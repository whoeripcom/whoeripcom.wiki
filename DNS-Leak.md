# What Is a DNS Leak?

A **DNS leak** occurs when your device uses your internet provider's DNS servers instead of the secure DNS servers provided by your VPN — even though you're connected to a VPN or proxy.

This leak exposes the websites you visit to third parties, such as your ISP, even if your IP is hidden.

---

## What Is DNS?

**DNS (Domain Name System)** is like the phone book of the internet. When you enter a domain (e.g. `example.com`), your device asks a DNS server to translate it into an IP address.

If that request goes to your ISP's DNS server instead of your VPN’s — you have a **DNS leak**.

---

## Why Is It Dangerous?

Even if your IP address is hidden by a VPN or proxy, a DNS leak can reveal:

- 🕵️‍♂️ **Websites you visit**  
- 🌍 **Time and frequency of requests**  
- 🛰️ **Your ISP and location**  
- 🛡️ **That you’re using a VPN (if DNS and IP don’t match)**

This undermines your privacy and defeats the purpose of anonymous browsing.

---

## How to Detect a DNS Leak

You can test for DNS leaks using tools like:

- 🔗 **[WhoerIP.com](https://whoerip.com/)** – detects DNS leaks, proxy/VPN usage, and browser fingerprinting

If your DNS server matches your ISP, you're leaking.

---

## How to Prevent DNS Leaks

- ✅ Use a trusted VPN that offers **DNS leak protection**
- 🔒 Choose VPNs that run their **own DNS servers**
- ⚙️ Manually set your DNS to trusted providers (e.g. Cloudflare `1.1.1.1`, Google DNS `8.8.8.8`)
- 🧪 Regularly check your DNS with online tools

---

## Related Topics

Want to improve your privacy further?

- 👉 [How to Hide Your IP Address](https://whoerip.com/blog/how-to-hide-your-ip-address/)  
- 👉 [How to Remain Anonymous on the Internet](https://whoerip.com/blog/how-to-remain-anonymous-on-the-internet/)  
- 👉 [How to Hide IP Address Without VPN](https://whoerip.com/blog/how-to-hide-ip-address-without-vpn/)

And check your full online fingerprint at  
🔗 **[WhoerIP.com](https://whoerip.com/)**
