# starship for TerraMaster TOS

在终端使用 starship 用项目和系统信息自定义 Shell 提示符。上游开发者为 The Starship developers，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-starship/releases)

下面两条命令分别预览提示符，并在当前 Bash 会话启用 Starship。新的终端开启后可根据需要重新启用。

```sh
starship prompt
eval "$(starship init bash)"
```

## 隐私与来源

提示符可显示当前目录、Git 分支、Shell 和工具版本。使用自定义模块时，模块按当前用户权限执行配置中的命令。分享终端截图前可检查其中的项目和分支名。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://github.com/starship/starship) · [对应版本源码](https://github.com/starship/starship/tree/v1.27.0) · [上游配置手册](https://starship.rs/config/)
