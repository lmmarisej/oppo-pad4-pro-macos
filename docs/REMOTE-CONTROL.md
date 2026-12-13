# 连接与控制平板 macOS —— 实测手册

> 适用：OPPO Pad 4 Pro（OPD2409）已刷本项目 macOS，主机为 Linux。
> 本文所有命令均在 Ubuntu 24.04 上实测通过（2026-12-13）。

## 0. 两条通道对比

平板默认开启 **CDC-NCM USB 网络**和**内核日志**（见项目 `SECURITY.md`），不需要额外装软件。

| 通道 | 地址 | 实测速度 | 稳定性 | 适用 |
| --- | --- | --- | --- | --- |
| **USB NCM** | `fe80::…%enx…`（链路本地 IPv6） | **9–10 MB/s** | 需直连、禁扩展坞 | 传大文件、装软件 |
| **Wi-Fi** | `OPPO-Pad-4-Pro.local` / `192.168.1.x` | 1.9 MB/s | 会因休眠抖动 | 日常操作、远程 |

**结论：大文件走 NCM，日常用 Wi-Fi。**

---

## 1. 前置：在平板上开服务

macOS 里：

| 服务 | 路径 | 用途 |
| --- | --- | --- |
| **远程登录** | 系统设置 → 通用 → 共享 → 远程登录 | SSH（必需） |
| **屏幕共享** | 同上 → 屏幕共享 | VNC（可选，能看画面） |

打开后端口：

```bash
# 在平板上确认
netstat -an | grep LISTEN | grep -E '\.22 |\.5900 '
```

---

## 2. USB NCM 通道

### 2.1 平板端长什么样

```
1d6b:0104  Product: Erhai RAM installer   ← 安装器阶段
1d6b:0001 / 1209:0001  Product: piano macOS debug   ← macOS 运行阶段
cdc_acm  → /dev/ttyACM0, ttyACM1（只读内核日志）
cdc_ncm  → enx025049414e03，平板 MAC 固定为 02:50:49:41:4e:02
```

平板上对应的接口是 `en1`。

### 2.2 主机配置（一次性）

```bash
# 1) 找到 NCM 接口
ncm=$(ip -o link | awk '$0 ~ "link/ether 02:50:49:41:4e:03 " {n=$2; sub(/:$/,"",n); print n; exit}')
echo "接口: $ncm"          # 通常 enx025049414e03

# 2) 让 NetworkManager 别管它（否则地址会被清掉）
sudo nmcli device set "$ncm" managed no

# 3) 启接口 + 加链路本地地址
sudo ip link set "$ncm" up
sudo ip -6 addr add fe80::1/64 dev "$ncm" nodad
```

### 2.3 发现平板地址

平板用 **隐私扩展地址**，每次重启会变，必须动态发现：

```bash
# 向所有节点组播，触发邻居发现
ping6 -c 2 -W 2 -I "$ncm" ff02::1 >/dev/null 2>&1
sleep 2

# 从邻居表取平板地址（排除本机的 fe80::1）
ip -6 neigh show dev "$ncm" | awk '$1 ~ /^fe80:/ && $1 != "fe80::1" {print $1; exit}'
```

> 注意：macOS 不响应基于 MAC 推导的 EUI-64 地址（`fe80::250:49ff:fe41:4e02`），
> 必须靠组播 + 邻居表发现。

### 2.4 登录

```bash
A="fe80::xxxx:xxxx:xxxx:xxxx%enx025049414e03"

ssh -6 "lmmarise.j@$A"                 # 交互 shell
ssh -6 "lmmarise.j@$A" 'sw_vers'       # 执行单条命令
```

> **scp 必须加方括号**，否则会把地址里的冒号当成路径分隔符：
> ```bash
> scp -r 本地文件 "lmmarise.j@[$A]:/tmp/"      # ✅
> scp -r 本地文件 "lmmarise.j@$A:/tmp/"        # ❌ Could not resolve hostname fe80
> ```

---

## 3. Wi-Fi 通道

### 3.1 地址

```bash
avahi-resolve -n OPPO-Pad-4-Pro.local
# OPPO-Pad-4-Pro.local   192.168.1.19
```

主机名来自 `board.toml` 的 `product-name`（我们改成了 `OPPO Pad 4 Pro`）。

### 3.2 登录

```bash
ssh lmmarise.j@192.168.1.19            # 密码 2333
ssh lmmarise.j@OPPO-Pad-4-Pro.local    # 同上
```

建议在 `~/.ssh/config` 里固化：

```
Host opd
    HostName 192.168.1.19
    User lmmarise.j
    IdentityFile ~/.ssh/id_ed25519_opd
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
    ServerAliveInterval 30
```

之后 `ssh opd`、`scp 文件 opd:/tmp/` 直接可用。

