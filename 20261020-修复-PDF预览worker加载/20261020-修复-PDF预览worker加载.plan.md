# PDF 预览 worker 加载 — 实施与验证

## 方案

将 `pdfjs-dist/build/pdf.worker.mjs?url` 改为 `?worker&url`，由现有 Vite worker 管线生成带哈希的 `.js` 文件。PDF.js 仍通过 `GlobalWorkerOptions.workerSrc` 使用独立模块 worker，保持现有取消和销毁行为。

另一可选方案是在服务器补齐 `.mjs` 的 JavaScript MIME 映射，但仓库没有对应线上 Nginx 配置；本次选择可随两端前端产物交付的局部修复，不引入服务端配置依赖。没有 API、数据模型或依赖版本变化，符合共享查看器架构；无新的授权、日志或主线程解析开销。

## 实施顺序与结果

1. 新增 `hr-qw/tools/test-pdf-worker.mjs`，通过两端实际 Vite 配置构建共享组件，断言 worker 文件扩展名及引用的部署前缀。修复前两端均复现 `.mjs` 断言失败。
2. 修改共享组件一处 worker 导入并补充原因注释。
3. 在 `hr-qw` 运行 `node --test tools/test-pdf-worker.mjs tools/test-resume-preview.mjs`：5 项通过。
4. 在 `hr-qw`、`hr-h5` 分别运行 `pnpm typecheck` 和 `pnpm build`：均通过；保留现有大包体警告。日志在 `.cache/pdf-worker-qw-build.log`、`.cache/pdf-worker-h5-build.log`。
5. 使用真实共享组件的本地生产构建和仓库合成 PDF，通过临时 HTTP 服务模拟 `.mjs: application/octet-stream`、`.js: application/javascript`。浏览器成功显示第 1/1 页，放大至 125%、适合宽度恢复 100%、重新打开均成功。截图 `.cache/pdf-worker-proof/verified.png`，无真实候选人资料。
6. 同步 `architecture.md` 的 worker 构建说明；业务流程、接口和操作未变，因此不改 `project.md`、`api.md`、`manual.md`，无数据库记录。

## 发布、回滚与提交建议

本次未发布、未提交 Git。部署需完整更新管理端与应聘端前端产物，并验证 worker HTTP 响应为 JavaScript MIME 及原简历实际预览。若回滚，恢复本次导入及对应前端产物；旧 `.mjs` 方案仍受线上 MIME 问题影响。

建议提交信息：`fix: 修复 PDF worker 静态资源 MIME 兼容性`。仅提交共享组件、回归测试、本目录及 architecture.md 的相关增量，不混入工作区已有任务修改。
