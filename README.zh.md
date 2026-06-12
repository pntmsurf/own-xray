<h1 align="center">own-xray</h1>

<p align="center">
  <img src="assets/waifu.webp" alt="waifu" width="100%">
</p>

<p align="center">
  <b>在您的 VPS 上自动部署 VLESS-Reality。快速启动、宿主机原生性能，以及自动化 network 吞吐优化。</b>
</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> |
  <a href="README.ru.md">🇷🇺 Русский</a> |
  <a href="README.zh.md">🇨🇳 简体中文</a> |
  <a href="README.fa.md">🇮🇷 فارسی</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ansible-Automation-EE0000?style=for-the-badge&logo=ansible&logoColor=white" alt="Ansible">
  <img src="https://img.shields.io/badge/Xray--core-VLESS--Reality-00599C?style=for-the-badge&logo=v2ray&logoColor=white" alt="Xray-core">
  <img src="https://img.shields.io/badge/OS-Ubuntu%20%7C%20Debian-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="OS">
</p>

---

本 Ansible 剧本完全自动化了 Xray 在宿主机系统中的安装与配置。它免去了手动生成 Reality 密钥对、配置防火墙以及阅读冗长教程的麻烦，在没有虚拟化或容器化额外资源开销的情况下，直接为您的 VPS 提供优异的性能表现。

## 🛠 架构设计

```mermaid
flowchart TD
    subgraph LocalMachine["本地电脑 (客户端)"]
        AnsibleClient["Ansible"]
        VPNClient["VPN 客户端 (Hiddify/Happ/V2RayTun)"]
    end

    subgraph TargetVPS["目标 VPS"]
        subgraph KernelSpace["Linux 内核空间"]
            BBR["BBR / TCP 调优"]
            Firewall["UFW 防火墙 (仅开放 SSH & 443)"]
        end

        subgraph HostOS["宿主机系统"]
            XrayService["Xray 服务 (systemd)"]
            Config["Xray 配置 (UUID, Reality 密钥)"]
        end
    end

    AnsibleClient -->|1. 通过 SSH 部署| XrayService
    AnsibleClient -->|2. 配置防火墙| Firewall
    AnsibleClient -->|3. 开启| BBR
    XrayService -->|Reading Config| Config
    VPNClient ==>|4. 加密 VLESS 端口 443 连接| XrayService
```

---

## ⚡ 优化与特性

> [!TIP]
> ### 🔒 VLESS + Reality (TLS 1.3 混淆伪装)
> 模拟正常的 HTTPS TLS 1.3 流量，无需购买域名，即可有效规避各类深度数据包检测 (DPI) 系统的拦截。

> [!NOTE]
> ### 🚀 宿主机原生运行
> 服务通过 `systemd` 直接运行在宿主机（免去 Docker 封装），极大地节省系统 CPU/RAM 开销，并提供无损的网络吞吐和延迟表现。

> [!IMPORTANT]
> ### 📈 系统级优化 (BBR & TCP 调优)
> 自动在 Linux 内核中开启 BBR 拥塞控制算法，优化 TCP 缓存窗口，并提升 `nofile` 最大打开文件限制，从而保证弱网与高负载下的链路稳定性。

> [!WARNING]
> ### 🛡️ 节点防探针机制 (IP/ASN 规避)
> 剧本默认配置了出站限制规则，阻止 VPN 节点主动请求特定国家政府资源、`.ru`/`.su` 域名及特定 IP 网段。这能防止主动监测系统反向审计您的 VPN 节点。

<details>
<summary>📦 <b>查看更多特性 (点击展开)</b></summary>

* **状态持久化**: 首次运行自动生成私有密钥与 UUID，后续重复部署（例如执行常规系统包升级）时将自动保留已有配置。
* **安全默认防护**: 自动配置 UFW 防火墙仅放行 SSH 与 Xray 流量，其余端口默认拦截。
</details>

---

## 📖 部署准备

| 组件 | 要求 |
| :--- | :--- |
| **本地电脑** | 已安装 Ansible。 |
| **VPS 服务器** | 清洁的 **Ubuntu** (20.04 / 22.04 / 24.04) 或 **Debian** 系统，且拥有公网 IPv4 地址。 |

---

## 🚀 部署两步走

### 步骤 1. 配置 SSH 免密登录
为了让 Ansible 能自动登录服务器进行配置，请将本地公钥复制到服务器：

```bash
ssh-copy-id root@您的服务器IP
```
> [!TIP]
> 如果您的服务器使用了非标准 SSH 端口（例如 `2222`），请指定端口：`ssh-copy-id -p 2222 root@您的服务器IP`。

### 步骤 2. 运行剧本部署
从本地电脑终端执行以下命令：

```bash
ansible-playbook -i "您的服务器IP," install.yaml
```
> [!IMPORTANT]
> **注意 IP 结尾的英文逗号**（例如 `"1.2.3.4,"`）。这是必须的，它告诉 Ansible 将此参数解析为主机列表，从而跳过寻找 inventory 配置文件的步骤。

部署完成后，直接复制控制台输出的 `vless://` 连接即可。

---

## ⚙️ 自定义参数 (可选)

您可以在运行时，通过 `-e` 参数传递以下变量进行定制：

| 变量 | 默认值 | 描述 |
| :--- | :--- | :--- |
| `xray_network_type` | `xhttp` | 传输协议。`xhttp` (新一代隐蔽 HTTP/2) 或 `tcp` (经典 VLESS-TCP-Reality + XTLS-Vision)。 |
| `reality_server_name` | `dl.google.com` | 伪装域名 (SNI)。必须支持 TLS 1.3。 |
| `ansible_port` | `22` | VPS 上的 SSH 端口。 |
| `xray_port` | `443` | Xray 守护进程监听的端口。 |

### 自定义运行示例：
```bash
ansible-playbook -i "您的服务器IP," install.yaml \
  -e "xray_network_type=tcp" \
  -e "reality_server_name=microsoft.com" \
  -e "reality_dest=microsoft.com:443"
```

> [!WARNING]
> **DPI 探测防范建议**: 为防范 GFW、RKN 或 GFI 等防火墙基于 ASN 关联性的探测拦截，强烈建议将 Reality 伪装域名（SNI）更换为与您的 VPS 宿主服务商位于同一自治系统（ASN）内的常见网站。例如，若服务器租用自 Hetzner，请选择同样托管在 Hetzner 上的网站。否则，防火墙容易通过 TLS SNI 与目的 IP/ASN 之间的矛盾判定其为代理服务。

---

## 📱 推荐客户端

复制生成的 `vless://` 链接并导入以下现代客户端中：

| 客户端 | 平台支持 | 特点 |
| :--- | :--- | :--- |
| **[Hiddify](https://github.com/hiddify/hiddify-next)** | Android, iOS, Windows, macOS, Linux | 界面精美、开箱即用的全平台一体化客户端。 |
| **[V2RayTun](https://github.com/ZiGZaG-2012/V2RayTun)** | Android, iOS | 界面简洁、极速轻量。 |
| **[Happ](https://apps.apple.com/app/id1659618069)** | iOS, macOS | 专为 Apple 设备设计的高效原生客户端。 |
| **[sing-box](https://sing-box.sagernet.org/)** / **[Nekobox](https://github.com/MatsuriDayo/nekoray)** | 全平台 | 支持精细配置各项网络协议参数。 |


