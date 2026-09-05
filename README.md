# dsh-shortcut

一键**静默**启动 DeepSeek Harness Web 的 Windows 桌面快捷方式包。
鲸鱼图标 + 无黑色终端窗口。

双击桌面 `DeepSeek` 快捷方式即可：后台启动 `dsh web`，并自动打开浏览器。

## 特性

- 双击桌面快捷方式即静默启动，**不弹命令行黑窗口**
- 自动打开默认浏览器到 `http://127.0.0.1:3080`（`dsh web` 自带的默认行为）
- 若已在运行则直接打开浏览器，不会重复启动
- 找不到 `dsh` / `npx` 时弹出中文提示，不会"点了没反应"
- 可爱的鲸鱼女仆图标（透明底）
- **可移植**：脚本按自身所在目录解析路径，放到任意位置都能用

## 环境要求

- Windows 10 / 11
- Node.js（`dsh` 已在 PATH；或可用 `npx` 兜底）

## 安装

1. 把本目录放到任意位置，例如 `C:\Users\<你的用户名>\dsh-shortcut`
2. 双击 `install-shortcut.cmd`
3. 桌面出现 `DeepSeek.lnk` 快捷方式，双击即可

> 系统可能会弹出 SmartScreen 提示，选择"更多信息 → 仍要运行"即可（脚本源码可见，无任何改动系统配置之外的操作）。

### 手动创建快捷方式（可选）

如果你不想用安装脚本，可手动新建快捷方式：

- 目标：`C:\Windows\System32\wscript.exe`
- 参数：`"<本目录>\Start-DSH-Web.vbs"`
- 起始位置：`<本目录>`
- 图标：`<本目录>\dsh-whale.ico`
- 窗口：普通

## 文件说明

| 文件 | 用途 |
|---|---|
| `Start-DSH-Web.vbs` | 静默启动入口（无窗口） |
| `Start-DSH-Web.ps1` | 后台启动 / 端口检测逻辑 |
| `Start-DSH-Web.cmd` | 手动 / 调试入口（可见命令行） |
| `install-shortcut.cmd` | 一键创建桌面快捷方式 |
| `install-shortcut.ps1` | 安装逻辑 |
| `dsh-whale.ico` | 快捷方式图标 |
| `tools/` | 图标生成工具（可选，仅重新生成图标时需要） |

## 重新生成图标（可选，需 Node.js）

图标已包含在仓库中，一般无需重新生成。若想调整：

```powershell
cd tools
npm i sharp
node make-icon.js
```

会读取 `tools\icon-source.png` 并输出新的 `dsh-whale.ico`（生成到本目录）。

> 图标素材源自上传的鲸鱼女仆贴纸图（`tools\icon-source.png`），请在分享/商用前确认素材权限。

## License

MIT
