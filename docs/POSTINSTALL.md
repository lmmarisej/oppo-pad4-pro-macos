<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# 装好之后：软件、终端与远程

[English](POSTINSTALL.en.md)

本页是**建议清单，不是安装要求**。系统装好就能用，下面的内容按需挑，不装也不影响。

目标机型与实测版本：OPPO Pad 4 Pro（OPD2409）512 GB / 16 GB，macOS 27.3 + 本项目 `0.9.0`。

---

## 一、先搞清楚能装什么

| 限制 | 后果 |
| --- | --- |
| **只有 arm64** | x86_64 程序**完全不能运行**（没有 Rosetta） |
| 无 App Store、iCloud、Apple 账户 | 只能从厂商官网下载 `.dmg` / `.pkg` |
| 无系统在线更新 | 换 macOS 版本要重新安装 |
| ad-hoc 签名可用 | 未公证的小工具也能跑，但要手动放行 |

**判断一个软件能不能装，只看一件事：有没有原生 arm64 版本、能不能从官网拿到安装包。**

### 装之前先验架构

```sh
# 挂上 dmg 后
lipo -archs "/Volumes/XXX/XXX.app/Contents/MacOS/XXX"
# 输出 "arm64" 或 "x86_64 arm64" → 能跑
# 只输出 "x86_64" → 装上也打不开
```

---

## 二、安装方法

### 常规两种

```sh
# 1) dmg：挂载 → 拖进 /Applications
hdiutil attach ~/Downloads/XXX.dmg -nobrowse
cp -R "/Volumes/XXX/XXX.app" /Applications/
xattr -dr com.apple.quarantine "/Applications/XXX.app"

# 2) pkg：双击或用 installer
sudo installer -pkg ~/Downloads/XXX.pkg -target /
```

### 被 Gatekeeper 拦下

优先用「右键 → 打开」，或：

```
系统设置 → 隐私与安全性 → 「仍要打开」
```

命令行一步到位（推荐）：

```sh
xattr -dr com.apple.quarantine /Applications/XXX.app
```

### 命令行工具链

系统自带的 `xcode-select` 在这台机器上找不到 SDK（Apple 的 CLT 包和 macOS 27.3 不匹配）。实测可行的做法是直接调用 CLT 的二进制：

```sh
export PATH="/Library/Developer/CommandLineTools/usr/bin:$PATH"
which git   # → /Library/Developer/CommandLineTools/usr/bin/git
```

想装 Homebrew 就把它写进 `~/.zshrc` 的第一行 PATH。GitHub 直连不稳时用国内镜像装（见下）。

---

## 三、软件建议

> 下表全部实测装过、能跑，但**没有一个是必须的**。

### 开发

| 软件 | 说明 | 备注 |
| --- | --- | --- |
| **IntelliJ IDEA** | JetBrains 官网要选 **Apple Silicon** 版 | Ultimate 需授权；学生可申请免费包 |
| **Android Studio** | 官网 `mac_arm` 包 | 首次启动会下 3–5 GB SDK，建议先配好代理 |
| **VS Code** | arm64 原生 | 轻量，适合当编辑器 |
| **iTerm2** | 比自带终端强很多 | 终端美化的前提，见第五节 |
| **Homebrew** | 命令行包管理器 | 提供 `wget` `jq` `rg` `fd` `htop` `tmux` `nvim` `tree` `bat` 等 |

### 日常

| 软件 | arm64 | 备注 |
| --- | --- | --- |
| **微信** | ✅ 通用版 | 官网 `WeChatMac_*.dmg` |
| **QQ** | ✅ 通用版 | 官方直链是**动态签名 URL**，会 403；见下方说明 |
| **网易云音乐** | ✅ arm64 | 官方 API 返回带 `arch=arm64` 的直链 |
| **Chrome** | ✅ 通用版 | `dl.google.com/chrome/mac/universal/stable/GGRO/googlechrome.dmg` |

### 远程

