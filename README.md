# KeyDeck · 四键小键盘四层指令台

把 IINE 蓝牙四键小键盘（四方向 + 左右红键）变成四层可变功能键的零驱动桌面工具：不装驱动、不占桌面，悬浮窗随时告诉你现在在哪一层。

> 本仓库只发布**官方安装包与使用说明**，不包含源代码（KeyDeck 为闭源软件）。
> 官网：<https://keydeck.app.workbuddy.host/?sharecode=V2AXM7QD2C>

## 下载 v1.1.0

到 [Releases](https://github.com/pengsiyuan39-glitch/keydeck/releases/tag/v1.1.0) 下载：

| 平台 | 文件 | 大小 | SHA-256 |
| --- | --- | --- | --- |
| Windows 10 / 11（64 位） | `KeyDeck-Setup-1.1.0.exe` | 73.8 MB（77,372,638 字节） | `88e7279f39f89e11f9f3892541be4545d721423c78d389978afaa621a38aaf0d` |
| macOS 11+（Apple 芯片 + Intel 通用） | `KeyDeck-1.1.0-macOS-universal.dmg` | 80.5 MB（84,394,355 字节） | `91a295f1ec268a55707de5697c7208b123fc0aa322d488842fd4fb2fb427259e` |

- 从 v1.1.0 起支持应用内自动更新：启动后自动检查新版本，弹窗展示更新说明，一键下载、校验 SHA-256 并覆盖安装；也可在托盘菜单点「检查更新…」。
- 每个安装包都配有同名 `.sha256` 文件。校验：Windows `certutil -hashfile 文件名 SHA256`；macOS `shasum -a 256 文件名`。
- macOS 另有 `.zip` 备用包（70.9 MB）。
- **首次打开提示**：Windows 是未买代码签名的安装包，SmartScreen 可能出现「未知发布者」，点「更多信息 → 仍要运行」；macOS 未做 Apple 公证，首次打开请**右键 →「打开」**，或直接运行 DMG 里的「安装 KeyDeck.command」。

## 四层默认动作

| 方向键 | 进入的层 | 左红键 | 右红键 |
| --- | --- | --- | --- |
| ←（F9） | 默认层 | 语音（原样透传 Shift+F10） | 回车 |
| ↑（F6） | 编辑层 | 复制（Win: Ctrl+C / Mac: ⌘C） | 粘贴（Ctrl+V / ⌘V） |
| →（F7） | 撤回层 | 撤回（Ctrl+Z / ⌘Z） | 退格（Backspace / ⌫，支持长按连发） |
| ↓（F8） | 截图层 | 截图（Win: Win+Shift+S / Mac: ⌘⇧4） | 粘贴（Ctrl+V / ⌘V） |

## 怎么确认是官方原包

- 只从本仓库 Releases 或官网下载；下载后对照上表 SHA-256，或与同名 `.sha256` 文件一致，才是官方原包。
- 被改过的包 SHA-256 对不上，也**不是**官方版本，请不要使用并向我们反馈。

## 反馈与联系

- 小红书：**嗨玩数码**（小红书号 `63078661636`），用 KeyDeck 遇到问题、想加功能，或发现有人倒卖/改包，都欢迎来小红书找我。
- 官网顶部导航「联系我」直达联系方式与二维码。

## 版权与许可

闭源专有软件，详见 [LICENSE.txt](LICENSE.txt)：官方安装包可原样下载使用与转发链接；禁止反编译、修改、换皮、二次打包分发与转售。
