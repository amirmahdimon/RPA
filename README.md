# 🔁 Reverse SSH & SOCKS5 Tunneling: macOS (VPN) to Ubuntu

**Project Name:** The Reverse Pipe Saga

**Infrastructure:** macOS (Local/VPN) ➔ Ubuntu (Bridge/Iran) ➔ Windows (Client)

## 📌 Phase 1: Network Routing (The Split)

Since OpenConnect hijacks all traffic, we must manually route the Server IP through the local Wi-Fi Gateway so the Mac can still "see" the Iran server.

### Identify Local Gateway (on Mac):

```bash
netstat -rn | grep default
# Look for the IP under "Gateway" (e.g., 192.168.1.1)

```

### Create Static Route:

```bash
sudo route -n add 185.129.119.213 <LOCAL_GATEWAY>

```

---

## 📌 Phase 2: The SOCKS5 "Pool" (macOS)

Create a proxy server on the Mac that captures the VPN's internet.

### Run Gost (Proxy Server):

```bash
# In one terminal tab:
gost -L socks5://:1080

```

### Verify on Mac:

```bash
curl -x socks5h://127.0.0.1:1080 https://ifconfig.me
# Result: Should show your VPN IP (188.92.255.221)

```

---

## 📌 Phase 3: The "Pipe" (Reverse Tunnel)

Connect the Ubuntu server's port to the Mac's proxy port. This is the core connection that bridges your local environment to the remote server.

### Execute Reverse Tunnel (from Mac):

```bash
ssh -N -R 1080:localhost:1080 root@185.129.119.213 -v

```

*Note: Added `-v` for real-time traffic monitoring and `-N` to keep the pipe focused solely on data forwarding.*

---

## 📌 Phase 4: Final Distribution (Windows Client)

Bring the proxy from the Iran server down to your Windows machine securely using a secondary local tunnel.

### Local Forwarding (from Windows CMD/PowerShell):

```powershell
ssh -L 1080:127.0.0.1:1080 root@185.129.119.213

```

### Configuration:

Set your Windows / Telegram / Browser proxy settings to:

* **Protocol:** `SOCKS5`
* **Address:** `127.0.0.1`
* **Port:** `1080`

---

## 🔒 Security & Identification

* **Hide Proxy:** Ensure `GatewayPorts no` is set in `/etc/ssh/sshd_config` on the Ubuntu server. This ensures the proxy is only accessible through an SSH tunnel.
* **Encrypted Path:** All traffic between Windows and Iran, and Iran and Mac, is fully encrypted inside the SSH layers.

---

## 🇮🇷 خلاصه سناریوی لوله‌کشی (Persian Summary)

در این سناریو، ما با استفاده از قابلیت **Reverse SSH**، اینترنت آزاد مک‌بوک (که به وی‌پی‌ان وصل است) را به سرور ایران ارسال کردیم. سپس با ایجاد یک **Local Tunnel** در ویندوز، آن پورت را به سیستم خودمان آوردیم. این یعنی ویندوز بدون اتصال مستقیم به فیلترشکن، از طریق سرور ایران به مک‌بوک متصل شده و از اینترنت آزاد آن استفاده می‌کند.

---

## 🏷️ Metadata & Hashtags

* **#Server_IP:** `185.129.119.213` ➔ این آی‌پی سرور ایران (اوبونتو) شماست.
* *چطوری به‌دست میاد؟* از پنل دیتاسنتر یا با زدن دستور `curl ifconfig.me` در ترمینال خود سرور.


* **#VPN_IP:** `188.92.255.221` ➔ این آی‌پی خروجی مک‌بوک شما بعد از وصل شدن به OpenConnect است.
* *چطوری به‌دست میاد؟* با زدن دستور `curl -x socks5h://127.0.0.1:1080 ifconfig.me` بعد از ران کردن Gost.


* **#Local_Gateway** ➔ این آی‌پی مودم یا روتر شماست (مثلاً 192.168.1.1).
* *چطوری به‌دست میاد؟* با دستور `netstat -rn | grep default` در مک قبل از اینکه تونل بزنید.


* **#Gost_SOCKS5** ➔ ابزاری که روی مک نقش تبدیل‌کننده اینترنت به پروکسی را دارد.

---

Would you like me to generate a keep-alive script or a systemd service file to make this tunnel persistent?
