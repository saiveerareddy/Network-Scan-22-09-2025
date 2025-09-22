# Network-Scan-22-09-2025

# Task 1 — Local Network Port Scanning

## Project overview
This repository contains my work for **Task 1: Scan Your Local Network for Open Ports**.  
Objective: discover live hosts and open ports on the local network to understand service exposure and identify potential security risks.

---

## Contents
- `README.md` — this file.
- `scan_results.txt` — Nmap text output (replace with your actual results).
- `screenshots/` — optional screenshots (Wireshark, terminal).
- `notes.md` — optional notes and findings.

---

## My environment
- Local IP (example): `172.16.1.117`  
- Subnet used: `172.16.1.0/24`  
- OS: (e.g., Windows 10 / Ubuntu 22.04 / macOS Ventura)  
- Tools: Nmap, (optional) Wireshark

*(Replace the above with your real environment info.)*

---

## Prerequisites / Install
- **Nmap**
  - Ubuntu/Debian: `sudo apt install nmap`
  - macOS: `brew install nmap`
  - Windows: download installer from https://nmap.org/download.html
- **Wireshark** (optional) from https://wireshark.org

---

## Commands I ran
Find live hosts:
```bash
nmap -sn 172.16.1.0/24 -oN scan_results_hosts.txt
