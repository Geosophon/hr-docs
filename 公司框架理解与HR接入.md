# HR项目公司框架开发规范与接入详解

日期：2026-10-11（Asia/Shanghai）  
状态：依据用户授权作为本项目开发规范，由[AGENTS.md](AGENTS.md)引用；包含已核对事实、执行规则、建议及待确认项。当前已建立三个工程并完成HR应用登记及基础联调；招聘业务尚未实现。

用户指定：后端使用sd公司框架，前端框架参考sstde，前端样式此前参考eom-page，用户在建项阶段明确以eom-pc实际部署界面为准。2026-10-11进一步确认MIXED部署、standalone前端、PostgreSQL、applicationId=`hr`；本轮进一步提供租户`zz`、业务client `qw/h5`和HR数据源`192.0.2.21 / PLATFORM_DB_USER / hr`（用户/schema均hr，端口5432已确认并核验）；平台系统使用同一数据库的PLATFORM_DB_USER用户和PLATFORM_DB_USER schema。后端常规业务统一Dataset，仅具体协议或传输受限时允许例外。此前通用Spring Boot方向及候选人常规Controller建议均被此方向替代。

## 0. 适用范围、约束强度与阅读顺序

本规范适用于HR系统的后端、管理Web、应聘H5、二期微信小程序及相关集成、数据库、任务、测试和部署配置。后续开发、迁移或排查上述内容时，先阅读本规范，再按功能读取框架skill及真实源码。

- **必须/禁止**：本项目执行规则，包括统一框架、数据访问、权限、跨层字段契约和敏感数据处理。
- **源码事实**：记录2026-10-11所读版本的行为，升级依赖后应重新核对。
- **建议**：实现方向或评审起点，不代表端口、模式、组件、容量或供应商能力已确定。
- **待确认**：不能静默写入代码、配置或数据库的决策和环境参数。

优先级按`docs/AGENTS.md`既有规则执行。本文是该文件引用的专项规范，不另建相互冲突的优先级；明确的用户要求优先。框架skills作为实施指南使用，若其目录、流程或约定与本项目AGENTS冲突，以本项目AGENTS为准，记录差异，确有未解决冲突再确认。

推荐阅读顺序：

1. 本项目`AGENTS.md`和本规范：确定规则与已选择的技术方向。
2. `project.md`及`architecture.md`：确定业务范围和模块边界。
3. 对应开发skill及必要引用：确定模板、接口和操作方法。
4. 当前实际依赖版本的源码与公开导出：防止套用旧API。
5. 当前功能的需求、计划和验收：再进行实现与验证。

本规范引用参考项目供只读核对。读取sd、sstde和eom不意味着可以修改它们，公共框架变更须单独明确范围并完成对应流程。

## 1. 资料来源与实际位置

| 用途 | 实际目录 | 本次核对 |
|---|---|---|
| 框架资料与skills | `/path/to/data/workspace/zz/platforms/sd/docs/sd` | 项目总览、技术白皮书、API/手册相关章节、编码规范、四个开发skills及核心引用 |
| 后端源码 | `/path/to/data/workspace/zz/platforms/sd/platform-sd` | POM、统一入口、Mapping加载、Anyline事务/数据源、认证、企微登录、短信、文件处理 |
| 前端框架与应用 | `/path/to/data/workspace/zz/sstde/zz-gis-engine` | workspace/package、公开导出、DataService、layout、platform/pm/sstde-admin应用关键链路 |
| 样式参考 | `/path/to/data/workspace/zz/eom/eom-page` | theme、布局、移动断点、Element Plus样式、主题初始化 |

源码HEAD记录：后端`63636f8`，sstde前端`07927ccd`，eom-page`1b749b09`。读取的是当前工作目录内容，HEAD仅作定位，不代表工作区无未提交改动或已部署版本一致。

本次没有逐个审核全部应用和全部源文件；已盘点apps并重点追踪HR相关的主链路。不将源码存在视为已运行验收通过，也不将框架源码版本视为本地Maven/npm实际可用发布物。

## 2. 框架的核心开发方式

Platform-SD是配置驱动的业务平台，菜单、按钮、模型、Dataset及权限共同定义业务操作。本项目管理端及应聘端常规JSON业务都必须通过Mapping/Dataset，不另建通用CRUD Controller；候选人身份通过独立鉴权组件适配。service/repository和供应商适配器属于内部实现，不能作为绕过Dataset的理由。

```text
前端 route.meta.menuId
  → useDataService().button(buttonId)
  → context-path + /applicationId/clientId/menuId/buttonId
  → mappings/**/applicationId-clientId.yml
  → modelId.datasetId
  → SQL Settings / Groovy Script / BeanDataset
  → Anyline业务库 + 权限检查
  → Dataset数据及UI配置
  → ZZPage / ZZForm / ZZTable 或复杂自定义页面
```

