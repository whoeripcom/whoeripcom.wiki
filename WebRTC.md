# What Is WebRTC?

**WebRTC (Web Real-Time Communication)** is a browser technology that allows direct, peer-to-peer communication between devices — without the need for external servers or plugins.

It enables features like:

- 📹 Video and voice calls (e.g. Google Meet, Discord)
- 📁 File sharing
- 🧠 Low-latency messaging

WebRTC is built into most modern browsers, including Chrome, Firefox, Safari, and Edge.

---

## Why Is WebRTC a Privacy Concern?

Even when you're connected to a VPN or proxy, **WebRTC can leak your real IP address** via STUN requests — bypassing the proxy tunnel entirely.

This is called a **WebRTC Leak**, and it exposes:

- Your **local IP address** (e.g., 192.168.1.2)
- Your **public IP address**, even behind a VPN

This makes WebRTC a major privacy risk for users trying to stay anonymous online.

---

## How to Detect a WebRTC Leak

You can test your browser with tools like:

🔗 **[WhoerIP.com](https://whoerip.com/)** — we detect WebRTC leaks, browser fingerprints, DNS leaks, and VPN usage.

📘 Read the full guide:  
👉 [WebRTC Leak Test — How to Prevent Your IP from Being Exposed](https://whoerip.com/blog/webrtc-leak-test-how-to-prevent-your-ip-from-being-exposed/)

---

## How to Disable WebRTC

### In Firefox:
1. Go to `about:config`  
2. Search for `media.peerconnection.enabled`  
3. Set it to `false`

### In Brave and other Chromium-based browsers:
- Go to browser settings  
- Find “WebRTC IP Handling Policy” under Privacy/Security (or use flags)  
- Choose `Disable non-proxied UDP`

---

## Learn More

WebRTC is just one of many ways websites can track you.  
Visit **[WhoerIP.com](https://whoerip.com/)** to check what your browser reveals and how to protect your privacy.
