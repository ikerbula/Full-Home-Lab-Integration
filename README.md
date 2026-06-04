# 🔗 Full Home Lab Integration — Active Directory + pfSense + Linux Mint

The final phase of my home lab series — all components running simultaneously in a unified virtualized network. This project brings together a Windows Server 2019 Active Directory domain, a pfSense CE firewall with VLAN segmentation, a Windows 10 domain-joined client, and a Linux Mint endpoint — simulating a real small-business network infrastructure from scratch.

---

## 📋 Overview

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain Controller | Windows Server 2019 — mydomain.com |
| Firewall/Router | pfSense CE 2.8.1-RELEASE |
| Windows Client | Windows 10 (CLIENT1) — domain joined |
| Linux Endpoint | Linux Mint 22.3 Cinnamon |
| Total VMs | 4 running simultaneously |

---

## 🌐 Full Network Architecture

```
[ Internet ]
     |
[ pfSense CE ] ──── WAN: em1 (NAT, DHCP from VirtualBox)
     |
     └── LAN: em0 (192.168.1.1)
          |
     _____|_______________________________
     |            |            |         |
  [OPT1]       [OPT2]       [OPT3]   [Linux Mint]
  VLAN 10      VLAN 20      VLAN 30   192.168.1.x
  CORP         Guest        SERVERS
  192.168.10   192.168.20   192.168.30

[ Windows Server DC ] ── 172.16.0.1 (Internal: intnet)
     |
[ CLIENT1 Win10 ] ── 172.16.0.100 (DHCP from DC)
     |
[ mydomain.com AD Domain ]
```

---

## 🖥️ VM Summary

| VM | OS | Role | IP | Network |
|---|---|---|---|---|
| DC | Windows Server 2019 | Domain Controller, DHCP, NAT Router | 172.16.0.1 | NAT + Internal (intnet) |
| CLIENT1 | Windows 10 | Domain-joined workstation | 172.16.0.100 (DHCP) | Internal (intnet) |
| Pfsensev2 | FreeBSD (pfSense CE 2.8.1) | Firewall, Router, VLAN segmentation | 192.168.1.1 (LAN) | Internal (intnet) + NAT |
| LinuxMint | Linux Mint 22.3 | Endpoint, pfSense GUI management | 192.168.1.x (DHCP) | Internal (intnet) |

---

## 🛠️ Integration Highlights

**Active Directory Side:**
- DC serves as domain controller, DHCP server, and NAT router for the 172.16.0.0/24 segment
- 1,052 users created via PowerShell script in the `_USERS` OU
- CLIENT1 (Windows 10) joined `mydomain.com` and authenticated as `mydomain\ibula`
- Verified with `whoami` command returning `mydomain\ibula`

**pfSense Side:**
- pfSense manages the 192.168.x.x segments with 3 VLANs (CORP/Guest/SERVERS)
- Linux Mint accesses the pfSense web GUI at `192.168.1.1` via Firefox
- DHCP enabled per VLAN; firewall rules configured for each OPT interface
- Connectivity verified: Linux Mint pinged across VLANs with 0% packet loss

**Cross-Lab Connectivity:**
- Both environments share the Internal Network (`intnet`) adapter in VirtualBox
- All 4 VMs ran simultaneously confirming the full lab is operational
- pfSense handles traffic for the 192.168.x.x range; DC handles 172.16.0.x range

---

## ✅ Verification Tests Performed

| Test | Result |
|---|---|
| CLIENT1 received IP via DHCP from DC | ✅ 172.16.0.100 |
| CLIENT1 pinged www.google.com through DC NAT | ✅ 4/4 packets, 0% loss |
| CLIENT1 joined mydomain.com domain | ✅ "Welcome to the mydomain.com domain" |
| CLIENT1 logged in with domain account | ✅ whoami = mydomain\ibula |
| CLIENT1 visible in AD Computers as CLIENT1 | ✅ Confirmed in ADUC |
| Linux Mint accessed pfSense GUI | ✅ http://192.168.1.1 |
| Linux Mint pinged across VLANs | ✅ 17/17 packets, 0% loss |
| Firewall rules applied per VLAN | ✅ OPT1, OPT2, OPT3 rules active |

---

## 📺 Demo

🎥 *Video walkthrough coming soon*

---

## 📚 Skills Demonstrated

- End-to-end home lab design and implementation
- Active Directory domain management and user automation
- pfSense firewall deployment and VLAN segmentation
- DHCP configuration across multiple network segments
- NAT routing and internet connectivity verification
- Windows domain join and authentication
- Linux endpoint administration and network testing
- Oracle VirtualBox multi-VM networking
- Network troubleshooting and connectivity validation

---

## 🔗 Related Projects

- [Active Directory Home Lab](https://github.com/ikerbula/active-directory-lab)
- [pfSense Firewall Lab](https://github.com/ikerbula/pfsense-firewall-lab)
