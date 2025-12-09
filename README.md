# 🔁 **IPHopper – Advanced Tor IP Rotation Tool**

**IPHopper** एक powerful IP rotation automation tool है, जो ethical hackers, cybersecurity learners और privacy researchers के लिए बनाया गया है।
यह tool **multiple Tor nodes**, **Privoxy proxy server**, और **auto IP rotation** का इस्तेमाल करता है ताकि आप हर X seconds में नया IP प्राप्त कर सकें।

यह खासतौर पर **Termux** और **Linux OS** (Kali, Ubuntu, Parrot OS आदि) के लिए optimized है।

---

## 🎯 **Purpose of IPHopper**

* IP blocking और rate-limiting से बचना
* Recon/testing के दौरान पहचान छुपाना
* Anonymity सीखना और Tor internals समझना
* Decentralized Tor network के साथ काम करना (VPN alternative)

---

## 🚀 **Features**

* 🔁 **Automatic IP Rotation** via Tor
* 🔥 **5 Parallel Tor Nodes** running simultaneously
* 🧱 **Privoxy Central Proxy** → route all traffic
* 🎯 **Custom Rotation Timer** (minimum 5 seconds)
* 📡 **API-based IP detection** (IPv4/IPv6 supported)
* 💻 **Works on Linux & Termux both**
* 🔒 **No root required in Termux**
* 🧹 **Auto-cleaning configs** at each run
* 🔧 Beginner-friendly + powerful config internally

---

## 📺 **Official YouTube Channel**

Tool developed and maintained by **Alok Thakur**
🔥 **Firewall Breaker** YouTube channel — Ethical hacking and Tor anonymity tutorials.

[https://www.youtube.com/@mackystech](https://www.youtube.com/@mackystech)

Make sure to support & subscribe! 🙌

---

# ⚙️ **How IPHopper Works**

1. Script **creates 5 Tor nodes**, each with separate data directories.
2. Then it **starts Privoxy** and configures it to forward traffic to all Tor nodes.
3. The script sends **SIGNAL NEWNYM** every X seconds → requesting new Tor exit IP.
4. Public IP is fetched from `https://api64.ipify.org`
5. IP auto-rotates across Tor network.

---

# 💡 Use Cases

| Use Case        | Purpose                       |
| --------------- | ----------------------------- |
| Recon           | Avoid soft rate limiting      |
| OSINT           | Reduce footprint              |
| Pentesting labs | Practice anonymity            |
| Learning Tor    | Understand multi-node routing |
| Automation      | IP hopping scripts            |

---

# 📄 **Disclaimer**

> ⚠️ This tool is for **educational & ethical** purposes only.
> ❌ Illegal use (attacks, fraud, bypassing paid services) is prohibited.
> ✔ Use only on systems you own or have permission for.
> ⚠ Developer is **NOT responsible** for misuse.
> ⚠ Tor does not guarantee 100% anonymity.

---

# 🧑‍💻 **Author**

* 👨‍💻 Alok Thakur
* 🔗 GitHub: [https://github.com/pankajkr-143](https://github.com/pankajkr-143)
* 📺 YouTube: [https://youtube.com/@mackystech](https://youtube.com/@mackystech)
* 🌍 India

---

# 📸 Preview

![Preview]<img width="632" height="331" alt="image" src="https://github.com/user-attachments/assets/9413688b-6518-4098-a7b4-5de1dba0940a" />


---

# 📦 **Termux Installation (Full Auto Setup)**

### One-line install:

```
apt update && apt upgrade -y && apt install tur-repo -y && apt install git tor privoxy netcat-openbsd curl -y && git clone https://github.com/thakur2309/IP-HOPPRR-.git && cd IP-HOPPRR- && bash setup.sh && bash iphopper.sh
```

### Step-by-step:

```
apt update && apt upgrade -y
apt install tur-repo -y
apt install git tor privoxy netcat-openbsd curl -y
git clone https://github.com/pankajkr-143/iphopper.git
cd iphopper
bash setup.sh
bash iphopper.sh
```

---

# 🐧 **Linux Installation (Kali, Ubuntu, Parrot OS, Arch)**

### 1️⃣ Update System

```
sudo apt update && sudo apt upgrade -y
```

### 2️⃣ Install Required Packages

```
sudo apt install git tor privoxy curl netcat -y
```

### 3️⃣ Clone Repository

```
git clone https://github.com/pankajkr-143/iphopper.git
cd iphopper
```

### 4️⃣ Setup Script

```
sudo bash setup.sh
```

### 5️⃣ Run the Tool

```
sudo bash iphopper.sh
```

---

# 🧪 **Linux Privoxy + Tor Verify Commands**

Check Tor:

```
ss -tulpn | grep 9050
```

Check Privoxy:

```
ss -tulpn | grep 8118
```

Test proxy:

```
curl --proxy http://127.0.0.1:8118 https://check.torproject.org/
```

If output says *“Congratulations. This browser is configured to use Tor.”*
→ Tool is working correctly.

---

# 🌐 **Browser Setup (Chrome / Firefox)**

### Use **HTTP Proxy**:

```
127.0.0.1
Port: 8118
```

✔ Also use for HTTPS
❌ Leave SOCKS empty

---

# 🛠 **Start Tool Anytime**

```
bash iphopper.sh
```

---

# 📌 Contact Me

<a href="https://youtube.com/@mackystech">
  <img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white">
</a>

<a href="https://github.com/pankajkr-143?tab=repositories">
  <img src="https://img.shields.io/badge/GitHub-000000?style=for-the-badge&logo=github&logoColor=white">
</a>

# iphopper
