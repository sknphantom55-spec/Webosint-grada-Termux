# 🛡️ GRADA CYBER - WEB OSINT & AUTO EXPLOIT (TERMUX)

[![Status](https://img.shields.io/badge/Status-78%25%20Development-yellow)]()
[![Platform](https://img.shields.io/badge/Platform-Termux%20%7C%20Ubuntu-black)]()
[![Version](https://img.shields.io/badge/Version-1.4-blue)]()
[![Author](https://img.shields.io/badge/Author-ZEKAI-red)]()
[![Org](https://img.shields.io/badge/Org-GRADA%20SIBER%20NUSANTARA-purple)]()

> ⚠️ **WARNING:** Tool ini masih dalam tahap pengembangan (**78%**).  
> Beberapa hasil mungkin belum valid / belum terverifikasi penuh.  
> Semua temuan yang tidak lolos validasi otomatis dipisahkan ke file `unverified.txt` agar tidak tercampur dengan hasil nyata.

---

## 📋 Deskripsi

Tool OSINT & Audit Keamanan Web otomatis berbasis **Bash + Python** untuk **Termux (Android)** dan **Ubuntu/Debian**.

Fitur utama:
- Passive OSINT (email, parameter, form, JavaScript, keyword)
- Crawl adaptif + thread-safe (thread-local session)
- Validasi ketat anti false-positive
- Deteksi file sensitif dengan signature verification
- Verifikasi admin dashboard bocor
- Verifikasi backdoor dengan exec-proof
- Verifikasi shell upload dengan token
- Verifikasi DB dump (score ≥ 5)
- Verifikasi XSS (raw reflection) & SQLi (error + boolean diff)
- Verifikasi kredensial (redirect non-login)
- WAF detection & bypass
- GitHub developer discovery
- Output live ke terminal + laporan tunggal `grada_cyber`
- File `unverified.txt` terpisah untuk temuan yang belum valid

---

## ⚠️ Status Pengembangan: 78%

| Modul | Status | Catatan |
|---|---|---|
| Passive OSINT | ✅ 95% | Stabil |
| Crawl & Extract | ✅ 95% | Thread-safe |
| Sensitive File Probe | ✅ 90% | Signature verified |
| DB Dump Verify | ✅ 85% | Score ≥ 5 |
| Admin Leak Verify | ✅ 85% | Multi-marker |
| Backdoor Verify | ✅ 80% | Exec-proof token |
| Shell Upload Verify | ⚠️ 70% | Tergantung target |
| XSS Verify | ⚠️ 75% | Raw reflection only |
| SQLi Verify | ⚠️ 75% | Error + bool diff |
| NoSQL/LDAP/RCE/SSRF/XXE | ⚠️ 65% | Payload terbatas |
| WAF Bypass | ⚠️ 70% | Header-based |
| Bruteforce Credentials | ⚠️ 70% | Default wordlist |
| GitHub Discovery | ✅ 85% | API + metadata |
| Report (`grada_cyber`) | ✅ 90% | Lengkap + unverified |

> Temuan yang masuk `verified_data.txt` / `grada_cyber` sudah lolos validator.  
> Temuan yang gagal validator masuk `unverified.txt` — **jangan dianggap valid**.

---

## 📦 Instalasi (Termux)

```bash
pkg update && pkg upgrade -y
pkg install -y bash curl python git openssl jq
git clone https://github.com/sknphantom55-spec/Webosint-grada.git
cd Webosint-grada
chmod +x webosint-termux.sh
bash webosint-termux.sh
