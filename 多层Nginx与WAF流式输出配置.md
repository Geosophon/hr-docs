# 多层 Nginx 与 WAF 流式输出配置

适用场景：浏览器通过 WAF、OpenResty 和多层 Nginx 访问 HR 的 SSE 流式接口。每一跳都需要及时转发响应片段，并把后端的关闭缓冲指示传给下一跳。只调整其中一层，其他层仍可能把内容攒到结束后一次性输出。

本次在第二层补充 `proxy_pass_header X-Accel-Buffering;` 后，用户于 2026 年 10 月 17 日确认流式输出恢复。后续部署应保留这项配置，并同时核对各层的响应缓冲、WAF 响应处理和请求大小限制。

## 转发链路与配置位置

```text
请求方向
浏览器 → 公网 WAF 或 OpenResty → 外层 Nginx → 内层 Nginx → HR 后端

响应方向
浏览器 ← 每一层及时转发响应片段，并继续透传 X-Accel-Buffering: no ← HR 后端
```

WAF 可能与某层 Nginx 部署在一起，也可能是独立入口。按实际请求路径检查，不以服务器名称或预期的层数代替验证。

本次涉及的 HR 流式接口为：

- `/hr/hr-server/agent-debug/stream`：交互测试，会创建模型任务。
- `/hr/hr-server/agent-calls/stream`：只读订阅已有调用记录，适合检查转发链路。

在每层**实际匹配这些接口的 `location`** 内配置。前端静态资源 `/hr/hr-qw` 的设置不会自动作用于后端 `/hr/hr-server`；同级 `location` 之间也不互相继承。

## 各层统一使用的配置片段

将以下内容合并进每层已有的后端代理 `location`，保留该层原有的 `proxy_pass`、Host、来源地址、鉴权和 TLS 配置。不要新建一个缺少原有鉴权或转发规则的重复 `location`。

```nginx
# 当前这一层立即转发响应，不攒完整结果
proxy_buffering off;
proxy_cache off;

# 继续向外层传递后端的 X-Accel-Buffering: no
proxy_pass_header X-Accel-Buffering;

# 固定使用兼容流式代理的上游协议，清除普通 HTTP 请求的逐跳连接头
proxy_http_version 1.1;
proxy_set_header Connection "";

# 排除压缩链路带来的额外攒包
proxy_set_header Accept-Encoding "";
gzip off;

# 这些值是运维基线，可按实际心跳和网络情况调整
proxy_read_timeout 300s;
proxy_send_timeout 300s;
send_timeout 300s;

# HR 调试附件使用 Base64 JSON，预留编码和历史对话空间
client_max_body_size 12m;
```

以本次内层 HR 后端为例，合并后的关键部分如下；其他层沿用各自原来的上游地址：

```nginx
location /hr/hr-server {
    proxy_pass http://192.0.2.20:38083;

    proxy_buffering off;
    proxy_cache off;
    proxy_pass_header X-Accel-Buffering;

    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Accept-Encoding "";
    gzip off;

    proxy_read_timeout 300s;
    proxy_send_timeout 300s;
    send_timeout 300s;
    client_max_body_size 12m;

    # 保留原有 Host、可信来源地址及其他业务转发配置
}
```

`proxy_set_header` 有自身的继承规则：在 `location` 新增该类指令后，需核对原来在 `server` 层配置的 Host、来源地址等是否仍被正确设置。不要直接用示例覆盖完整站点配置。[Nginx 请求头继承规则](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_set_header)

## 必要条件与兼容性设置

| 配置或行为 | 作用与使用条件 |
| --- | --- |
| `proxy_buffering off` | 关闭当前代理的响应缓冲。每层都应明确核对，避免依赖未知的默认值或继承值。 |
| `proxy_pass_header X-Accel-Buffering` | Nginx 默认隐藏上游响应中的 `X-Accel-*` 头；这项配置让关闭缓冲的指示继续到达外层，是本次修复的关键补充。 |
| `proxy_cache off` | 防止继承父级的代理缓存策略，流式响应应实时来自后端。 |
| `proxy_http_version 1.1` | 固定上游协议，避免不同 Nginx 版本的默认值差异；日志出现 HTTP/1.0 是排查线索，本身不足以证明一定发生缓冲。 |
| `Connection ""` | 用于普通 HTTP SSE。SSE 不需要 WebSocket 的 `Upgrade` 或 `Connection: upgrade`。 |
| `Accept-Encoding ""` 与 `gzip off` | 分别阻止上游压缩和当前层 gzip，作为低延迟输出的兼容性基线；压缩并非在所有实现中都会破坏流式传输。 |
| 超时和心跳 | 超时应大于正常心跳间隔。`proxy_read_timeout` 是两次上游读取之间的超时，不是整个请求总时长。 |
| `client_max_body_size` | 控制请求体大小，解决上传被拒绝的问题，与响应是否及时输出分别检查。 |

