## 2026-11-06 AI前沿快递接口

新增aiDigestList菜单的search/settings/recipients/saveSettings/sendNow/detail及隐藏aiDigestView/detail，均走hr/qw文件Mapping。设置版本冲突及同请求不同内容返回409，立即发送异步创建任务，详情按员工成员资格与接收关系校验。参数、状态、开关和迁移流程见[接口与操作](20261106-开发-AI前沿快递/接口与启用说明.md)。

## 2026-11-05 安排 HR 跟进日程补齐（待部署）

沿用带 `requestId` 的会议安排确认发送/再次发送入口，无新增请求参数。线下、手填邀请与 LiveKit 的发送批次快照增加可选 `hrCalendarRecipient:{employeeId,employeeName}`，接收人沿用最早发送批次的 `originalHr`，不随当前重发者改变；已是正式面试官或抄送人时为空并复用已有日程，自动企微会议已有 `calendarRecipient` 时保留其原 HR 提醒。

新增 HR 日程复用 `hr_meeting_copy_calendar` 的预约/员工唯一身份，发送历史记录 `recipientRole=hr_reminder,channel=calendar`；HR 进入抄送名单时复用同一记录，重发更新原外部 ID。正文仅含跟进提醒及 `/recruitment/appointments?recordId=<appointmentId>`，不含参会入口，提前900秒提醒。worker 复核企微应用绑定、有效员工及面试安排详情权限；重试/未知对账沿用 `calendarRetry/calendarReconcile` 的 `taskType=copy`，原关联标识兼容保留。

取消或正式替换旧预约沿用原日程清理流程；新预约须确认发送才创建新日程。历史发送快照不改写，旧安排可明确再次发送补建。沿用现有表，无新增迁移，仍需满足会议安排抄送功能原有升级前提。验证：18项后端测试（含隔离数据库）、28项两端流程回归、PC/手机类型检查通过；未发送真实企微消息，尚未发布。

## 2026-11-03 面试任务默认隐藏失效邀请

`hr/qw/interviewTaskList/search` 的 `schedule.tasks` 默认可见性在原规则上增加排除 `phase='expired'`，覆盖底层仍pending但因时间或原安排失效而显示“邀请已失效”的任务；`showAll=true/1` 时可查看。筛选、total统计及分页顺序保留，确认超时phase不在本次新增排除范围；本人工作台统计不变。无数据库迁移，需重新加载后端，两端共用。

## 2026-11-03 面试任务列表状态展示

`hr/qw/interviewTaskList/search` 的 `schedule.tasks.rows` 新增只读布尔 `arrangementSubmitted`，与面试安排列表的发送口径一致：正式预约及转交／添加邀请按所关联预约的租户、应用、ID和版本读取通知提交记录；方案无正式预约时为false，邀请自己的ID与修订不参与发送判断。原会议技术状态、任务phase、本人可见范围和确认流程保留；PC与手机按该布尔值显示待准备或已安排（线上／线下），待确认任务标红。无数据库结构或权限迁移，需更新前后端。

## 2026-11-03 面试安排列表状态展示

`hr/qw/appointmentList/search` 的 `recruitment.appointments` 增加只读布尔字段 `arrangementSubmitted`。正式预约同租户、应用、预约ID及版本存在 `meeting_ready` 或 `meeting_arrangement_sent` 通知提交记录时为 true；完成、核实未参加、取消或替换的结束动作增加修订时，允许读取结束前一版本的发送记录。待确认方案始终为 false。该字段表示已确认提交发送，不等于外部渠道已送达；原 `meetingState` 保留技术含义。列顺序为 `meetingState/state/interviewResult/score`，无参数、权限、数据库结构或发送流程变更，需要更新后端配置及前端。

## 2026-11-03 会议安排抄送与发送历史（本地实现，待迁移部署）

`applicationId=hr/clientId=qw`，PC与手机共用现有员工入口。`appointmentList.detail`新增`meetingArrangement.recipients({id,keyword?,page?,pageSize?,selectedIds?})`及`history({id,beforeId?,pageSize?})`；人员返回label/value，已选人员补充回显，历史返回items/legacy/nextId，各批包含snapshot及逐人deliveries。ID为字符串，历史默认20/最多50批。

`recruitment.meeting`增加可选requestId/ccEmployeeIds；自动线上`meetingPreview`增加ccEmployeeIds并校验预览，`confirmMeetingSend`增加requestId。`meetingArrangement.resend({id,expectedRevision,requestId,ccEmployeeIds,previewRevision?})`：手工/线下仅经appointmentList.meeting；自动线上仅经appointmentList.confirmMeetingSend并检查已确认会议和previewRevision。相同请求返回原sendId，明确再次发送须新requestId，不增加预约修订或重建会议。

`meetingCopyView.detail → meetingArrangement.copyDetail({sendId})`强制员工会话/成员/实际抄送归属，仅返回面试时间、方式、地址/入口及必要名称；失效安排隐藏旧入会入口。原calendarRetry/calendarReconcile可用taskType=copy处理抄送日程，未知结果先对账。详见[接口及操作](20261103-开发-会议安排抄送与重发/接口与操作说明.md)。

## 2026-11-03 智能体职位资料输入增量（待部署）

公共业务请求和报告输出结构不变。初筛、出题、报告的私有`job`及推荐`jobs[]`包含`publicNote`、`internalNote`，后者由服务端可信职位ID读取。`_internalContext`记录`jobId/jobVersionId/jobRevision/capturedAt`，仅供调用审计。候选人接口、公开职位版本、投递快照与上传上下文不增加这些内部字段。既有任务与调用不回填；重试沿用原输入，新任务固定创建时的内部资料。

平台提示词统一要求处理公开说明/内部备注，保留现有输出字段和证据ID；应届生潜力参考写入现有summary/strengths/missing，不新增公共字段或分值维度。人工备题仍使用human-questions-v1，评价仍使用原公司评价表及分制。

## 2026-11-02 职位面试官配置增量（开发库已迁移，服务待升级）

员工 `hr/qw/jobList/configureInterviewers` 入口新增两个 BeanDataset：读取 `job.interviewers: {id}`，返回 `data: {id,title,interviewerRevision,interviewerIds,options}`；保存 `job.saveInterviewers: {id,expectedInterviewerRevision,interviewerIds}`，返回更新后的独立配置修订号和名单。配置不调用职位编辑/发布，不增加职位内容修订或发布版本。读取和保存均要求当前按钮授权及平台员工会话。

面试官 `detail/save/mine/saveMine` 范围字段由 categoryIds 切换为 jobIds，`options/mine` 返回 jobs 选项；列表由 categoryNames 改为 jobNames，职位列表新增 interviewerCount。ID 作为字符串返回。旧分类字段提交返回 400，不静默扩大或转换范围；空 jobIds 表示不匹配任何职位。409 表示并发或状态变化，503 表示迁移未就绪。后端、PC、手机需协调升级，完整契约和迁移顺序见[接口与操作](20261102-开发-面试官精确职位范围/接口与操作说明.md)。

## 2026-10-24 LiveKit 面试接口

新增模型rtcMeeting（员工appointmentList/interviewTaskList/meetingList）与candidateRtc（候选h5白名单），所有业务读写走显式Dataset和按钮权限。员工提供create/switchProvider/prepare/status/joinToken/leave/admit/remove/end/transcripts/reviseTranscript/photos/photoTicket/saveNotes/search；候选提供prepare/status/wait/joinToken/leave/captureTasks/prepareCapture。候选看不到内部转写全文与名册。三条仅媒体协议POST路径rtc/internal/claim、rtc/internal/event、rtc/webhook分别验证内部HMAC或官方LiveKit签名，不接受普通业务JSON请求绕过权限。

