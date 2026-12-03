# Penetration Testing Report: Footprinting & Network Scanning Phases

**W2-PM-FINAL | Cybersecurity | Networkwalks | Week 02**

| | |
|---|---|
| **Pentester Name** | Usman Hammatullahi Kehinde |
| **Program / Batch** | B084 - Networkwalks |
| **Date** | 2 December 2026 |
| **Modules completed** | W2-PM1 (Multiple Kali Tools), W2-PM5 (Zenmap Scanning) |
| **Client / Target** | 1. Networkwalks (secured written permission already) 2. My own local LAN network |
| **Permission secured from client?** | Yes |
| **Phases covered** | Phase 1: Reconnaissance & Footprinting. Phase 2: Scanning & Network Discovery. Phase 3-5: In progress |

---

## 1. Liability Disclaimer

I performed these activities only on systems and devices where I had secured written permission, or on devices and systems that I own myself. All materials are for education and research purposes only. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

## 2. Introduction

This report covers footprinting the `networkwalks.com` domain using multiple Kali Linux tools (W2-PM1) and scanning my own local network with Zenmap (W2-PM5). One module covers the footprinting phase and the other covers the scanning phase, so together they show how an attacker moves from gathering public information to mapping live hosts on a network. It is the Week 2 part of my ongoing cybersecurity training program at Networkwalks.

Footprinting was done in Kali Linux and scanning was done with Zenmap. Every step below includes the command used, the result I observed, a screenshot as evidence, and a short note on why the finding matters from an attacker's point of view.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Kali Linux & Windows | Operating systems used for the activities |
| `whois` | Find domain registration details (owner, dates, name servers) |
| `whatweb` | Fingerprint web technologies (server, CMS, plugins, IP) |
| `nslookup` | Resolve the domain name to its IP address using DNS |
| `curl -I` | Read the HTTP response headers of the website |
| `wafw00f` | Detect whether a Web Application Firewall protects the site |
| `dnsrecon` | Enumerate DNS records (NS, MX, SPF, TXT, SRV) |
| Zenmap (Nmap GUI) | Scan the local subnet to find live hosts, IPs and MAC addresses |
| Windows CMD (`ipconfig`) | Local IP and MAC address identification |

## 4. Activities Performed

### 4.1 Footprinting & Reconnaissance

I performed reconnaissance against the `networkwalks.com` domain using six Kali Linux tools: WHOIS, WhatWeb, Nslookup, Curl, Wafw00f and DNSRecon. Each tool collected a different type of information about the target.

> **TODO before publishing:** the findings below came from the sample report. Check each one against your own terminal output and edit anything that differs.

**1. WHOIS.** I used WHOIS to obtain publicly available domain registration information and identify the domain's name servers. The results showed the domain registration and hosting infrastructure.

```bash
whois networkwalks.com
```

![whois output](evidence/1_whois.png)

**2. WhatWeb.** I used WhatWeb to identify the technologies used by the website. The results identified WordPress 7.0.4 and WP Download Manager 3.3.58, along with other information exposed by the website.

```bash
whatweb networkwalks.com
```

![whatweb output](evidence/2_whatweb.png)

**3. Nslookup.** I resolved the domain name to its IP address. The result identified `192.232.216.135`.

```bash
nslookup networkwalks.com
```

![nslookup output](evidence/3_nslookup.png)

**4. Curl.** I used `curl` with the `-I` option to inspect the HTTP response headers. This gave more information about the web application and exposed the WordPress REST API endpoint `/wp-json/`.

```bash
curl -I https://networkwalks.com
```

![curl output](evidence/4_curl.png)

**5. Wafw00f.** I used Wafw00f to check whether a Web Application Firewall protects the website. The result identified ModSecurity (SpiderLabs).

```bash
wafw00f https://networkwalks.com
```

![wafw00f output](evidence/5_wafw00f.png)

**6. DNSRecon.** I used DNSRecon to enumerate DNS records. The results showed name servers, mail servers, SPF/TXT records, service records and DNS software information.

```bash
dnsrecon -d networkwalks.com
```

![dnsrecon output](evidence/6_dnsrecon.png)

### 4.2 Network Scanning with Zenmap

For the second activity I used Zenmap to perform network discovery on my local network. The task required me to identify my local IP address and subnet, discover live hosts, identify their IP and MAC addresses, and generate a network topology.

**Step 1: local IP address and subnet.** I used the Windows `ipconfig` command. My local IPv4 address is `192.168.56.1`, on the `192.168.56.0/24` subnet.

> **TODO:** confirm the subnet mask from your `ipconfig` screenshot.

**Step 2: live host discovery.** I entered the subnet into Zenmap and selected **Ping Scan** to identify active hosts.

![Zenmap ping scan](evidence/7_zenmap_ping_scan.png)

