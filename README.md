# 🔁 Technical Documentation: Reverse Pipe Architecture

**Project:** Routing VPN-Protected Internet from macOS to Ubuntu (Iran) & Windows Clients.

## 🏗️ 1. The Core Infrastructure (The Pipe)

The most critical part of this setup is the **Reverse SSH Tunnel**. This command, executed on your **MacBook**, opens a gateway on the Iran server and pipes it back to your local machine.

### The Master Command (Run on macOS):

```bash
ssh -N -R 1080:localhost:1080 root@185.129.119.213 -v

```

**Breakdown of the Pipe:**

* **`-N`**: Do not execute a remote command (Keep the tunnel open only).
* **`-R 1080:localhost:1080`**: **The Reverse Pipe.** It tells the Iran Server: "Listen on your port `1080`, and send every bit of data received there back to my Mac's port `1080`."
* **`-v`**: Verbose mode. This is essential for debugging the "flow" of data.
* **`root@185.129.119.213`**: The destination bridge (Iran Server).

---

## 🌊 2. The Source: SOCKS5 Stream (macOS)

Before the pipe can carry any "water" (data), you must start the proxy service on your Mac. This service grabs the internet from your **OpenConnect VPN**.

### Start the Proxy (Run on macOS):

```bash
brew install gost  # If not installed
gost -L socks5://:1080

```

*Now, port `1080` on your Mac is an exit point for your VPN.*

---

## 🚰 3. Client Access (The Consumers)

Once the pipe is active, different clients can tap into this stream.

### A. Local Access on Iran Server

To use the Mac's internet directly inside the Ubuntu server:

```bash
# Test command on the Iran Server
curl --socks5-hostname 127.0.0.1:1080 https://ifconfig.me

```

### B. Windows Client Access (Secondary Tunnel)

To bring the proxy from the Iran server to your Windows PC securely:

```powershell
# Run in Windows CMD/PowerShell
ssh -L 1080:127.0.0.1:1080 root@185.129.119.213

```

*Set your Windows App/System proxy to:* `SOCKS5 | 127.0.0.1 | 1080`

---

## ⚙️ 4. Server-Side Prerequisites (Ubuntu)

For the pipe to bind correctly, ensure the SSH daemon on the Iran server allows forwarding:

1. Edit config: `sudo nano /etc/ssh/sshd_config`
2. Set: `AllowTcpForwarding yes`
3. Set: `GatewayPorts no` (Keep it `no` for security; clients should connect via the Windows-to-Iran tunnel).
4. Restart: `sudo systemctl restart ssh`

---

## 🇮🇷 خلاصه سناریوی لوله‌کشی (Persian Summary)

در این معماری، **مک‌بوک** شما به عنوان منبع اینترنت آزاد (از طریق VPN) عمل می‌کند.
۱. ابتدا با `Gost` یک استخر SOCKS5 روی مک می‌سازیم.
۲. با دستور اصلی **`ssh -N -R 1080:localhost:1080`** یک لوله از مک به سرور ایران می‌کشیم. این دستور پورت ۱۰۸۰ سرور ایران را مستقیماً به استخر مک وصل می‌کند.
۳. در نهایت، هر کلاینتی (ویندوز یا خودِ سرور) با وصل شدن به پورت ۱۰۸۰ سرور ایران، در حقیقت از اینترنت VPN مک‌بوک استفاده می‌کند.

---

## 🏷️ Metadata & Hashtags

* `#Main_Pipe`: `ssh -N -R 1080:localhost:1080 root@185.129.119.213 -v`
* *How it's obtained:* This is the manual manual binding of the remote port to the local proxy.


* `#Remote_Bridge_IP`: `185.129.119.213`
* *Identity:* Your Ubuntu Server in Iran. Obtained via your VPS panel.


* `#SOCKS5_Engine`: `Gost`
* *Identity:* The tool that converts your Mac's VPN traffic into a pipeable format.


* `#Tunnel_Type`: **Reverse SSH Tunnel**
* *Context:* Used when the "Server" (Mac) is behind a NAT/VPN and cannot be reached directly by the "Client" (Iran Server).



---

**Would you like me to create a "Keep-Alive" script for your Mac that automatically restarts this pipe if the connection drops?**
