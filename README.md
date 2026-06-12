<h1 align="center">own-xray</h1>

<p align="center">
  <img src="assets/waifu.webp" alt="waifu" width="100%">
</p>

<p align="center">
  <b>Automated VLESS-Reality deployment for your server. Fast setup, native host performance, and automatic network optimization.</b>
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

This Ansible playbook fully automates the installation and configuration of Xray directly onto the host system. It eliminates the hassle of manually generating Reality keys, setting up firewalls, and reading lengthy guides, running without the resource overhead of virtualization or containers.

## 🛠 Architecture

```mermaid
flowchart TD
    subgraph LocalMachine["Local Machine (Client)"]
        AnsibleClient["Ansible"]
        VPNClient["VPN Client (Hiddify/Happ/V2RayTun)"]
    end

    subgraph TargetVPS["Target VPS"]
        subgraph KernelSpace["Linux Kernel Space"]
            BBR["BBR / TCP Tuning"]
            Firewall["UFW (Only SSH & 443 open)"]
        end

        subgraph HostOS["Host OS"]
            XrayService["Xray Service (systemd)"]
            Config["Xray Config (UUID, Reality Keys)"]
        end
    end

    AnsibleClient -->|1. Deploy via SSH| XrayService
    AnsibleClient -->|2. Configure| Firewall
    AnsibleClient -->|3. Enable| BBR
    XrayService -->|Reading Config| Config
    VPNClient ==>|4. Encrypted VLESS on Port 443| XrayService
```

---

## ⚡ Optimizations & Features

> [!TIP]
> ### 🔒 VLESS + Reality (TLS 1.3 Masquerading)
> Bypasses active DPI probing by mimicking secure, standard web traffic without the need to buy a domain.

> [!NOTE]
> ### 🚀 Native Performance
> Direct installation on the host system via `systemd` (no Docker overhead) saves CPU/RAM and guarantees minimum latency.

> [!IMPORTANT]
> ### 📈 Network Tuning (BBR & TCP Buffers)
> Automatically enables BBR congestion control in the Linux kernel, tunes TCP windows, and raises the `nofile` open limits to maintain connection stability under load.

> [!WARNING]
> ### 🛡️ DPI Anti-Probing Logic (ASN Shielding)
> Blocks outgoing requests from your VPN server to domestic state resources, `.ru`/`.su` domains, and Russian IP ranges. This prevents active censorship/DPI nodes from auditing your VPN server's traffic patterns when accessing domestic sites.

<details>
<summary>📦 <b>View Additional Features (Click to expand)</b></summary>

* **State Preservation**: Automatically generates private/public Reality keys and client UUIDs on first setup, while subsequent updates preserve existing credentials.
* **Firewall Security**: Configures UFW to block all ports except SSH and the designated Xray ingress.
</details>

---

## 📖 Prerequisites

| Component | Requirement |
| :--- | :--- |
| **Local Machine** | Ansible installed. |
| **Server (VPS)** | Clean **Ubuntu** (20.04 / 22.04 / 24.04) or **Debian** server with a public IPv4. |

---

## 🚀 Quick Start (2 Steps)

### Step 1. Set Up SSH Key Access
Ansible requires passwordless SSH access to the server. Copy your public SSH key:

```bash
ssh-copy-id root@YOUR_SERVER_IP
```
> [!TIP]
> If your server uses a non-standard SSH port (e.g., `2222`), use: `ssh-copy-id -p 2222 root@YOUR_SERVER_IP`.

### Step 2. Deploy
Run the playbook from your terminal:

```bash
ansible-playbook -i "YOUR_SERVER_IP," install.yaml
```
> [!IMPORTANT]
> **Do not forget the comma** at the end of the IP address (e.g., `"1.2.3.4,"`). This comma tells Ansible that the argument is a list of hosts directly, bypassing the need for an inventory file.

Once done, copy the generated `vless://` connection URI displayed in the terminal.

---

## ⚙️ Customization (Optional)

You can customize the installation using extra variables passed via the `-e` flag.

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `xray_network_type` | `xhttp` | Network transport. `xhttp` (stealthy HTTP/2) or `tcp` (classic TCP + XTLS-Vision). |
| `reality_server_name` | `dl.google.com` | Masquerade domain (SNI). Must support TLS 1.3. |
| `ansible_port` | `22` | Custom SSH port on the target server. |
| `xray_port` | `443` | Port where the Xray daemon will listen. |

### Example run:
```bash
ansible-playbook -i "YOUR_SERVER_IP," install.yaml \
  -e "xray_network_type=tcp" \
  -e "reality_server_name=microsoft.com" \
  -e "reality_dest=microsoft.com:443"
```

> [!WARNING]
> **Reality Masquerade Security Tip**: To bypass advanced ASN-based DPI blocking, it is highly recommended to mask your traffic using a domain hosted on the same provider (or ASN) as your VPS. For instance, if your VPS is hosted on Hetzner, choose a domain hosted on Hetzner. Otherwise, DPI firewalls can easily detect the SNI vs destination IP mismatch.

---

## 📱 Recommended Clients

Import the generated `vless://` link into any of these modern clients:

| Client | Supported Platforms | Notes |
| :--- | :--- | :--- |
| **[Hiddify](https://github.com/hiddify/hiddify-next)** | Android, iOS, Windows, macOS, Linux | Polish, clean, and user-friendly all-in-one client. |
| **[V2RayTun](https://github.com/ZiGZaG-2012/V2RayTun)** | Android, iOS | Lightweight, fast, and stable. |
| **[Happ](https://apps.apple.com/app/id1659618069)** | iOS, macOS | Excellent native client for Apple systems. |
| **[sing-box](https://sing-box.sagernet.org/)** / **[Nekobox](https://github.com/MatsuriDayo/nekoray)** | All platforms | Powerful options for advanced parameter tuning. |