- `context-path`为部署前缀，不属于四段业务入口。
- Mapping文件作用域来自文件名，目录仅用于组织；文件系统与JAR均递归扫描。
- 标准查询与保存用SQL Dataset；状态流转、排期冲突、复核、外部调用编排用BeanDataset。
- 文件型Groovy由共享ScriptDataset执行，不再额外包装；旧Script Bean才需要兼容适配。
- 静态跨应用Dataset与Transfer、Bean内部`datasetCalls + DatasetInvoker`是不同能力，不可混用。
- **当前HR的文件配置方式**：数据库配置菜单、按钮、租户可用关系和权限；菜单按钮到Dataset的对应关系只由 `src/main/resources/mappings` 定义，SQL/Script配置从资源加载、BeanDataset从代码注册。不得为此重复写 `zz_model`、`zz_dataset`、`zz_menu_button_op`。2026-10-24用户纠正后，LiveKit误增的75条登记已精确撤销；旧功能的历史数据库记录不在本次清理范围内。
- 九思不是自动等同于Platform-SD Provider；其Bearer API用业务集成适配器调用，不能套公司服务间HMAC协议。

源码依据：[统一入口](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-core/src/main/kotlin/com/zz/platform/sd/core/consumer/NewDataController.kt:25)、[Mapping加载](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-core/src/main/kotlin/com/zz/platform/sd/core/config/MappingsLoader.kt:25)。

## 3. 后端技术与数据库约定

当前POM：`platform-sd 0.2-SNAPSHOT`、Solon `4.0.3`、JDK `21`、Kotlin `2.1.20`、Anyline `17.7.6-SNAPSHOT`、Groovy `5.0.1`。HR后端采用公司框架，不另建Spring Boot/MyBatis/JPA体系；实际开发先核对本地依赖一致性，不擅自更新Snapshot。

数据库规则对所有代码适用，包括定时任务、回调、文件Controller和集成服务：

- 当前租户应用用`getDb()`，平台自有能力才用`getSysDb()`；业务数据库通过平台登记及租户应用关联解析。
- 多表写入、排期占位、状态迁移在同一Anyline服务事务中进行，失败抛出异常回滚。
- 普通查询使用框架列表/条件API，复杂SQL参数绑定；动态排序等采用服务端白名单。
- 前端及Dataset字段camelCase，数据库字段snake_case；雪花ID前端按字符串避免精度丢失。
- 写入使用真实列元数据和RowUtil过滤；ID由框架ID生成器产生。
- 新业务表保留7字段：`id bigint`、`founder bigint`、`founder_name varchar(200)`、`found_time timestamp`、`updater bigint`、`updater_name varchar(200)`、`update_time timestamp`。
- PostgreSQL schema按各连接用户名派生，连接URL、平台登记、初始化和回查保持一致，不回退public。

依据：[POM](/path/to/data/workspace/zz/platforms/sd/platform-sd/pom.xml:6)、[业务选库](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-core/src/main/kotlin/com/zz/platform/sd/core/db/datasource.kt:263)、[事务扩展](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-core/src/main/kotlin/com/zz/platform/sd/core/db/transaction.kt:9)。

## 4. 平台部署方式与身份

| 方式 | 组合 | 对HR的含义 |
|---|---|---|
| 独立项目 | MIXED＋本地default | 携带完整default配置与模块，管理平台库及内部Session |
| 接公司统一用户平台 | CONSUMER＋远程default | 平台验证会话、权限及获取业务库配置；HR不直连平台库 |
| 单独平台服务 | PROVIDER＋本地default并开放remote | 平台基础服务，不是HR业务端默认模式 |

