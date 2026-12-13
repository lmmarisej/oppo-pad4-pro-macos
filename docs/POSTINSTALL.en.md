<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
# After installation: software, terminal and remote access

[中文](POSTINSTALL.md)

This page is a **set of suggestions, not installation requirements**. The system works as
installed; pick what you need from the lists below and skip the rest.

Target model and tested versions: OPPO Pad 4 Pro (OPD2409), 512 GB / 16 GB, macOS 27.3 with
this project's `0.9.0`.

---

## 1. What can be installed at all

| Limit | Consequence |
| --- | --- |
| **arm64 only** | x86_64 programs **do not run** (there is no Rosetta) |
| No App Store, iCloud or Apple account | `.dmg` / `.pkg` from the vendor's site only |
| No in-place macOS updates | Changing macOS version means reinstalling |
| Ad-hoc signing works | Unnotarized tools run, but need a manual approval |

**One test decides it: does the application ship a native arm64 build you can download from
the vendor?**

### Check the architecture first

```sh
lipo -archs "/Volumes/XXX/XXX.app/Contents/MacOS/XXX"
# "arm64" or "x86_64 arm64" → runs
# "x86_64" only           → installs but will not launch
```

---

## 2. Installing

### The two usual forms

```sh
# 1) dmg: mount, copy, drop the quarantine bit
hdiutil attach ~/Downloads/XXX.dmg -nobrowse
cp -R "/Volumes/XXX/XXX.app" /Applications/
xattr -dr com.apple.quarantine "/Applications/XXX.app"

# 2) pkg
sudo installer -pkg ~/Downloads/XXX.pkg -target /
```

### Gatekeeper refuses to launch it

Use right-click → Open, or System Settings → Privacy & Security → "Open Anyway", or:

```sh
xattr -dr com.apple.quarantine /Applications/XXX.app
```

### Command-line toolchain

`xcode-select` cannot find an SDK here (Apple's Command Line Tools package does not match
macOS 27.3). Calling the CLT binaries directly works:

```sh
export PATH="/Library/Developer/CommandLineTools/usr/bin:$PATH"
which git   # → /Library/Developer/CommandLineTools/usr/bin/git
```

Put that path first in `~/.zshrc` if you want Homebrew.

---

## 3. Software

> Everything below was installed and run on this device, but **none of it is required**.

### Development

| Software | Note |
| --- | --- |
| **IntelliJ IDEA** | Pick the **Apple Silicon** build on JetBrains' site; Ultimate needs a licence (free for students) |
| **Android Studio** | Take the `mac_arm` package; the first launch downloads 3–5 GB of SDK |
| **VS Code** | Native arm64 |
| **iTerm2** | Required for the terminal work in section 4 |
| **Homebrew** | Provides `wget` `jq` `rg` `fd` `htop` `tmux` `nvim` `tree` `bat` |

### Everyday

| Software | arm64 | Note |
| --- | --- | --- |
| **WeChat** | ✅ universal | Official `WeChatMac_*.dmg` |
| **QQ** | ✅ universal | The official direct link is a **time-signed URL** and returns 403 |
| **NetEase Cloud Music** | ✅ arm64 | The download API returns an `arch=arm64` link |
| **Chrome** | ✅ universal | `dl.google.com/chrome/mac/universal/stable/GGRO/googlechrome.dmg` |

### Remote access

| Software | Note |
| --- | --- |
| **AnyDesk** | arm64, relays over the internet, no shared LAN needed |
| Remote Login (SSH) | **The reliable one**, see section 5 |
| Screen Sharing / VNC / ToDesk | **Not usable**, see section 5 |

### Proxy

Clash Verge Rev (arm64) works; subscriptions in Clash YAML import directly. Remember to turn
on the system proxy afterwards.

Configuration directory:
`~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/`

### Two traps worth knowing

**QQ's official link returns 403.** The `pcConfig.json` on `im.qq.com` hands out a
**time-signed URL**; plain `curl` always gets 403 (this is also why Homebrew disabled the
`qq` cask). Use a browser to click the download button, or a community mirror of the official
package.

**The NetEase download API needs a Referer.**

```sh
curl -L -e "https://music.163.com/" -A "Mozilla/5.0 (Macintosh)" \
  -o netease.dmg "https://d1.music.126.net/dmusic/…_arm64.dmg"
```

---

## 4. Terminal beautification, as a method

**Five layers, each doing one job. Leaving one out leaves the result visibly incomplete.**

