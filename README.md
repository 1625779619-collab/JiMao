# JiMao#抖音玩儿墙

急猫是一只桌面猫。打字或点击鼠标时，它会跟着拍键。1.46 正式版提供 Windows、macOS 和 Linux X11 安装包。

## 下载急猫 1.46

选择你的系统即可下载。只想使用桌面猫时，选「急猫主程序」。已安装急猫，想单独添加或更新换装功能时，选「急猫换装」。如果主程序安装器已经提供换装选项，可在安装时勾选，省去第二次下载。

| 系统 | 适用电脑 | 急猫主程序 | 急猫换装（可选） |
| --- | --- | --- | --- |
| Windows | x86 或 x64，安装器最低要求 Windows 7 SP1 | [下载安装程序](https://github.com/1625779619-collab/JiMao/releases/download/v1.46/JiMao-1.46-Windows.exe) | [下载换装工具](https://github.com/1625779619-collab/JiMao/releases/download/v1.46/JiMao-Wardrobe-1.46-Windows.exe) |
| macOS | Intel 从 10.15 起，Apple 芯片从 11 起 | [下载磁盘映像](https://github.com/1625779619-collab/JiMao/releases/download/v1.46/JiMao-1.46-macOS.dmg) | [下载换装工具](https://github.com/1625779619-collab/JiMao/releases/download/v1.46/JiMao-Wardrobe-1.46-macOS.dmg) |
| Linux X11 | AMD64 或 ARM64，使用 X11 图形会话 | [下载安装程序](https://github.com/1625779619-collab/JiMao/releases/download/v1.46/JiMao-1.46-Linux-X11.run) | [下载换装工具](https://github.com/1625779619-collab/JiMao/releases/download/v1.46/JiMao-Wardrobe-1.46-Linux-X11.run) |

## 安装

- **Windows**　打开下载的主程序 EXE，按提示确认系统授权并输入分享者提供的安装口令。完成后从开始菜单打开「急猫」。
- **macOS**　打开 DMG，运行里面的「安装急猫」，输入安装口令，选择「应用程序」并完成安装。单独安装换装工具时，打开换装 DMG，将「急猫换装」拖到同一窗口的 Applications（应用程序）文件夹。
- **Linux X11**　在下载目录用当前桌面账号运行 `python3 ./JiMao-1.46-Linux-X11.run --user`，在安装窗口按提示输入口令。若使用纯终端，可在命令末尾加上 `--terminal`，在隐藏输入提示中粘贴口令。安装后从应用菜单打开「急猫」。如需单装换装工具，将命令中的文件名换成表中下载的换装文件名。运行环境需要 Python 3、OpenSSL、Qt 5 和 X11 相关运行库。Wayland 会话请先切换到 X11。

## 让 AI 帮你安装

将本项目链接交给能操作这台电脑的 AI，告诉它「帮我安装适合这台电脑的急猫。装过同版就跳过，只下载需要的文件」。

1. 检查本机系统、版本、CPU 架构和已装的急猫版本。Linux 还要确认当前图形会话。优先从已安装程序、系统安装记录或应用内版本信息判断；已有同版或更新版就结束。
2. 读取[安装包清单](install-manifest.json)，按平台和架构选择一个文件。默认选 `main`。仅在用户需要换装时考虑 `wardrobe`。找不到匹配环境时说明原因并停下。
3. 从上表直链获取选中的文件。本地已有相同 SHA-256 的文件就直接复用。不要克隆仓库、批量下载 Release 附件或下载 GitHub 自动生成的归档。
4. 比对该文件与清单里的 SHA-256，匹配后再打开安装器。请用户直接在本机输入口令或确认系统授权。安装完成后检查程序版本和启动结果。
