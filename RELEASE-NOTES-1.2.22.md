# Clippery 1.2.22

## 托盘直接下载更新

- 发现更新后，托盘右键新增“下载更新”，可以直接开始后台下载，不需要再打开设置并滚动到关于区。
- 下载期间隐藏“下载更新”和“更新可用”入口，显示下载进度和“取消下载更新”；失败或取消后恢复“下载更新”。
- 下载完成后仍显示“更新已就绪”，点击打开设置关于区，再点“重启并安装”完成更新。
- 保留 v1.2.20/v1.2.21 的后台下载、托盘动态图标、取消入口和升级后首次启动展示历史小窗。

## 验证

- Windows 构建 0 warning / 0 error；448/448 自动化测试通过。
- 下载仍走 HTTPS 白名单、文件大小和 SHA-256 校验；安装流程不变。
- 安装包未签名；SmartScreen 可能提示未知发布者，可核对下方 SHA-256 后选择“更多信息 → 仍要运行”。
- Windows 10 21H2 LTSC/Enterprise 仍仅完成静态兼容性审计，未实机验收。

## SHA-256

```text
751924058A3AB56B2254D82FA3B9EF37264B27BEC56575974D33851B2EC3DCF1  Clippery-Setup-1.2.22.exe
```

## Detached signature

Use `RELEASE-SIGNING-KEY.asc` to verify `RELEASE-MANIFEST.json.asc` before trusting the manifest.