字段、请求格式、版本/设备/票据约束及错误码详见[完整契约](20261024-开发-LiveKit面试渠道/接口与操作说明.md#6-dataset-契约)。功能默认关闭；共享库升级及重复登记纠错已执行，仍需实际授权及业务联调。视频页面入口和转写回调支持HTTP/HTTPS，LiveKit/FunASR支持WS/WSS，不按环境或主机限制HTTP/WS；HTTPS及证书为推荐项，无须专门HTTP开关。地址格式、凭据校验及业务鉴权保留，浏览器设备权限和混合内容规则独立生效。

## 候选人身份与短信配置（2026-10-23，覆盖下方旧身份说明）

`hr.candidate.auth-mode` 选择 `openid` 或 `sms`，当前 `app.yml` 使用 `${HR_CANDIDATE_AUTH_MODE:sms}`。首页、公司介绍和公开职位详情不要求手机号验证；投递、上传、我的申请和投递详情使用当前模式对应的候选会话，并保持本人资料归属校验。

所有候选 Dataset 仍为 POST `/{context-path}/hr/h5/candidateAuth/{method}`，请求外层 key 为 `candidateAuth.{method}`：

| 方法 | 入参 | 结果与约束 |
| --- | --- | --- |
| methods | 空对象 | `identityProvider=wechat_mp` 或 `phone_sms`，公开读取当前方式 |
| captcha | phone | 仅sms模式；返回天爱SLIDER拼图、尺寸、captchaId和120秒有效期，不返回缺口答案 |
| send | phone、captchaId、captchaTrack | 仅sms模式；轨迹含图片尺寸、startTime/stopTime、trackList（x/y/t/type），需绑定手机号/IP并单次消费。通过后发短信，返回challengeId、expiresIn=300、retryAfter=60 |
| login | phone、challengeId、code | 仅sms模式；六位验证码最多5次尝试，成功消费并建立phone_sms会话 |
| wechatUrl | returnTo | 仅openid模式；服务端静默授权后建立wechat_mp会话，不接受客户端自报OpenID |
| session | 空对象 | 从HttpOnly Cookie恢复当前模式会话，返回candidateId、csrf、identityProvider，不返回短信验证码或OpenID |
| logout | 空对象及CSRF头 | 撤销服务端会话并删除Cookie |

短信会话与Cookie固定30天，访问不续期；退出、过期或清除Cookie需重新验证。OpenID流程不要求短信；旧方式及历史短信会话拒绝。短信手机号为独立身份，不按简历联系电话合并微信资料。`claimOffline`允许当前已验证的wechat_mp或phone_sms身份，仍须手机号与HR绑定码。

管理端短信接口为 `/hr/qw/smsSettings/search` → `smsSettings.detail` 和 `/hr/qw/smsSettings/save` → `smsSettings.save`，保存携带expectedRevision。只读数据库中的加密配置，不从文件或环境变量读取短信账号、签名、模板；保存不发短信。详见[短信配置](20261023-开发-短信配置/接口与操作说明.md)。

## 菜单按钮权限（2026-10-23）

移除employeeScope与recruitmentAccess入口。当前租户应用成员凭相应菜单按钮权限访问全部职位；Offer节点角色、指定处理人、面试官本人任务和候选人本人资料规则保留。历史范围表保留但不参与运行时校验，旧菜单与Dataset元数据由 `tools.migrations.remove_employee_scope_migration` 清理。

## 扫描PDF简历解析（2026-10-22）

简历解析及重新解析Dataset参数和返回契约不变。扫描PDF无可提取文字且模型不是PDF直读时，允许已开启图片输入且连接测试通过的绑定模型，按原页序转图后调用。进度可能出现 `phase=converting`；内部调用输入保存 `document:{type:"pdf",pageCount}`、`inputMode:"rendered_images"`，结果继续要求人工核对。转换超时、受保护或超限进入 `needs_manual`；没有可用模型时为 `blocked`，过程消息明确需要图片输入或PDF直读能力。不自动重新启动历史blocked任务。

## 公众号候选身份恢复（2026-10-22）

`{context-path}/hr/h5/candidateAuth/captcha`、`send`、`login` 停用并返回HTTP410。`wechatUrl/session/policy/acceptPolicy/logout` 及其他候选Dataset契约不变；私有接口拒绝非wechat_mp会话。

`wechatUrl`接收 `{candidateAuth.wechatUrl:{returnTo}}`，返回微信静默授权URL；后端从平台指定公众号应用解析AppID与客户端LOGIN_SECRET。回调固定为 `HR_WECHAT_PUBLIC_ORIGIN + context-path + /wechat/callback`，不采用请求传入或平台SSO回调。回跳限本人业务路径，state短期、浏览器绑定、一次性消费。`session`不返回OpenID/Secret；上传context由后端验证会话并保存AppID/OpenID，客户端不能自报身份。

`claimOffline`继续按手机号与HR单次码核对，当前主体必须为微信身份；默认48小时、旧码撤销、成功原子消耗与失败限流保持。当前开发库无phone_sms身份，不进行历史数据迁移。见[方案](20261022-调整-恢复公众号投递/20261022-调整-恢复公众号投递.plan.md)。

## 独立企微移动端（2026-10-21）

`hr-mobile` 是新的页面部署入口，业务 API 仍为 `/{context-path}/hr/qw/{menuId}/{buttonId}`，沿用原 Dataset key、字段、员工会话、按钮权限、岗位范围及版本校验。没有新增 `mobile` client 或接口。SSO prepare/callback/bind 复用原实现；平台返回的 OAuth 回调必须与移动部署路径匹配，否则前端明确拒绝。开发通过 Vite 代理访问原本地后端；测试及生产使用现有服务地址。见[移动端说明](../hr-mobile/README.md)。

2026-10-22：移动端发起 `auth.extLoginPrepare` 时增加 `redirectUri: callbackUrl()`，由当前域名和部署路径生成完整回调地址，不写死生产域名。`VITE_APP_WECOM_REDIRECT_PATH` 留空时取当前页面 pathname，填写时只覆盖部署路径；最终追加 `/#/login/wecom`。例如生产入口 `https://www.example.invalid/hr/hr-mobile/` 对应 `https://www.example.invalid/hr/hr-mobile/#/login/wecom`，测试和其他域名入口分别使用自己的完整地址。原有 `checkedAuthUrl()` 对企微端点、state 和回调地址的校验保留。

## 面试会议发送确认（2026-10-20）

2026-10-29：新创建的企微会议只把有效且已确认的面试官加入 `attendees.userid`，按 `participant_id` 升序选择第一位面试官作为 `admin_userid`。生成会议的 HR 另存为日程提醒接收人；HR 仅在同时是本次已确认面试官时以面试官身份参会。创建外部会议前保存管理员身份，查询/取消沿用保存的上下文。旧请求未取得 CREATE 回执时可采用新规则；已有回执和历史已批准预览保留原语义。

新版 `recruitment.meetingPreview.content` 增加 `calendarPurpose="hr_reminder"`、`calendarRecipient:{employeeId,employeeName,member}` 和 `calendarEntry`，分别表示 HR 跟进用途、生成会议 HR 的日程身份和面试安排页入口。`calendar.schedule.attendees` 只含该 HR；日程正文明确无需参会，不含入会链接。`employees/message/entry` 继续表示面试官通知及本人任务入口。确认发送不接受客户端更改接收人或正文，日程接收人变化同样使预览失效。worker 重核安排 HR 的企微映射，只向原接收人同步，改期/取消/未知结果对账沿用现有机制。旧预览缺少新增字段时维持原面试官日程；线下、手工与 LiveKit 不变。无新增入口、字段迁移或外部真实发送验收。

2026-10-21诊断补充：`recruitment.appointmentDetail` 在需要准备会议且未处于生成中的正式人工预约上追加可空的 `meetingSetup:{ready,errorMessage}`。只校验本运行服务开关、平台API配置和当前HR身份，无外发、不返回供应商上下文或凭据；`autoMeeting` 返回也追加可空 `errorMessage`，区分开关关闭、平台能力与身份配置错误。缺字段的旧服务仍可兼容读取。详见[接口操作](20261020-调整-面试会议与日程发送/接口与操作说明.md)。

生成申请、异步创建及确认发送的时间截止统一为正式预约 `endAt`：仅当前时间严格超过结束时间才拒绝，开始时间已过不阻止申请；不调整原起止时间，无新增数据库迁移。

`appointmentList` 新增 `recruitment.meetingPreview`（正式预约 `id`）和 `recruitment.confirmMeetingSend`（会议任务 `id`、预约 `expectedRevision`、`previewRevision`），沿用 Mapping/Dataset、员工会话和招聘岗位权限。`autoMeeting` 新任务通过企微创建，成功只保存会议和待发送结果；确认发送才入队日程及面试官企微／站内通知。读取预览无外发；请求不接收正文、收件人或 token。过期预览拒绝，重复有效确认返回 `duplicate=true`，返回沿用 `{data: ...}`、ID 字符串。升级前需兼容迁移，真实企微权限和邀请、入会仍待验收。详见[接口操作](20261020-调整-面试会议与日程发送/接口与操作说明.md)。

## 面试任务默认过滤（2026-10-27）

`hr/qw/interviewTaskList/search` 的 `schedule.tasks` 增加可选 `showAll` 参数：缺省、`false`、数值 `0` 排除原始状态 `cancelled`、`replaced`，以及任务phase `transferred`（已转交）、`transfer_declined`（拒绝转交申请）、`addition_declined`（拒绝添加申请）；`true`、数值 `1` 纳入这些历史记录；其它类型/值返回400。qw和mobile各自已有筛选表单新增“显示所有”数值开关，改变条件回第一页，重置恢复默认隐藏。关键词、任务状态（phase）、轮次及本人有效分配/租户/应用/归档条件仍叠加，关闭时按这些隐藏状态筛选也不返回记录。拒绝邀请的原始state仍为declined，由邀请kind派生两类phase，不改写历史数据；过滤在总数及分页前统一执行。

2026-10-29：`schedule.tasks.rows[]` 在既有 `meetingState` 外补充 `meetingMode`（来自任务视图的现有字段，可空），供“会议安排”区分线下已确认；不增加请求参数或数据库字段。

过滤在 `total` 统计及分页之前执行，返回 `rows/total/page/pageSize/proposals/appointments` 结构不变；确认超时、待评价等状态保持原可见性；2026-11-03起邀请已失效仅在显示所有时可见。此条件只作用于任务列表，不改工作台统计，也不改变面试安排列表单独排除 `expired` 的规则。无需迁移；两端和后端同步更新。

## 面试官自添时间段（2026-10-27）

`hr/qw/interviewTaskList/confirmSlots` 中 `schedule.confirmSlots.selections` 仍提交 `startAt`（ISO UTC）及正整数 `durationMinutes`，qw与mobile的本人任务增加自行填写北京时间的日期/开始时间，不受上方推荐范围限制。服务端仅对已分配的面试官本人线上确认允许新增时间；根据原offered范围计算新增项，精确保存到既有 `confirmationDetails.staffAddedSlots`，不接受客户端越界授权标记。推荐时间继续沿用原检查，HR线下登记范围约束不变。

应聘者仍只能选择accepted选项。生成预约时，只有与服务端保存的新增时间起止完全一致的选项才可超出原方案范围并覆盖每周偏好；双方确认、角色及分类/轮次、方案版本、冲突、周额度及资源锁继续校验。当前候选人确认失效规则不变。无表结构、入口或字段类型变更；两端与后端需同步更新。

## 面试安排默认过滤（2026-10-27）

现有 `hr/qw/appointmentList/search` 的 `recruitment.appointments` 增加可选筛选参数 `showAll`，qw 和独立 mobile 共用：缺省、`false` 或数值 `0` 时排除 `cancelled`、`replaced`、`expired`；`true` 或数值 `1` 时纳入这些状态。其它类型或值返回400。显示所有仍与 `keyword`、`state`、租户、应用、归档及原权限条件叠加，状态筛选不能绕过关闭的开关。过滤在总数统计及分页前执行，返回结构不变。条件表单新增“显示所有” `ZZSwitch`，数字开关契约为 `1/0`；两端现有配置驱动表单直接渲染，重置后恢复隐藏。此变更需更新后端并重新加载条件配置，无数据迁移。

## 面试安排结果列（2026-10-20）

`recruitment.appointments` 新增只读 `interviewResult` 展示字段，按正式预约ID、投递ID、租户和应用关联 `hr_interview_result`，返回“通过 / 拒绝 / 下一轮面试 / 储备（待HR决定）”。待确认方案及无正式结果的预约返回 null，管理端显示“—”；不使用投递的最新结果覆盖历史场次。该列紧跟“面试进度”，业务列末尾依次为“推荐面试官、反馈原因、面试官反馈”。沿用现有查询入口与权限，无数据库迁移。

## 投递记录三级排序（2026-10-20）

`recruitment.applications` 接受可选 `sorts:[{field,direction}]`，最多3项，按数组顺序优先排序；`direction` 仅接受小写 `asc/desc`。字段为投递列表公开列：`title/candidateName/bindingCode/state/screenState/screenScore/revision/foundTime/gender/phone/education/school/major/experience/targetJob/location/salaryMin/salaryMax`。省略、null或空数组恢复 `update_time DESC,id DESC`，自定义排序后也追加该稳定顺序。

字段经服务端常量白名单映射，拒绝重复字段、额外键、非法类型、方向及SQL片段（400），不会把原始 `sorts` 传给SQL执行器；其他招聘列表不接受此参数。排序在权限过滤和分页查询中执行，初筛参考分按JSON数值转换，非法历史分数为null。管理端每次调整排序回到第1页，表格和卡片复用同一查询结果。操作见手册9.13，无表结构或权限元数据迁移。

## 面试协作员工通知与当前环境入口（2026-10-20）

既有排期确认、反馈、预约及人工评价正式提交事务增加员工企微通知任务：`interview_staff_confirmed/interview_staff_feedback/interview_booked/interview_evaluation_submitted`，无新增公开接口。确认／反馈／预约通知原安排人，无当前招聘权限时回退岗位招聘HR；评价通知岗位招聘HR及仍有权限的原安排人，接收人去重，草稿不通知。

发送前复核岗位权限、来源记录及状态。失效业务取消通知，接收人无权限阻塞；正式拒绝评价使投递关闭时仍允许本次评价通知。`hr.notify.employee-base-url` 指定当前HR管理端HTTPS目录，独立于平台认证回调；未配置时只接受HR `#/login/wecom` 回调作为回退，拒绝通用SSO入口。面试官消息与日程进入本人任务，安排人进展进入面试安排，评价进入对应投递详情，Offer审批进入对应Offer；消息只提供业务提示。企微拒绝回执保存数值错误码，不持久化原始供应商响应中的敏感信息。沿用通知表及队列，无业务DDL迁移。操作和排查见手册6.5、14.3。

## 人工面试分钟排期与历史补录（2026-10-20）

- `schedule.preview`、`schedule.offer` 接受可选 `durationMinutes`，省略或null默认30；有效值为1至43200的整数分钟。自动匹配返回能容纳该时长的连续范围，详情的默认时长沿用已保存值。
- 候选范围允许历史时间，仅限制结束晚于开始及跨度最多30天。管理端按分钟填写和提交，默认从当前分钟开始至一周后，不再裁剪过去时间。
- `schedule.offer` 可提交 `manualSlots:[{startAt,durationMinutes?}]` 替换自动范围，每条省略时长时沿用外层时长。接受1至12个不重叠时段，开始精确到分钟，最终范围取手动时段的最早开始及最晚结束，跨度仍最多30天。保存于既有选项和确认信息，来源为 `timeSource=manual`；手动时段不受一般可用窗口限制，仍检查职位分类、面试官资格、冲突与周额度。
- 人工方案各待确认阶段的确认期限从本次提交或面试官确认起算24小时，历史时段可走现有在线或HR线下确认，再形成正式预约和补录完成。候选人先确认时沿用本阶段原截止；数字人排期仍沿用未来时间规则。
- 自动匹配为空且范围结束时间不晚于服务端当前时间时，`schedule.offer` 仍可发送填写的历史范围；范围须容纳指定时长，保存 `timeSource=historical` 和 `historicalRanges` 供后续确认，不要求切换手动填写。确认和形成预约时仍校验资格、实际冲突和额度；未来或跨当前时间的空范围仍拒绝。
- 非法时长、顺序、跨度、重复或重叠返回400；冲突、额度或版本变化返回409。冲突和额度不再合并为一个模糊原因：409消息分别说明候选人／面试官的冲突时间（北京时间，按实际开始和结束时间判断，无额外缓冲），或自然周起止、已安排次数与上限；并存时分别列出，最多展示5项。消息不包含其他应聘者身份。沿用现有Dataset、按钮权限及事务；无需对既有环境执行DDL或元数据迁移。

操作见[使用手册](manual.md)第11.3、11.4、11.8至11.10节；实现及验证命令见[后端说明](../hr-server/README.md)。

## 投递记录状态筛选（2026-10-19）

沿用 `hr/qw/applicationList/search` → `recruitment.applications`，`state` 支持字符串数组，按任一所选状态匹配；省略、空字符串或空数组表示不限制状态。最多50项，每项为不超过60字符的字符串；非法类型返回400。兼容既有单字符串，原 `screening_manual` 查询同时包含下述两个阶段。

- `screening_running`（初筛中）：投递持久状态为 `screening_manual`，且最新 `kind=screen` 任务状态为 `pending/running/retry_wait`。
- `screening_review`（待初筛复核）：投递持久状态为 `screening_manual` 的其余情况，含没有任务记录。
- `reserve`（储备，待HR决定）：`t1.state=decision_pending` 且同租户、同应用的当前面试结果 `ir.conclusion=reserve`。`decision_pending` 仅匹配其余待录用确认记录；两项多选可取得完整待决定集合。

以上三个值均为查询派生阶段。2026-11-06阶段筛选删除旧流程独立选项，面试统一使用 `waiting_interview/interview_confirming/interview_scheduled/interview_active/interview_evaluation/interview_passed` 加 `:<轮次>`，默认初面、二面、三面，并补充权限范围内实际存在的更高轮次。投递查询新增 `showAll`，省略、`false` 或 `0` 默认排除已关闭，`true` 或 `1` 可查询已关闭，其他值返回400。阶段筛选提供“已关闭”，须开启“显示所有”才能命中。开关与其他条件取交集，归档、待核对资料及租户／应用／职位权限继续生效。

统一选项查询覆盖对应历史状态。

| 统一筛选值 | 同时匹配的历史状态 |
| --- | --- |
| `waiting_interview:1` | `first_manual_pending`、`waiting_first` |
| `interview_scheduled:1` | `first_scheduled` |
| `interview_active:1` | `first_active` |
| `interview_evaluation:1` | `first_evaluation`、`first_review` |
| `waiting_interview:2` | `waiting_second` |
| `interview_scheduled:2` | `second_scheduled` |
| `interview_evaluation:2` | `second_evaluation` |

`first_review` 在筛选中归入初面待评价，仍需人工复核。旧状态字符串参数继续按原值精确匹配，与统一选项多选时取并集。

最新任务按同租户、同应用、同投递的 `found_time DESC,id DESC` 选取，忽略其它智能体任务。其余状态值照常匹配；状态内取并集，与关键词、轮次、招聘岗位权限和未归档范围取交集。响应保留真实 `state/screenState`，这些派生筛选值不写入数据库，也不改变招聘流转。其它招聘列表的 `state` 仍只接受单字符串。


## 面试官默认启用与本人配置（2026-10-19）

沿用 `hr/qw/interviewerList` 与 `hr/qw/myAvailability` 的现有 Mapping 和按钮权限，配置共用功能无需新增表或权限元数据；后续名称调整仅更新下述两处文案。

2026-10-19追加名称调整：`myAvailability` 对应菜单和页面统一显示“面试设置”，保存按钮为“保存面试设置”。既有环境使用 `tools.migrations.interview_settings_label_migration --apply` 更新两处文案元数据；菜单ID、路由和上述接口保持不变。

- `interviewer.list`：鉴权和参数校验后，为当前租户 HR 应用内启用且具有效面试官角色的员工补齐缺失配置。默认 `enabled=true`、`weeklyLimit=3`、`timezone=Asia/Shanghai`，分类和时间为空。重复访问不覆盖原数据、修订号或明确停用。历史无角色配置保留，实际新排期仍检查角色资格。
- `interviewer.options.data`：增加 `eligibleEmployeeIds` 字符串数组，供管理端隐藏有效面试官的删除操作。
- `interviewer.mine`：只接受空参数，由当前员工身份初始化并返回本人配置；`data` 增加 `categories`（复用现有分类选项）和 `configured`。明确停用时返回 `configured=false` 和提示，不能由本人重新启用。无有效角色或员工身份失效返回403。
- `interviewer.saveMine`：`{expectedRevision, categoryIds?, weeklyLimit?, windows, exceptions}`。分类支持0–100个不重复正整数 ID（大 ID 使用字符串），空分类表示不匹配任何职位；每周次数为1–30。省略分类或次数时保留当前值，兼容旧时间保存请求。拒绝 `id/employeeId/enabled` 等额外字段；员工和配置 ID 均由服务端确定。
- 本人保存复用 `interviewer.save` 的分类状态、时间规则、事务与修订号校验；当前配置停用或本人无有效角色时403，过期修订号409，非法字段400，非当前租户/应用分类404，启用配置选取停用/归档分类或父分类409。管理端也支持清空分类。
- `interviewer.remove`：仍具有效面试官角色时409，提示停用；无角色的历史配置沿用修订号和面试历史引用保护。管理页面不再提供新增入口。

两处编辑的分类、次数、一般时间和例外保存到相同配置，更新同一修订号；已确认面试不因偏好更新自动改期。实施与验证见[计划](20261019-调整-面试官默认启用与本人配置/20261019-调整-面试官默认启用与本人配置.plan.md)。

## 职位推荐与岗位选择（2026-10-19）

`applicationList.audit/recommend` 均登记 `recruitment.recommendJobs` 和 `recruitment.selectRecommendedJob`，使用原有按钮权限及当前租户HR应用内的已发布职位。

- `recommendJobs`：`{id, expectedRevision, jobIds, selectionMode?}`，新请求仅允许1至3个不同的在招职位，空选、超出、重复或非法ID均400。允许原 screening_pending、screening_manual、closed，以及 waiting_first、first_manual_pending、waiting_second、waiting_interview、interview_confirming、interview_scheduled、interview_active、interview_evaluation 和旧版 first_scheduled/first_active/first_evaluation/first_review/second_scheduled/second_evaluation。interview_passed、decision_pending、所有 offer_*、withdrawn、hired、not_hired 等阶段409。初筛pending/running/retry_wait/unknown时409。仅推荐不改职位、进度、轮次或通知。`selectionMode`仅auto/manual；所有阶段省略均默认manual；原初筛／closed阶段可显式选择auto，新增阶段显式auto返回409。任务保存模式及发起人，模型仅接收岗位列表与完整简历。自动模式完成后仍重查采用条件，有评分首位及条件有效才换岗并创建初筛，否则保留推荐供人工处理。
- `selectRecommendedJob`：`{id, expectedRevision, executionId, jobId}`。在投递行锁事务内校验同一阶段白名单；有效待确认排期／预约、当前周期已完成但未形成正式结果的面试、待评价阶段、初筛执行或结果待核查、任何已有Offer记录均409。仅允许选择当前投递版本已成功推荐中的岗位；目标仍须在招、发布版本与推荐时相同、当前员工有招聘权限且候选人没有该岗位的其它有效投递。返回 `{ok:true, selection:{mode,state,jobId,jobTitle,applicationRevision,screenExecutionId}}`。重复或过期提交409，非推荐岗位400，无权限403。
- `detail.recommendation`返回`{canRecommend,canAutoSelect,canSelect,blockedReason,maxJobs:3}`，采用能力含实时面试／Offer／初筛门禁，前端展示原因但最终接口再次校验。历史最多30岗的任务／结果继续兼容读取，不能绕过新请求3岗限制。
- `detail.ai[]` 增加 `selectionMode`；推荐 `report.selection.state` 为 `awaiting_selection/manual_required/applied`，人工提示放在 `message`，已替换时包含岗位与新初筛任务ID。历史缺少模式的任务按人工处理。

选择同步更新 `jobId/jobVersionId/policyId/snapshot.job/snapshot.policy`，保留简历；重置 currentRoundNo=1、currentAppointmentId=null、latestInterviewResultId=null，不删除历史面试/结果；投递版本加一，进入 `screening_manual`，取消旧活动初筛，记录 `recommended_job_selected` 事件。初筛结论仍需人工复核。部署须重跑 `python3 -m tools.migrations.job_recommendation_migration --apply`，无需新增业务表字段。

## 核对简历修改岗位与来源（2026-10-19）

`applicationList.offlineConfirm` 下的 `offline.confirm` 新增可选 `jobId`、`source`。省略时分别沿用收录岗位与来源；显式提交的来源去除首尾空白后必填，最多200字。仍须 `id/expectedRevision/parseRevision/confirmed` 和原资料字段。`offline.detail` 增加 `jobTitle`，与原 `jobId/source` 一起用于表单回填。

确认事务同时校验原收录与目标岗位的招聘权限、目标已发布且在招，并同步写入收录记录、投递岗位及发布版本、职位规则、快照来源说明。进入 `screening_pending`，后续按所选岗位初筛。`offline_imported` 事件保留 `originalJobId/originalSource` 和确认后的 `jobId/source`。相同确认可幂等重试；重复确认改变岗位或来源返回409，过期版本返回409，无权限403，非法字段400。无需 schema 或平台元数据迁移。

## 管理端企微登录（2026-10-15）

管理端通过部署 context-path 下的 /hr/qw/sso/{button} 请求，归一化 default/pc。请求 Dataset 为 auth.checkSession、auth.extLoginPrepare、auth.extLoginCallback、auth.extBind；prepare/callback/poll/methods 为登录前入口，checkSession/绑定/解绑/改密必须有 sessionId。prepare 使用已配置的 realmCode/methodCode；callback 与 extBind 续传 requestProof，SUCCESS 使用结果中的平台 session。HR 层不接受自造成员身份或任意回调 URL。checkSession 固定校验 zz/hr，成功后必要时 sso.switch 选择 HR，qw 菜单仍由 auth.init 初始化。

2026-10-22 多回调契约：`auth.extLoginPrepare` 可额外传入字符串 `redirectUri`，与 `realmCode`、`methodCode` 放在同一个 Dataset 参数对象中：

```json
{
  "auth.extLoginPrepare": {
    "realmCode": "<实际 realmCode>",
    "methodCode": "<实际 methodCode>",
    "redirectUri": "https://www.example.invalid/hr/hr-mobile/#/login/wecom"
  }
}
```

平台按所选企微应用的默认回调地址和附加回调地址进行完整字符串匹配，包含协议、域名、端口、路径、查询及 hash，不接受任意地址。未传或传空字符串时使用默认回调；非字符串、无效 URL 或未列入允许列表的地址返回 400。所选地址随登录 state 保存，后续回调继续使用该地址；若期间从允许列表移除，则拒绝继续授权并要求重新登录。

部署前先更新支持多回调的框架后端和 platform 管理端，在“外部账号 → 企微连接 → 企微应用编辑”配置默认地址及附加地址（一行一个完整 HTTP(S) URL），再构建部署移动端。正式、测试或移动入口共用同一企微应用及登录方式时，将各入口加入该应用允许列表，并在各环境配置对应的 realm、method；员工无需选择环境。

环境访问规则及精确测试配置见 [任务需求](20261015-开发-企微工作台自动登录/20261015-开发-企微工作台自动登录.spec.md)，框架完整契约以 sd/docs/sd/api.md 的外部身份章节为准。

2026-10-16 登录分流修复：企微 UA 优先自动登录，普通浏览器保留现有扫码/账密入口。prepare/callback 请求契约不变；平台返回官方 `qrConnect` 时，企微内先校验端点、state 和回调，再使用同一应用参数构造 OAuth 链接，scope 为 `snsapi_base`。已返回 OAuth 时保留原 scope，追加授权亦然。普通浏览器继续官方内嵌扫码，原 state/requestProof、服务端身份和权限校验不变；无需修改平台 auth_flow/render_mode。详见[修复计划](20261016-修复-企微与浏览器登录分流/20261016-修复-企微与浏览器登录分流.plan.md)。

## 面试官反馈（2026-10-16）

`schedule.decline` 新增可选 `response=reject/recommend`，两者 `reason` 必填（最多1000字）；recommend 可选 `recommendedInterviewerIds` 数组（最多30人），reject 不接受推荐人。仍须 id/expectedRevision 和本人面试官资格。无 response 保持旧取消排期行为。staffDetail 提供 recommendationOptions 和 staffResponse；结束任务只返回最小反馈回执，不含简历下载信息。HR 使用原 `schedule.cancel` 处理 declined 反馈并记录 resolution。参见 [接口说明](20261016-开发-面试官反馈安排/接口与操作说明.md)。

## 线下简历可选绑定（2026-10-16）

`offline.list/detail` 增加 `applicationState`、`applicationArchived`、`screeningPassed`，`actions.code` 仅在 HR 初筛审核通过、投递未结束且未归档时返回。`offline.code` 在事务内校验同样资格，不满足返回409；`candidatePortal.claimOffline` 对旧码也重新校验，不满足仍返回通用400，不泄露收录详情。`ready` 仅表示资料已确认，绑定不再是后续线下招聘的前置条件。详见[方案](20261016-修复-初筛后可选绑定/20261016-修复-初筛后可选绑定.plan.md)。

绑定码长度追加：`offline.code` 新生成6位数字字符串，保留前导0；`claimOffline` 兼容有效期内历史16位码。短码重复会在事务锁下重新生成，不改变已有哈希唯一约束。

### 模型凭据存储（2026-10-16）

成功读取的密钥缓存在本进程内存中，重复读取直接复用；模型保存事务成功后清除缓存，包括保留密钥时修改其他参数。保存失败不清除，缺失记录和读取错误不缓存。接口字段保持不变。

模型管理沿用既有 `secret` 写入及 `keyAction=keep/replace/clear` 契约，公开响应仅提供 `credentialConfigured`，不返回明文、密文或引用。替换密钥以新引用加密入库，和模型修改处于同一事务；清除解除当前绑定，保留历史凭据记录供历史引用使用。服务端错误 503 区分引用缺少数据库加密记录、主密钥版本不符、解密失败；错误不包含密钥内容。客户端无需新字段或重新发布智能体。
## 数字人统一报告（2026-10-16）

可信数字人events结束回调在完整文字核对后创建kind=report、resultContract=evaluation-v1任务，返回executionId；重复回调返回同一任务，不重复调用。输出与人工AI评价同为evaluation JSON，包含可选十分制score及四种recommendation。完整评分和明确结论才发布既有轮次结果；证据不足为needs_review。report保存完整评价明细，面试记录内部接口返回recommendation和evaluationDetails，应聘端过滤这两项及score/content。正式结果score沿用百分制存储，展示除10。面试重试入口的旧kind=score映射到report，保留旧任务。新流程不调用score/review。


## Offer 审批企微通知（2026-10-16）

沿用现有 `offer.submitApproval`、`offer.approve`、`offer.returnApproval`、`offer.rejectApproval`，不增加请求参数或公开接口。审批与通知任务同事务保存，异步通过平台HR应用发送企微卡片：

| eventType | 接收人 |
| --- | --- |
| `offer_approval_pending` | 当前节点有效角色、租户应用成员与岗位范围的交集，按员工去重 |
| `offer_approval_returned` | 原实际处理人；首节点退回为本轮发起人 |
| `offer_approval_rejected` | 本轮发起人 |
| `offer_approval_approved` | 本轮发起人，提示继续现有发出操作 |

`offer.detail.notifications` 增加 `recipientId`、`recipientName`，原有 `eventType/channel/state/errorMessage` 字段保持；新增字段只在管理端详情返回，候选人不获取内部通知。通知 `payload` 保存固定标题、提示语、字符串轮次ID/流转事件ID/修订号/节点、角色和接收人姓名，不存薪资、正文、意见或外部跳转地址。唯一去重键按流转事件ID、员工ID和渠道生成。

发送前重新校验投递未结束/归档、Offer当前轮次、修订、节点/状态、最后流转事件及接收权限。旧流转返回 `STALE_OFFER_APPROVAL` 并取消；接收人撤权返回 `APPROVAL_RECIPIENT_UNAUTHORIZED` 并阻塞，不转派。企微身份缺失沿用 `WECOM_MEMBER_UNMAPPED`；HR回调入口不正确为 `OFFER_ENTRY_INVALID`。已知受理及结果未知沿用原通知核查协议。

卡片链接由平台HR应用的HTTPS回调 `.../#/login/wecom` 构造为同部署路径的 `.../#/recruitment/offers?offerId=<ID>`。管理端按字符串ID查询详情，未登录时经过现有授权并恢复站内目标；链接不授予查看或审批权限。历史审批不补发。

## 简历对照预览（2026-10-16）

- 简历下载票据保留 ticket/path/fileName，增加 `files: [{assetId:string,fileName:string}]`；单文件仅一项，多图按原分组 pageIndex 排序。其它类型文件的票据保持原结构。读取内容仍使用 X-HR-Asset-Ticket。
- `schedule.download` 保留必填 kind/id，增加可选 assetId；不传仍下载本次任务主文件。传入值须是任务快照主文件或同组图片页，否则403；非法ID为400。每次重新核查本人任务归属及原有文件权限。
- 管理端 `recruitment.interviewDetail`、`recruitment.appointmentDetail` 增加 resumeSnapshot，`recruitment.recordDetail` 增加 snapshot，均取关联投递已固定的简历快照。候选人申请详情未增加内部字段。

2026-10-21：`applicationList/appointmentList.recordDetail` 的 `recruitment.recordDetail.data` 增加 `evaluationTranscripts` 数组。人工面试返回该安排在 AI 评价中保存的文字输入，字段仅含 `id/interviewerName/foundTime/transcript`，按保存时间、ID倒序；数字人面试返回空数组并沿用原对话记录。读取沿用按钮及投递岗位范围校验，评价提交、安排完成或投递关闭不阻止历史读取；不调用生成状态接口，不更新调用状态，不返回备注、提示词或其他调用输入。只导入／粘贴而未提交 AI 评价的文字尚未入库。

- `recruitment.appointmentDetail` 的正式预约详情追加可空的 `previousArrangement`（仅管理端）：`appointmentId`、`state`、`meetingState`、`calendarState`。只读取已授权当前预约的同租户、同投递、同轮次原安排，不返回旧链接、外部会议ID或供应商上下文。会议状态为 `not_created/pending/cancelled/unknown/needs_attention/manual`；日程为 `not_created` 或撤销任务状态，原任务未转撤销时为 `needs_attention`。两项独立解释；`cancelled` 才表示对应外部撤销完成，`manual` 表示原创建人需取消手工会议。没有父预约时为 null，不改变原请求参数。
- appointmentList.detail、evaluationList.detail 既有 Mapping 增加 recruitment.download，可在各自菜单 detail 按钮下仅请求该 Dataset；不新增按钮或角色权限。applicationList/interviewList 继续原 download 按钮。

旧请求与响应字段继续兼容；无数据库迁移。前后端发布须包含上述 Mapping 并重启后端使其生效。

## Offer审批面试与简历只读资料（2026-10-18）

在既有 `offerList.detail` 按钮下新增 `offer.interviewRecord` Dataset；在既有 `offerList.download` 按钮下新增 `offer.resumeDownload`，沿用 `qw` 员工身份、按钮授权和Offer岗位数据范围，不新增按钮、人员角色或业务表。发布前通过 `python3 -m tools.migrations.offer_review_migration --apply` 增加两条Dataset及两条按钮操作关联；默认不加参数仅检查，`--rollback` 冲突检查后撤销本次新增元数据。

| 入口/Dataset | 输入 | 输出 |
| --- | --- | --- |
| `offerList.detail` / `offer.detail` | 既有Offer详情输入不变 | 管理端增加 `reviewContext: {snapshot, records}`，snapshot来自该投递确认简历（含原件assetId、fileName、files），records复用InterviewFlow所有轮次记录；`approval.nodeMembers` 按本轮角色提供现有成员，退回当前节点受原处理人限制 |
| `offerList.detail` / `offer.interviewRecord` | `{id: OfferID, appointmentId}` | `{snapshot, records: [本场记录], interview}`；数字人interview仅含id、applicationRecordId、state、mode及按序保存的transcript（最多10000段），不暴露媒体租约、模型调用凭据或照片 |
| `offerList.download` / `offer.resumeDownload` | `{id: OfferID, assetId}` | 既有60秒、一次性 `{ticket,path,fileName,files}` 文件授权，仅支持本次确认简历根文件及其图片组页面 |

ID按字符串传输。所有新增接口仅员工可用：Offer必须可读、投递未归档、岗位范围有效；场次属于同一投递，原件来自其确认简历版本，图片页以真实组内清单核验。原件不能以其他候选人的文件、另一份简历或Offer附件替换。简历下载票据增加内部 `offerReviewId` 上下文，兑换时重查相同授权及归属；撤权/归档后拒绝，保留既有审计与一次性限制。通用资产接口权限不扩大。

候选人Offer详情在返回公开文书后提前结束，不返回reviewContext、审批轨迹和内部评价。无权访问/跨投递记录或文件为403；确认状态不一致为409；不存在或失效的原件按既有404提示。前端按approvalEvents审计顺序逐次绘制实际节点（含重复经过），末尾单独显示当前待办和未到节点，不能以currentNode覆盖历史经过。

## Offer列表审批入口（2026-10-18）

`offerList.search` / `offer.list` 每行增加布尔值 `canApprove`（默认false）。现有列表条件、分页、配置和岗位范围保持；服务端只接受既有查询字段，不允许客户端提交员工ID、角色或审批标记。模板列表不增加该字段。

服务端对当前页Offer批量读取有效待审批轮次及该轮审计，当前员工有效业务角色与岗位范围集中读取一次；复用详情的 `OfferApprovalRules.canApprove`，同时满足草稿、pending、当前角色与岗位范围、退回原处理人归属。普通员工未知原处理人按false处理；启用的超级管理员（平台root角色）对所有有效待审批Offer返回true，退回专人节点也可见。列表字段仅作入口展示，不代表实际审批授权，审批接口仍按最新修订及完整业务规则重新授权。

前端桌面表格和手机卡片复用OfferListActions：详情使用既有detail按钮；只有 `canApprove === true` 才增加复用approve按钮权限的“审批”入口。点击仅查询并打开该行Offer详情，不执行审批。未返回标记的旧后端按隐藏处理；审批完成后按原有列表刷新取得最新标记。无新增HTTP路由、Dataset或平台元数据。


## 线下收录20MB与失败反馈（2026-10-19）

`applicationList.offlinePrepare` / `offline.prepare` 沿用既有单文件 `fileName/size/sha256` 及图片组 `files` 契约，单文件和同份图片总量改为最大20 × 1024 × 1024字节（含边界）；最多30张图片。`/candidate-assets/upload` 按真实线下收录票据允许20MB，仍校验声明大小、校验值和归属。普通候选人简历及Offer票据原有10MB、照片2MB保持。HTTP接收上限改为文件21MB、请求体22MB，为multipart留出空间，业务上限仍为20MB；后端配置须重启生效。

原件读取、隔离文档检查和模型PDF/图片输入同步支持20MB，既有页数、图片尺寸、Word解压及文本长度约束保持。管理端失败汇总由本批本地上传结果生成，不新增接口或数据库字段；显示失败文件及原因，保留批次供重试，已收录组跳过，重复内容维持单独提示。

### 逐图压缩补充（2026-10-19）

按用户选择允许适度缩放压缩、优先降低视觉输入：管理端线下每张PNG/JPG调用共享处理器时启用2048最长边、300万像素和2MiB目标，并要求每张尝试一次；已经更紧凑的同尺寸原图保留。IntakePage.uploadPrepared只作本批临时缓存，重试复用实际文件，哈希与票据清单均采用处理后的真实字节。PDF/Word及共享处理器其他入口的默认策略保持；后端20MiB票据契约不变。解析使用图片，后续初筛使用解析后的简历信息，具体视觉token取决于模型而非仅文件字节。

## 线下图片收录合并（2026-10-19）

复用 `applicationList.offlinePrepare` / `offline.prepare`：`action=mergePreview` 输入2至30条收录 `ids`，返回 `requestKey`、带原修订的 `records`、按初始顺序的 `pages`、主简历选项 `resumes` 及关联 `applications`。`action=merge` 提交上述 `requestKey/records`、重新排列的 `assetIds`、`confirmed=true` 和必填 `primaryOfflineId`。允许跨职位，分别校验每个来源职位权限，复用指定主收录及其候选人、岗位、来源和已有投递；其余收录及投递归档。请求内容与幂等键绑定，修订冲突返回409。

合并后重新解析。`offline.detail` 返回 `mergeSourceIds`；有主投递时另返回 `mergePrimaryApplication={id,revision,state}`，人工确认需提交 `expectedApplicationRevision`，新增简历版本并保留主投递招聘阶段。合并记录不能在核对时改换岗位。主简历尚无投递时，核对后在其岗位新建投递并补齐归并历史。`recruitment.detail.mergedApplications` 返回只读归档历史，按各历史投递原职位权限过滤，连续归并可追溯。

## 模型流式调用超时（2026-10-19）

模型 `timeoutSeconds` 仍为5至120秒（默认45秒），用于响应头等待及流式读取的无输出等待；持续输出的流另设600秒总时长上限。超时按既有 `timeout` 结果处理并保留已收到内容，不把截断结果当作成功。队列与容量租约覆盖响应等待、完整流式预算及10秒余量，避免正常长输出被提前回收。接口字段及调用入口保持不变。

## 收录撤回与图片排序（2026-10-19）

复用 `applicationList.offlinePrepare` / `offline.prepare`：

- `action=withdraw`：`id/expectedRevision/expectedApplicationRevision/confirmed=true`。仅已确认或已认领收录可撤回；持投递行锁校验有效待确认排期、预约、面试及结果历史。停止未完成任务、撤销未使用认领码，保留原投递并退回资料核对。已接受Offer沿用人工取消录用门禁。
- `action=pageOrderPreview`：传 `offlineId` 或 `applicationRecordId`（二选一），返回 `offlineId/assetId/expectedRevision/expectedApplicationRevision/pages`。
- `action=reorderPages`：提交预览返回的收录、原资产、修订和完整 `assetIds` 新页序。只允许相同图片集合的排列，未变化返回 `unchanged=true`。禁止排队或执行中解析的图片排序；新建不可变分组及当前简历版本，原文件键复用，不读取本地文件或自动调用模型。

`offline.list/detail` 增加 `applicationRevision/interviewArranged/acceptedOffer` 和 `withdraw` 操作资格；详情增加 `pageOrder`。撤回详情增加 `withdrawnForReview/reviewApplication`，再次 `offline.confirm` 必须提供 `expectedApplicationRevision`，复用原投递、更新资料后重新初筛；返回 `reconfirmed=true`。`recruitment.detail` 也返回当前可维护的 `pageOrder`。已认领资料以 `claimedBy` 作为有效候选人归属，保留原收录内部ID、本人账号和验证手机号。

撤回时原投递设为 `archived=true`，从投递列表及本人申请列表移除；重新确认恢复原投递 `archived=false`。投递列表同时排除 `snapshot.offlineReviewPending=true`，兼容旧版撤回记录。仅线下收录维护入口可按原收录关联、撤回标记、身份及岗位权限读取待核对的归档投递，普通投递详情仍拒绝访问归档记录。

`offline.delete` 沿用 `applicationList.offlineDelete` 授权：普通未确认收录提交 `id/expectedRevision`；已撤回收录须额外提交 `expectedApplicationRevision`。已撤回记录的 `actions` 包含 `delete`；服务端重新检查撤回标记、资料待核对阶段、面试事实和解析任务。成功后收录归档关闭，关联投递保持归档并追加 `offline_deleted` 事件，清理独占简历文件及解析/版本内容，保留关联编号和操作审计；其他有效收录/投递仍引用的文档保留。返回 data.ok=true 及 data.fileCleanupPending（文件清理失败数，正常为0），前端须对非0提示维护。显式删除的旧残留不再参与全局文件查重；关联的已归档投递同时退出按账号/已核对手机号的一年人员判重，其他有效或普通历史投递仍参与，兼容既有delete审计，无需数据迁移。普通归档不受影响。尚未撤回、尚未核对的普通合并投递、重新推进或修订过期返回409。

## 线下简历拆分（2026-10-19）

复用 `applicationList.offlinePrepare` → `offline.prepare`，沿用按钮授权和招聘岗位范围，不新增迁移。

- `action=splitPreview, offlineId`：读取图片分组或多页 PDF，返回 `requestKey/offlineId/assetId/expectedRevision/expectedApplicationRevision/parseId/parseRevision/applicationRecordId/claimed/kind/pages/files`。图片的 `pages[].key` 是资产 ID 字符串，PDF 是从 1 开始的页码字符串；`files` 是原文件预览清单。
- `action=split`：原样提交预览的 `requestKey/offlineId/assetId/expectedRevision/expectedApplicationRevision/parseId/parseRevision`，以及 `groups: string[][], confirmed:true`。至少两组、每组非空、所有页面恰好出现一次；数组顺序决定分组和组内页序。返回 `id/ids/count`，`ids[0]` 保留原收录。
- 活跃解析、有效排期、面试历史和已接受 Offer 拒绝拆分。保存时锁定原记录、投递、解析并校验修订，过期页面返回409；无权限返回403。`requestKey` 相同且内容相同重试返回原结果，内容变更拒绝。
- 分组与其它有效收录内容相同时，`split` 返回 `needsResolution:true, conflicts:[{group,keepOriginal,restricted,matches}]`，此时不写入资产、解析、收录或审计，也不生成 PDF 私有文件。当前收录和归档收录不参与冲突。`matches` 仅包含当前 HR 可访问岗位的 `offlineId/assetId/expectedRevision/fileName/jobTitle/source/state/canReuse`；授权范围外只标记 `restricted`。
- 核对后以同一请求键及分组补交 `duplicateChoices`：第1份 `{group:1,keepOriginal:true}`；其它重复份 `{group,offlineId,assetId,expectedRevision}`。第1份始终保留当前收录及原投递，允许与其它现存收录内容相同；其它份仅可复用同岗位、有效且内容及页序完全相同的已有收录。服务端按 ID 顺序锁定原记录及显式复用目标，重查权限、归属、版本、资产与内容；目标变化返回409。复用目标不重建解析、不更新资料、投递、绑定或状态。成功结果增加 `reusedIds/createdCount`，`ids` 仍按组返回，重复选择纳入幂等指纹和审计。 本次需前后端一起更新；旧客户端不能处理 `needsResolution` 分支。
- 各组建立新的不可变资产引用和空白 `needs_manual` 解析，等待主动重解析或人工填写。第一组保留有效候选人、收录及原投递（若有），投递转 `resume_manual/offlineReviewPending=true`，撤销未完成任务及未使用绑定码；其余组建立独立候选人和收录，不继承账号绑定、投递和混合资料。
- 图片复用物理文件；PDF 按页导出新私有文件，失败事务回滚并清理本次文件。原文件、简历版本及审计保留。详情 `resumeSplit` 用于显示入口，拆分未确认期间不回填原混合姓名电话。


## 邮箱采集Dataset（2026-10-20）

新增hr/qw/zz菜单mailConnectionList与mailCaptureList，分别映射mailConnection及mailCapture模型。配置支持list/detail/save/test/folders/owners/enable/disable/sync/resync，采集支持list/connections/detail/judge/retry/jobs/transfer/download。列表分页和负责人范围由后端限制；修改采用expectedRevision，转入采用冻结groups/excludedPartIds/idempotencyKey并复用线下收录。

唯一文件字节接口GET /mail-capture/content使用员工会话和X-HR-Mail-Ticket，不暴露存储路径。凭据不回显，一般智能体记录不返回邮件输入输出。参数表、错误码、示例、启用边界见[邮箱接口与操作说明](20261020-开发-邮箱简历采集/接口与操作说明.md)。源码及开发库登记已完成，真实邮箱与界面全流程联调尚未执行。

邮箱采集列表的subject参数保留名称，扩展为匹配邮件标题、发件人、采集邮箱名称或地址的关键字；状态参数state及带时区时间界限fromAt/toAt保持原契约。前端将“采集时间段”转换为这两个界限，清空时间段即移除范围条件。


## 初筛人工改分（2026-10-21）

复用 `hr/qw/applicationList/audit` → `recruitment.screen`，沿用按钮及岗位招聘职责，不新增平台授权。

- 普通复核：原 `id/expectedRevision/decision/reason` 契约保留；可选增加 `score/scoreReason`，与复核结论同事务保存。
- 详情独立改分：提交 `id/expectedRevision/action=adjustScore/score/scoreReason`，不提交 `decision/reason`；不改变招聘阶段、不发通知。
- `score` 必须是0至100的有效数值，最多1位小数；`scoreReason` 为1至2000字的内部理由。提交相同分数、缺理由或非法输入返回400；过期修订、已有面试排期/历史、初筛执行中或待核查返回409；无招聘职责返回403。取消安排不删除面试事实。
- `recruitment.detail.screeningScore` 包含 `initialScore/finalScore/screenExecutionId/screenState/history/canAdjust/lockedReason`。`history` 以时间升序返回，事件包含 `id/reason/founderName/foundTime/payload`；payload含 `screenExecutionId/initialScore/previousScore/score`。
- 列表 `screenScore` 保留字段名和排序契约，显示标题改为“最终得分”。取当前初筛周期最新人工分，否则取最新有效初筛报告分；无有效分数为null，0为有效值。
- `hr_application_event.event_type=screen_score_adjusted` 只追加，不覆盖初筛报告。重新初筛、岗位切换及撤回资料核对隔离评分周期；内部改分事件从应聘端时间线排除。

无schema迁移。前后端配套更新；旧客户端仍可按原复核请求操作。实施及验证见[初筛人工改分计划](20261021-开发-初筛人工改分/20261021-开发-初筛人工改分.plan.md)。


### 集成状态只读诊断（2026-10-21）

沿用 `integrationSettings/search` 的 `integration.status` Dataset，不新增业务入口。返回 `data.checkMode=configuration_only`、`productionReady=false`。`channels[]` 保留 `name/ready/parameters/note`，追加 `statusLabel/owner/checkScope/configuration/verification/troubleshooting/blocker`。`ready` 仅表示 `checkScope` 指定的本地检查通过，不表示外部授权或端到端验收；邮箱与文书卡片仅检查开关。会议使用当前查看账号的创建前置检查，不代表其他HR，也不检查四项按钮授权。AI逐项检查解析、初筛、出题、报告的发布版本及绑定模型；旧score/review不作为新版数字面试可用性的前置条件。

刷新不调用供应商、不发消息、不生成会议、不修改权限。失败原因取原业务任务；不把历史成功转成全局接通标记。会议拒绝继续保存 `errcode`，追加最多200字脱敏 `errmsg` 摘要，不回显请求提示、URL、IP、凭证和创建者成员标识。48002给出授权核对入口；400233及其他未核实码不统一归因为权限或账号套餐。旧任务丢失的原始说明不能追溯恢复。

2026-10-21 会议参会人修复：`meeting/create.attendees.userid` 包含已核实的会议管理员和正式预约所有 `kind=employee` 面试官，按企微成员ID去重；面试官从同租户、同应用的预约参与表读取，经平台有效企微关联解析，不接收前端传入的成员ID。缺失或无效关联阻止创建；查询、核查、取消不依赖面试官当前关联。生成时企微可能直接邀请参会人；本系统日程和通知仍在HR确认发送后入队。`errmsg=admin_userid must in attendees` 按返回说明提示管理员必须在参会人列表，不将400233的其他说明归入此原因。参会人标识一并用于错误摘要脱敏，无新增公共参数或数据库迁移。


### 已开始面试的企微会议时段（2026-10-21）

`recruitment.autoMeeting` 保持原入口及参数。尚未到确认开始时沿用预约时段；已到或超过开始、未超过确认结束时，worker执行创建时取UTC当前时间＋300秒。新开始早于原结束则保留原结束，否则外部会议结束＝新开始＋原面试时长。严格超过确认结束时拒绝自动生成，返回“历史会议只能手动粘贴会议链接”；详情的`meetingSetup`也显示该原因。结束时刻本身仍允许按上述规则生成。

外发前将本次确切时段存入既有`hr_meeting_task.provider_context.meetingWindow`（start/duration/appointmentStart/appointmentEnd，秒级Unix时间戳）；无schema迁移，不回写确认预约起止。请求、详情绑定和未知结果核查均使用该快照；详情优先核对reserve_meeting_start/reserve_meeting_duration，旧响应回退meeting_start/meeting_duration。已有ID不重新创建；旧任务无快照时沿用原时段校验。

有快照的新任务，其发送预览content追加`externalMeetingWindow:{adjusted,startAt,endAt}`（UTC ISO8601），只为说明外部会议时段；系统日程和通知继续使用已确认的预约时间。旧任务不追加此字段，避免仅因升级使已授权预览失效。400034保留脱敏企微说明并提示核对会议开始时间，不再泛指权限或会议账号。


### 企微详情省略会议ID的核查兼容（2026-10-21）

`meeting/get_info` 成功响应可能不回传`meetingid`。HR先校验任务已保存或本次核查所指定的外部ID，并以该ID查询详情；详情省略ID时继续核对业务关联、请求时段快照、官方HTTPS入会链接和会议状态，不把省略回显判为创建回执丢失。若响应明确带有ID，仍须合法且与查询ID一致。创建响应仍必须返回有效ID并先持久化；未知结果或已有ID绝不重新创建。有已保存ID的原企微任务在新版后端自动核查恢复，仍待HR预览与确认发送系统通知。

### 自动核查已有会议与可读标题（2026-10-21）

`appointmentList.detail` → `recruitment.appointmentDetail` 的 `meetingTask` 追加可空 `title` 和 `autoRecovery:{active,nextAt,failures,limit}`。`nextAt` 为UTC时间（运行中为租约截止；等待中为最早重试时间），`limit=6`。详情仍先按当前员工及岗位范围鉴权；已有会议ID、供应商为wecom、create且处于unknown或租约过期的running时，可唤醒原任务GET恢复。定时worker也处理同一队列；数据库租约、SKIP LOCKED和进程内去重防止刷新并发重复处理。详情不直接调用外部API，不创建新会议、不确认发送；集成状态检查保持只读。无新增入口或按钮权限，系统恢复不要求当前读者具有`meetingReconcile`权限；人工异常处理仍走原按钮鉴权。

首次创建后的详情失败保留ID、原上下文与时段；自动GET失败累计6次后停止，等待间隔依次为10/20/40/60/120秒（由worker或打开弹窗后的刷新唤醒，非严格定时承诺）。400/404/409核验错误立即停止。回执缺失、旧腾讯任务及明确停止的任务不自动重放；人工核查入口保留。已有ID的详情恢复不受原确认结束时间的新建门禁阻断，仍核对外部会议有效状态；已超确认结束仍禁止确认发送。

新创建在外发前将`meetingContent:{title,description}`存入既有`provider_context`，与`meetingWindow`一并保留。标题从投递快照的profile.name、job.title及预约roundNo组成“候选人姓名 · 岗位名称 · 第N轮面试”，UTF-8不超过60字节，保留轮次，姓名及岗位过长时省略；说明控制在600字节内，保留更完整信息及独立一行`HR预约关联:<requestMarker>`，缩略不截断关联行。绑定核对已保存标题与说明关联行、外部ID、时段及官方链接；无meetingContent的旧回执仍按原编码标题核验，不修改已创建会议。响应仅返回可读title及恢复摘要，providerContext不返回前端。

### 拒绝后选岗的历史补充（2026-10-21）
选岗事件及 report.selection 追加 previousState、previousRoundNo、previousAppointmentId、previousInterviewResultId、previousSnapshot，旧职位和政策快照在原投递被更新前保存。详情沿用 events/ai/interviewRecords/appointments/evaluations 返回全部历史，ai[] 追加输入职位的 jobTitle。旧记录缺失字段保持缺失，不用当前值伪造；已安排面试的评分锁按最近 recommended_job_selected 之后的记录判断。无需新增业务字段或迁移。


## 2026-10-23 投递来源

`recruitment.applications` 新增可选查询条件 `sourceType`，支持 `offline`（线下收录）、`email`（邮箱采集）、`wechat`（公众号投递），空值查询全部，其它值返回400。返回行新增同名字段；列表配置将“来源”放在绑定码前，排序支持 `sourceType`。来源由服务端生成，候选人和收录接口不接受来源分类覆写。新增投递在 snapshot.sourceType 保存入口；旧数据根据 snapshot.intakeMetadata.collectionChannel=email、snapshot.source=offline/offlineResumeId 依次识别，否则视为公众号投递。沿用原数据权限和分页条件。

### 面试任务的只读参考资料（2026-10-23）

`schedule.staffDetail` 在原有本人任务及投递访问校验通过后，新增 `interviewRecords`（同投递历轮已保存正式评价；不含其他面试的会议链接和会话ID）、`ai`（初筛与职位推荐报告，投递执行按时间倒序，末尾附带 `origin=offline` 的收录推荐）、`events`（初筛请求、人工复核、改分、选岗及收录撤回事件）和只读 `screeningScore`。不返回模型输入、凭证、调用日志或未提交评价。已拒绝/建议他人并结束的任务沿用最小反馈回执，不附这些资料。没有新增 Dataset、Mapping、数据库字段或写入动作；前端复用任务详情按钮。

## 2026-10-26 投递分数段筛选

`recruitment.applications` 增加可选参数 `scoreMin` / `scoreMax`：0–100分，最多一位小数，分别执行大于等于、小于等于。数字及数字字符串均接受，空值/空字符串表示不限；非法类型、越界、超过一位小数、上下限倒置返回400。示例：`{"scoreMin":80,"scoreMax":90}`。

过滤使用与列表 `screenScore` 相同的当前轮有效初筛得分（人工改分优先），在排序和分页前执行，分页总数随筛选变化；未评分记录只在不限分数时保留。与现有关键词、状态、来源等条件组合，沿用租户应用与可见性规则。共享condition-form增加“初筛最低分”“初筛最高分”，PC及移动端直接读取，无需数据库迁移。


## 跨渠道重复投递拦截（2026-10-26）

既有上传、`offline.prepare`、`offline.confirm`、`candidatePortal.apply` 及公众号上传自动投递统一执行文件优先、人员其次的检查，无新增 Dataset 或请求必填字段。

- 完整文件内容已存在：`offline.prepare` 的预检查继续返回 `{duplicateContent:true,message:"该简历已收录，已跳过重复简历"}`；最终上传或正式投递返回409及同一消息。跨公众号/线下/邮箱、跨岗位、不受一年窗口限制。多页比较完整有序分组；客户端哈希仍须服务端验证。
- 文件不同，但同账号或已核对招聘手机号在最近一年已有投递：返回409，消息 `该候选人最近一年内已有投递，请勿重复投递`，不创建新正式投递或后续任务。候选人上传自动投递在已有可靠身份信息可用时于解析入队前检查；线下和邮箱在人工核对确认时检查。
- 同次幂等请求沿用原返回，不算新投递。已有投递的合并、撤回复核及再次核对属于资料修订，复用原投递。
- 新投递快照补充 `contactPhone/contactConfirmed` 供历史判重，资产上下文保留已消费的 `applicationRecordId`；均复用 JSON 存储，无DDL迁移。模型提取号码不自动视为确认号码；错误不返回他人记录信息。

详见[任务方案及验证状态](20261026-调整-跨渠道一年重复投递/20261026-调整-跨渠道一年重复投递.plan.md)。

## 面试评价抄送（2026-10-26）

`interviewTaskList.submit → schedule.submitEvaluation` 与 `evaluationList.submit → recruitment.submitEvaluation` 增加可选 `ccEmployeeIds: string[]`；不传兼容旧请求，每次最多50人，草稿不抄送。候选接收人包括当前租户 HR 应用全部有效员工，不依赖角色权限。原评价人的 detail 按钮可调用 `evaluationCopy.recipients({})` 和 `evaluationCopy.sent({evaluationId})`，submit 按钮可调用 `evaluationCopy.append({evaluationId,ccEmployeeIds})`。

隐藏菜单 `evaluationCopyView.detail → evaluationCopy.detail({id})` 返回 `{data:{id,snapshot,evaluation,roundNo,startAt,endAt}}`；`evaluationCopyView.download → evaluationCopy.download({id,assetId})` 返回原文件短期票据，其中 id 始终为抄送记录 ID。不要求接收角色或按钮权限，但必须登录、属于当前租户 HR 应用的有效员工且为该抄送记录本人接收人；仅本次评价及本投递简历可读，不返回其他轮次/内部调用过程。非法参数400、越权403、状态冲突409、功能暂停503。全部 ID 按字符串传输。完整字段、兼容迁移和通知事件见[接口与操作说明](20261026-开发-面试评价抄送/接口与操作说明.md)。


## 面试评价保存与提交（2026-10-27）

`interviewTaskList.save → schedule.evaluate`新增按预约暂存：`{appointmentId,expectedAppointmentRevision,id?,expectedRevision?,score?,recommendation?,content?,evaluationDetails,ccEmployeeIds?}`。已有草稿必须带id和expectedRevision；首次保存返回`{data:{ok:true,id:string,revision:number}}`，重复保存使用最新修订。保留原按评价id保存方式。保存允许必填项空白，仅校验已填值的格式、长度及范围，不改变预约、面试、投递状态，不发布结果或创建通知。

`interviewTaskList.submit → schedule.submitEvaluation`及`evaluationList.submit → recruitment.submitEvaluation`执行完整必填校验：岗位职责、五项评价、评价结果、综合评语和评分。校验后在同一事务确认面试完成、提交评价并更新投递；失败整体回滚。评分为0–10分，最多一位小数，数据库按0–100存储。保存草稿时允许暂缺评分。草稿抄送人存入evaluationDetails.ccEmployeeIds（字符串数组），只在提交时发送；服务端再次核验接收员工的有效身份。

`schedule.tasks`返回本人草稿或正式评价score；`recruitment.appointments`返回正式结果score。列表均置于状态列之后，由客户端除以10显示。无DDL，前后端配套更新；详见[实施记录](20261027-调整-面试评价保存与提交/20261027-调整-面试评价保存与提交.plan.md)。

## 2026-10-28 面试题目与只读题库

管理端 `hr/qw/interviewTaskList/questions` 通过Mapping调用 `interviewQuestion.workspace/saveDraft/generate/status/confirm`，参数均带任务定位 `{kind:'proposal'|'appointment',id}`。workspace返回 `{workspaceId,draftId,revision,draftRevision,data:{config,candidates,basket},questions,job,profile,durationMinutes,roundNo,editable,progress}`。个人草稿仅本人可读写；共享正式题单与个人草稿分别校验版本。

- `saveDraft` 另传 `expectedDraftRevision`、`data:{config,candidates,basket}`；config为 `{count,difficulty,requirements}`，题数1至30、难度easy/medium/hard/mixed，题目篮最多100题。题干最多4000字，答案最多12000字，面试官要求最多10000字。只能编辑来自本人候选、题目篮或本场正式题单的题目。
- `generate` 另传 `expectedDraftRevision`、`requestKey`、`config`；返回 `{callId,draftId,state,errorMessage,questions}`。请求标识同一草稿内幂等，进行中不重复出题。服务端读取完整简历和投递职位等上下文；完整内容超模型输入限制时返回413，不静默截断。
- `status` 另传本人 `callId`，完整结果校验后保存候选批次；重复读取不覆盖人工修改。准备中为queued/running/result_ready；成功succeeded；失败、截断及过期不作为可选完整结果。
- `confirm` 另传 `requestKey,expectedRevision,expectedDraftRevision,selectedIds`，题目从服务端草稿读取；选1至30题，总用时不得超过当场预算。返回 `{confirmed:true,revision,questions}`。确认及题库入库同事务，重复请求返回原结果。

题目结构为 `{id,job:{id,title,versionId},text,reference,dimension,difficulty,seconds,sourceCallId?,bankQuestionId?}`；职位属性由服务端确定，前端及模型不能改挂。dimension为professional/practice/problemSolving/communication。用户界面统一使用分钟、支持0.5分钟步进；传输仍以整数 `seconds` 表示（30至1800），例如1.5分钟发送90秒，不改变数字面试旧协议。

流式订阅复用 `POST /agent-calls/stream`，body为 `{scope:'interview_questions',id:本人draftId}`。使用平台员工会话和 `interviewTaskList/questions` 权限，随后验证草稿及任务归属；不返回完整简历输入。调用后台继续执行与查看连接独立。

只读题库入口：`hr/qw/interviewQuestionBank/search` → `interviewQuestionBank.list/jobs`；`hr/qw/interviewQuestionBank/detail` → `interviewQuestionBank.detail`。list参数为 `{keyword?,jobId?,difficulty?,dimension?,page?,pageSize?}`，默认每页20条，最多100条，返回 `{rows,total,page,pageSize}`。jobs返回题库已使用职位的 `{value,label}`，含历史职位。detail传 `{id}`，返回完整题干、参考答案、职位对象及分类和收录审计。没有题库增删改接口。

400表示输入、答案或用时不满足要求，403表示菜单/归属无权，409表示状态或版本冲突，413表示模型输入过长，503表示尚未迁移或未发布智能体。所有ID前端均按字符串处理，查询和写入均固定当前租户HR应用。


## 2026-10-29 意向地点筛选

`recruitment.applications` 和 `interviewInterest.list` 均增加可选文本参数 `location`（最长120字符），按展示列对应的 `rv.intended_location` 执行包含匹配。去掉首尾空格，省略、null、空串或纯空格表示不限；非字符串或超长返回400。筛选在分页前执行，可与原有条件组合，沿用权限及可见性约束。两处condition-form新增可清空的“意向地点”ZZInput，PC和移动端共用，无数据库迁移。


## 2026-10-29 简历池当前阶段与退出规则

`interviewInterest.list` 增加 `stageLabel`（当前阶段中文展示）及 `canExpress`（当前是否允许新增面试意愿）字段；`interviewInterest.detail` 同时返回 `state/currentRoundNo/stageLabel/canExpress`。阶段复用面试轮次标签，储备结论仅提供阶段文案，不返回内部评价正文。

列表在分页前排除所有 `offer_*` 已定义状态、撤回/关闭/录用/未录用、归档、解析/初筛阶段和当前人工通过批次失效的记录；详情、下载票据签发/消费及意愿操作采用同一退出规则。Offer拒绝、过期、撤销不会自行重新入池；HR显式退回面试流程且人工通过批次有效后恢复，可复用该批次历史意愿，不删除历史记录。

`decision_pending`（待录用确认或储备待定）仍可查看，但 `canExpress=false`；`express` 在投递锁内重验并返回409，`withdraw` 仍允许取消已有意愿。已移出列表时详情/原件返回403，旧意愿请求返回409。请求结构、菜单按钮及数据库结构不变。

## 2026-10-29 简历 HTML 快照分享

三个员工详情菜单新增 `shareResume`，绑定 `resumeShare.preview/recipients/create`。管理入口 `resumeShareView/mine,revoke` 强制员工登录、有效成员和创建人归属；创建还复核投递、简历池或本人任务访问权限。接收页按用户要求免登录，仅 `GET/HEAD /resume-shares/{随机token}` 返回固定的服务端脱敏 HTML，7天有效、可撤销；不开放原件或其它业务JSON。快照及企微任务同事务，requestKey 幂等，确认前资料变化409；token哈希查找、原值加密，日志不含token。企微内部员工选择后由应用卡片发送，受理与已读分开；外部持有效链接也能查看。功能默认关闭；2026-10-29开发库兼容迁移已按授权完成并复检零差异，真实角色授权及发布尚未执行。完整契约、操作及限制见[接口与操作说明](20261029-开发-简历快照分享/接口与操作说明.md)。

## 2026-10-29 面试参与人变更与多人评价

状态：代码及本地验证完成，需先执行兼容迁移再部署新版后端／前端。员工入口沿用`context-path/hr/qw/<menu>/<button>`，测试环境context-path为`/hr/hr-server-test`；租户和员工身份取可信会话，不能通过请求指定操作人。

| 菜单／按钮 | Dataset | 主要参数 |
|---|---|---|
| interviewTaskList/transfer | schedule.participantOptions（query）／schedule.transferInterview（exec） | 查询：appointmentId、keyword、page、pageSize；执行：appointmentId、expectedParticipantRevision、targetInterviewerId、requestId |
| interviewTaskList/addInterviewers | schedule.participantOptions／schedule.addInterviewers | appointmentId、expectedParticipantRevision、interviewerIds[]、requestId |
| interviewTaskList/respondInvitation | schedule.respondParticipantInvitation | invitationId、expectedRevision、response=accept/decline |
| interviewTaskList/withdrawInvitation | schedule.withdrawParticipantInvitation | invitationId、expectedRevision |
| appointmentList/confirmTeamConclusion | recruitment.confirmTeamConclusion | appointmentId、summaryId、expectedRevision、conclusion、reason |

示例：

```json
{"schedule.addInterviewers":{"appointmentId":"9007199254740993","expectedParticipantRevision":2,"interviewerIds":["9007199254741001","9007199254741002"],"requestId":"synthetic-request-20261029-01"}}
```

选择人员返回rows、hasMore、page；每页最多50人，每次添加1–20人，转交仅一人。执行返回invitations（每人id、state）；回应返回state。requestId为8–80位字母、数字、下划线或短横线，同一员工请求标识重放须内容一致。创建邀请不等于加入，只有接收人接受后增加participantRevision；接受／拒绝／撤回使用邀请自己的revision。

`schedule.staffDetail`新增kind=participant_invitation，仅接收人可读；有效待确认邀请及仍为有效参与者的已接受邀请，返回本次简历resumeData/resumeText/assetId、完整profile和原有面试过程／初筛／推荐记录，供统一详情展示。拒绝、撤回、失效后只返回确认回执。下载仍使用schedule.download，kind=participant_invitation、id为邀请ID，票据绑定appointmentId，领取和使用时校验有效参与关系或有效待确认接收关系；不授予会议入会、备题、评价、转交或添加操作。正式预约详情增加participantRevision、myEmployeeId、canChangeParticipants、interviewers、participantInvitations、evaluationSummary。本人存在待确认转交时canChangeParticipants=false，人员选项查询及新的转交／添加执行均返回409；同requestId同请求体重试仍返回已有邀请。拒绝、撤回或失效后按预约有效性重新判断；不限制其他有效面试官。已转交员工及其关联旧提案返回完整只读详情：historicalAssignment=true、readOnly=true、canChangeParticipants=false，保留本场简历、资产、安排、人员进度、可见评价汇总和历史资料；不返回会议入口或RTC关联ID，禁止业务写操作和简历分享。文件票据绑定正式预约，读取时允许当前有效参与者、有效待确认接收人及本场已转交历史参与者；历史读取不扩大到其他投递。

`evaluationSummary`包含expectedCount、submittedCount、state（collecting／awaiting_conclusion／published）、score、summaryId、revision、evaluations、progress。HR只读已提交评价；面试官全员提交前仅能查看本人正式内容及他人进度，全员提交后可看本场全部正式评价。输入个人score仍为0–10分、最多一位小数；返回score沿用100分存储单位，83显示为8.3分。单人和多人正式提交时缺少评分均返回400。未齐全时最终score为空；结论有分歧时score已形成、正式结果尚未发布，HR确认conclusion=pass/reject/next_round/reserve并填写reason后发布一次。

400表示格式、人数或评分无效，403表示非本人邀请／已退出／越权，409表示修订、预约、资格、时段、周上限或处理状态冲突；未知ID按租户范围返回404。重复接受不重复写任务、日程或通知。开始时间到达、取消、改期、评价冻结后邀请失效，不能复活原安排。

邀请、确认回执采用员工站内及企微渠道。原安排HR通知在本地变更成功后登记，不因日程仍在同步而延迟；日程／通知失败状态分开展示。此次变更不产生候选人消息，公开候选人接口不包含面试官名单、员工标识、邀请及内部评分。

## 2026-10-29 投递关键词搜索

`recruitment.applications.keyword` 沿用可选文本、最长120字符的现有契约，搜索范围扩展为展示列对应的投递职位、候选人姓名、学历、学校、专业和意向地点。姓名沿用快照优先、候选人姓名回退；其余简历摘要字段使用关联确认版本。SQL 使用 concat_ws 忽略 NULL 字段，并通过框架 LIKE 条件参数绑定执行包含匹配；支持与原有筛选组合，分页及总数使用同一条件。共享 condition-form 提示列出六项搜索范围，PC及移动端共用；无数据库迁移。

## 2026-11-04 会议安排重发的原HR通知

`meetingArrangement.resend` 的请求字段保持原契约；原HR由服务端定位当前预约最早发送批次的创建人，不接受前端指定。历史快照增加可选 `originalHr: {employeeId, employeeName}`。再次发送新增原HR的站内/企微通知（角色 `hr_reminder`），与当前正式/抄送员工去重；对应回执同样纳入发送历史。历史批次无新增字段时按原内容展示，不改写。通知入口为 `/recruitment/appointments?recordId=<appointmentId>`，接收人仍需有效员工身份与详情权限。日程沿用现有归属和关联，当前重发人由批次founder继续记录。

## 2026-11-04 PDF转图与打开密码提示

简历解析入口及参数不变。内部文档检查增加requiresImages/imageReason；图片/轮廓正文、可打开受限PDF或文字提取异常时使用rendered_images，筛选已测试且imageInputEnabled=true的绑定模型。parseTrace继续展示过程说明；真正无法打开的PDF保存errorCode=PDF_PASSWORD_REQUIRED、state=needs_manual，解析详情增加errorCode，收录列表增加parseErrorCode用于加工processingLabel；列表/详情直接显示“需要PDF打开密码”，并提示使用正确密码解锁后重新上传。未增加密码输入或持久化字段，文件不可打开时不发送模型。单文件、混合组共用规则，原页数/像素/时间/大小限制不变。


## 投递操作与意愿入口（2026-11-05）

投递操作在沿用后端按钮定义和授权的基础上，按 `detail/screen/audit/arrangeInterview/createOffer/interests/recommend/close` 优先排序；先过滤隐藏配置及行业务条件，再进行直接显示与更多分组。PC和独立手机端中，`interests` 与 `recommend` 复用 `canRecommendJobs(state,screenState,ai,latestConclusion)` 的业务显示条件，零意愿不隐藏，保留独立按钮权限；`applicationList.interests` → `interviewInterest.people` 的请求和有效批次过滤规则不变，无有效意愿返回空列表。

## 2026-11-27 招聘信息汇总表接口

`POST {context-path}/hr/qw/recruitmentSummary/search` 接收 `recruitmentSummary.list` 对象，返回同名 Dataset 的 `data`，含 `rows`、`total`、`page`、`pageSize`。首查传 `requireConfig: true` 后另返回 `config`，含 `columns`、`filters` 和 `sortOptions`。默认第 1 页、每页 20 行，每页上限 100 行。

查询及导出共用 `candidateName`、`jobId`、`school`、`major`、`sourceDescription`、`sourceType`、`contactName`、`education`、`stage`、`interviewerId`、`interviewResult`、`offerState`、`appliedDateRange`、`interviewDateRange`、`sorts`。姓名、院校和专业独立模糊匹配。各下拉筛选接受数组，同一字段内命中任一值即可，不同字段需同时满足。`sourceDescription` 和 `contactName` 分别匹配报表显示的来源说明和对接人姓名。`sourceType` 匹配招聘渠道。日期区间使用 `YYYY-MM-DD`，按北京时间包含起止日。`sorts` 依优先级接受最多三项 `{field, direction}`，方向为 `asc` 或 `desc`。字段从 `config.sortOptions` 获取，选项对应报表业务列，并包含供投递日期筛选使用的投递时间（`appliedTime`）。序号按结果顺序生成。用户可见字段及筛选语义见[需求文档](20261127-开发-招聘信息汇总表/20261127-开发-招聘信息汇总表.spec.md)。

`POST {context-path}/recruitment-report/export` 接收查询条件对象并返回 XLSX 附件，使用平台 `sessionId` 与 `recruitmentSummary/export` 权限校验。导出包含全部匹配行，沿用列表排序。无权访问时拒绝请求，参数无效时返回 400。会话限定当前 HR 租户和应用。已发 Offer 的预计入职日期与面试评分各使用 Excel 的对应类型。

## 面试安排催办（2026-11-27）

`appointmentList.remind` 通过 `appointmentReminder.preview` 查询当前环节。传入 `id` 和 `kind`（`proposal` 或 `appointment`），返回 `stage`、`text`、`recipients`（待办理面试官的显示名称）及 `token`。只有存在待办理事项及可接收的办理人时才返回预览。

同一按钮的 `appointmentReminder.send` 接收 `id`、`kind`、`token`、`requestKey` 和 `text`。事项最多 240 字符。环节或办理人变化时返回 409。事务提交后返回 `recipientCount`，同一个请求键重复提交相同内容复用原结果。通知任务在发送前再次检查环节和接收人。催办仅面向仍需处理当前环节的面试官。
