# NetGuard-Audit
Lightweight open-source CLI security auditing and reconnaissance tool for developers and students.

# NetGuard-Audit 🛡️

**NetGuard-Audit** is a lightweight, open-source CLI security auditing and reconnaissance tool designed to help developers, students, and small teams quickly identify common network misconfigurations, exposed ports, and HTTP security header vulnerabilities.

## 🚀 Features
- **Fast Port & Service Scanner:** Detects open TCP ports and identifies running services.
- **HTTP Security Headers Audit:** Checks web targets for missing critical headers (CSP, HSTS, X-Frame-Options, etc.).
- **SSL/TLS Basic Inspection:** Verifies certificate validity and expiration.
- **Actionable Reports:** Generates clean terminal and JSON summaries with remediation tips.

## 🛠️ Installation
```bash
git clone [https://github.com/Rashed-391/NetGuard-Audit.git](https://github.com/Rashed-391/NetGuard-Audit.git)
cd NetGuard-Audit
pip install -r requirements.txt

python netguard.py --target example.com

2. **إنشاء ملف الكود الأساسي `netguard.py`:**
   * في صفحة المستودع الرئيسية، اضغط على **Add file** ثم **Create new file**.
   * اكتب اسم الملف: `netguard.py`
   * الصق فيه هذا الكود الأولي الفعّال، ثم اضغط **Commit changes**:

```python
import socket
import argparse
import urllib.request
from datetime import datetime

SECURITY_HEADERS = [
    "Strict-Transport-Security",
    "Content-Security-Policy",
    "X-Frame-Options",
    "X-Content-Type-Options",
    "Referrer-Policy"
]

COMMON_PORTS = {
    21: "FTP", 22: "SSH", 23: "Telnet", 25: "SMTP",
    53: "DNS", 80: "HTTP", 443: "HTTPS", 3306: "MySQL", 8080: "HTTP-Proxy"
}

def scan_ports(target):
    print(f"\n[+] Scanning common ports on {target}...")
    open_ports = []
    for port, service in COMMON_PORTS.items():
        sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        sock.settimeout(0.8)
        result = sock.connect_ex((target, port))
        if result == 0:
            print(f"  [OPEN] Port {port} ({service})")
            open_ports.append((port, service))
        sock.close()
    return open_ports

def audit_headers(url):
    if not url.startswith("http"):
        url = "http://" + url
    print(f"\n[+] Auditing HTTP security headers for {url}...")
    try:
        req = urllib.request.Request(url, headers={'User-Agent': 'NetGuard-Audit/1.0'})
        with urllib.request.urlopen(req, timeout=5) as response:
            headers = dict(response.getheaders())
            for header in SECURITY_HEADERS:
                if header in headers:
                    print(f"  [OK] {header} is present.")
                else:
                    print(f"  [MISSING] {header} is missing!")
    except Exception as e:
        print(f"  [!] Could not fetch headers: {e}")

def main():
    parser = argparse.ArgumentParser(description="NetGuard-Audit: Lightweight CLI Security Auditing Tool")
    parser.add_argument("--target", required=True, help="Target domain or IP address")
    args = parser.parse_args()

    print(f"=== NetGuard-Audit Started at {datetime.now().strftime('%Y-%m-%d %H:%M:%S')} ===")
    scan_ports(args.target)
    audit_headers(args.target)
    print("\n=== Audit Complete ===")

if __name__ == "__main__":
    main()