---

## 4. 免密登录（推荐）

```bash
# 主机上生成密钥
ssh-keygen -t ed25519 -N '' -f ~/.ssh/id_ed25519_opd

# 推到平板
ssh-copy-id -i ~/.ssh/id_ed25519_opd.pub lmmarise.j@192.168.1.19
```

---

## 5. 传文件

### 5.1 小文件：scp

```bash
scp 文件 opd:/tmp/
scp -r 目录 opd:~/
scp opd:/tmp/文件 ./
```

### 5.2 大文件：HTTP + NCM（最快，10 MB/s）

```bash
# 主机：在 NCM 链路上开 HTTP 服务
python3 -m http.server 8898 --bind fe80::1%enx025049414e03 \
  --directory /path/to/files

# 平板：走 NCM 下载
curl -sL -o /tmp/file.dmg "http://[fe80::1%25en1]:8898/file.dmg"
```

> 平板侧 `[fe80::1%25en1]` 里的 `%25` 是 `%` 的 URL 编码，`en1` 是平板上的 NCM 接口名。
> 实测 1.6 GB 文件约 2.5 分钟。

---

## 6. 屏幕共享（VNC）

开启后平板监听 **5900**。从主机：

```bash
# 走 Wi-Fi
vncviewer 192.168.1.19::5900

# 走 NCM
vncviewer "[fe80::xxxx%enx025049414e03]::5900"
```

需要 macOS 里设置的登录密码。

> `screencapture`（命令行截图）通过 SSH 调用会失败：
> `Could not switch to audit session`——SSH 会话不在 GUI 会话上下文里，属正常限制。

---

## 7. 故障排查

### 7.1 RAM 安装器阶段等不到 `/dev/ttyACM0`

**症状**：`TimeoutError: Installer USB serial did not appear`

**原因**：平板经 USB-C 扩展坞连接。`fastboot boot` 后坞上的 USB 3.0 Hub 会掉线且不再枚举。

**解决**：平板**直连**主机。判据：

```bash
lsusb -t | grep -A2 "22d9:2769\|1d6b:0104"
# 平板应直接挂在 root hub 下，中间不能有 Hub
```

### 7.2 `avahi-resolve` 返回 `169.254.x.x`

**原因**：mDNS 解析到了 NCM 链路上的 IPv4 链路本地地址（平板 Wi-Fi 掉线时会发生）。

**解决**：过滤掉 169.254 段，改用已知 IP：

```bash
ip=$(avahi-resolve -n OPPO-Pad-4-Pro.local | awk '{print $2}')
case "$ip" in 169.254.*) ip=192.168.1.19;; esac
```

### 7.3 SSH 卡在 `banner exchange` 或 `Connection timed out`

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| ping 通但 SSH 超时 | 平板负载高（如 SDK 下载） | 重试几次，或换 NCM 通道 |
| `Connection closed by ... port 22` | 手机上 Termux 的 sshd 被冻结 | `termux-wake-lock` 后重启 sshd |
| 完全无响应 | 平板休眠 | 按电源键唤醒 |

### 7.4 NCM 地址莫名消失

NetworkManager 会清掉手工加的 IPv6 地址。先 `nmcli device set <iface> managed no`。

---

## 8. 脚本

两个脚本在 `~/opd2409/`：

### `mac.sh` —— 执行命令 / 传文件

```bash
./mac.sh 'sw_vers'                     # 执行命令
./mac.sh --put /tmp 本地文件            # 上传到平板 /tmp
./mac.sh --get 远程路径 本地目录         # 下载
./mac.sh --where                       # 显示当前用的通道
```

自动选路：NCM 优先（需 `fe80::1` 在位且能发现平板），否则回退 Wi-Fi。

### `control-macos.sh` —— 首次配置通道

```bash
sudo ./control-macos.sh --setup        # 只配主机侧 NCM 接口
sudo ./control-macos.sh --find         # 只发现平板地址
sudo ./control-macos.sh                # 直接 SSH 登录
sudo ./control-macos.sh '命令'          # 执行单条
```

---

## 9. 关键事实速查

| 项 | 值 |
| --- | --- |
| 平板 SSH 端口 | 22 |
| 平板 VNC 端口 | 5900 |
| NCM 平板 MAC | `02:50:49:41:4e:02` |
| NCM 主机侧地址 | `fe80::1/64` |
| NCM 接口名（主机） | `enx025049414e03` |
| NCM 接口名（平板） | `en1` |
| 平板用户名 | `lmmarise.j` |
| 平板主机名 | `OPPO-Pad-4-Pro.local` |
| 密码 | `2333`（首次安装默认是 `erhai`/`yzddmr6`） |
| 免密密钥 | `~/.ssh/id_ed25519_opd` |
