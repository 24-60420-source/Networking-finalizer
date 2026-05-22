# 📡 NetReview — Networking Final Exam Reviewer

A clean, no-nonsense study site covering everything you need for your CCNA fundamentals final exam. Built for students who want real understanding, not just memorization.

## 📚 Topics Covered

| # | Topic | What you'll learn |
|---|-------|------------------|
| 1 | 🔒 Remote Access Security | SSH setup, hardening, Telnet vs SSH |
| 2 | 🔀 VLAN | Creating VLANs, access ports, trunk ports |
| 3 | 🔁 Inter-VLAN Routing | Router-on-a-Stick vs Layer 3 Switch SVIs |
| 4 | ⚡ EtherChannel | LACP, PAgP, static bundling |
| 5 | 📦 DHCPv4 & DHCPv6 | IPv4 DHCP server, Stateless DHCPv6 dual stack |
| 6 | 🛡 Port Security | MAC limiting, sticky learning, violation modes |
| 7 | 🌳 STP Defense | PortFast, BPDU Guard, Root Guard |
| 8 | 📶 WiFi (Item 7) | WPA2, AES, SSID, channel config in Packet Tracer |

## 🚀 Deploy to GitHub Pages (Live Site)

### Step 1 — Create a GitHub repository

1. Go to [github.com](https://github.com) and sign in
2. Click the **+** button → **New repository**
3. Name it: `networking-reviewer`
4. Set it to **Public**
5. Click **Create repository**

### Step 2 — Push these files

```bash
# In your terminal, navigate to this folder
cd networking-reviewer

# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "Initial commit — NetReview final exam site"

# Connect to your GitHub repo (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/networking-reviewer.git

# Push
git branch -M main
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo on GitHub
2. Click **Settings** tab
3. Scroll down to **Pages** in the left sidebar
4. Under **Source**, select **Deploy from a branch**
5. Choose **main** branch → **/ (root)**
6. Click **Save**

### Step 4 — Your site is live!

After about 1–2 minutes, your site will be at:
```
https://YOUR_USERNAME.github.io/networking-reviewer
```

## 🛠 Local Preview

Just open `index.html` in any browser — no server needed.

```bash
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

## 📁 File Structure

```
networking-reviewer/
├── index.html      ← The entire site (single file)
└── README.md       ← This file
```

Everything is in one `index.html` file — no dependencies, no build step, no frameworks. Just open and study.

---

Good luck on the exam! 🎓
