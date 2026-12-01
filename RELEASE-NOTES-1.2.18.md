# Clippery 1.2.18

## 应用内自动更新

- 新增应用内更新：设置 → 关于可以检查、下载、校验并安装新版本，安装完成后自动重启；不再需要手动打开浏览器下载覆盖。
- 检查更新优先请求国内官网镜像 `https://clippery.ljj233.top/latest.json`，失败时自动回退 GitHub Releases；只发送标准 User-Agent，不发送剪贴板历史、机器标识或 API Key。
- 下载仅允许 HTTPS 白名单地址，实时显示百分比和已下载大小，支持取消；下载完成后强制核对文件大小和 64 位 SHA-256，失败立即删除，绝不执行未通过校验的安装包。
- 安装使用 `/SILENT /SUPPRESSMSGBOXES /NORESTART` 静默覆盖，成功后自动重启新版本；既有命令行 `/VERYSILENT` 部署方式保持不变。
- 托盘“更新可用”现在直接打开设置关于区；关于区新增“立即更新 / 重启并安装 / 发布详情 / 取消 / 重试”和中英文提示。

## 隐私

- 隐私说明升级到 v3：明确更新检查会访问国内镜像与 GitHub Releases；安装包下载只在你主动点击后开始，并披露 HTTPS 白名单与 SHA-256 校验流程。

## 验证

- Windows 11 x64 完成应用内升级闭环：检查新版本、流式下载、SHA-256 校验、静默安装、自动重启，剪贴板历史与设置数据完整保留。
- Windows 构建 0 warning / 0 error；436/436 自动化测试通过。
- 安装包未签名；SmartScreen 可能提示未知发布者，可核对下方 SHA-256 后选择“更多信息 → 仍要运行”。
- Windows 10 21H2 LTSC/Enterprise 仍仅完成静态兼容性审计，未实机验收。

## SHA-256

```text
F11676A9361402E593C5B5E4FF3CE625C8F45617E15AA7A47A8F1A394D3FBB48  Clippery-Setup-1.2.18.exe
```

## Detached signature

Use `RELEASE-SIGNING-KEY.asc` to verify `RELEASE-MANIFEST.json.asc` before trusting the manifest.
