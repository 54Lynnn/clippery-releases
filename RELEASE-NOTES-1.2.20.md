# Clippery 1.2.20

## 后台下载更新

- 关闭设置页不再取消更新下载：下载任务由应用级服务管理，继续在托盘后台进行；重新打开设置即可看到实时进度。
- 下载期间托盘图标切换为动态旋转下载图标，托盘菜单显示下载百分比，并提供“取消下载更新”。
- 下载完成或失败会通过托盘气泡提示；完成后菜单显示“更新已就绪”，点击直接打开设置安装。
- 退出 Clippery 时才会终止下载并清理临时文件；安装流程不变（SHA-256 校验通过后确认静默安装并重启）。

## 验证

- Windows 构建 0 warning / 0 error；442/442 自动化测试通过。
- 实机验证：1.2.18 测试版下载线上 1.2.19，开始 8 秒后关闭设置页，`.part` 文件继续从 8.1 MB 增长到 13.2 MB，约 132 秒完成并通过 SHA-256；应用保持运行。
- 安装包未签名；SmartScreen 可能提示未知发布者，可核对下方 SHA-256 后选择“更多信息 → 仍要运行”。
- Windows 10 21H2 LTSC/Enterprise 仍仅完成静态兼容性审计，未实机验收。

## SHA-256

```text
CB7EFC46A2383BAD98DC4ABAA76848B26B0F213316D2F469251DFA4AD6B76ADC  Clippery-Setup-1.2.20.exe
```

## Detached signature

Use `RELEASE-SIGNING-KEY.asc` to verify `RELEASE-MANIFEST.json.asc` before trusting the manifest.