本项目已选择MIXED＋完整本地default，应用标识为`hr`，一期不依赖远程统一用户平台。平台系统与HR业务使用同一PostgreSQL数据库PLATFORM_DB_USER，分别由PLATFORM_DB_USER/PLATFORM_DB_USER和hr/hr账号/schema连接，连接池独立；租户采用用户指出的已有`zz`，业务client为`qw`（按企微管理入口使用）；两套连接参数见[架构§4.3](architecture.md#43-本轮提供的身份及数据库参数)。两套连接的连通性/权限已核验，候选人client为h5，不能套用sstde/pm的历史值。CONSUMER/PROVIDER仅为框架能力说明，不是一期备选默认配置。

管理端可以复用已有企微外部身份能力：prepare生成授权URL，callback换取外部身份，再关联已有平台用户建立平台会话。源码支持QR_CONNECT和OAuth路径；实际企微PC/手机环境、回调域名和权限仍须验证。未绑定身份不能自动成为HR或面试官。

依据：[企微适配器](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-auth/src/main/kotlin/com/zz/platform/sd/auth/ext/provider/wecom/WeComExternalLoginProvider.kt:12)、[外部身份API](/path/to/data/workspace/zz/platforms/sd/docs/sd/api.md:812)。

候选人是外部用户：不能用内部员工会话或前端提交的tenantId/applicationId代替身份认证。源码有No-Session分支，但它只用于上下文处理，不是候选人“只看本人”权限方案。应聘端设计独立验证码验证、候选人会话、每条资料归属检查，并通过可信上下文桥接调用候选人Dataset；不将候选人建成员工。具体拦截器接线、平台审计字段及精确授权委派先做原型验证。

`LoginScript`当前是账号密码＋图形验证码；`sso.genCode/checkCode`是会话认证码交换，不能当成短信OTP。[登录源码](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-auth/src/main/kotlin/com/zz/platform/sd/auth/script/sso/LoginScript.kt:22)。

框架已有短信配置、HTTP模板发送和管理测试发送；尚未从已查看代码确认完整候选人短信登录接口。可评估复用发送底层，但OTP存储、一次性验证、频控、候选人建号、业务通知/回执仍要实现。已有Sender把渲染后的URL及部分响应写入发送日志，若含手机号/验证码/密钥需适配脱敏后再复用。

依据：[短信发送](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-auth/src/main/kotlin/com/zz/platform/sd/auth/dataset/messageconfig/MessageSender.kt:22)、[测试短信入口](/path/to/data/workspace/zz/platforms/sd/platform-sd/platform-sd-auth/src/main/kotlin/com/zz/platform/sd/auth/dataset/messageconfig/MessageConfigService.kt:51)。

## 5. 前端框架与应用参考

参考sstde工程为pnpm workspace：apps是运行应用，packages是可复用业务，components是基础控件，libs是HTTP/路由/Store服务，utils是纯函数。HR自身已选择standalone，按发布包公开导出复用这些能力，不直接加入参考workspace。读取的根配置要求Node `^20.19.0 || >=22.12.0`，pnpm `10.11.0`；应用使用Vue3、Vite、Element Plus、Pinia。

apps已盘点：platform、sstde、sstde-admin、dac、element-map、pm、project-generator、support-example、test、tmp。其中platform用于平台管理和外部身份参考；pm是非GIS业务的配置页面样本；sstde/sstde-admin可核对成熟壳层及多应用行为；support-example供组件参考。历史业务逻辑不自动迁入HR。

- 标准页面用ZZPage、ZZForm、ZZTable、分页、动态按钮。
- 首次查询请求RequireAllConfig，之后只更新数据和分页。
- 下拉和面试官选择Dataset必须绑定到当前页面当前按钮Mapping。
- DataService默认从route.meta.menuId取菜单，响应按model.dataset读，不附provider前缀。
- Pinia先于业务packages安装；HTTP初始化在页面发请求前；公开CSS和导出必须核对。
- 管理菜单按钮由平台配置和后端授权提供，不以前端硬编码角色代替。
- 新项目用skill内置模板，既有apps用于参照行为；未选择产品复制模式时不整套复制现有app。
- workspace内依赖可用workspace:^；standalone仅消费发布包公开入口，不深层导入或引用相邻项目源码。

依据：[DataService](/path/to/data/workspace/zz/sstde/zz-gis-engine/libs/base/src/service/data-service.ts:50)、[PM配置页面](/path/to/data/workspace/zz/sstde/zz-gis-engine/apps/pm/src/views/components/PmDatasetPage.vue:1)、[PM启动入口](/path/to/data/workspace/zz/sstde/zz-gis-engine/apps/pm/src/main.ts:1)。

HR主要使用base库与组件；没有业务需要时不加入Cesium、地图、SSTDE数据胶囊等GIS页面。不过components-base当前peer依赖中含libs-gis，需按包实际依赖解决构建，不能承诺所有GIS依赖可直接删除。

## 6. EOM样式的采用边界

视觉参考为`/path/to/data/workspace/zz/eom/eom-page`，功能、权限、路由、数据协议仍遵循Platform-SD前端框架。

已核对的样式：

| 项目 | EOM当前定义 | HR采用建议 |
|---|---|---|
| 主色 | rgba(25,81,193,1)，即#1951C1 | 管理端主题主色 |
| 页面底色/内容 | #f2f3f5 / 白色 | 工作台、候选人详情及管理页面 |
| 主文字 | rgba(50,50,51,1) | 标题与主要文本 |
| 字号 | 14px基础字号，语义字体变量 | 保留层级，小屏考虑触控及输入可读性 |
| 间距 | --gap-*、页面/表单/模块语义变量 | HR主题统一定义，避免逐页硬编码 |
| 顶栏 | 主色底，60px菜单高度 | 管理端顶部视觉参考 |
| 侧栏 | 230px，1200px以下200px | 桌面参考；窄屏折叠/抽屉 |
| 移动布局 | useMyBreakpoints以1000px为界，隐藏顶部/标签/侧栏 | 保留手机导航和返回，不只隐藏所有导航 |
| 表格/表单 | 浅色表头、单元格间距、强调标签 | 按ZZTable/VXE及ZZForm实际DOM适配 |

EOM包含自己的`@skzz-platform/*`、`@vunk/*`、UnoCSS和Naive UI，与sstde的`@skzz/*`并非同一包体系。复用视觉变量及局部样式，按需重写布局，不把旧API/登录/Store或全局reset直接混入HR。Element Plus与VXE版本不同，表格、弹窗、日期控件等需验证覆盖选择器。

源码依据：[主题颜色](/path/to/data/workspace/zz/eom/eom-page/packages/theme/element-plus/color.ts:1)、[字体](/path/to/data/workspace/zz/eom/eom-page/packages/theme/font/index.ts:1)、[间距](/path/to/data/workspace/zz/eom/eom-page/packages/theme/gap/index.ts:1)、[EOM布局](/path/to/data/workspace/zz/eom/eom-page/app/src/layouts/default/index.vue:1)。

sstde基础layout当前移动断点992px，EOM为1000px。HR实施时统一壳层断点，页面内用可用宽度适配，不让两套设备判断同时控制导航。现有通用布局不等于候选人卡片、面试报告、排期和评价已自动适配；这些页面仍需按既定方案专门设计。

## 7. HR业务映射建议

| HR功能 | 框架实现方向 |
|---|---|
| 职位/配置/普通列表 | SQL Dataset＋配置UI＋平台菜单按钮 |
| 简历报告、对话时间线、照片 | 自定义详情组件，后端受控读取及对象权限 |
| 初筛提交与人工复核 | BeanDataset＋service/repository＋异步任务 |
| 双方预约、改期、录用确认 | BeanDataset＋Anyline事务＋状态/版本校验 |
| 九思与腾讯会议 | 服务端HTTP/SDK适配器，长期密钥不进前端 |
| 初面控制及文字记录 | Mapping/BeanDataset＋候选人会话与状态校验 |
| 音视频流与文件字节 | 协议需要时媒体SDK/专用上传通道，授权和资产登记仍走Dataset |
| 通知与提醒 | 业务事件/任务表去重，评估框架调度与发送能力后接入 |
| 企微员工登录 | 平台外部身份连接＋已授权平台用户 |
| 候选人H5及二期小程序 | 独立鉴权＋候选人Mapping/Dataset＋统一候选人ID，不套员工菜单壳 |
| 外部回调 | 兼容时Dataset；固定路径、原始体签名或特殊应答等明确限制才用薄Controller |

统一数据入口当前接收JSON，不支持multipart或原始上传请求。源码已有专用`/api/file`控制器，可以作为能力参考；简历和照片需要更小的业务上传限制及本人/岗位文件权限，不能默认通用10GB限制或文件ID即授权足够。

框架的workflow和scheduler分别包含工作流服务连接及算法调度/回调能力；需要结合HR业务验证，不把算法调度模块存在当作可靠招聘提醒任务已经实现。

## 8. 后续实施约定与未确定项

已确定方向：公司Platform-SD后端、MIXED＋本地default、sstde基础框架、standalone前端、EOM样式、PostgreSQL、applicationId=`hr`和Dataset优先。已提供zz、qw及两套连接的主机/数据库/用户/schema；候选人client h5和运行端口已确认、两套连接及发布包已核验，正式域名和外部业务服务环境仍待提供；不将这些环境参数混写为已确认。

应用建立不能止于工程目录和配置参数，必须完成应用及租户数据源关联、菜单/按钮及权限，并验证文件Mapping、Dataset实现和实际运行；当前静态方式不要求在数据库登记模型/Dataset及按钮-Dataset关系，详见[架构§4.4](architecture.md#44-hr应用建立流程工程与平台元数据闭环)。当前已有PLATFORM_DB_USER平台schema和zz租户，不执行新平台foundation seed；仅为hr登记新的业务范围。实际bootstrap模板将客户端放在zz_application.client JSON中，不能把旧手册的zz_application_client表清单当作未核验DDL。default公共定义只幂等复制zz_button和zz_role到hr；default菜单、模型、Dataset及权限不整套克隆，平台功能通过transfer复用。

框架skills要求新项目先选创建方式，再收集适用参数，随后完成spec和plan，再实现。本项目按已选MIXED对应空白独立方向推进，不重复询问已确认的模式、前端形态、数据库及应用ID。用户已明确改为根目录hr-server/hr-qw/hr-h5/docs结构，覆盖skill默认backend/frontend结构；空白模式仍使用内置assets，不能直接从PM/SSTDE拼项目。

文档归档以本项目AGENTS为准：代码或数据库任务使用`docs/<task>/<task>.spec.md`和`<task>.plan.md`，数据库变更另写`docs/dbs/`记录。框架skills的`docs/specs/`、`docs/plans/`要求在本项目映射到上述需求和计划文件，不重复建立两套归档，也不因路径差异增加重复确认。用户后续明确改变归档方式时再同步调整。本规范本身是文档维护，不建立代码开发任务目录。

下一阶段按已选MIXED/standalone/hr细化候选人Dataset认证、媒体权限、双入口构建和业务模型，并收集剩余环境参数。当前已确定的业务需求继续有效，九思真实执行接口仍需单独验证。


## 9. 框架skills的使用规范

| 场景 | 必读入口 | 本项目执行方式 |
|---|---|---|
| 新建完整项目 | [project-bootstrap](/path/to/data/workspace/zz/platforms/sd/docs/sd/skills/platform-sd-project-bootstrap/SKILL.md) | 确认创建方式、收集模式所需参数、需求与计划、模板生成及初始化 |
| 后端功能或排错 | [backend-dev](/path/to/data/workspace/zz/platforms/sd/docs/sd/skills/platform-sd-backend-dev/SKILL.md) | 核对路由、Dataset、Anyline、Provider、权限及运行配置 |
| 前端页面或排错 | [frontend-dev](/path/to/data/workspace/zz/platforms/sd/docs/sd/skills/platform-sd-frontend-dev/SKILL.md) | 核对公开组件、壳层、配置返回、字段、动态路由及构建 |
| 已有应用完整功能 | [fullstack-feature](/path/to/data/workspace/zz/platforms/sd/docs/sd/skills/platform-sd-fullstack-feature/SKILL.md) | 覆盖模型、菜单按钮、配置、服务端规则、页面及租户权限 |

数据库访问同时阅读[Anyline规范](/path/to/data/workspace/zz/platforms/sd/docs/sd/skills/platform-sd-backend-dev/references/anyline-database-access.md)。项目创建方式和参数依照[参数确认协议](/path/to/data/workspace/zz/platforms/sd/docs/sd/skills/platform-sd-project-bootstrap/references/parameter-confirmation.md)。

使用规则：

- 当前对话已确认的业务、技术方向和授权继续有效，不重复询问。
- 必须区分“理解资料”“编写方案”和“开始开发”。只读学习不触发项目生成、数据库初始化或安装依赖。
- 完整项目创建有四种方式：空白独立、统一用户平台空白、本地复制产品、远程复用产品。HR本期按已选MIXED使用空白独立模板；之后只收集该模式尚缺的参数，不把示例值当真实值。
- 按用户最新指令，新项目根目录直接包含`hr-server/`、`hr-qw/`、`hr-h5/`、`docs/`；两前端为各自standalone工程，身份及构建隔离，不加入sstde monorepo。
- 空白项目从skill内置assets生成；只有明确选择产品复制/复用时才复制指定产品，并记录来源版本。
- 空白独立模式携带完整default mapping/settings/直接引用脚本及所需公共模块；统一用户平台模式依赖远程default，不误带本地default资源。
- 业务依赖与框架源码应同一套可用版本；新建后端parent使用空`relativePath`，不混用相邻reactor源码和旧Maven Snapshot。
- standalone的发布包选择按skill规则核实registry及版本；monorepo仅对真实workspace成员使用workspace依赖。禁止为了完成安装静默降级或深层导入源码。

## 10. 每个业务功能的跨层契约

开发前在该任务的计划中记录一张契约表；下列内容是占位模板，不是HR已登记的真实标识。

| 项目 | 必须记录的内容 |
|---|---|
| 身份与应用 | 使用候选人还是员工身份；已确认applicationId、clientId、tenantId和上下文来源 |
| HTTP路径 | context-path及完整四段业务入口；专用Controller另标用途和认证方式 |
| 平台入口 | menuId、buttonId、菜单组件、按钮展示方式和授权范围 |
| Mapping | 配置文件和入口key，Dataset列表、执行模式及必要datasetCalls |
| Dataset | modelId、datasetId、SQL/Script/Bean类型，实际实现或settings文件 |
| 参数与返回 | Dataset请求key、必填项、分页、返回key及异常行为 |
| 字段 | 数据库snake_case与前端camelCase映射、类型、ID精度及时间格式 |
| UI配置 | 条件表单、列、表单、规则、按钮、关联下拉及label/value字段 |
| 数据范围 | 本人/岗位/部门/分配面试范围、文件访问范围、服务端检查点 |
| 状态与事务 | 允许状态迁移、版本、幂等标识、冲突规则和失败回滚 |

标准管理页配置与复杂页面规则：

1. 后端可提供的列表、表单、规则、按钮不在前端维护第二份定义。
2. 前端首查请求完整配置，后续查数据；配置更新按框架加载机制重新编译/重启并核对实际实例。
3. 当前页面下拉、面试官选择和其他关联Dataset必须绑定当前入口；不能只绑到另一个页面。
4. 动态菜单普通组件映射当前应用views；业务package组件按公开注册名和busiMode匹配。
5. 面试报告、证据时间线、双人排期和音视频室可自定义交互，但仍遵循身份、权限、字段和业务状态契约。
6. 保存字段按白名单与真实列过滤；复核、录用、改期等流程动作不通过通用自由字段修改绕过服务端规则。
7. 数据行及审计字段的意义不能由前端任意指定；候选人操作的审计主体如何记录在实现计划中明确，不伪装成内部管理员。

## 11. 身份、权限与外部集成规范

### 11.1 管理端

管理端复用平台会话及动态菜单按钮授权。root/admin/super是框架角色，不直接等同于HR业务角色；HR、面试官、负责人需要明确关联及岗位数据范围。

- 菜单权限控制进入功能，业务对象权限控制哪些候选人、哪些投递、哪些面试可操作，二者都必须服务端执行。
- 平台管理员角色的广泛能力要明确授予范围，不能仅靠前端隐藏照片和评价保障隔离。
- 企微登录先验证外部身份再建立平台用户关联，state及租户上下文由服务端维护。
- 企微打开的页面或User-Agent不是可信身份；通知链接登录后重新验证对象权限。

### 11.2 候选人端

候选人短信认证与员工平台认证分开设计，常规应聘操作使用候选人client下的Mapping/Dataset，二期绑定微信身份后保持内部候选人ID稳定。

候选人守卫验证完整路由、会话及可信租户应用，然后桥接框架上下文并在请求结束清理。框架AuthInterceptor排除配置也会匹配menu/button，不能只配置匿名排除就宣称完成候选人授权；必须验证同名管理操作、其他应用及直连后端不会被意外放行。具体接线见[架构§6.2](architecture.md#62-候选人dataset入口与身份适配)。

- 验证码绑定手机号、用途和有效期，限制发送/尝试次数；成功使用后作废。
- 客户端不能仅提交candidateId、手机号、tenantId或applicationId就获得资料访问权。
- 本人简历、投递、预约、文字和照片均通过可信会话归属检查。
- 微信身份绑定需验证并处理账号冲突及手机号回收，禁止无条件按相同号码合并。
- 候选人不需要成为公司企微通讯录员工，外部登录适配器不能替代招聘身份流程。

### 11.3 集成与调用

九思API Key、公司Provider HMAC、腾讯会议凭据及微信凭据分别存放，按各自正式协议鉴权。九思页面已确认Bearer方式，执行路径和请求字段仍待正式文档验证。

- 不从网页名称、SDK文件或相似平台推测真实接口；请求样例标明来源和验证状态。
- 长期密钥仅服务端注入，禁止进入仓库、前端环境变量、文档及日志。
- 回调验证实际支持的签名、有效期、事件标识及关联业务；没有签名机制时另行设计可信接入方式。
- 外部调用记录任务ID、业务关联ID、版本和状态，不记录完整候选人资料或敏感凭据。
- 九思输出需结构、分数类型和证据校验；技术错误进入人工处理，不生成能力不通过结论。
- 不在数据库锁事务中等待长时间AI或媒体调用；业务状态与待执行事件一起提交，外部任务在事务外执行。
- 未知会议创建结果先对账，不直接重复创建；通知发送、回执和双方确认分别记录。

## 12. 上传、媒体、调度与业务状态规范

上传授权、文件归属登记、下载授权、面试创建/恢复/结束、短时媒体凭证及JSON文字批次使用Dataset。文件字节和实时音视频不硬塞入JSON统一入口：实际multipart、二进制或流协议需要时才选择受控上传Controller、对象存储直传或九思媒体SDK。供应商回调优先评估Dataset兼容性；例外须记录固定URL/方法、原始体签名、特殊应答等具体限制，以及鉴权、上下文、幂等和审计，不能将全部集成模块一概改为Controller。

- 文件允许类型、大小、数量、采集节点及留存期作为明确业务配置；不能照搬框架通用上限。
- 存储引用不等于授权；查看、下载、导出及短时URL生成都要校验对象权限并审计。
- 完整文字以会话、说话人、序号和时间戳保存，处理流式中间/最终结果及重复事件。
- 拒绝权限、弱网、断线和缺失照片有明确恢复或改约路径，不伪造完整记录。
- AI报告、题目、评分规则、简历和岗位快照可追溯；人工修改结论保留原报告及原因。
- 提醒任务核对预约版本及当前状态，改期/取消后旧提醒不发送；重启恢复后继续业务去重。
- 后台异步任务必须显式携带已确定的业务上下文，不依赖请求ThreadLocal在任务线程自动传播；访问数据库仍遵循Anyline选库规则。
- 框架调度与工作流能力是否用于招聘需专项验证，状态、去重和错误补偿仍由HR业务负责。

## 13. EOM样式与响应式实施规则

视觉采用EOM变量和设计层级，数据行为采用Platform-SD。优先在HR应用样式层实现主题；只有出现真实跨应用复用时才改公共组件或建立共享包。

| 层次 | 应采用的内容 | 实施要求 |
|---|---|---|
| 主题变量 | 主色、背景、文本、边框、字体与间距 | 集中定义或映射，避免每页不同常量 |
| 应用壳层 | 顶栏、侧栏、标签、内容区 | 保留Platform-SD动态菜单和切换，按EOM视觉适配 |
| 基础控件 | 表单、按钮、弹窗、表格 | 使用公开组件；样式覆盖核对实际DOM和包版本 |
| 业务页面 | 工作台、报告、排期和评价 | PC多栏，手机卡片/单列/分步，复用同一数据与权限 |
| 应聘页面 | 职位、预约、面试室 | 适合外部候选人的页面结构，不强制内部平台导航 |

响应式要求：

1. HR壳层只维护一套设备断点；992px和1000px是参考源码事实，不是已经确定的HR最终值。
2. 窄屏仍提供可用导航、返回和主要操作；隐藏顶栏/侧栏不能导致用户无入口。
3. 候选人列表改卡片，筛选可收起；报告按摘要和页签展示；排期用日期时段列表；评价单列及草稿保存。
4. 日期弹层、人员选择浮层、长文本和文件预览不超出可视区域；浮层自身滚动，主要操作避开键盘和底部安全区。
5. 标准表格样式同时兼顾VXE与Element Plus；不把EOM的el-table选择器视为已覆盖ZZTable。
6. 不整体复制EOM全局reset、旧组件或登录Store；避免影响框架弹窗、禁用状态、主题及权限。
7. 实测企微PC窗口和手机、微信H5及系统浏览器；参考源码具有移动分支不等于HR适配通过。

## 14. 验证与交付检查

验证命令从目标项目真实scripts、POM和工具链获取；本文的参考命令不能被报告为已经运行。只执行与变更有关的检查，完成后按本项目AGENTS记录到任务计划。

| 变更 | 必需检查 |
|---|---|
| Mapping/Dataset | JSON/YAML可解析、引用可达、应用客户端正确、资源进入JAR、关联下拉可用 |
| 数据库 | 保留字段、账号同名schema、正确选库、参数绑定、字段转换、事务回滚及并发冲突 |
| 权限 | 员工不同角色及岗位范围、候选人跨账号拒绝、媒体及导出越权拒绝 |
| 前端 | 构建/类型检查、动态菜单、首查配置、保存回填、关联选择、复杂动作及移动布局 |
| 集成 | 合成或已授权样本、超时、重复回调、无效结构、未知结果对账及敏感日志检查 |
| 排期/提醒 | 双方确认、同时占位、改期取消、版本校验、worker恢复、失败补偿 |
| 媒体 | 权限拒绝、断线恢复、丢段标记、文字顺序、约定照片及兼容入口 |

共享层变更先构建该层及受影响依赖，再构建应用。不能只更新本地Maven/npm仓库却继续使用旧运行JAR，或只改源码而不重建共享包。根脚本、工作区滤镜和standalone命令不能互相替代。

交付报告区分已实现、已静态检查、已运行测试、已真机验收及未验证项。不存在业务代码时不编造构建和测试通过记录；只更新规范时检查链接、结构、范围和实际变更即可。

## 15. 维护与开发前决策清单

本规范记录长期规则，业务事实在`project.md`、技术方案在`architecture.md`、一次任务过程在任务目录。框架升级或新的接入证据改变本规范事实时，更新受影响段落、来源及日期；已确认规则的变更遵循用户授权和项目流程。

开发前尚需明确：

- MIXED本地default完整资源及可用框架版本；该模式不再待选择。
- standalone发布包、管理/应聘双入口的构建及发布配置；前端形态不再待选择。
- 已确认并实施：applicationId hr、tenantId zz、qw/h5、HTTP38083、Dubbo22224、前端1238/1239、后端 dev/test context-path `/hr/hr-server-test`、prod `/hr/hr-server`（2026-10-14 调整）及管理首页/dashboard。正式域名另行提供，不全局修改框架default/pc。
- PostgreSQL端口及两套连接权限核验、已有zz状态；主机192.0.2.21、数据库PLATFORM_DB_USER已提供，平台账号/schema为PLATFORM_DB_USER，HR账号/schema为hr。用户确认hr schema已建且可建表，无业务表。按用户指令，真实密码直接写后端本地配置文件并排除版本控制，不进入本规范；getSysDb/getDb使用对应数据源，不复用一个可变search_path连接池。
- Redis地址已提供redis://192.0.2.21:6379，密码已提供且直接配置，database编号1已确认；HTTP38083、Dubbo22224、hr-qw 1238、hr-h5 1239均已确认。
- 存储、短信、企微、会议和九思的测试环境及配置方式。
- 候选人会话实现、数据访问范围、岗位审批角色、采集和留存策略。
- 九思执行协议及数字人媒体能力、小程序接口权限与兼容范围。

以上清单不改变既有业务目标，也不意味着规范交付时需要用户立刻填写；开始依赖相应决策的实现前再按已有授权确认。

规范归档记录：此前扩充本文件并加入`AGENTS.md`专项规范入口与索引；本次同步已确认的部署、工程、数据库、应用ID及Dataset优先规则，并补充平台/业务两套账号/schema及独立数据源边界，保留既有引用，不再次修改`AGENTS.md`。未修改框架或参考项目，未新增依赖、执行数据库迁移或进行发布。本文由用户明确要求纳入项目规范，非平台网站或第三方内容自行授予权限。


## 16. 建项阶段新增事实与当前样式规范

用户指定工程直接位于根目录hr-server/hr-qw/hr-h5，两个前端独立standalone。已从内置模板生成，现有MIXED平台库只做hr范围幂等登记，已完成root登录、切换、查询、一次HR配置保存和回查；招聘业务未实现。具体运行及检查见architecture§19与建项计划。

eom-pc主参考：/path/to/data/workspace/zz/eom/eom-pc/src/styles.css、App.vue、EomListTable.vue及用户提供的http://192.0.2.20:7086/eom-pc/#。已读取部署CSS index-CymXXkKZ.css；必须读取最终覆盖规则，尤其mobile-filter-layout/group与list-region，不能只取文件前面的基础卡片样式。当前主色#2563eb、底色#f8fafc、白色248px侧栏、42px页签；前述eom-page颜色/顶栏只保留作为旧资料理解。

一级页面必须以蓝色面包屑、紧凑标题、两字段分组筛选面板、分离的列表工具条和填充剩余高度的列表组织，分页放底部。设置工具须真实改变当前页面视图/列/密度，不写仅弹提示的装饰按钮。实际字段/条件/权限来自后端，不能复制EOM审批数据或虚构页签凑布局；保留390px窄屏适配。

后端基础依赖已核对实际发布JAR。安装包中Anyline当前接口为selects/getRow，应按真实依赖编译核对，不能照抄旧querys样例。运行包用独立副本，避免在运行时覆盖其JAR。SQL参数日志含密码的实际问题已修正为项目自己的logger WARN＋启动后关闭参数日志，早期生成日志已脱敏；不修改共享框架。

## 17. 系统管理复用实施约定与事实（2026-10-11）

九项系统管理使用packages公开业务组件，以busiComponentStore注册名配合busiMode=2加载；HR只维护EOM展示层。全局展示适配器复用公开ZZForm、ZZTable、Pagination及Element Plus组件，保持props/事件/插槽/校验行为；原生筛选通过公开VNode组合分组，业务逻辑继续来自共享包。列表列显隐、密度及刷新须真正生效；手机缩小固定操作列并折叠额外筛选。

采用本项目vendor版本化构建归档，来源、版本、SHA与源映射校验见manifest。基础libs-base也必须与业务包匹配，不能只按相同源码版本号假定npm内容一致。实际归档纠正源包UMD/类型入口及workspace peer，未深层导入相邻源码。

业务模式登记中的来源关联并不自动生成静态四段Mapping。必须盘点全部编辑、下拉和专门操作，当前hr/qw已登记56条transfer及13个业务页面注册名。资源内容更新应验证打包哈希，防止Maven因复制文件保留旧mtime而沿用旧JSON；执行clean test package。

岗位/职级公共Dataset时间戳错误已复现，用户明确要求暂不修改框架。当前两个页面标记待修复；待框架修复后再验收有数据的读取/保存回显。前端接入存在和空列表可展示不等于完整功能验收通过。详情见[实施计划](20261011-复用-系统管理业务组件/20261011-复用-系统管理业务组件.plan.md)。
