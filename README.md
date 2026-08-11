<p align="center">
  <img src="src-tauri/icons/icon.png" alt="MacWin" width="88" />
</p>

<h1 align="center">MacWin</h1>

<p align="center">把 Windows 习惯装进一张通行证。</p>

<p align="center">
  <a href="https://github.com/aswansong/macwin/releases/latest"><img src="https://img.shields.io/github/v/release/aswansong/macwin?display_name=tag&sort=semver" alt="Latest release" /></a>
  <a href="https://github.com/aswansong/macwin/blob/main/LICENSE"><img src="https://img.shields.io/github/license/aswansong/macwin" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/Windows%2010%2F11%20%E2%86%92%20Apple%20Silicon-5275e7" alt="Windows to Apple Silicon" />
  <img src="https://img.shields.io/badge/本地运行-默认零上传-4aa88a" alt="Local by default" />
</p>

<p align="center">
  <a href="https://github.com/aswansong/macwin/releases/latest">下载 v1.0.1</a> ·
  <a href="https://github.com/aswansong/macwin/issues">反馈问题</a> ·
  <a href="docs/releases/README-FIRST.md">安装前须知</a>
</p>

> MacWin 只迁移习惯与环境，不搬个人文件。v1.0.1 是未签名公开版：SmartScreen 或 Gatekeeper 可能阻止安装或启动。遇到阻止请停止并阅读系统提示，不要关闭或绕过系统安全策略。

![MacWin 首页：导入一张迁移通行证](docs/assets/readme/macwin-home.png)

## 它解决什么

- 把 Windows 上熟悉的键盘、鼠标、Finder 和常用软件习惯带到新 Mac。
- 应用前先展示迁移计划；每个模块独立验证，失败不会被“总成功”掩盖。
- 自动保存一份迁移前快照，支持按模块恢复，并生成简洁报告与使用指南。

## Windows → Mac

1. **Windows**：扫描白名单项目，勾选后导出 `.habitpack`。
2. **Mac**：导入迁移包，查看具体计划。
3. **确认**：确认后才修改系统；完成后查看报告，需要时恢复。

![MacWin 迁移计划：确认前不修改系统](docs/assets/readme/macwin-plan.png)

## 当前版本能做什么

| 支持 | 边界 |
| --- | --- |
| Windows 10/11 x64 → Apple 芯片 Mac（macOS 15/26） | 不搬个人文件、项目代码或账号会话 |
| 键盘重复速度、MacBook 内置键盘 Control ↔ Command、Finder 扩展名 | 外接键盘不做全局交换；Option 与 Fn 不重映射 |
| 鼠标/触控板方向、浏览器与开发软件白名单提示 | 不迁移浏览器书签、历史、密码、Cookie 或登录状态 |
| 本地报告、指南、快照与按模块恢复 | Wi‑Fi 密码、软件自动安装、第三方工具静默配置尚未启用 |

![MacWin 执行结果：已验证与需手动完成分开显示](docs/assets/readme/macwin-result.png)

![MacWin 恢复：回到这次迁移前的快照](docs/assets/readme/macwin-restore.png)

> 上面截图来自浏览器演示，使用虚构数据；不会读取或修改你的真实系统。

## 下载与安全

前往 [GitHub Releases](https://github.com/aswansong/macwin/releases/latest) 下载：

- Windows：x64 NSIS 安装器
- Mac：Apple Silicon DMG

下载后先用同一 Release 中的 `SHA256SUMS.txt` 校验，再阅读 `README-FIRST.md`。本版没有 Windows Authenticode、Apple Developer ID 签名或公证，也没有未签名自动更新链。

## 隐私边界

MacWin 默认本地运行、无账号、无大模型、零上传。迁移包使用标准 ZIP 结构的 `.habitpack` 文件；不要把迁移包、密码、设备序列号、账号或未脱敏日志上传到 Issue。

## 开发者

```bash
npm install
npm run tauri dev
```

只看浏览器演示（虚构数据，不修改系统）：

```bash
npm run dev -- --port 4173
```

检查：

```bash
npm test
npm run build
cargo test --manifest-path src-tauri/Cargo.toml --locked
./scripts/validate-m1
```

更多产品决策与验证记录见 [`docs/`](docs/)。

## 反馈与贡献

欢迎通过 [GitHub Issues](https://github.com/aswansong/macwin/issues) 提交脱敏后的版本、错误码和复现步骤。提交 PR 前请先阅读 [AGENTS.md](AGENTS.md) 与 [SECURITY.md](SECURITY.md)。

## License

[MIT](LICENSE)

MacWin 不是 Apple Inc. 或 Microsoft Corporation 的官方产品，也不受其赞助或认可。