**Step 3: live hosts, IP and MAC addresses.**

> **TODO:** replace the rows below with your own scan results.

| # | IP address | MAC address |
|---|---|---|
| 1 | `[your host IP]` | `[MAC]` |
| 2 | `[your host IP]` | `[MAC]` |
| 3 | `[your host IP]` | `[MAC]` |

**Number of live hosts:** [N] (including my own PC)

**Step 4: topology.** I opened the **Topology** tab in Zenmap, enabled the legend and saved the network topology as a PDF, as the task required.

![Zenmap topology](evidence/8_zenmap_topology.png)

The saved topology PDF is in this repository: [`evidence/topology.pdf`](evidence/topology.pdf).

## 5. Risk Analysis / Impact

Based on the information collected during the footprinting and network scanning activities, I identified the following potential risks.

| # | Risk / Finding | Evidence / Observation | Potential Impact | Risk Level |
|---|---|---|---|---|
| 1 | Web technology information exposed | WhatWeb identified WordPress and WP Download Manager | Attackers may use exposed technology and version information to identify software that needs further security review | 🟠 Medium |
| 2 | Server IP address identifiable | Nslookup resolved the domain to 192.232.216.135 | Reveals the network location of the web service | 🟢 Low |
| 3 | HTTP technical information exposed | Curl returned HTTP response headers and exposed `/wp-json/` | May assist technology fingerprinting and further enumeration | 🟢 Low |
| 4 | WAF technology identifiable | Wafw00f identified ModSecurity (SpiderLabs) | Reveals information about the web application's security architecture | 🟢 Low |
| 5 | DNS infrastructure information exposed | DNSRecon identified DNS, mail and service-related records | DNS information can help build a broader infrastructure profile | 🟠 Medium |
| 6 | Multiple live hosts visible on local network | Zenmap identified [N] live hosts on 192.168.56.0/24 | Unknown or unauthorised devices may be present on a network | 🟠 Medium |

Risk level key: 🔴 Critical, 🟠 Medium, 🟢 Low.

These risks are observations from the footprinting and scanning exercises, not confirmed vulnerabilities. The exercises were information gathering and host discovery only. No exploitation or vulnerability validation was performed. The presence of a software version, IP address or DNS record does not by itself mean a system is vulnerable. Further authorised security testing would be needed to confirm any actual vulnerability.

## 6. Recommendations

1. **Review publicly exposed technology information.** Organisations should regularly review what information about their web technologies, CMS and plugins is publicly visible.
2. **Keep software updated.** CMS platforms, plugins and other web technologies should be updated regularly and checked against current security advisories.
3. **Review HTTP headers.** Check whether response headers expose unnecessary technical information.
4. **Review DNS records regularly.** Make sure only required information and services are publicly exposed.
5. **Properly configure and monitor the WAF.** Keep the WAF (ModSecurity) enabled and tuned, since it already blocks naive attacks.
6. **Perform regular internal network discovery.** Scan your own networks periodically to identify active devices.
7. **Investigate unknown devices.** Any unexpected device found during scanning should be investigated and verified.
8. **Maintain network documentation.** Keep the network topology and device information documented and up to date.
9. **Perform security testing with authorisation.** Reconnaissance and scanning should only be done against systems and networks where authorisation has been given.

## 7. Conclusion

During Week 2 of my Cybersecurity & Ethical Hacking training I completed practical activities covering footprinting, reconnaissance and network scanning.

In the footprinting activity I used six Kali Linux tools to collect information about the target domain. I learned how WHOIS provides domain information, WhatWeb identifies web technologies, Nslookup resolves domain names, Curl inspects HTTP headers, Wafw00f identifies a WAF, and DNSRecon provides DNS information.

In the network scanning activity I used Zenmap to identify my local network configuration and discover active hosts. I also collected IP and MAC address information and created a network topology.

The exercises showed me that information gathering is an important part of cybersecurity. Even before trying to exploit a system, a security professional can learn a lot about an environment by carefully analysing public information and network responses.

I also learned that technical findings must be documented clearly. A good report explains what was done, what was found, what it means, what risk it may create, and how to reduce that risk.

Finally, I learned that reconnaissance and scanning must always stay within an authorised scope. These activities were completed as part of an assigned educational cybersecurity lab.

## 8. Evidence Collected

All screenshots are in the [`evidence/`](evidence/) folder: `1_whois.png`, `2_whatweb.png`, `3_nslookup.png`, `4_curl.png`, `5_wafw00f.png`, `6_dnsrecon.png`, `7_zenmap_ping_scan.png`, `8_zenmap_topology.png` and `topology.pdf`.

---

## Author

**Usman Hammatullahi Kehinde**
Cybersecurity Trainee, B084

📌 **Program:** Cybersecurity program at Networkwalks | **Week:** 02 | **Repository:** GitHub
