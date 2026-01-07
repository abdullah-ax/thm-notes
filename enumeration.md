# Enumeration (THM Notes)

## Rule
Enumerate **services first**, then **versions**, then **content/users**, then **misconfig**.

## Host discovery
```bash
ping -c 1 10.10.10.10
```
- Why: quick check (ICMP may be blocked).

```bash
nmap -sn 10.10.10.0/24
```
- Why: find live hosts (no port scan).

## Port scan (typical)
```bash
nmap -p- --min-rate 2000 -T4 10.10.10.10
```
- Why: find all TCP ports fast.

```bash
nmap -sC -sV -p 22,80,443 10.10.10.10
```
- Why: default scripts + service versions.

```bash
nmap -O -p 22,80 10.10.10.10
```
- Why: OS guess (can be noisy/inaccurate).

## UDP quick check
```bash
sudo nmap -sU --top-ports 50 10.10.10.10
```
- Why: UDP is slow; start with top ports.

## Web enumeration
```bash
whatweb http://10.10.10.10
```
- Why: quick tech fingerprint.

```bash
nikto -h http://10.10.10.10
```
- Why: common web misconfigs/default files.

```bash
gobuster dir -u http://10.10.10.10 -w /usr/share/wordlists/dirb/common.txt -x php,txt,html
```
- Why: discover hidden paths/files.

```bash
ffuf -u http://10.10.10.10/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-small-words.txt
```
- Why: fast fuzzing; good for large wordlists.

## SMB (Windows shares)
```bash
nmap -p 139,445 --script smb-os-discovery,smb-enum-shares 10.10.10.10
```
- Why: detect SMB details + list shares.

```bash
smbclient -L //10.10.10.10 -N
```
- Why: list shares with null session.

```bash
smbclient //10.10.10.10/share -N
```
- Why: browse/download files.

## SSH checks
```bash
ssh user@10.10.10.10
```
- Why: confirm creds/access.

```bash
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no user@10.10.10.10
```
- Why: force password auth (testing).

## FTP
```bash
ftp 10.10.10.10
```
- Why: check anonymous login, file access.

## SNMP
```bash
snmpwalk -v2c -c public 10.10.10.10 1.3.6.1.2.1
```
- Why: pull system info if community string is known/weak.

## Users/credentials hunting (post-access)
```bash
grep -RniE "pass|password|token|key" /var/www 2>/dev/null
```
- Why: find secrets in configs.

```bash
env
```
- Why: leaked creds/tokens in environment.

## Output discipline
- Save results: `nmap -oN nmap.txt -oX nmap.xml ...`
- Why: prevents re-scanning; easier reporting.