```
terminal emulator   iTerm2          ← renders the canvas
    ↓
shell               zsh             ← macOS default
    ↓
framework           oh-my-zsh       ← plugins, aliases, completion
    ↓
theme               powerlevel10k   ← what the prompt looks like
    ↓
font                Nerd Font       ← the layer people forget
```

### The font is the layer people forget

Themes like p10k and starship draw their icons from **Nerd Font glyphs** (git branches,
folders, language logos). Menlo and Monaco have none of them, so without the font the prompt
is a row of tofu boxes `□`. This is the usual reason a freshly themed shell "does not work".

### Full sequence

```sh
# 1) font (MesloLGS NF is what p10k recommends)
brew install --cask font-meslo-lg-nerd-font

# 2) oh-my-zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 3) powerlevel10k as an oh-my-zsh theme
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git \
  ~/.oh-my-zsh/custom/themes/powerlevel10k

# 4) two plugins worth having
git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions \
  ~/.oh-my-zsh/custom/plugins/zsh-autosuggestions
git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting \
  ~/.oh-my-zsh/custom/plugins/zsh-syntax-highlighting
```

The relevant `~/.zshrc` lines:

```sh
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="powerlevel10k/powerlevel10k"
DISABLE_AUTO_UPDATE="true"

plugins=(git z history-substring-search macos zsh-autosuggestions zsh-syntax-highlighting)

source "$ZSH/oh-my-zsh.sh"
[[ -f ~/.p10k.zsh ]] && source ~/.p10k.zsh
```

### p10k configuration

The first launch runs an interactive wizard. To skip it, copy a bundled preset:

```sh
cp ~/.oh-my-zsh/custom/themes/powerlevel10k/config/p10k-lean.zsh ~/.p10k.zsh
```

Presets: `p10k-lean`, `p10k-classic`, `p10k-rainbow`, `p10k-pure`.

### Point iTerm2 at the Nerd Font

`Cmd+,` → Profiles → Text → Font → **MesloLGS NF**.

Or from the command line, which is what you want when configuring remotely:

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

> iTerm2 writes that plist only after its first launch, and it must be quit and reopened for
> the change to take effect.

### Aliases worth having

```sh
alias ll='ls -lah'
alias ports='lsof -iTCP -sTCP:LISTEN -P -n'
alias flushdns='sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder'
alias showhidden='defaults write com.apple.finder AppleShowAllFiles -bool true && killall Finder'
```

Together with `setopt AUTO_CD` (type a directory name to enter it), `SHARE_HISTORY`, and
`HISTSIZE=100000`.

---

## 5. Remote access

### First choice: SSH over Wi-Fi

Enable once on the tablet: System Settings → General → Sharing → Remote Login.

From any machine on the same LAN:

```sh
ssh user@<tablet-ip>
ssh user@<hostname>.local      # survives DHCP changes
```

**Key authentication:**

```sh
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_pad -N ''
ssh-copy-id -i ~/.ssh/id_ed25519_pad.pub user@<tablet-ip>
```

```
Host pad
    HostName <hostname>.local
    User user
    IdentityFile ~/.ssh/id_ed25519_pad
    ServerAliveInterval 30
```

### Second choice: the USB network (faster, needs the cable)

The project enables CDC-NCM USB Ethernet by default. With the cable attached the tablet
exposes `en1` and the host gets an `enx*` interface; addressing is IPv6 link-local:

```sh
sudo ip -6 addr add fe80::1/64 dev enx… nodad
ping6 -c2 -I enx… ff02::1          # multicast probe
ip -6 neigh show dev enx…          # the tablet's address appears here
ssh user@fe80::…%enx…
```

Measured at roughly **5× Wi-Fi** (9–10 MB/s versus 1.9 MB/s) — the right path for large files.

### Why the screen cannot be viewed remotely

**This port's display driver does not implement macOS's standard screen-capture interface**
(`CGDisplayStream` / IOSurface framebuffer capture). Measured:

```
screencapture -x        → could not create image from display
VNC authentication      → succeeds
VNC screen update       → connection dropped
AnyDesk / ToDesk        → same failure
Screen Sharing on 5900  → listening, but never produces a frame
```

**The only working capture path is the project's own `gop-shot`**, which reads the DPU
framebuffer and needs root:

```sh
sudo gop-shot /tmp/shot.png
# source=flip size=3392x2400 format=&BGA layout=8-bit
```

Under a non-native HiDPI mode it returns the full pre-scale source frame (for example
`4522×3200` at 150%).

So remote access covers **command-line work and still screenshots**, not clicking through the
UI. GUI remote control is not possible on this version.

### Keeping the tablet reachable

A sleeping tablet drops SSH. Three layers:

