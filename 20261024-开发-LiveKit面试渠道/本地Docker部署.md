# 本地 Docker 联调

## 当前本机业务进程（2026-10-24）

本机预约时间窗口测试开关已按用户指示配置为hr.livekit.enforce-schedule-window=false；需重新构建并由用户自行重启HR生效。只解除RTC准备/入会和按预约结束时间关闭的限制，不解除取消、结束、权限、告知和留存到期判断。

按用户最新指示，HR后端由用户自行启动；已停止本次由助手启动的后端PID31224，并移除对应backend.pid。Python转写worker PID31317保留运行，两个槽位继续重试；用户启动配置匹配的后端后会自动连接。未停止LiveKit、TURN或FunASR。

本机LiveKit业务与转写开关已在私有配置中开启。信令 `ws://127.0.0.1:7880`、FunASR `ws://127.0.0.1:10096`，worker回调 `http://127.0.0.1:38083/hr/hr-server-test`。员工/候选/移动入口分别配置为HTTP localhost1238/1239/1240下各自的hr-*-test目录；本次未启动三端Vite页面。

停止助手创建的后端前，真实HMAC领取接口返回成功且无待领取任务，5秒内nonce记录增长4条；尚无真实面试转写验证。后端未启动时worker出现连接失败重试属预期，不代表当前领取成功。

私有配置：按用户要求直接写入 `src/main/resources/app-dev.yml`，包含本机LiveKit/转写启用值、连接地址、三端入口及与worker一致的密钥，并在同一文件提供app.yml占位符所需的本地属性，无需在IDE额外填写环境变量。已用实际Solon依赖仅构造配置对象并完成解析（未启动HTTP、数据库或业务worker），清除HR_*环境变量后两个开关均为true、七组参数绑定一致；YAML无重复键。用户自行重新构建/启动后仍需复查运行接口，不能将离线检查当作运行态验证。修改前备份保存在.local/rtc-docker/app-dev-before-file-settings-*.yml。此前503的运行态覆盖原因尚未确定。

worker PID文件、日志及状态：`.local/rtc-docker/worker.pid`、`worker.log`、`business-status.json`。当前已运行，勿重复启动；需要重新启动worker时，在hr-server目录执行：

```sh
python3 tools/rtc-transcriber/deploy/run_local.py worker
```

前台worker可Ctrl+C停止；后台worker可核对PID文件后发送TERM。`local.py down`仅停止Docker服务，不会停止Python业务进程。HR后端按用户自己的方式管理，本次不再由助手启动。

以下内容记录此前基础设施部署过程；其中“未开启/未启动业务”是当时阶段状态，当前状态以上述执行记录为准。

2026-10-24，按用户要求完成本机 LiveKit/内置 TURN/FunASR 部署。三个基础服务均已启动，真实模型中文转写及经 LiveKit 的实际 worker 链路通过合成语音验证；未接通真实 HR 招聘业务，已通过的检查见末尾验收记录。

后续状态：用户另行授权共享数据库升级并纠正数据库/Mapping职责，DDL保留，首次多写的75条数据库Dataset登记已撤销，当前净增125条菜单按钮配置，见[数据库执行记录](../dbs/20261024-1200-LiveKit面试渠道.md)。本文“未迁移”描述仅指此前Docker联调阶段，仍未启用真实招聘业务或授权员工。

## 下载网络

用户明确要求 Docker 拉取不经过 Aurora。通过 Docker Desktop 自带本机设置接口修改 vm.proxy.mode 和 vm.containersProxy.mode 为 none，原配置备份在 hr-server/.local/rtc-docker/docker-proxy-backup.json。保持 Aurora 与 macOS 系统代理原设置。已核对 Docker 运行日志 host/Linux 均为 `proxy: disabled`，阿里云官方 registry 的路由经192.0.2.27/en0。后续镜像下载只用该通道，不为下载失败退回 Aurora。

## 目标

本地默认仅监听127.0.0.1，保留HR默认关态及现有会议渠道，不执行共享数据库迁移、不发送通知、不分配真实员工权限。FunASR CPU低并发；模型缓存是权重文件，不保存面试音视频。

