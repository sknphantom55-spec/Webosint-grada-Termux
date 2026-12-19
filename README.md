# 🛡️ GRADA CYBER - WEB OSINT & AUTO EXPLOIT (TERMUX)

[![Status](https://img.shields.io/badge/Status-78%25%20Development-yellow)]()
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Ubuntu-black)]()
[![Author](https://img.shields.io/badge/Author-ZEKAI-red)]()
[![Org](https://img.shields.io/badge/Org-GRADA%20SIBER%20NUSANTARA-purple)]()

> ⚠️ **STATUS: 78% DEVELOPMENT**  
> Beberapa modul masih dalam pengembangan. Temuan yang gagal validasi otomatis dipisahkan ke `unverified.txt` agar tidak tercampur dengan hasil nyata.

---

## 📋 Deskripsi

Tool OSINT & Audit Keamanan Web otomatis berbasis **Bash + Python** untuk **Termux (Android)** dan **Ubuntu/Debian**.

**Fitur:**
- Passive OSINT (email, param, form, JS, keyword)
- Crawl adaptif + thread-safe (thread-local session)
- Validasi ketat anti false-positive
- Sensitive file probe + signature verification
- Admin dashboard leak verification
- Backdoor verification (exec-proof)
- Shell upload verification (token)
- DB dump verification (score ≥ 5)
- XSS raw-reflection & SQLi error/bool-diff verification
- Credential bruteforce verification
- WAF detection & bypass
- GitHub developer discovery
- Live output + laporan tunggal `grada_cyber`
- Pemisahan `unverified.txt`

---

## ⚠️ Status Modul (78%)

| Modul | Status | Catatan |
|---|---|---|
| Passive OSINT | ✅ 95% | Stabil |
| Crawl & Extract | ✅ 95% | Thread-safe |
| Sensitive Probe | ✅ 90% | Signature verified |
| DB Dump Verify | ✅ 85% | Score ≥ 5 |
| Admin Leak Verify | ✅ 85% | Multi-marker |
| Backdoor Verify | ✅ 80% | Exec-proof token |
| Shell Upload | ⚠️ 70% | Tergantung target |
| XSS Verify | ⚠️ 75% | Raw reflection |
| SQLi Verify | ⚠️ 75% | Error + bool diff |
| NoSQL/LDAP/RCE/SSRF/XXE | ⚠️ 65% | Payload terbatas |
| WAF Bypass | ⚠️ 70% | Header-based |
| Bruteforce | ⚠️ 70% | Default wordlist |
| GitHub Discovery | ✅ 85% | API + metadata |
| Report | ✅ 90% | Lengkap + unverified |

---

## 📦 Instalasi & Run (One-Shot Termux)

Copy-tempel seluruh blok ini:

```bash
termux-change-repo 2>/dev/null || true
sed -i 's|https://mirror.textcord.xyz/termux/termux-main|https://packages-cf.termux.dev/apt/termux-main|g' $PREFIX/etc/apt/sources.list 2>/dev/null || true
sed -i 's|https://mirror.textcord.xyz/termux/termux-x11|https://packages-cf.termux.dev/apt/termux-x11|g' $PREFIX/etc/apt/sources.list 2>/dev/null || true

pkg update -y && pkg upgrade -y
pkg install -y bash curl python git openssl jq

cd ~
rm -rf Webosint-grada Webosint-grada-Termux
git clone https://github.com/sknphantom55-spec/Webosint-grada-Termux.git
cd Webosint-grada-Termux

chmod +x *.sh
bash webosint-termux.sh
