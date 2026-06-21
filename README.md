<div align="center">

# 🖥️ Linux Production Server — Hetzner Cloud
### Secure Infrastructure with Docker, Nginx, SSL & Disaster Recovery

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docker.com/)
[![Nginx](https://img.shields.io/badge/Nginx_Proxy_Manager-SSL%2FHTTPS-009639?logo=nginx&logoColor=white)](https://nginxproxymanager.com/)
[![Fail2Ban](https://img.shields.io/badge/Fail2Ban-Anti--BruteForce-red)](https://www.fail2ban.org/)
[![UFW](https://img.shields.io/badge/UFW-Firewall-orange)](https://help.ubuntu.com/community/UFW)
[![Let's Encrypt](https://img.shields.io/badge/SSL-Let's%20Encrypt-003A70?logo=letsencrypt&logoColor=white)](https://letsencrypt.org/)
[![DuckDNS](https://img.shields.io/badge/DNS-DuckDNS-yellow)](https://www.duckdns.org/)
[![Hetzner](https://img.shields.io/badge/Cloud-Hetzner-D50C2D?logo=hetzner&logoColor=white)](https://www.hetzner.com/)

**[🌐 Live Portfolio](https://jesusjuarez.com) • [💳 Live App](https://jesus-tarjetas.duckdns.org) • [📁 Live Demo](https://jesus-portafolio.duckdns.org)**

</div>

---

## 📋 Table of Contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Security Hardening](#security-hardening)
- [Disaster Recovery](#disaster-recovery)
- [Live Deployments](#live-deployments)
- [How to Replicate](#how-to-replicate)
- [Author](#author)

---

## 🔍 Overview / Descripción

**EN:** Production-ready Linux server deployed on Hetzner Cloud, implementing security best practices, containerization with Docker, automated SSL certificate management, and a disaster recovery strategy with sub-2-minute recovery time.

**ES:** Servidor Linux en producción desplegado en Hetzner Cloud, implementando buenas prácticas de seguridad, contenedores con Docker, gestión automática de certificados SSL, y estrategia de recuperación ante desastres con tiempo de restauración menor a 2 minutos.

---

## 🏗️ Architecture / Arquitectura

```
┌─────────────────────────────────────────────────┐
│               INTERNET / USERS                  │
└────────────────────┬────────────────────────────┘
                     │ HTTPS (443)
                     ▼
┌─────────────────────────────────────────────────┐
│          HETZNER CLOUD SERVER (Ubuntu 24.04)    │
│                                                 │
│  ┌──────────────────────────────────────────┐   │
│  │       UFW FIREWALL                       │   │
│  │  Ports: 22 (SSH) | 80 (HTTP) | 443 (SSL)│   │
│  └────────────────┬─────────────────────────┘   │
│                   │                             │
│  ┌────────────────▼─────────────────────────┐   │
│  │    NGINX PROXY MANAGER (Docker)          │   │
│  │    SSL/HTTPS via Let's Encrypt           │   │
│  │    DNS via DuckDNS                       │   │
│  └──────┬─────────────────────────┬─────────┘   │
│         │                         │             │
│  ┌──────▼──────┐         ┌────────▼──────┐      │
│  │  App #1     │         │  App #2       │      │
│  │  (Docker    │         │  (Docker      │      │
│  │  Container) │         │  Container)   │      │
│  └─────────────┘         └───────────────┘      │
│                                                 │
│  ┌──────────────────────────────────────────┐   │
│  │  FAIL2BAN — Anti-Brute Force Protection  │   │
│  └──────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

| Component | Technology | Purpose |
|-----------|-----------|---------|
| OS | Ubuntu 24.04 LTS | Base system |
| Containers | Docker & Docker Compose | App isolation |
| Reverse Proxy | Nginx Proxy Manager | Traffic routing + SSL |
| SSL Certificates | Let's Encrypt (auto-renew) | HTTPS encryption |
| DNS | DuckDNS | Domain management |
| Firewall | UFW | Network security |
| Intrusion Prevention | Fail2Ban | Anti-brute force |
| Cloud Provider | Hetzner Cloud | Hosting |

---

## 🔒 Security Hardening

| Measure | Status | Details |
|---------|--------|---------|
| SSH Key Authentication | ✅ Active | Password login **disabled** |
| Firewall (UFW) | ✅ Active | Only ports 22, 80, 443 open |
| Anti-Brute Force | ✅ Active | Fail2Ban — ban after **3 failed attempts** |
| Auto Security Updates | ✅ Active | Unattended Upgrades enabled |
| App Isolation | ✅ Active | Each app runs in its own Docker container |
| SSL/TLS Encryption | ✅ Active | Let's Encrypt — auto-renewal |

---

## 💾 Disaster Recovery

- **Strategy:** Automated server Snapshots on Hetzner Cloud
- **Recovery Time Objective (RTO):** < 2 minutes for full infrastructure restore
- **Recovery Point Objective (RPO):** Configurable snapshot frequency
- **Method:** Restore server from snapshot → services auto-start via Docker Compose

> ⚡ Full infrastructure recovery in under 2 minutes from a catastrophic failure.

---

## 🌐 Live Deployments

All domains include active SSL (HTTPS) certificates:

| Project | URL | Status |
|---------|-----|--------|
| 💼 Personal Portfolio | [jesusjuarez.com](https://jesusjuarez.com) | 🟢 Live |
| 💳 Business Cards App | [jesus-tarjetas.duckdns.org](https://jesus-tarjetas.duckdns.org) | 🟢 Live |
| 📁 Portfolio Demo | [jesus-portafolio.duckdns.org](https://jesus-portafolio.duckdns.org) | 🟢 Live |

> 💡 **Note:** Server is kept offline when not in use (cost optimization). Boots in under 60 seconds via Hetzner Cloud Console.

---

## 🚀 How to Replicate / Cómo replicar

### 1. Install Docker
```bash
curl -fsSL https://get.docker.com | sh
```

### 2. Apply Server Hardening
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install and configure UFW
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Install Fail2Ban
sudo apt install fail2ban -y
sudo systemctl enable fail2ban

# Disable SSH password authentication
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart sshd

# Enable automatic security updates
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure --priority=low unattended-upgrades
```

### 3. Deploy Nginx Proxy Manager
```bash
# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: '3.8'
services:
  nginx-proxy-manager:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81'
      - '443:443'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt
EOF

docker compose up -d
```

### 4. Configure DuckDNS + SSL
- Create free domain at [duckdns.org](https://www.duckdns.org)
- In Nginx Proxy Manager → SSL Certificates → Add Let's Encrypt
- Use DuckDNS credentials for DNS challenge

---

## 👤 Author

**Jesus Juarez** — Linux SysAdmin & Cloud Infrastructure

[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-jesusjuarez.com-blue)](https://jesusjuarez.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin)](https://linkedin.com/in/TU-USUARIO-AQUI)
[![GitHub](https://img.shields.io/badge/GitHub-gjuarezjesus--eng-181717?logo=github)](https://github.com/gjuarezjesus-eng)

**Skills:** Linux • Docker • Nginx • SSL/TLS • UFW • Fail2Ban • Cloud Infrastructure • Disaster Recovery

---

<div align="center">
⭐ If this helped you, consider giving it a star!
</div>
