<div align="center">

<img src="https://capsule-render.vercel.app/api?type=cylinder&color=gradient&customColorList=12,20,24&height=280&section=header&text=Samuel%20Pangaribuan&fontSize=54&fontColor=00E5A0&animation=fadeIn&fontAlignY=42&desc=%5B%20SysAdmin%20%5D%20%5B%20Network%20Engineer%20%5D%20%5B%20Web%20Dev%20%5D&descAlignY=66&descSize=20&descColor=ffffff" width="100%" />

<a href="https://github.com/SamuelPangaribuan16">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=22&pause=900&color=00E5A0&center=true&vCenter=true&width=720&height=50&lines=%24+ssh+root%40production-server;%24+systemctl+status+everything+%E2%9C%85;%24+docker+compose+up+-d+%F0%9F%90%B3;%24+ping+-c+4+8.8.8.8+%F0%9F%8C%90;%24+tail+-f+%2Fvar%2Flog%2Fsyslog+%F0%9F%91%80;Automate+everything.+Monitor+everything." alt="Typing SVG" />
</a>

<br/><br/>

![Visitors](https://komarev.com/ghpvc/?username=SamuelPangaribuan16&color=00e5a0&style=for-the-badge&label=VISITORS)
![Followers](https://img.shields.io/github/followers/SamuelPangaribuan16?style=for-the-badge&color=00e5a0&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/STATUS-ONLINE-00e5a0?style=for-the-badge&logo=statuspage&logoColor=white)
![Uptime](https://img.shields.io/badge/UPTIME-99.9%25-00e5a0?style=for-the-badge&logo=uptimekuma&logoColor=white)

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" height="4" />

</div>

## 🖥️ &nbsp;`$ neofetch`

<table>
<tr>
<td width="50%" valign="middle">

```text
        .-/+oossssoo+/-.
    `:+ssssssssssssssssss+:`
  -+ssssssssssssssssssyyssss+-
 /ssssssssssshdmmNNmmyNMMMMhssss/
 +ssssssssshmydMMMMMMMNddddyssssssss+
/sssssssshNMMMyhhyyyyhmNMMMNhssssssss/
.ssssssssdMMMNhsssssssssshNMMMdssssssss.
+sssshhhyNMMNyssssssssssssyNMMMysssssss+
ossyNMMMNyMMhsssssssssssssshmmmhssssssso
+sssshhhyNMMNyssssssssssssyNMMMysssssss+
 /ssssssssshNMMMyhhyyyyhdNMMMNhssssssss/
  -+sssssssssdmydMMMMMMMMddddyssssssss+-
```

</td>
<td width="50%" valign="middle">

```yaml
samuel@homelab
──────────────────────────
OS:        Linux (Ubuntu/Debian)
Role:      SysAdmin & Network Engineer
Shell:     bash + zsh
Editor:    vim / VS Code
Network:   VLAN · VPN · Firewall
Containers: Docker
Monitoring: Grafana + Prometheus
Location:  Indonesia 🇮🇩
Uptime:    always 🟢
Motto:     Never deploy on Friday
```

</td>
</tr>
</table>

<br/>

## ⚡ &nbsp;Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=linux,ubuntu,debian,bash,nginx,docker,git,githubactions,ansible,grafana,prometheus,cloudflare,python,js,html,css&perline=8&theme=dark" />

<br/><br/>

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![MikroTik](https://img.shields.io/badge/MikroTik-293239?style=for-the-badge&logo=mikrotik&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=for-the-badge&logo=wireguard&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)

</div>

### 📶 Skill Meter

```text
Linux Administration  ████████████████░░░░  80%
Networking            ███████████████░░░░░  75%
Docker / Containers   ██████████████░░░░░░  70%
Shell Scripting       █████████████░░░░░░░  65%
Web Development       ████████████░░░░░░░░  60%
Monitoring            ███████████░░░░░░░░░  55%
Kubernetes (learning) ██████░░░░░░░░░░░░░░  30%
```

> Angka di atas hanya contoh, silakan sesuaikan dengan kemampuan sebenarnya.

<br/>

## 🗺️ &nbsp;Homelab Topology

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

    style NET fill:#0f2027,stroke:#00e5a0,color:#fff
    style CF fill:#f38020,stroke:#fff,color:#fff
    style FW fill:#e95420,stroke:#fff,color:#fff
    style VPN fill:#88171a,stroke:#fff,color:#fff
    style SW fill:#203a43,stroke:#00e5a0,color:#fff
    style SRV fill:#2c5364,stroke:#00e5a0,color:#fff
    style D1 fill:#2496ed,stroke:#fff,color:#fff
    style D2 fill:#f46800,stroke:#fff,color:#fff
    style D3 fill:#4eaa25,stroke:#fff,color:#fff
    style LAN fill:#203a43,stroke:#00e5a0,color:#fff
```

<br/>

## 📊 &nbsp;GitHub Stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=SamuelPangaribuan16&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&rank_icon=github" />
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SamuelPangaribuan16&layout=donut-vertical&theme=tokyonight&hide_border=true" />

<img src="https://github-readme-streak-stats.herokuapp.com/?user=SamuelPangaribuan16&theme=tokyonight&hide_border=true" />

<img src="https://github-profile-trophy.vercel.app/?username=SamuelPangaribuan16&theme=onedark&no-frame=true&no-bg=true&row=1&column=7" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=SamuelPangaribuan16&theme=react-dark&hide_border=true&area=true&color=00e5a0&line=00e5a0&point=ffffff" width="100%" />

</div>

<br/>

## 🏗️ &nbsp;Featured Project

<div align="center">

<a href="https://github.com/SamuelPangaribuan16/inventra">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=SamuelPangaribuan16&repo=inventra&theme=tokyonight&hide_border=true" />
</a>

</div>

| | Fokus | Deskripsi |
|:-:|---|---|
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
<summary>🎯 <b>Roadmap belajar</b></summary>
<br/>

- [x] Linux server & Docker
- [x] Dasar routing, VLAN, VPN
- [ ] Sertifikasi jaringan (mis. CCNA)
- [ ] Sertifikasi Linux (mis. RHCSA / LPIC)
- [ ] Kubernetes & Infrastructure as Code
- [ ] Network automation dengan Python

</details>

<details>
<summary>🧰 <b>Cheat sheet favorit</b></summary>
<br/>

```bash
ss -tulpn                       # port yang terbuka
journalctl -u nginx -f          # log service live
mtr -rw 1.1.1.1                 # trace jalur jaringan
tcpdump -i eth0 port 53         # sniff traffic DNS
docker ps --format "table {{.Names}}\t{{.Status}}"
```

</details>

<br/>

## 💬 &nbsp;Quote of the Day

<div align="center">

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" />

</div>

<br/>

## 📫 &nbsp;Let's Connect

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SamuelPangaribuan16)
<!-- Tambahkan LinkedIn / Email / Telegram milikmu di sini -->

<br/>

```text
$ echo "It's not DNS. There's no way it's DNS. It was DNS."
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=120&section=footer" width="100%" />

</div>
