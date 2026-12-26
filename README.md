<img src="docs/assets/dsh-whale.png" align="right" width="128" alt="DeepSeek 桌面快捷方式的鲸鱼女仆图标">

# DeepSeek Harness 桌面启动器

`dsh web` 连空格才 7 个字符。为了少敲这 7 个字符，我打包了 5 个脚本，还请了位鲸鱼女仆。

以后双击桌面上的 **DeepSeek**，后台服务和浏览器就会一起启动。平时不用留着终端窗口。要是只关了网页，再双击一次就能回去。

**[下载 dsh-shortcut.zip](https://github.com/Mknecar/DeepseekHarness-/releases/download/V1.0.1/dsh-shortcut.zip)**　·　[查看发行页](https://github.com/Mknecar/DeepseekHarness-/releases/tag/V1.0.1)　·　[单独下载图标](https://github.com/Mknecar/DeepseekHarness-/releases/download/V1.0.1/dsh-whale.ico)

用过旧版？把新版解压到新文件夹，双击里面的 `install-shortcut.cmd`，桌面上的旧入口就会指向新版。

## 第一次用

适用于 Windows 10 / 11。压缩包里是快捷方式和启动脚本，使用前请先准备好 [Node.js](https://nodejs.org/)。

1. 下载上面的 `dsh-shortcut.zip`，完整解压。先把 `dsh-shortcut` 文件夹放到打算长期保留的位置。
2. 进入文件夹，双击 `install-shortcut.cmd`。创建快捷方式时会出现一个命令行窗口，请确认桌面上已有小鲸鱼图标。
3. 以后双击桌面的 **DeepSeek** 就行。日常启动时不会弹出那个黑框。

如果桌面上有其他软件使用的同名快捷方式 `DeepSeek.lnk`，先给它改个名，避免被覆盖。以后挪动了文件夹，去新位置再运行一次安装脚本。

## 双击之后，发生了什么？

| 本机情况 | 小鲸鱼怎么做 |
| --- | --- |
| 本机 TCP 端口 `3080` 已有程序监听 | 直接打开本机页面 `http://127.0.0.1:3080`，跳过启动步骤 |
| 服务还没启动，能找到 `dsh` | 在后台执行 `dsh web`，由 DSH 打开默认浏览器 |
| 找不到 `dsh`，但有 `npx` | 通过 `npx` 运行 `@deepseek-ai/dsh`，首次使用可能需要联网下载 |
| 两个命令都找不到 | 弹出中文提示，请你检查 Node.js 和命令路径 |
| 读不到本机 TCP 监听列表 | 提示检查失败并退出，避免重复启动 |

**V1.0.1 修好了端口误判。** 现在两个入口都只认 TCP 监听端口 `3080`，别的程序用着 `30801` 也不影响启动。脚本不会核对监听程序的身份。如果打开了别的页面，请先确认是谁占用了 `3080`。

关于默认地址和启动选项，可以看 [DeepSeek Harness 官方命令说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/cli/reference/README.md)。首次走 `npx` 时，脚本会自动同意获取所需包，具体行为见 [npm 的 npx 说明](https://docs.npmjs.com/cli/v11/commands/npx/)。

## 网页没打开怎么办？

先在浏览器里打开 `http://127.0.0.1:3080`。如果页面能正常使用，说明服务已经起来了。如果仍然打不开，双击解压目录里的 `Start-DSH-Web.cmd` 看启动信息。这个入口特意保留了命令行窗口，方便找出哪里卡住了。

关掉浏览器标签页后，后台服务可能还在运行。删除桌面快捷方式也只会移除入口。

<details>
<summary>想自己创建快捷方式？</summary>

把下面的「安装目录」换成实际解压路径。快捷方式名称可以自己定。

| 属性 | 填写内容 |
| --- | --- |
| 目标 | `"%WINDIR%\System32\wscript.exe" "安装目录\Start-DSH-Web.vbs"` |
| 起始位置 | `安装目录` |
| 图标 | `安装目录\dsh-whale.ico` |

</details>

<details>
<summary>压缩包里的 5 个脚本分别做什么？</summary>

| 文件 | 用途 |
| --- | --- |
| `install-shortcut.cmd` | 双击创建快捷方式的入口 |
| `install-shortcut.ps1` | 写入图标、启动目标和工作目录 |
| `Start-DSH-Web.vbs` | 桌面图标调用的静默入口 |
| `Start-DSH-Web.ps1` | 检查端口和命令，决定是否启动服务 |
| `Start-DSH-Web.cmd` | 在终端中显示启动过程，方便排查问题 |

</details>

<details>
<summary>重新生成图标</summary>

包里已经有 `dsh-whale.ico`，正常使用不需要这一步。如果想换成自己的图，先备份原图标，替换 `tools\icon-source.png`，然后在解压目录中打开 PowerShell 运行以下命令。

```powershell
cd tools
npm i sharp
node make-icon.js
```

脚本会根据源图重新生成上一级目录的 `dsh-whale.ico`。

</details>

## 许可

脚本按压缩包内的 MIT 许可证提供。鲸鱼女仆图标来自原项目使用的贴纸，另行分发或商用前请确认素材授权。