官方 ARM64 镜像：LiveKit v1.13.10平台摘要 sha256:28fd7d58cee32086c777235824e7a2057663d962156a039c34156016ea102af7；FunASR online cpu0.1.13平台摘要 sha256:2d719554ea8168bfb6b5fe04c03353d8863f709653b2ac144408f9e2aff02948。Compose 使用不可变平台摘要，启动使用 `--pull never`，先完成下载再启动，不隐式更换镜像。

## 本机操作

工作目录为 `hr-server`，使用现有 Docker Desktop 与 Python3，不读取 HR 的真实数据库配置。当前模板面向已核实的 Apple Silicon ARM64；其它架构需重新核对平台摘要。

```sh
docker pull livekit/livekit-server@sha256:28fd7d58cee32086c777235824e7a2057663d962156a039c34156016ea102af7
docker pull registry.cn-hangzhou.aliyuncs.com/funasr_repo/funasr@sha256:2d719554ea8168bfb6b5fe04c03353d8863f709653b2ac144408f9e2aff02948
docker pull nginx@sha256:65645c7bb6a0661892a8b03b89d0743208a18dd2f3f17a54ef4b76fb8e2f2a10
python3 tools/rtc-transcriber/deploy/local.py init
python3 tools/rtc-transcriber/deploy/local.py up livekit tls
python3 tools/rtc-transcriber/deploy/local.py up funasr
python3 tools/rtc-transcriber/deploy/local.py status
```

`init` 首次生成随机 API key/secret 和30天自签名本地 TLS 证书，私有文件均位于被 Git 忽略的 `.local/rtc-docker/`，目录权限700、凭据600。再次初始化保留已有凭据。未安装系统根证书、未调整浏览器信任。

本机已有上述镜像时可跳过 pull。当前官方直连大镜像速度较低，本次额外使用私有临时分段下载器从同一官方 registry/签名 OSS 地址下载，全部层与配置 SHA256 校验后导入 Docker，再通过官方 digest pull 登记引用；未使用第三方镜像站。该临时下载缓存不属于业务源码或模型运行卷。

| 用途 | 本机地址 | 说明 |
|---|---|---|
| LiveKit 本地 SDK/业务联调 | `ws://127.0.0.1:7880` | 信令无TLS；默认端口绑定本机 |
| TLS 信令入口 | `wss://127.0.0.1:17443` | 自签名；浏览器和后端需按测试环境显式配置可信证书 |
| RTC | TCP7881、UDP7882 | 仅绑定本机 |
| 内置 TURN | UDP3478，中继UDP30000–30039 | 本地网络回退验证；未配置生产TURN/TLS443 |
| FunASR | `ws://127.0.0.1:10096` | 仅本机，容器内部10095；业务前端不直接连接 |

协议支持已按用户要求调整：HR业务可直接配置 `ws://127.0.0.1:7880`，三端可配置HTTP入口，转写回调可配置HTTP，无需证书或特别开关。现有17443 TLS入口作为可选方式；使用它时才需处理自签名证书信任。HTTP/HTTPS与WS/WSS均受支持，TLS为推荐项。当前Docker端口的本机绑定与浏览器的设备权限限制是独立事项。

模型首次启动需要下载权重，健康状态达到 `healthy` 才可进行转写。模型使用固定公开 ID/revision，关闭 LM/ITN 以减少本地初次验证占用；实际中文质量、标点和数字归一化仍需专门验收。容器最多4核/6GiB；这不是并发容量承诺。

默认本机配置不适合手机访问；手机里的127.0.0.1指手机自身。局域网联调可执行：

```sh
python3 tools/rtc-transcriber/deploy/local.py init --advertise-ip 192.0.2.23
python3 tools/rtc-transcriber/deploy/local.py up livekit
```

此时自动叠加 `compose.lan.yaml`，保留127.0.0.1端口，同时只在指定局域网IP增加信令TCP7880、媒体TCP7881/UDP7882、TURN UDP3478及中继UDP30000–30039；ICE公布局域网IP，LAN模式关闭容器回环候选以避免地址映射冲突。不向局域网开放FunASR、可选自签名TLS入口或所有主机网卡。密钥、证书和模型缓存保留，不拉取镜像。up会重建所选服务以应用生成的挂载配置。IP变化后须重新初始化并重建LiveKit。