`proxy_pass_header` 不负责关闭当前层缓冲；它负责把响应头向外传。若所有层都已显式关闭缓冲，透传该头并不是 SSE 协议本身的硬性要求，但在本项目多层代理和 WAF 链路中应统一保留。[响应缓冲与控制头](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_buffering)、[默认隐藏的响应头](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_hide_header)

## WAF 层的额外检查

在 WAF 中找到 `www.example.invalid` 实际命中的站点、回源和 URL 规则，再核对以下事项：

1. SSE 路径使用实时回源，响应缓存和代理响应缓冲关闭；后台生成的 Nginx 配置中确实包含相应规则。
2. 后端的 `Content-Type: text/event-stream` 和 `X-Accel-Buffering: no` 能进入 WAF 的代理处理；没有通过 `proxy_ignore_headers X-Accel-Buffering` 忽略这项指示。
3. 响应内容检查、内容替换、页面注入、压缩等处理不会要求先收齐整个 SSE 响应。存在此类处理时，使用产品支持的 SSE 配置或仅为明确的流式接口调整相应响应处理规则。
4. 请求体检查上限足够接收 Base64 JSON。WAF 自身的检查上限可能独立于 Nginx 的 `client_max_body_size`。
5. WAF 的连接空闲超时允许心跳持续通过。

保留认证、权限、访问控制和请求侧防护。不要把“关闭响应缓冲”直接等同于关闭整个 WAF，也不要把所有 HR 接口加入不检查的白名单。不同 WAF 产品和版本的设置名称不同，应以实际生成配置和逐段到达测试为准。

本次 13MiB 的合成请求收到宝塔 WAF 的“Nginx缓冲区溢出”页面，HTTP 状态却为 200。因此验收必须同时看状态、响应类型和响应内容，不能只看 HTTP 200。

## 后端与浏览器的配合

HR 后端使用以下响应头，并在每个事件写入后执行 `flush()`：

```http
Content-Type: text/event-stream;charset=UTF-8
Cache-Control: private, no-store
X-Accel-Buffering: no
```

事件必须以空行结束，例如 `data: {"type":"content","text":"片段"}\n\n`。交互测试连接每 5 秒发送注释心跳；调用记录订阅约每秒检查一次变化，并发送 `feed` 事件维持连接。依据：[交互测试控制器](../hr-server/src/main/kotlin/com/zz/platform/sd/hr/ai/AgentDebugController.kt)、[调用记录控制器](../hr-server/src/main/kotlin/com/zz/platform/sd/hr/ai/AgentCallFeedController.kt)、[调用记录事件游标](../hr-server/src/main/kotlin/com/zz/platform/sd/hr/ai/AgentCallFeed.kt)。

浏览器通过 `fetch` 的响应流持续读取，并按 SSE 空行边界处理完整事件。不能先等待 `response.text()` 或完整 JSON 返回后才显示。浏览器请求头中的 `Accept: text/event-stream` 可以表达期望，但不会自动关闭代理缓冲。

## 请求大小与常见误区

HR 调试附件合计最多 6MiB，Base64 后约为 8MiB，另有提示词和历史对话。后端公共配置为 `server.request.maxBodySize: 12MB`；各层网关至少要允许本项目实际支持的完整请求，WAF 还需满足自身的请求体检查上限。

