---
created: 2027/01/02 00:30
updated: 2027/01/02 01:17
---
# Ubuntu 极简搭配

繁易简难，能用默认就不折腾。

## 显卡驱动

```sh
sudo apt update
# 自动安装推荐版本驱动
sudo ubuntu-drivers install
sudo reboot
```

（查看推荐版本：`ubuntu-drivers devices`；验证：`nvidia-smi`）

## 终端与开发环境

- **zsh + oh-my-zsh**（保持默认，不装额外插件和主题）

```sh
sudo apt update && sudo apt install -y zsh git curl
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

- **mise**（统一管理多语言版本，替代 nvm / pyenv / asdf）

```sh
curl https://mise.run | sh
echo 'eval "$(~/.local/bin/mise activate zsh)"' >> ~/.zshrc
```

## 核心软件

- **Zed**：https://zed.dev
- **VS Code**：https://code.visualstudio.com
- **Syncthing**：`sudo apt install syncthing`
- **EasyTier**（非自建可用 ZeroTier）：内网穿透
- **Obsidian**：https://obsidian.md
- **Celluloid**（视频播放器）：`sudo apt install celluloid`

## 输入法

- **IBus + Rime + 雾凇拼音**：自建开箱 `.deb` 仓库 https://github.com/qiuliw/ibus-rime-ice

```sh
sudo apt install ./ibus-rime-ice_*_all.deb
```

（从 Releases 下载最新 `.deb` 安装；若未立即出现，注销重登或运行 `ibus-rime-ice-setup`）

## 字体、缩放与渲染

- **字体**：更纱黑体 `Sarasa UI SC 11`（等宽 `Fira Code 11`）
- **渲染增强**：`lucidglyph` 默认 `sudo` 安装（https://github.com/maximilionus/lucidglyph ）
- **缩放**：16寸 `2560×1600` 用 `167%` 显示缩放 + `1.05` 字体缩放（约等于 `175%`）

```sh
gsettings set org.gnome.desktop.interface text-scaling-factor 1.05
```

## 桌面扩展

先装扩展管理器，后面全部在图形界面里搜名字装：

```sh
sudo apt install gnome-shell-extension-manager
```

- **剪切板**：`Clipboard Indicator`
- **磨砂**：`Blur my Shell`
- **动态壁纸**：`Hanabi`（https://github.com/jeffshee/gnome-ext-hanabi ）
  - 在 Hanabi 设置底部 **Developer** 里打开 **Enable Graphics Offload**（大幅降 CPU/GPU 占用）
  - 壁纸站：[MoeWalls](https://moewalls.com)（4K/60fps MP4 免费直下）
  - 当前壁纸：[Window - The Last of Us](https://moewalls.com/lifestyle/window-the-last-of-us-live-wallpaper/)
