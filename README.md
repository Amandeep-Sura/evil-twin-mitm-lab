# 📡 Evil Twin AP & DNS Spoofing Lab (MITM)

![Kali Linux](https://img.shields.io/badge/Kali_Linux-2025-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![hostapd](https://img.shields.io/badge/AP-hostapd-red?style=flat-square)
![dnsmasq](https://img.shields.io/badge/DHCP%2FDNS-dnsmasq-2C3E50?style=flat-square)
![Apache2](https://img.shields.io/badge/Web_Server-Apache2-D22128?style=flat-square&logo=apache&logoColor=white)

A controlled **Man-in-the-Middle (MITM)** wireless security lab demonstrating how an attacker can stand up a rogue open access point (**Evil Twin**), assign DHCP leases, spoof DNS records, and redirect connected test clients to a cloned login portal.

> *Educational simulation conducted strictly in an isolated local VirtualBox lab using owned test devices. No real users or unauthorized networks were targeted.*

## 🧰 Lab Equipment & Stack
- **OS:** Kali Linux 2025 (VirtualBox)
- **Wireless Adapter:** TP-Link AC600 (`RTL8821AU` chipset, monitor mode enabled)
- **Test Clients:** Windows laptop & iPhone
- **Tooling:** `airmon-ng`, `iw`, `hostapd`, `dnsmasq`, `apache2`, `iptables`, `curl`

## ⚔️ Attack Chain Walkthrough

| Step | Phase | Key Commands / Tools | Outcome |
| :--- | :--- | :--- | :--- |
| **1** | **Monitor Mode** | `airmon-ng check kill` / `airmon-ng start wlan0` | Terminated conflicting services & switched `wlan0` to monitor mode |
| **2** | **Network & IP Forwarding** | `ip addr add 192.168.150.1/24 dev wlan0` + `sysctl -p` | Configured attacker gateway & enabled IPv4 packet forwarding |
| **3** | **Rogue Access Point** | `hostapd hostapd.conf` | Broadcasted fake open Wi-Fi SSID (`CampusFreeWiFi`) |
| **4** | **DHCP & DNS Spoofing** | `dnsmasq -C dnsmasq.conf -d` + `/etc/hosts` | Assigned IPs (`192.168.150.10–50`) & redirected `facebook.com` → `192.168.150.1` |
| **5** | **Phishing Portal** | `apache2` + `curl http://192.168.150.1` | Served cloned login page to connected test client |

> *Lab Note: Real-world HSTS/HTTPS prevents silent spoofing unless a user clicks through a certificate warning. This lab demonstrated local HTTP redirection to illustrate the mechanics of credential-harvesting portals.*

## 🛡️ How to Defend (Enterprise & User Controls)
- **802.11w (Protected Management Frames / PMF):** Prevents deauthentication/disassociation spoofing used to force clients onto Evil Twin APs.
- **WPA3-Enterprise & Certificate Validation:** Enforces mutual authentication so devices refuse rogue APs.
- **WIDS / WIPS:** Wireless intrusion detection/prevention systems to alert on and contain unauthorized BSSIDs/SSIDs.
- **HTTPS, HSTS & VPNs:** Encrypts traffic end-to-end and makes DNS spoofing ineffective even on compromised Wi-Fi.
- **Disable Auto-Connect:** Avoid open/unfamiliar public Wi-Fi networks and keep OS/browsers patched.