后端内部仍设 `HR_LIVEKIT_URL=ws://127.0.0.1:7880`，另设 `HR_LIVEKIT_CLIENT_URL=ws://192.0.2.23:7880`；后者仅用于浏览器入会，不改变既有会议任务的内部地址快照。三端页面入口配置使用各自可达的局域网地址。后端代码及配置更新后由用户重启，不由本地基础设施脚本启动。

业务支持HTTP/WS，不强制证书。浏览器获取摄像头/麦克风仍受安全上下文约束：普通局域网HTTP通常不能申请设备权限；如所用手机浏览器限制该能力，需另行提供设备信任的HTTPS页面及WSS信令。不要直接使用不受信任或不含正确SAN的既有本地自签名证书。

局域网合成探测（不调用硬件）：

```sh
RTC_PROBE_SIGNAL_URL=ws://192.0.2.23:7880 RTC_PROBE_TURN_HOST=192.0.2.23 .local/rtc-venv/bin/python tools/rtc-transcriber/deploy/probe_local.py
```

## 无录像与转写处理

本模板没有 Egress、录像容器或音频文件卷。FunASR 根文件系统只读、临时目录使用 tmpfs、禁用 core dump，持久卷仅为模型缓存；服务 stdout 丢弃，Docker 日志驱动设为 `none`，避免上游 INFO 打印识别正文。生产配置仍需按实际运行时检查，不能由 worker 不写文件推断所有依赖均不落盘。

合成测试使用系统已安装的 Tingting 语音生成“你好，这是本地面试测试。”；测试临时 WAV 转为内存 PCM 后立即删除，不采集人声、不调用摄像头。发送方把合成 PCM 发布到 LiveKit；真实 Python worker 以不可发布的订阅身份接收，再调用本地真实 FunASR。业务回调为内存替身，因此不访问 HR 库、不会发送通知。此测试不证明 HR 的真实鉴权/迁移/业务状态联调已完成。

```sh
.local/rtc-venv/bin/python tools/rtc-transcriber/deploy/probe_local.py
.local/rtc-venv/bin/python tools/rtc-transcriber/deploy/probe_asr_local.py
```

虚拟环境使用 Python3.12 和 `tools/rtc-transcriber/requirements.lock`。中文测试还需要本机 `say` 的 Tingting 语音及 `ffmpeg`，这些是测试依赖，不参与业务运行。探测房间为随机名称，结束后删除；结果写到私有本地目录的 `rtc-probe.json` / `asr-probe.json`。

## 停止与回滚

```sh
python3 tools/rtc-transcriber/deploy/local.py down
```

只停止并删除本项目容器/网络，保留本地镜像、随机密钥和模型缓存，方便继续验证。HR 的媒体/转写开关仍默认关闭；本步骤不对真实库迁移、不启动真实业务 worker。

Docker 直连是 Desktop 级设置，也适用于其它 Docker 下载。原配置保存在私有备份文件；如需回滚，可将该文件原样 POST 到 Docker Desktop 本机 `backend.sock` 的 `/app/settings`。不要将带凭据的设置文件提交仓库或输出到日志。按本次用户要求，当前保持直连。

## 已完成验收

- Docker 的 `proxyHttpMode` 和 `containersProxyHttpMode` 均为 `none`；运行日志确认 host/Linux proxy disabled。官方 registry 的下载 curl 显式使用 `--noproxy '*'`。
- LiveKit、nginx TLS 容器已启动；HTTP返回OK，TLS入口使用 `curl --cacert` 成功校验证书。
- STUN Binding 成功；正常和强制 TURN 两条链路均收到5帧合成音频及1帧合成视频，接收方面试官身份发布轨道数为0。仅验证本机 UDP TURN，不代表企业防火墙/TLS443回退通过。
- Python 转写协议回归8项通过；本地脚本语法和 Compose 配置检查通过。
- FunASR 官方 ARM64 镜像约1.1GiB压缩大小，直连下载、层/配置摘要核验、Docker导入及官方摘要登记均通过；模型缓存约747MiB，容器 `healthy`。
- 真实 FunASR 直连识别输出“你好，这是本地面试测试。”；同一合成语音经 LiveKit 麦克风轨道、实际 Python `Assignment` 和真实 FunASR 后得到相同最终文字，1个最终段落、完成事件为 `complete`，订阅 worker 无发布轨道。业务回调仅为内存替身。
- 合成测试后模型缓存未发现 `.wav/.pcm/.mp3/.mp4/.webm/.flac/.ogg/.log` 文件；容器 `/tmp` 检查仅有 ModelScope 会话元数据，未见音频。实际配置核对为根文件系统只读、日志驱动 `none`、core hard/soft均0。测试的临时合成 WAV 已删除。以上是本次短样本观测，不代替生产长会及其它运行时版本验收。
- 测试后空闲内存：FunASR约984MiB、LiveKit约33MiB、nginx约10MiB，不能据此推导并发容量。三个容器保持运行，所有映射端口仅绑定127.0.0.1。
- 最后复核 Docker 两处代理仍为 `none`；未改变 Aurora/macOS 系统代理，未迁移共享库、授权员工、发布或提交 Git。


