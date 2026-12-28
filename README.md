# KeyDeck · 四键小键盘四层指令台

把 IINE 蓝牙四键小键盘（四方向 + 左右红键）变成四层可变功能键的零驱动桌面工具：不装驱动、不占桌面，悬浮窗随时告诉你现在在哪一层。

> 本仓库只发布**官方安装包与使用说明**，不包含源代码（KeyDeck 为闭源软件）。
> 官网：<https://keydeck.app.workbuddy.host/?sharecode=V2AXM7QD2C>

## 下载 v1.1.3（国内直连，无需代理）

| 平台 | 文件 | 大小 | 下载 | SHA-256 |
| --- | --- | --- | --- | --- |
| Windows 10 / 11（64 位） | `KeyDeck-Setup-1.1.3.exe` | 73.8 MB（77,382,498 字节） | [腾讯云 COS 直链](https://keydeck-d1-1581522688.cos.ap-guangzhou.myqcloud.com/KeyDeck-Setup-1.1.3.exe) | `caf802d9796b829c58a3ddbc90f5fb1f7c8b74017ec522df8245f2988bd2c0cd` |
| macOS 11+（Apple 芯片 + Intel 通用） | `KeyDeck-1.1.3-macOS-universal.dmg` | 80.6 MB（84,497,735 字节） | [腾讯云 COS 直链](https://keydeck-d1-1581522688.cos.ap-guangzhou.myqcloud.com/KeyDeck-1.1.3-macOS-universal.dmg) | `e30b25dc1d16fa79f42916230e08be2b2c37003abfe87cb3d7b5064fe1496d09` |

- **国内直连**：官网首页与 `update.json` 里的安装包地址均指向腾讯云 COS（广州）直链，不用开 VPN；海外备用下载在 [Releases](https://github.com/pengsiyuan39-glitch/keydeck/releases/tag/v1.1.3)。
- **更新检查走官网**：应用内检查更新优先读取官网 `update.json`（<https://keydeck.app.workbuddy.host/?sharecode=V2AXM7QD2C>，国内可直连），GitHub Release 只作备用源；自动更新的安装包下载地址也由该文件配置，后续切换镜像只改这一个文件。
- v1.1.3 修复：蓝牙小键盘自动休眠/重连后换层失灵、一直停在默认层（只能重启软件）的问题——现在会自动清理残留按键状态，并在主窗口/托盘新增「刷新连接」一键恢复。
- v1.1.1 修复：旧版程序文件被占用（如输入法/旧进程加载了运行库 DLL）时安装器报 Permission denied 中断的问题。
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

- 只从官网（腾讯云 COS 直链）或本仓库 Releases 下载；下载后对照上表 SHA-256，或与同名 `.sha256` 文件一致，才是官方原包。
- 被改过的包 SHA-256 对不上，也**不是**官方版本，请不要使用并向我们反馈。

## 反馈与联系

- 小红书：**嗨玩数码**（小红书号 `63078661636`），用 KeyDeck 遇到问题、想加功能，或发现有人倒卖/改包，都欢迎来小红书找我。
- 官网顶部导航「联系我」直达联系方式与二维码。

## 版权与许可

闭源专有软件，详见 [LICENSE.txt](LICENSE.txt)：官方安装包可原样下载使用与转发链接；禁止反编译、修改、换皮、二次打包分发与转售。
