# Clippery 1.2.19

## 自动检查更新更可靠

- 启动后延迟 10 秒自动检查一次（需要隐私已同意且“自动检查更新”开启）。
- 运行期间每小时评估一次；距上次成功检查满 24 小时才会真正发起请求，避免重复请求。
- 失败的自动检查同样按 24 小时节流，离线或服务不可用时不会每小时重试。
- 仍然只提示、不自动下载：发现新版本后通过托盘气泡、“更新可用”菜单和设置关于区提醒，由你决定是否下载。
- 手动“检查更新”保持随时可用，不受 24 小时节流影响。

## 验证

- Windows 构建 0 warning / 0 error；442/442 自动化测试通过。
- 应用内下载、SHA-256 校验、静默安装和自动重启沿用 1.2.18 已验证流程。
- 安装包未签名；SmartScreen 可能提示未知发布者，可核对下方 SHA-256 后选择“更多信息 → 仍要运行”。
- Windows 10 21H2 LTSC/Enterprise 仍仅完成静态兼容性审计，未实机验收。

## SHA-256

```text
D138CDAA601B3F4C0CB0D6A1BEE90AE9B1EA4035E3129C29AD0151CE4EE5A6DF  Clippery-Setup-1.2.19.exe
```

## Detached signature

Use `RELEASE-SIGNING-KEY.asc` to verify `RELEASE-MANIFEST.json.asc` before trusting the manifest.
