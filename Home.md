Welcome to the xcs-bugbounty wiki!



Welcome to the official **XCS Bug Bounty Toolkit Wiki.**
This toolkit is a one-stop automation framework for bug bounty hunters, penetration testers, and OSINT researchers.

---

## 🔹 **Overview**

`xcs-bugbounty-full.sh` combines the most-used bug bounty tools into **one unified script**.
It automates recon, subdomain enumeration, port scanning, vulnerability detection, OSINT (emails & phones), and reporting.



---

## 🛠 **Features**

* **Reconnaissance**

  * Subdomain discovery (Subfinder + Httpx)
  * Status code detection
  * Directory brute-force (Dirsearch)
  * Real IP & WHOIS lookup

* **Vulnerability Assessment**

  * Port scan, OS, service detection (Nmap)
  * Nuclei templates for CVEs, misconfig, exposures
  * Golismero vulnerability tests
  * SQLi parameter finder
  * XSS & CSRF checks

* **OSINT & Data Breach Check**

  * Email lookup (Holehe, h8mail)
  * Phone lookup (PhoneInfoga)
  * Breach dump correlation
  * Suspicious / phishing detection

* **Reporting**

  * Auto-classifies findings into High / Medium / Low / Informational
  * Generates reports in Markdown, HTML, PDF

---

## 📥 Installation

See [INSTALL.md](../blob/main/INSTALL.md) for full setup.

Quick setup:

```bash
git clone https://github.com/YOUR_USERNAME/xcs-bugbounty.git
cd xcs-bugbounty
chmod +x xcs-bugbounty-full.sh
./xcs-bugbounty-full.sh -h
```

---

## 🚀 Usage Examples

Run full recon & vuln scan:

```bash
./xcs-bugbounty-full.sh -d example.com -o out/example
```

Deep scan with all modules:

```bash
./xcs-bugbounty-full.sh --deep -d target.com -o out/target
```

Only email/phone OSINT:

```bash
./xcs-bugbounty-full.sh --osint -e user@example.com
./xcs-bugbounty-full.sh --osint -p +91XXXXXXXXXX
```

---

## 📂 Output

Example output:

```
[+] Subdomain: api.example.com [200]
[+] Open Port: 443/tcp (https)
[!] Vulnerability: CVE-2023-XXXX [High]
[+] Email user@example.com found in 2 breaches
[+] Report saved: out/example_report.pdf
```

Generated reports:

* `example_report.md`
* `example_report.html`
* `example_report.pdf`

---

## 📊 Roadmap

* Add SSRF / RCE detection
* Automatic CVE patch-date tracking
* GitHub Actions for CI/CD
* Dockerized version

---

## 📜 License

Released under the [MIT License](../blob/main/LICENSE).

---