同一台 Nginx 中，`client_max_body_size` 在匹配到的 `location` 显式配置后，会覆盖从 `server` 或 `http` 继承的值。另一台代理的限制仍独立生效；某层允许 500m，不会使其他层也允许 500m。[请求大小配置](https://nginx.org/en/docs/http/ngx_http_core_module.html#client_max_body_size)

以下设置不能替代关闭响应缓冲：

- `proxy_request_buffering off` 控制的是上传请求体缓冲，不是模型响应缓冲。附件完整上传后才开始生成回复，也不能据此认定 SSE 有故障。
- `client_body_buffer_size` 是读取请求体的缓冲区大小，不是通用上传上限。特定 WAF 插件对它的依赖要单独检查。
- `proxy_max_temp_file_size 0` 只禁止把代理响应写入临时文件，不能关闭内存中的响应缓冲。
- `proxy_set_header X-Accel-Buffering no` 设置的是发给上游的请求头，不能代替响应头的 `proxy_pass_header`。
- `add_header X-Accel-Buffering no` 可向下一跳声明策略，但不会自动替代当前层的 `proxy_buffering off`；本项目优先透传后端原有的控制头。
- `chunked_transfer_encoding on` 无需作为通用修复反复添加；HTTP/2 也不使用 HTTP/1.1 的 chunked 编码。

## 配置加载与回滚

先备份实际挂载的配置文件，修改每层对应的站点配置。容器部署时，修改宿主机挂载源文件，避免只在容器内临时修改而在重建后丢失。

在**真正提供服务的实例或容器**内检查：

```bash
docker exec nginx nginx -T
docker exec nginx sh -c 'nginx -t && nginx -s reload'
```

非容器环境使用实际进程对应的 Nginx 可执行文件和配置路径执行 `nginx -T`、`nginx -t`、`nginx -s reload`；启动时使用了 `-c` 的实例，检查和重载也要指定相同配置。WAF 托管的配置优先通过其管理入口更新，防止后续被面板覆盖。[Nginx 检查与重载](https://nginx.org/en/docs/beginners_guide.html#control)

检查输出中包含预期文件路径和实际命中的 `location`。`nginx -T` 只证明磁盘配置可读取和校验，还要确保重载成功且请求命中该实例。不要公开粘贴可能含凭据的完整配置。

需要回滚时，恢复本次备份的配置，重新执行语法检查和平滑重载，再检查普通 API 与流式接口。无需为这些代理设置重启 HR 后端。

## 逐层验证

先用有权限的员工会话订阅只读 `/agent-calls/stream`，避免为了测网络反复创建模型任务。在受控内网或 SSH 隧道中测试后端和内层入口，在公网通过正常 HTTPS 测试 WAF 入口；保留证书验证。

| 检查点 | 观察内容 |
| --- | --- |
| 后端直连 | 收到开始事件后，持续收到心跳或增量事件。 |
| 内层代理入口 | 数据到达时间与后端接近，没有一直等到连接结束。 |
| 外层代理入口 | 保持同样的逐段到达行为。 |
| 公网 WAF 入口 | 响应类型为 SSE，事件持续到达，浏览器界面随片段更新。 |

可在浏览器开发者工具的 Network 中查看 EventStream 或响应接收过程；使用命令行时，`curl -N` 用于关闭 curl 自身的输出缓冲，不能控制服务端代理。诊断时只记录事件时间、类型和字节数，不公开 Session、简历或模型正文。

若某一跳之前持续有事件，经过该跳后才集中出现，重点检查该跳的缓冲和响应处理。边界请求返回 401/403 只能证明认证拒绝，不能验证 SSE；HTTP/1.0、`Server: openresty` 或未看到最终响应头，也都不能单独证明缓冲根因。

最后在交互测试中发送合成文字，确认思考或正文在完成前已逐段显示；再用支持范围内的合成附件验证请求大小。若只看到心跳、模型正文直到最后才出现，还需检查模型服务是否真正逐段返回，以及后台增量保存和前端处理是否及时。

## 本次排查记录

| 检查事项 | 结果及范围 |
| --- | --- |
| 上传限制 | 最初约 2MiB 合成请求返回 413；调整后 2MiB、9MiB 请求到达应用并返回无会话的 401。 |
| 更大请求 | 13MiB 请求被宝塔 WAF 返回 HTML 拦截页，状态为 200；未据此确定精确的 WAF 阈值。 |
| 内层配置 | 检查时 `/hr/hr-server` 已允许 500m，并关闭响应缓冲、代理缓存和 gzip，使用上游 HTTP/1.1。500m 是该实例当时的配置，不是本项目建议的业务附件上限。 |
| 公网入口 | 内层访问日志显示来源为 `122.112.249.49`，该入口当时仍以 HTTP/1.0 转发。 |
| 恢复确认 | 补充响应头透传配置后，用户确认流式输出恢复；最终 WAF 完整配置未另行导出归档。 |

部署时以实际入口、生成配置和逐层事件到达情况为验收依据，保留 `proxy_pass_header X-Accel-Buffering;`，避免下次复制配置时遗漏。
