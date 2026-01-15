🔁 Reverse SSH & SOCKS5 Tunneling: macOS (VPN) to Ubuntu
Project Name: The Reverse Pipe Saga

Infrastructure: macOS (Local/VPN) ➔ Ubuntu (Bridge/Iran) ➔ Windows (Client)

📌 Phase 1: Network Routing (The Split)
Since OpenConnect hijacks all traffic, we must manually route the Server IP through the local Wi-Fi Gateway so the Mac can still "see" the Iran server.

Identify Local Gateway (on Mac):

Bash

netstat -rn | grep default
# Look for the IP under "Gateway" (e.g., 192.168.1.1)
Create Static Route:

Bash

sudo route -n add 185.129.119.213 <LOCAL_GATEWAY>
📌 Phase 2: The SOCKS5 "Pool" (macOS)
Create a proxy server on the Mac that captures the VPN's internet.

Run Gost (Proxy Server):

Bash

# In one terminal tab:
gost -L socks5://:1080
Verify on Mac:

Bash

curl -x socks5h://127.0.0.1:1080 https://ifconfig.me
# Result: Should show your VPN IP (188.92.255.221)
📌 Phase 3: The "Pipe" (Reverse Tunnel)
Connect the Ubuntu server's port to the Mac's proxy port.

Execute Reverse Tunnel (from Mac):

Bash

ssh -4 -N -v -o ServerAliveInterval=30 \
  -R 1080:127.0.0.1:1080 \
  root@185.129.119.213
📌 Phase 4: Final Distribution (Windows Client)
Bring the proxy from the Iran server down to your Windows machine securely.

Local Forwarding (from Windows CMD/PowerShell):

PowerShell

ssh -L 1080:127.0.0.1:1080 root@185.129.119.213
Configuration: Set Windows/Telegram/Browser proxy to: SOCKS5 | 127.0.0.1 | 1080

🔒 Security & Identification
Hide Proxy: Ensure GatewayPorts no is set in /etc/ssh/sshd_config on the Ubuntu server.

Encrypted Path: All traffic between Windows and Iran, and Iran and Mac, is encrypted inside SSH.

🇮🇷 خلاصه سناریوی لوله‌کشی (Persian Summary)
در این سناریو، ما با استفاده از قابلیت Reverse SSH، اینترنت آزاد مک‌بوک (که به وی‌پی‌ان وصل است) را به سرور ایران ارسال کردیم. سپس با ایجاد یک Local Tunnel در ویندوز، آن پورت را به سیستم خودمان آوردیم. این یعنی ویندوز بدون اتصال مستقیم به فیلترشکن، از طریق سرور ایران به مک‌بوک متصل شده و از اینترنت آزاد آن استفاده می‌کند.

🏷️ Metadata & Hashtags
#Server_IP: 185.129.119.213 ➔ این آی‌پی سرور ایران (اوبونتو) شماست. > چطوری به‌دست میاد؟ از پنل دیتاسنتر یا با زدن دستور curl ifconfig.me در ترمینال خود سرور.

#VPN_IP: 188.92.255.221 ➔ این آی‌پی خروجی مک‌بوک شما بعد از وصل شدن به OpenConnect است.

چطوری به‌دست میاد؟ با زدن دستور curl -x socks5h://127.0.0.1:1080 ifconfig.me بعد از ران کردن Gost.

#Local_Gateway ➔ این آی‌پی مودم یا روتر شماست (مثلاً 192.168.1.1).

چطوری به‌دست میاد؟ با دستور netstat -rn | grep default در مک قبل از اینکه تونل بزنید.

#Gost_SOCKS5 ➔ ابزاری که روی مک نقش تبدیل‌کننده اینترنت به پروکسی را دارد.

آیا می‌خوای یک فایل .sh برات درست کنم که تمام این مراحل رو به صورت خودکار روی مک اجرا کنه؟
