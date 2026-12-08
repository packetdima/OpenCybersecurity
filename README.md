# Open source cybersecurity software

The following table lists open source software, which can be installed on Linux server to create an appliance and replace vendor's proprietary hardware.
<br> :white_check_mark: `Hardware server` + `linux` + `open source software` = `appliance`

> Last reviewed: **December 2026**. Projects marked :warning: are archived or no longer maintained and are kept for reference only; a maintained successor is listed next to each one where there is one.

|cybersecurity function                                          |open source software                                                  |
|----------------------------------------------------------------|----------------------------------------------------------------------|
|`firewall`                                                      |`OPNsense` `pfSense CE` `VyOS` `IPFire` `OpenWrt` `NethSecurity` `Zentyal` `Webmin` `Cockpit` `ClearOS`:warning: |
|`WAF`                                                           |`ModSecurity` (now OWASP) `Coraza` (OWASP) `BunkerWeb` `Vulture` `NAXSI` (community fork) `IronBee`:warning: `Shadow Daemon`:warning: |
|`NGFW`                                                          |`OPNsense` `pfSense CE` `IPFire` `NethSecurity`                                      |
|`web proxy` `url filtering` `content filtering`                 |`Squid` `e2guardian` `ufdbGuard` `SquidGuard`:warning: `DansGuardian`:warning:       |
|`SSL offloader` `reverse proxy`                                 |`HAProxy` `Traefik` `nginx` `Varnish` `Apache Traffic Server` `Pound`                |
|`unified access gateway` `identity gateway` `app gateway`       |`OpenIG` (Open Identity Platform) `OWASP application gateway`                        |
|`DPI tools`  `AppID` `application visibility`                   |`nDPI` `ntop`                                                                        |
|`VPN`                                                           |`OpenVPN` `WireGuard`                                                                |
|`IDS` `IPS` `threat detection` `threat defence` `malicious activity detection` `online traffic scanning`|`Snort` `Suricata` `Zeek` `Slips`   |
|`antispam` `spam filtering` `mail gateway` `phishing prevention` `email threat prevention` |`SpamAssassin` `MailScanner` `ASSP` `Proxmox Mail Gateway` `OrangeAssassin`:warning: |
|`sandbox` `threat sandboxing`                                   |`CAPEv2` `Cuckoo`:warning: (`Firejail` = application isolation, not malware analysis) |
|`antiDDoS`                                                      |`Gatekeeper` `FastNetMon` `CrowdSec`                                         |
|`antivirus`                                                     |`ClamAV`                                                                     |

### Status notes (December 2026)

- **ModSecurity** – Trustwave ended its support on 1 July 2024 and handed the project to OWASP in January 2024. It is still developed under OWASP. **OWASP Coraza** (Go, compatible with ModSecurity rules and the OWASP CRS) is the newer engine the CRS team is focusing on.
- **NAXSI** – the original `nbs-system/naxsi` repository was archived on 8 Nov 2023. Development continues in the `wargio/naxsi` fork.
- **Shadow Daemon** – the repository was archived on 23 Jul 2023.
- **IronBee** – no active development for many years. Treat it as historical.
- **DansGuardian** – no longer maintained. Its successor is **e2guardian**.
- **SquidGuard** – the last upstream release is 1.4 (2009). Distributions patch it, but upstream is dormant. **ufdbGuard** is a maintained alternative.
- **Sensei** – removed from the IDS/IPS row. It was renamed **Zenarmor** in 2021 and is a commercial plugin for OPNsense (it has a free tier), not open source.
- **Cuckoo Sandbox** – the 2.x repository was archived in April 2021 and is unmaintained. **CAPEv2** is the maintained, Cuckoo-derived sandbox.
- **OrangeAssassin** (a Python port of SpamAssassin) – dormant. Use **Apache SpamAssassin**.
- **ClearOS** – discontinued. The last release dates from 2020–2021, and it is based on CentOS 7, which reached end of life on 30 Jun 2024. Do not use it for new deployments.
- **OpenIG** – ForgeRock's open-source line ended. The open-source project continues under the **Open Identity Platform** community.

