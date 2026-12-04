# PDF 预览 worker 加载修复

## 背景与现状

用户截图显示原简历 PDF 无法预览，报错 `Setting up fake worker failed`，动态导入 `pdf.worker-PhvoOpM7.mjs` 失败。2026-10-20 只读检查线上响应：HTTP 200，`Content-Type: application/octet-stream`。共享组件使用 `pdf.worker.mjs?url`，直接输出 `.mjs` 静态资源；浏览器模块加载要求 JavaScript MIME。

## 目标与验收

- 共用查看器输出可执行的 `.js` worker，保留管理端和应聘端部署前缀。
- 两端构建产物回归测试、现有简历预览测试、类型检查及生产构建通过。
- 模拟 `.mjs` 返回 `application/octet-stream` 的服务中，合成 PDF 可显示、缩放和重新打开。

## 范围、风险与关联

影响 `shared/components/PdfPreview.vue`，覆盖简历与既有 Offer PDF 查看入口。不新增依赖、不修改业务接口、文件权限或数据库，不在本次执行线上发布。需重新构建、部署前端产物；旧页面仍引用旧资源时需刷新。

关联 `project.md` §5 管理端与应聘端，以及 `architecture.md`“统一简历原件对照”。待确认问题：无实现阻塞；线上更新后仍需验收。
