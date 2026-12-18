<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f2027,50:203a43,100:2c5364&height=260&section=header&text=Samuel%20Pangaribuan&fontSize=52&fontColor=00E5A0&animation=twinkling&fontAlignY=40&desc=SysAdmin%20%E2%80%A2%20Network%20Engineer%20%E2%80%A2%20Web%20Dev&descAlignY=62&descSize=20&descColor=ffffff" width="100%" />

<a href="https://github.com/SamuelPangaribuan16">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&pause=900&color=00E5A0&center=true&vCenter=true&width=700&height=50&lines=%24+ssh+root%40production-server;%24+systemctl+status+everything+%E2%9C%85;%24+docker+compose+up+-d+%F0%9F%90%B3;%24+ping+-c+4+8.8.8.8+%F0%9F%8C%90;%24+tail+-f+%2Fvar%2Flog%2Fsyslog+%F0%9F%91%80;Automate+everything.+Monitor+everything." alt="Typing SVG" />
</a>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=SamuelPangaribuan16&color=00e5a0&style=for-the-badge&label=VISITORS)
![Followers](https://img.shields.io/github/followers/SamuelPangaribuan16?style=for-the-badge&color=00e5a0&logo=github&logoColor=white)
![Repos](https://img.shields.io/github/search/SamuelPangaribuan16/SamuelPangaribuan16/user?style=for-the-badge&color=00e5a0&label=GitHub)
![Status](https://img.shields.io/badge/STATUS-ONLINE-00e5a0?style=for-the-badge&logo=statuspage&logoColor=white)

</div>

<br/>

## 🖥️ &nbsp;`$ whoami`

```yaml
name:        Samuel Pangaribuan
role:        System Administrator & Network Engineer
location:    Indonesia 🇮🇩
focus:
  - Linux servers & self-hosted services
  - Networking, routing, VPN & firewall
  - Containers & automation
  - Web apps for managing infrastructure
learning:
  - Kubernetes
  - Infrastructure as Code (Ansible / Terraform)
  - Network automation
motto:       "Automate everything. Monitor everything. Never deploy on Friday."
```

<br/>

## ⚡ &nbsp;Tech Stack

<div align="center">

### 🐧 System & Servers
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)

### 🐳 Containers & DevOps
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)

### 🌐 Networking
![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=for-the-badge&logo=mikrotik&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

### 📈 Monitoring
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)

### 💻 Web Development
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

<br/>

## 🗺️ &nbsp;Homelab Topology

> Diagram contoh arsitektur yang saya kelola. Edit sesuai setup aslimu.

```mermaid
flowchart LR
    NET([🌍 Internet]) --> CF[☁️ Cloudflare<br/>DNS + Proxy]
    CF --> FW{{🔥 Router / Firewall}}
    FW --> VPN[🔐 WireGuard VPN]
    FW --> SW[🔀 Managed Switch<br/>VLAN]
    SW --> SRV[🖥️ Server<br/>Proxmox / Linux]
    SRV --> D1[🐳 Docker<br/>Apps]
    SRV --> D2[📈 Grafana<br/>Prometheus]
    SRV --> D3[🗄️ Database<br/>& Backup]
    SW --> LAN[💻 LAN Clients]
```

<br/>

## 📊 &nbsp;GitHub Stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=SamuelPangaribuan16&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&rank_icon=github" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SamuelPangaribuan16&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=SamuelPangaribuan16&theme=tokyonight&hide_border=true" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=SamuelPangaribuan16&theme=react-dark&hide_border=true&area=true&color=00e5a0&line=00e5a0&point=ffffff" width="100%" />

</div>

<br/>

## 🏗️ &nbsp;Projects

| | Project | Deskripsi |
|:-:|---|---|
| 🧾 | **[inventra](https://github.com/SamuelPangaribuan16?tab=repositories)** | Aplikasi web manajemen inventaris |
| 🏠 | **Homelab** | Layanan self-hosted dengan Docker + reverse proxy |
| 🔐 | **VPN & Network** | Tunnel site-to-site, segmentasi VLAN, aturan firewall |
| 📈 | **Monitoring** | Dashboard uptime & metrik server |

<details>
<summary>🔧 <b>Yang biasa saya kerjakan sehari-hari</b></summary>
<br/>

- Setup & hardening server Linux (SSH, firewall, fail2ban)
- Konfigurasi routing, VLAN, NAT, dan VPN
- Deploy aplikasi dengan Docker & reverse proxy
- Backup, monitoring, dan troubleshooting jaringan
- Otomasi tugas berulang dengan Bash & Python

</details>

<details>
<summary>🎯 <b>Target belajar</b></summary>
<br/>

- [ ] Sertifikasi jaringan (mis. CCNA)
- [ ] Sertifikasi Linux (mis. RHCSA / LPIC)
- [ ] Kubernetes & Infrastructure as Code
- [ ] Network automation dengan Python

</details>

<br/>

## 🧰 &nbsp;Cheat Sheet Favorit

```bash
# Cek port yang terbuka
ss -tulpn

# Lihat log service secara live
journalctl -u nginx -f

# Trace jalur jaringan
mtr -rw 1.1.1.1

# Lihat container yang berjalan
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

<br/>

## 📫 &nbsp;Contact

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SamuelPangaribuan16)
<!-- Tambahkan LinkedIn / Email / Telegram milikmu di sini -->

<br/>

*"It's not DNS. There's no way it's DNS. It was DNS."* 😅

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" />

</div>