| 软件 | 说明 |
| --- | --- |
| **AnyDesk** | arm64，走公网中转，不依赖同一局域网 |
| 系统自带「远程登录」（SSH） | **最可靠**，见第六节 |
| 屏幕共享 / VNC / ToDesk | **当前不可用**，原因见第六节 |

### 代理

Clash Verge Rev（arm64）可用，订阅按 Clash YAML 格式导入。装好后需要：

```
系统设置 → 网络 → 代理，或 Clash Verge 里打开「系统代理」
```

配置目录：`~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/`

### 两个曾经踩到的坑

**QQ 的官方直链会 403。** `im.qq.com` 的 `pcConfig.json` 给出的下载地址是**动态签名 URL**，直接 `curl` 一律 403（Homebrew 也是因为这个把 `qq` cask 禁用了）。可行路径：浏览器打开官网点下载，或从社区维护的官方原包镜像取（例如 GitHub 上的 QQ 版本归档仓库）。

**网易云的下载接口需要 Referer。** 直接请求会 403：

```sh
curl -L -e "https://music.163.com/" -A "Mozilla/5.0 (Macintosh)" \
  -o netease.dmg "https://d1.music.126.net/dmusic/…_arm64.dmg"
```

---

## 四、终端美化方法论

**核心思路：五个层次各管一件事，缺一层效果就不完整。**

```
终端模拟器   iTerm2          ← 负责渲染、配色画布
    ↓
外壳         zsh             ← macOS 默认就是
    ↓
框架         oh-my-zsh       ← 插件、别名、补全生态
    ↓
主题         powerlevel10k   ← 提示符长什么样
    ↓
字体         Nerd Font       ← ★ 最容易漏的一层
```

### ★ 字体是最容易漏的一层

p10k / starship 这类主题靠 **Nerd Font 的图标字形**（分支符号、文件夹图标、语言 logo）。系统自带的 Menlo / Monaco **没有这些字形**，不装字体的话提示符里全是一个个豆腐块 `□`。

很多人装完主题觉得"没效果"，就是这个原因。

### 完整步骤

```sh
# 1) 装字体（MesloLGS NF 是 p10k 官方推荐）
#    手动：下载 4 个 ttf 放进 ~/Library/Fonts/
#    或用 Homebrew：
brew install --cask font-meslo-lg-nerd-font

# 2) 装 oh-my-zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 3) 装 powerlevel10k（作为 oh-my-zsh 主题）
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ~/.oh-my-zsh/custom/themes/powerlevel10k

# 4) 装两个必备插件
git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions \
  ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting \
  ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

`~/.zshrc` 关键几行：

```sh
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"
DISABLE_AUTO_UPDATE="true"          # 没有 git 或不想联网时必须关

plugins=(git z history-substring-search macos zsh-autosuggestions zsh-syntax-highlighting)

source "$ZSH/oh-my-zsh.sh"
[[ -f ~/.p10k.zsh ]] && source ~/.p10k.zsh
```

### p10k 配置

第一次打开会进交互式向导；想跳过向导直接用预设：

```sh
cp ~/.oh-my-zsh/custom/themes/powerlevel10k/config/p10k-lean.zsh ~/.p10k.zsh
```

可选预设：`p10k-lean`（双行、精简）、`p10k-classic`（经典多段）、`p10k-rainbow`（彩色）、`p10k-pure`（极简）。

### iTerm2 换成 Nerd Font

图形界面里：`Cmd+,` → Profiles → Text → Font → 选 **MesloLGS NF**。

**也可以命令行改**（适合远程配置，不用点界面）：

```sh
python3 - <<'EOF'
import plistlib, os
p = os.path.expanduser("~/Library/Preferences/com.googlecode.iterm2.plist")
d = plistlib.load(open(p, "rb"))
for b in d.get("New Bookmarks", []):
    if "Normal Font" in b:
        b["Normal Font"] = "MesloLGSNF-Regular 14"
        b["Non Ascii Font"] = "MesloLGSNF-Regular 14"
