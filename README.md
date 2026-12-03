# Enterprise Network Attack Surface Assessment with Nmap

A lab-based network assessment of **Metasploitable 2** using Nmap. The
project covers host discovery, TCP/UDP enumeration, service and OS
fingerprinting, NSE-based vulnerability checks, a controlled
scan-evasion experiment, and scan comparison with an HTML report.

> **Environment:** Kali Linux · Metasploitable 2 · VMware virtual
> network\
> **Target:** `192.168.80.129` · **Target MAC:** `00:0C:29:94:B8:A1`

## Objectives

-   Identify live hosts on the lab subnet.
-   Enumerate exposed TCP and UDP services.
-   Fingerprint selected services and the target operating system.
-   Run targeted Nmap NSE checks and document potential weaknesses.
-   Compare scan results and generate an HTML report.

## Methodology and evidence

| Phase | Activity | Evidence |
|:---:|---|---|
| 1 | Host discovery on `192.168.80.0/24` | `01_discovery.png` |
| 2 | Full TCP port scan and top-50 UDP scan | `02_all_tcp_ports.png`, `03_all_udp_ports.png` |
| 3 | Service/version detection, default scripts and OS fingerprinting | `04_services.png`, `05_os_fingerprinting.png` |
| 4 | Vulnerability and targeted NSE checks | `06_vuln_01.png`–`14_vuln_09.png` |
| 5 | SYN scan with fragmentation, decoys, packet padding and slower timing | `15_firewall_ids_experiment.png` |
| 6 | Rescan, Ndiff comparison and HTML report | `16_rescan.png`, `17_comparison.png`, `18_report.png` |

## Key findings

### Host discovery

Four live hosts were identified on `192.168.80.0/24`. The assessment
target was `192.168.80.129`.

### Exposed services

The scans identified a broad service footprint, including FTP (21), SSH
(22), Telnet (23), SMTP (25), DNS (53), HTTP (80), RPC (111),
NetBIOS/SMB (139/445), several legacy remote services, MySQL (3306),
PostgreSQL (5432), VNC (5900), IRC (6667), and additional high-numbered
ports in the later full-port rescan.

The UDP scan reported several ports as `open|filtered`; this state does
**not** confirm that a service is listening.

### Security observations

NSE output reported or indicated the following issues on the lab target:

-   **vsftpd 2.3.4 backdoor:** Nmap reported the service as vulnerable
    and demonstrated a command result with root privileges.
-   **Legacy SMB/Samba:** SMB OS discovery identified Samba 3.0.20 on
    Debian. The targeted MS08-067 check did not report the host as
    vulnerable.
-   **HTTP exposure:** Directory enumeration identified TikiWiki,
    `/test/`, `phpinfo.php`, `phpMyAdmin/`, `/doc/`, and other
    potentially sensitive or browsable paths.
-   **TLS weaknesses:** The scan reported SSL/TLS CCS Injection, POODLE,
    and weak Diffie--Hellman parameters (1024-bit group).
-   **SMTP:** The NSE output flagged a Slowloris-related condition as
    likely vulnerable.
-   **Database service:** MySQL was identified as version
    `5.0.51a-3ubuntu5`.

These are results from an intentionally vulnerable training machine. NSE
results should be treated as scan findings requiring validation, not as
proof that a production system is exploitable.

## Tools

-   **Nmap** --- host discovery, port scanning, service detection, OS
    fingerprinting and NSE
-   **Ndiff** --- comparison of Nmap scan results
-   **xsltproc** --- conversion of Nmap XML output to HTML
-   **Kali Linux / Metasploitable 2** --- assessment and target lab

## Reproducing the assessment

Run only against systems you own or have explicit permission to assess.
Example commands used in the lab:

``` bash
# Host discovery
sudo nmap -sn 192.168.80.0/24 -oA scans/01_discovery

# Full TCP scan
sudo nmap -p- -T4 --min-rate 1000 -Pn 192.168.80.129 -oA scans/02_allports

# Top 50 UDP ports
sudo nmap -sU --top-ports 50 -Pn 192.168.80.129 -oA scans/03_udp

# Service detection, default scripts and OS fingerprinting
sudo nmap -sV -sC -O -p 21,22,23,25,80,111,139,445,512,513,514,1524,2049,3306,5432,5900,6667,8180 -Pn 192.168.80.129 -oA scans/04_services

# Vulnerability scripts
sudo nmap --script vuln -p 21,22,23,25,80,139,445,3306,5432 -Pn 192.168.80.129 -oA scans/05_vuln

# Targeted checks
sudo nmap --script ftp-vsftpd-backdoor -p 21 192.168.80.129 -oN scans/06_ftp.txt
sudo nmap --script smb-vuln-ms08-067,smb-os-discovery -p 445 192.168.80.129 -oN scans/07_smb.txt
sudo nmap --script http-enum,http-title -p 80 192.168.80.129 -oN scans/08_http.txt
sudo nmap --script mysql-info,mysql-empty-password -p 3306 192.168.80.129 -oN scans/09_mysql.txt

# Controlled scan-evasion experiment
sudo nmap -sS -f -D RND:5 --data-length 25 -T2 -p 21,22,80 -Pn 192.168.80.129 -oN scans/10_evasion.txt

# Rescan, compare and create HTML report
sudo nmap -p- -T4 --min-rate 1000 -Pn 192.168.80.129 -oX scans/11_rescan.xml
ndiff scans/02_allports.xml scans/11_rescan.xml
xsltproc scans/04_services.xml -o reports/report.html
```

## Repository structure

``` text
nmap-assessment/
├── scans/                 # Nmap output files
├── screenshots/           # Evidence screenshots referenced below
├── reports/               # Generated HTML report
└── README.md
```

## Screenshots

Place the collected evidence in a `screenshots/` directory using these
filenames:

``` text
01_discovery.png
02_all_tcp_ports.png
03_all_udp_ports.png
04_services.png
05_os_fingerprinting.png
06_vuln_01.png
07_vuln_02.png
08_vuln_03.png
09_vuln_04.png
10_vuln_05.png
11_vuln_06.png
12_vuln_07.png
13_vuln_08.png
14_vuln_09.png
15_firewall_ids_experiment.png
16_rescan.png
17_comparison.png
18_report.png
```

## Limitations

-   The target is a deliberately vulnerable lab VM; findings do not
    represent a production environment.
-   OS fingerprinting provides a best-effort estimate and may be
    affected by scan conditions.
-   `open|filtered` UDP results are inconclusive.
-   The scan-evasion experiment records the scan configuration and
    observed responses; it does not, by itself, establish that a
    firewall or IDS was bypassed.
-   Findings should be independently validated before assigning final
    risk ratings.

## Disclaimer

This assessment was conducted in an isolated, authorized lab environment
for educational and portfolio purposes. Do not scan or test systems
without explicit authorization.
