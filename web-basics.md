# Web Basics (THM Notes)

## HTTP request essentials
- **Method**: GET/POST/PUT/DELETE  
- **Headers**: Host, Cookie, Authorization, Content-Type  
- **Body**: data for POST/PUT  
- Why: web attacks usually manipulate method/headers/body.

## Quick tests
```bash
curl -i http://10.10.10.10/
```
- Why: view status + headers + body quickly.

```bash
curl -I http://10.10.10.10/
```
- Why: headers only (fast fingerprint).

```bash
curl -s http://10.10.10.10/robots.txt
```
- Why: common hidden paths disclosure.

```bash
curl -s http://10.10.10.10/sitemap.xml
```
- Why: list site endpoints.

## Status codes to remember
- `200` OK (content exists)
- `301/302` redirect (new location)
- `401` auth required
- `403` forbidden (exists but blocked)
- `404` not found
- `500` server error (often useful for bugs)

## Cookies / sessions
- Cookie holds a **session id** (usually)
- Why: session handling bugs → auth bypass, fixation, hijack

```bash
curl -i -b "session=XYZ" http://10.10.10.10/admin
```
- Why: test access with specific cookies.

## Authentication headers
```bash
curl -i -H "Authorization: Basic dXNlcjpwYXNz" http://10.10.10.10/
```
- Why: test Basic Auth endpoints.

## Common web enumeration
```bash
whatweb http://10.10.10.10
```
- Why: identify frameworks/CMS.

```bash
gobuster dir -u http://10.10.10.10 -w /usr/share/seclists/Discovery/Web-Content/common.txt
```
- Why: find hidden directories.

## Parameters (where bugs live)
- Query: `/?id=1`
- Body: `username=a&password=b`
- Headers: `X-Forwarded-For`, `Host`, `Referer`
- Why: injection often depends on where input is parsed.

## LFI / path traversal patterns
```text
../../../../etc/passwd
..%2f..%2f..%2fetc%2fpasswd
```
- Why: bypass filters via encoding.

## SQLi quick probes (safe-ish)
```text
'  "  )  --  #  /* */
```
- Why: trigger SQL errors/behavior changes.

## Command injection probes
```text
; id
&& whoami
| uname -a
```
- Why: detect shell command chaining.

## File upload basics
- Check: extension filtering, MIME type, path, execution
- Why: upload → RCE if executable or reachable.

## Burp workflow (fast)
- Intercept → Repeater → Intruder (if needed)
- Why: replay and mutate requests reliably.