plistlib.dump(d, open(p, "wb"))
EOF
```

> iTerm2 必须先运行过一次才会生成这个 plist；改完要**退出重开**才生效。

### 有用的别名

```sh
alias ll='ls -lah'
alias ports='lsof -iTCP -sTCP:LISTEN -P -n'
alias flushdns='sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder'
alias showhidden='defaults write com.apple.finder AppleShowAllFiles -bool true && killall Finder'
```

配合 `setopt AUTO_CD`（输目录名直接进入）、`SHARE_HISTORY`（多窗口共享历史）、`HISTSIZE=100000`。

---

## 五、远程访问

### 首选：SSH（走 Wi-Fi，不依赖 USB）

装好系统后只需在平板上打开一次：

```
系统设置 → 通用 → 共享 → 远程登录
```

之后从同一局域网的任何机器：

```sh
ssh 用户名@平板IP
# 或者用 mDNS 主机名，IP 变了也不用改
ssh 用户名@<主机名>.local
```

**免密（推荐）**：

```sh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_pad -N ''
ssh-copy-id -i ~/.ssh/id_ed25519_pad.pub 用户名@平板IP
```

`~/.ssh/config` 里加个别名：

```
Host pad
    HostName <主机名>.local
    User 用户名
    IdentityFile ~/.ssh/id_ed25519_pad
    ServerAliveInterval 30
```

### 备选：USB 网络（更快，但要插线）

本项目默认开启 CDC-NCM USB 以太网。插线时平板上会出现 `en1`，主机侧对应一个 `enx*` 接口，走 IPv6 链路本地地址：

```sh
# 主机侧：给 NCM 接口加链路本地地址
sudo ip -6 addr add fe80::1/64 dev enx… nodad

# 发现平板地址（组播探测 + 邻居表）
ping6 -c2 -I enx… ff02::1
ip -6 neigh show dev enx…

ssh 用户名@fe80::…%enx…
```

实测 USB NCM 比 Wi-Fi 快约 **5 倍**（9–10 MB/s vs 1.9 MB/s），适合传大文件。

### 为什么不能远程看屏幕

**这台机器的显示驱动没有实现 macOS 标准的屏幕捕获接口**（`CGDisplayStream` / IOSurface 抓帧）。实测结果：

```
screencapture -x        → could not create image from display
VNC 认证                → 通过
VNC 取画面              → 连接被断开
AnyDesk / ToDesk        → 同类问题
屏幕共享 5900           → 端口在听，但拿不到帧
```

**唯一能用的截图方式是项目自带的 `gop-shot`**，它直接读 DPU 帧缓冲，需要 root：

```sh
sudo gop-shot /tmp/shot.png
# 输出: source=flip size=3392x2400 format=&BGA layout=8-bit
```

HiDPI 非原生档位下它返回缩放前的完整源帧（例如 150% 档为 `4522×3200`）。

所以远程只能做**命令行操作 + 静态截图**，不能点界面。需要 GUI 远程控制的场景，当前版本做不到。

### 让平板长期可连

平板一旦睡眠，SSH 就断了。三层保障：

```sh
# 1) 系统永不睡，但屏幕可以熄（省电 + 保连接）
sudo pmset -a sleep 0 displaysleep 5 disksleep 0 \
              powernap 0 standby 0 womp 1 tcpkeepalive 1