```sh
# 1) never sleep the system, but let the display go dark
sudo pmset -a sleep 0 displaysleep 5 disksleep 0 \
              powernap 0 standby 0 womp 1 tcpkeepalive 1

# 2) a caffeinate LaunchAgent (RunAtLoad + KeepAlive) using -imsu
```

```xml
<key>ProgramArguments</key>
<array><string>/usr/bin/caffeinate</string><string>-imsu</string></array>
<key>RunAtLoad</key><true/>
<key>KeepAlive</key><true/>
```

> `-d` prevents **display** sleep and costs a lot of battery over hours; it is usually not
> what you want.

---

## 6. Power and heat

### The three real drains

| Source | Symptom |
| --- | --- |
| Display never off | `displaysleep 0` plus 120 Hz plus backlight — the largest single load |
| CPU pinned at maximum | `cpu0-demand` can sit at the top step while idle |
| Fast charging | Up to 8 A into the battery; the body gets noticeably warm |

### Tunables

**CPU frequency ceiling** (`kern.erhai_cpu`):

```sh
sysctl kern.erhai_cpu.cap0_khz kern.erhai_cpu.cap1_khz   # current ceilings
sudo sysctl kern.erhai_cpu.cap0_khz=2000000              # domain 0 (CPU 0-5) → 2.0 GHz
sudo sysctl kern.erhai_cpu.cap1_khz=2400000              # domain 1 (CPU 6-7) → 2.4 GHz
sudo sysctl kern.erhai_cpu.cap0_khz=0 kern.erhai_cpu.cap1_khz=0   # 0 = full speed
```

Measured: capping 3.53 / 4.32 GHz down to 2.0 / 2.4 GHz brought temperatures from the 70 °C
range to **50–55 °C**, with no perceptible slowdown in ordinary use.

sysctl does not survive a reboot; make it persistent with a LaunchDaemon that runs a small
script.

**Low power mode**: `sudo pmset -a lowpowermode 1` also lowers the GPU ceiling.

### Why 0.9.0 runs hotter

`0.9.0` moved the CPU throttle from **80 °C to 118 °C** (matching Linux `step_wise`) in
exchange for +16 % eight-thread throughput. The device therefore gets hotter at the same
load. That is a deliberate trade, not a fault: cap the frequency, or go back to `0.8.2`.

### Resolution and compositing cost

HiDPI modes differ a lot in GPU canvas size, which directly drives WindowServer load:

| Mode | Logical | 2× canvas | Cost |
| --- | --- | --- | --- |
| 250 % | 1357×960 | 2714×1920 | low, but the DPU scales every frame |
| **200 % (native)** | 1696×1200 | 3392×2400 | **1:1 zero-copy, best** |
| 175 % | 1938×1371 | 3876×2742 | high |
| 150 % | 2261×1600 | 4522×3200 | highest |

Measured: going from 250 % to 200 % dropped WindowServer from 47–61 % to 16–35 %, and
`frames-dpu-scaled` stopped increasing.

Switch it in System Settings, or from the command line with `displayplacer`:

```sh
displayplacer "id:<display-id> res:1696x1200 hz:120 color_depth:4 enabled:true scaling:on origin:(0,0) degree:0"
```

---

## 7. Keyboard cover

The magnetic cover talks over POGO contacts. **OPPO and OnePlus share USB vendor ID
`0x22D9` and the same protocol**, so it works as soon as it attaches:

```
keyboard → VID 0x22D9 / PID 0x3869 → the native IOHIDEventDriver
trackpad → VID 0x05AC / PID 0x0265 → treated as an Apple trackpad
```

Presenting the trackpad under Apple's VID/PID is deliberate: three- and four-finger gestures,
momentum scrolling and tap-to-drag then come from the system's own implementation.

```sh
ioreg -rc ErhaiKeyboard | grep CoverPhase
# "waiting for unpowered attach sense" → not attached
# "HID published"                       → recognised
```

---

## 8. Tools the project installs

Under `/opt/erhai`, symlinked into `/usr/local/bin`:

| Tool | Purpose |
| --- | --- |
| `gop-shot` | framebuffer screenshot (root) |
| `erhai-torch on/off` | flashlight |
| `boot-switch` | multi-OS switching |
| `erhai-bench` | benchmarks |
| `erhai-camera` | camera (front/rear, fixed focus, no video) |
| `erhai-pen` | stylus |

---

## 9. In one line

**Check `lipo -archs` before installing; do not skip the Nerd Font when theming; SSH is the
remote access that actually works.** Everything else is optional.
