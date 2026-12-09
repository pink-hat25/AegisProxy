# AegisProxy — Hardened Nginx Reverse Proxy & Automated SSL

![License: MIT](https://img.shields.io/badge/License-MIT-ff2e93?style=for-the-badge)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's%20Encrypt-003A70?style=for-the-badge&logo=letsencrypt&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu%20Linux-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Security Hardening](https://img.shields.io/badge/Hardening-UFW%20%2B%20Fail2Ban-16161e?style=for-the-badge&logo=linux&logoColor=ff2e93)

Implementasi **Nginx Reverse Proxy** dengan otomasi sertifikat **TLS/SSL (Let's Encrypt via Certbot)** serta **Linux OS Hardening** (UFW, Fail2Ban, dan SSH Key-Only Authentication) untuk melindungi layanan *backend* internal yang berjalan secara terisolasi pada *loopback interface* (`127.0.0.1`).

---

## Arsitektur & Alur Trafik

Seluruh trafik publik disaring melalui lapisan firewall dan dihentikan (*SSL termination*) pada Nginx sebelum diteruskan secara lokal ke *backend*:

```text
[ Client / Internet ]
         │
         ▼  HTTPS (Port 443) / HTTP Redirect (Port 80 -> 301)
┌─────────────────────────────────────────────────────────┐
│  Linux Host (Hardened: UFW + Fail2Ban + SSH Key-Only)   │
│                                                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Nginx Reverse Proxy                              │  │
│  │  • TLS Termination (Let's Encrypt Auto-Renewal)   │  │
│  │  • Server Signature Hidden (server_tokens off)    │  │
│  │  • Header Forwarding (X-Real-IP, X-Forwarded-*)   │  │
│  └─────────────────────────┬─────────────────────────┘  │
│                            │  Internal Loopback         │
│                            ▼  (127.0.0.1:8080)          │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Upstream Application Service                     │  │
│  │  • Not exposed directly to public interfaces      │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘

