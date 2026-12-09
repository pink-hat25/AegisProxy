# AegisProxy — Hardened Nginx Reverse Proxy & Automated SSL

Implementasi **Nginx Reverse Proxy** dengan otomasi sertifikat **TLS/SSL (Let's Encrypt via Certbot)** serta **Linux OS Hardening** (UFW, Fail2Ban, dan SSH Key-Only Authentication) untuk melindungi layanan *backend* internal yang berjalan pada *loopback interface* (`127.0.0.1`).

## Dokumentasi Lengkap (Writeup)
- 📄 **[AegisProxy Technical Writeup (PDF)](docs/aegisproxy-writeup.pdf)**

## Struktur Repositori
- `configs/aegisproxy.nginx.conf` — Konfigurasi *virtual host* Nginx Reverse Proxy (sanitized).
- `docs/aegisproxy-writeup.pdf` — Dokumentasi teknis *step-by-step* dan *troubleshooting*.
- `LICENSE` — MIT License.

---
**Author:** Bayu (Pinkhat) Afrian  
**GitHub:** [github.com/pink-hat25](https://github.com/pink-hat25)  
**License:** MIT License
