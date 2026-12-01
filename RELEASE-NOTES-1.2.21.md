# Clippery 1.2.21

## 安装/更新后展示历史小窗

- 首次安装完成隐私确认后，自动打开历史小窗并提示安装完成，不再静默进入托盘。
- 应用内更新或覆盖安装后，首次启动自动打开历史小窗并提示“已更新到 vX.Y.Z”；之后正常启动保持托盘，不重复打扰。
- 通过 `LastRunVersion` 判断版本变化，兼容从旧版本升级（旧版没有该字段）和手动安装。
- 保留 v1.2.20 的后台下载：关闭设置页继续下载，托盘显示动态下载图标、进度百分比和“取消下载更新”，完成/失败有托盘提示。

## 验证

- Windows 构建 0 warning / 0 error；448/448 自动化测试通过。
- 1.2.20 → 1.2.21 的应用内更新可同时验证后台下载、托盘动画和更新后自动展示小窗。
- 安装包未签名；SmartScreen 可能提示未知发布者，可核对下方 SHA-256 后选择“更多信息 → 仍要运行”。
- Windows 10 21H2 LTSC/Enterprise 仍仅完成静态兼容性审计，未实机验收。

## SHA-256

```text
FDBDB30F59138C72B43FD6D378D8E73F38E0D54E38C9206F4AD01ADE7FE83BB0  Clippery-Setup-1.2.21.exe
```

## Detached signature

Use `RELEASE-SIGNING-KEY.asc` to verify `RELEASE-MANIFEST.json.asc` before trusting the manifest.