# 2) caffeinate 守护（LaunchAgent，RunAtLoad + KeepAlive）
#    -imsu：只保系统/磁盘不睡，不阻止息屏
```

LaunchAgent 示例（`~/Library/LaunchAgents/local.keepawake.plist`）：

```xml
<key>ProgramArguments</key>
<array><string>/usr/bin/caffeinate</string><string>-imsu</string></array>
<key>RunAtLoad</key><true/>
<key>KeepAlive</key><true/>
```

> 注意 `-d` 会**阻止屏幕休眠**，长期挂机会显著增加耗电，一般不需要。

---

## 六、功耗与温度

### 三个真实耗电源头

| 源头 | 现象 |
| --- | --- |
| 屏幕不熄 | `displaysleep 0` + 120 Hz + 背光，平板最大功耗项 |
| CPU 顶满频 | 空载时 `cpu0-demand` 也可能停在最高档 |
| 快充 | 充电电流可达 8 A，机身发热明显 |

### 可调项

**CPU 频率上限**（`kern.erhai_cpu` 系列 sysctl）：

```sh
sysctl kern.erhai_cpu.cap0_khz kern.erhai_cpu.cap1_khz   # 查看上限
sudo sysctl kern.erhai_cpu.cap0_khz=2000000              # 域0（CPU 0-5）限到 2.0 GHz
sudo sysctl kern.erhai_cpu.cap1_khz=2400000              # 域1（CPU 6-7）限到 2.4 GHz
sudo sysctl kern.erhai_cpu.cap0_khz=0 kern.erhai_cpu.cap1_khz=0   # 0 = 恢复满性能
```

实测：满频 3.53 / 4.32 GHz 降到 2.0 / 2.4 GHz 后，温度从 70 °C 级降到 **50–55 °C**，日常使用感知不到变慢。

sysctl 重启失效，要持久化就写成 LaunchDaemon 调用一个 shell 脚本。

**低电量模式**：`sudo pmset -a lowpowermode 1`，会同时压低 GPU 上限。

### 关于 0.9.0 更烫

`0.9.0` 把 CPU 降频阈值从 **80 °C 提到 118 °C**（对齐 Linux 的 `step_wise`），换来八线程 +16% 性能。代价是同负载下**机身更热**——这是设计取舍，不是故障。想要凉快就限频或回退 `0.8.2`。

### 分辨率与合成开销

不同 HiDPI 档位的 GPU 画布大小差别很大，直接影响 WindowServer 占用：

| 档位 | 逻辑分辨率 | 2× 画布 | 合成开销 |
| --- | --- | --- | --- |
| 250% | 1357×960 | 2714×1920 | 低，但 DPU 每帧缩放 |
| **200%（原生）** | 1696×1200 | 3392×2400 | **1:1 零拷贝，最优** |
| 175% | 1938×1371 | 3876×2742 | 高 |
| 150% | 2261×1600 | 4522×3200 | 最高 |

实测从 250% 切到 200% 后，WindowServer 从 47–61% 降到 16–35%，`frames-dpu-scaled` 停止增长。

切换可以用系统设置，也可以命令行（`brew install displayplacer`）：

```sh
displayplacer "id:<屏幕ID> res:1696x1200 hz:120 color_depth:4 enabled:true scaling:on origin:(0,0) degree:0"
```

---

## 七、键盘盖

磁吸键盘盖使用 POGO 触点，**OPPO 与一加共用 USB 厂商 ID `0x22D9`，协议相同**，接上即用：

```
键盘   → VID 0x22D9 / PID 0x3869  → 系统原生 IOHIDEventDriver
触控板 → VID 0x05AC / PID 0x0265  → 系统按 Apple 触控板处理
```

触控板伪装成 Apple 的 VID/PID 是设计上的巧思：这样三指/四指手势、惯性滚动、轻点拖移全部走系统原生实现。

查看状态：

```sh
ioreg -rc ErhaiKeyboard | grep CoverPhase
# "waiting for unpowered attach sense" → 未接
# "HID published"                       → 已识别
```

---

## 八、项目自带工具

装在 `/opt/erhai`，`/usr/local/bin` 里有软链：

| 工具 | 用途 |
| --- | --- |
| `gop-shot` | 读帧缓冲截图（root） |
| `erhai-torch on/off` | 手电筒 |
| `boot-switch` | 多系统切换 |
| `erhai-bench` | 性能测试 |
| `erhai-camera` | 相机（前后摄，固定焦点，不支持录像） |
| `erhai-pen` | 手写笔 |

---

## 九、一句话提醒

**装软件前先 `lipo -archs` 查架构；终端美化别忘装 Nerd Font；远程只有 SSH 靠谱。**

其余按需来，不装也能正常用。