## 2026-10-25 电脑端同源信令

本机浏览器如果能连接127.0.0.1但连接局域网信令失败，PC/H5开发环境使用同源/hr/rtc-proxy，由Vite转发到本机7880；业务API也通过相对/hr/hr-server-test及Vite转发38083。无需为此重启HR，前端刷新后生效；若自行重启前端，仍使用原pnpm dev命令。生产/test构建没有配置VITE_RTC_SIGNAL_PROXY_PATH时继续使用后端签发的地址。

电脑面试官入口仍为http://localhost:1238/hr/hr-qw-test/，电脑应聘者入口用http://localhost:1239/hr/hr-h5-test/；设备权限由本人在浏览器授权。用户已暂停手机测试，暂时不部署手机HTTPS入口。此前尝试创建的hr-rtc-web独立容器已删除，原LiveKit/FunASR/worker保留运行；证书与网关预备文件仅保存在私有本地目录，不涉及系统或手机信任。


## 2026-10-26 Docker重置后的镜像恢复

已恢复本文三个原固定摘要的ARM64镜像，现有compose.env引用均已校验可用。DockerHub直连失败时使用DaoCloud公开入口拉取并验证原摘要，临时registry mirror在登记原引用后已移除；Docker两处代理保持none。FunASR复用此前官方来源的归档，配置及23层SHA256复核通过，并重新登记阿里官方摘要。模型缓存保留。本轮仅恢复镜像，尚未启动容器；后续仍可使用既有local.py up命令，按用户要求不代启动HR后端。详见验证记录。


## 2026-10-26 本机测试启动状态

当前电脑测试使用127.0.0.1信令/ICE/TURN及本机FunASR，旧192.0.2.23已失效，相关基础设施配置已备份并改回回环。LiveKit/TURN、FunASR及Python转写worker已恢复运行；TLS反代17443和手机网关18443关闭。原HR38083后端由用户管理。当前/hr/rtc-proxy合成音视频及强制TURN通过，真实FunASR直连/经LiveKit合成中文转写complete。转写worker正常关闭连接时不再误置failed，异常断开仍保留partial。


## 仅向VPN开放信令给远端nginx

2026-10-26检测时本机LAN192.0.2.25、VPN192.0.2.26。如最后一层nginx跨机器连接本机，可执行：

```sh
python3 tools/rtc-transcriber/deploy/local.py init --signal-bind-ip 192.0.2.26
python3 tools/rtc-transcriber/deploy/local.py up livekit
```

此选项仅增加指定地址的TCP7880，保留127.0.0.1；与advertise-ip发布媒体/ICE/TURN不同，不更改媒体候选或其它端口。运行后已验证两地址无令牌校验返回401；远端nginx仍需从其自身网络验证可达性，并指向实际VPN地址。VPN地址变化要重新配置。init不带此参数并up livekit可撤销额外监听。

公网经宝塔→nginx1→nginx2→LiveKit时，宝塔及nginx1保留完整/hr/rtc-proxy路径，nginx2直连7880并用proxy_pass末尾/去掉前缀，三层均透传Upgrade。此模式末端不经过Vite；本机开发仍可用Vite同源代理。

注意：后续检测中192.0.2.26从网卡消失；当前等待用户恢复VPN并确认地址。上述信令监听配置不负责建立VPN，只有VPN在线且远端具有路由时才能从第二层访问。不要依据本机回环正常断言公网链路已通。