# Open Source firewall (and router+fw) operating system comparison
|firewall<br>distro |base<br>distro         |package manager|latest release (as of Dec 2026)|technological<br>stack           |arch       |comments            |
|-------------------|-----------------------|--------------|--------------|--------------------------------------------|-----------|--------------------|
|OPNsense           |FreeBSD 15.1           |pkg           |26.7 "Xenial Xenops" (15 Jul 2026), patch 26.7.10|`PHP` `JavaScript` `Python` `Shell`|`x86`|One of the most common products, with a fairly simple and logical core. Firewall and QoS work differently from Linux (pf/ipfw), and there can be performance and hardware (NIC driver) issues. Two releases a year (January and July) and frequent patch releases. A commercial Business Edition also exists.|
|pfSense CE         |FreeBSD 15-CURRENT snapshot|pkg       |2.8.1 (Aug 2025)|`PHP` `JavaScript` `Shell`               |`x86`        |Same lineage as OPNsense. The free CE edition is updated much less often than the commercial pfSense Plus (versions 25.xx/26.xx), and Netgate encourages users to move to Plus.|
|OpenBSD (pf)       |own                    |pkg_add       |8.0 (20 Oct 2026)|`C`                                       |`x86` `ARM64` `RISC-V` and more|The home of pf. A minimal, security-focused base for building your own firewall from the CLI, with no web GUI. Releases every 6 months. Includes CARP/pfsync for HA, relayd and OpenBGPD.|
|VyOS               |Debian 12 (Bookworm)   |image-based (deb inside)|1.5 LTS "Circinus" (31 Mar 2026)|`Python` (legacy `Perl` being removed) |`x86` `ARM` |More a router than a firewall. Has a Junos-like CLI, an HTTP API and an optional VPP-accelerated dataplane. LTS images are for subscribers; free rolling/Stream builds and the source code are public.|
|IPFire             |own (built from scratch)|Pakfire      |2.29 Core Update 205 (Nov 2026)|`Perl` `C` `Shell`                 |`x86` `ARM64` (`RISC-V` experimental)|A specialised firewall distribution with core updates roughly every six weeks. In 2025–2026 it gained native WireGuard, Suricata 8 IPS, a DNS firewall (IPFire DBL) and, in CU 203, Knot Resolver in place of Unbound.|
|OpenWrt            |own (embedded Linux)   |apk (since 25.12; opkg before)|25.12 (5 Mar 2026), service release 25.12.6|`C` `Lua` `JavaScript` (LuCI)|`ARM` `MIPS` `x86`|Builds a firewall on low-end and embedded hardware and supports more than 2,200 devices. **24.10 has been end of life since September 2026**, so upgrade to 25.12.|
|NethSecurity       |OpenWrt 25.12          |apk (follows OpenWrt)|8.8.0 (31 Jul 2026)|`Python` `JavaScript` `Shell`     |`x86`        |A ready-made UTM firewall from Nethesis, built on OpenWrt and the successor to the NethServer 7 firewall. 8.8.0 moved the base from OpenWrt 24.10 to 25.12. The community edition is free; subscriptions add services and a central controller.|
|Turris OS          |OpenWrt 24.10          |opkg          |9.0.x (9.0 released 28 Nov 2025)|`C` `Python` `JavaScript` (reForis/LuCI)|`ARM`|An OpenWrt derivative from CZ.NIC for Turris routers (Omnia, Omnia NG, MOX). Adds automatic updates, the reForis web UI and Turris Sentinel threat sharing. Turris maintains the 24.10 base itself.|
|FreshTomato        |own (embedded Linux)   |none (firmware image; Entware optional)|2026.5 (11 Nov 2026)|`C` `JavaScript` `Shell`|`ARM` `MIPS` (Broadcom)|Alternative firmware for Broadcom-based home and SOHO routers. Limited firewall features, and parts of it still use OpenSSL 1.1 with backported fixes.|
|Zentyal            |Ubuntu 24.04 LTS       |apt/dpkg      |8.1 (Mar 2026)|`JavaScript` `Perl` `Shell`                  |`x86`        |More a server management tool (AD/domain, mail) than a firewall|
|Webmin             |any (Debian, RHEL, …)  |any           |2.680 (Nov 2026)|`Perl`                                       |`many`       |More a server management tool than a firewall. The firewall interface is limited, but a new nftables module was added in 2026.|
|Cockpit            |any (Debian, RHEL, …)  |any           |2026 (frequent releases)|`JavaScript` `C` `Python`            |`many`       |A more modern counterpart to Webmin, sponsored by Red Hat|
|Endian Firewall Community :warning:|own (CentOS-derived, Linux 4.4 kernel)|rpm-based updates|3.3.x (last update 3.3.25, 2023)|—|`x86`|**Effectively unmaintained.** Its old kernel and base mean it should not be used for new deployments.|
|ClearOS :warning:  |RHEL/CentOS 7          |rpm           |7.9 (2020–2021), discontinued|`JavaScript` `PHP` `Shell` `C++` `Python` |`x86`        |**Discontinued.** More a server management tool than a firewall. It was once sold with HPE servers. Its CentOS 7 base reached end of life in June 2024.|

**Not included on purpose:** Arista NG Firewall (formerly Untangle) and Sophos UTM Home, which are vendor products with commercial licensing, and IPCop and Smoothwall Express, which were abandoned long ago.

### Findings
- There is no complete open-source counterpart to `Cisco Security Manager` (centralised multi-vendor firewall policy management). Partial options exist: `Firewall Builder` (GUI policy compiler for iptables/PF/Cisco ASA/IOS ACL, no longer actively developed) and `NetSPoC` (a topology-aware policy compiler originally written to replace Cisco Secure Policy Manager). Commercial NSPM tools (FireMon, Tufin, AlgoSec) cover this space.
- Pick projects that are maintained. Several tools that used to be popular (Cuckoo, DansGuardian, SquidGuard, NAXSI upstream, Shadow Daemon, ClearOS) no longer get security fixes.
