# Termuxforme
Termux 前期配置记录

- 更新

`pkg update && pkg upgrade -y`

- 获取存储权限

`termux-setup-storage`

- 安装

`pkg install openssh fish starship -y`

- 默认 Shell 设置

`chsh -s fish`

- 配置 Starship 至 Fish

`mkdir -p ~/.config/fish && echo 'starship init fish | source' >> ~/.config/fish/config.fish`

- 设置 NF 字体

``-fLo ~/.termux/font.ttf https://github.com/zelbloo/Termuxforme/blob/main/MapleMono-NF-CN-Regular.ttf``

- 配置 Starship 预设

`starship preset catppuccin-powerline -o ~/.config/starship.toml`

- 修改用户名，更新 format 字段

`nano ~/.config/starship.toml`

- 载入配置

`termux-reload-settings`



