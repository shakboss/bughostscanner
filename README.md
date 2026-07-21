# BugScanner

**All-in-one bug host discovery tool for finding SNI/HTTP hosts suitable for tunneling and free internet access.**

Find hosts on CDNs that your ISP allows without internet quota. Scans for HTTP 200 responses, detects CDN providers, tests SSL/SNI, scans ports, and enumerates subdomains.

---

## Features

| Feature | Description |
|---|---|
| **Direct Scanner** | HTTP/HTTPS bug host discovery with CDN fingerprinting |
| **DirectNon302** | Excludes redirect responses (301/302/303/307/308) - essential for bug hosts |
| **SSL/SNI Scanner** | TLS/SSL handshake analysis with SNI mismatch detection |
| **Port Scanner** | TCP port scanning for common tunneling ports |
| **Subdomain Enumerator** | Passive subdomain discovery from crt.sh, HackerTarget, ThreatMiner |
| **Proxy Scanner** | Bug host scanning through HTTP proxy |
| **UDP Scanner** | UDP connectivity testing |
| **CDN Detection** | Identifies 21+ CDN providers from response headers |
| **Cache Status** | Reads X-Cache, CF-Cache-Status and other cache headers |
| **Custom Validation** | Filter by status code, response body, or headers |
| **Multi-threaded** | Configurable thread count for fast scanning |

---

## Requirements

- **Python 3.6+**
- **pip** (Python package manager)

---

## Installation

### Option 1: Install from source (recommended)

```bash
git clone https://github.com/shakboss/bughostscanner
cd bugscanner
pip install -r requirements.txt
```

### Option 2: Install via pip

```bash
pip install bugscanner
```

### Verify installation

```bash
python -m bugscanner --help
```

---

## Quick Start

### Step 1: Create a host list

Create a text file with target domains (one per line):

```
# bughosts.txt
facebook.com
google.com
youtube.com
netflix.com
```

### Step 2: Find subdomains (optional but recommended)

Discover hidden subdomains that may work as bug hosts:

```bash
python -m bugscanner bughosts.txt --mode subdomain --output subs.txt
```

### Step 3: Scan for bug hosts

Scan discovered hosts for HTTP 200 responses without redirects:

```bash
python -m bugscanner subs.txt --non302 --validate-200 --port 80,443
```

### Step 4: Save results

```bash
python -m bugscanner subs.txt --non302 --validate-200 --port 80,443 --output results.txt
```

---

## Usage

```
python -m bugscanner <filename> [options]
```

### Arguments

| Argument | Description |
|---|---|
| `filename` | Input file with host/domain list (required) |

### Options

| Option | Description | Default |
|---|---|---|
| `--mode` | Scanning mode | `direct` |
| `--method` | HTTP method(s), comma-separated | `head` |
| `--port` | Port(s), comma-separated | `80` |
| `--tunnel-ports` | Scan common tunneling ports (80,443,8080,8443,8888) | off |
| `--proxy` | Proxy in `host:port` format | none |
| `--threads` | Number of threads | `16` |
| `--output` | Save results to file | none |
| `--ssl` | Force HTTPS | off |
| `--non302` | Exclude all redirect responses | off |
| `--validate-200` | Only report HTTP 200 responses | off |
| `--validate-body` | Response body must contain text | none |
| `--validate-header` | Response header must match (`Header:value`) | none |
| `--sni-mismatch` | Test SNI mismatch for domain fronting (SSL mode) | off |

---

## Modes

### Direct Mode (default)

Scans HTTP/HTTPS responses and detects CDN providers.

```bash
python -m bugscanner hosts.txt --mode direct --port 80,443
```

### DirectNon302 Mode

Excludes all redirects. Only reports hosts returning direct 200 OK responses.

```bash
python -m bugscanner hosts.txt --non302 --validate-200 --port 80,443
```

### SSL/SNI Mode

Tests TLS/SSL handshake via SNI (Server Name Indication). Useful for finding hosts that respond to SNI requests.

```bash
python -m bugscanner hosts.txt --mode ssl --port 443
```

With SNI mismatch detection (tests if cert covers multiple domains):

```bash
python -m bugscanner hosts.txt --mode ssl --sni-mismatch --port 443
```

### Port Mode

Scans for open TCP ports on target hosts.

```bash
python -m bugscanner hosts.txt --mode port --tunnel-ports
```

```bash
python -m bugscanner hosts.txt --mode port --port 80,443,8080,8443,8888,1080,3128
```

### Subdomain Mode

Passively discovers subdomains using crt.sh, HackerTarget, and ThreatMiner APIs.

```bash
python -m bugscanner domains.txt --mode subdomain --output subdomains.txt
```

### Proxy Mode

Scans through an HTTP proxy.

```bash
python -m bugscanner hosts.txt --mode proxy --proxy 127.0.0.1:8080 --port 80,443
```

### UDP Mode

Tests UDP connectivity.

```bash
python -m bugscanner hosts.txt --mode udp
```

---

## Full Workflow Example

```bash
# 1. Create domain list
echo -e "facebook.com\ngoogle.com\nyoutube.com\nnetflix.com\ntiktok.com" > targets.txt

# 2. Find all subdomains
python -m bugscanner targets.txt --mode subdomain --output subs.txt

# 3. Scan subdomains for bug hosts (Non302 + 200 only)
python -m bugscanner subs.txt --non302 --validate-200 --tunnel-ports --threads 50

# 4. Save results
python -m bugscanner subs.txt --non302 --validate-200 --tunnel-ports --threads 50 --output bughosts_found.txt

# 5. Test SSL/SNI on found hosts
python -m bugscanner bughosts_found.txt --mode ssl --sni-mismatch --port 443
```

---

## Output Format

Results saved to file use this format:

```
METHOD  HOST  PORT  CDN_PROVIDER  STATUS_CODE
```

Example:

```
HEAD  cdn.example.com  80  Cloudflare  200
HEAD  api.example.com  443  Akamai  200
GET   static.example.com  8080  CloudFront  200
```

---

## CDN Detection

The scanner detects these CDN providers from response headers:

| Provider | Signature Headers |
|---|---|
| Cloudflare | `cf-ray`, `cf-cache-status`, `cf-connecting-ip` |
| Akamai | `x-akamai-transformed`, `x-akamai-request-id`, `akamai-grn` |
| CloudFront | `x-amz-cf-id`, `x-amz-cf-pop` |
| Fastly | `x-served-by`, `x-cache`, `x-timer` |
| Vercel | `x-vercel-id`, `x-vercel-cache` |
| Netlify | `x-nf-request-id` |
| BunnyCDN | `cdn-pullzone`, `cdn-uid` |
| Azure CDN | `x-msedge-ref`, `x-azure-ref` |
| Google Cloud CDN | `x-goog-generation` |
| Imperva | `x-iinfo`, `x-cdn` |
| + 11 more | Varnish, Tengine, OpenResty, Nginx, LiteSpeed, ATS, Squid, GitHub Pages, Heroku, KeyCDN, Sucuri |

---

## Bug Host List

The included `bughosts.txt` file contains 200+ well-known domains organized by category:

- **Social Media** - Facebook, Instagram, TikTok, Twitter/X
- **Google** - google.com, youtube.com, googleapis.com, gstatic.com
- **Microsoft** - live.com, outlook.com, onedrive.com, office365.com
- **Apple** - apple.com, icloud.com
- **Amazon** - amazonaws.com, cloudfront.net, twitch.tv
- **CDN Providers** - cloudflare.com, akamai.com, fastly.net
- **Streaming** - netflix.com, spotify.com, discord.com
- **Regional ISPs** - jio.com, telkomsel.com, airtel.africa, smart.com.ph

### Using the bug host list

```bash
# Find subdomains from the bug host list
python -m bugscanner bughosts.txt --mode subdomain --output subs.txt

# Scan for working bug hosts
python -m bugscanner subs.txt --non302 --validate-200 --tunnel-ports --output results.txt
```

---

## Combining with Tunneling Apps

The scanner output can be used with tunneling/VPN apps:

| Scanner Mode | Tunneling Use Case |
|---|---|
| `--mode direct` | HTTP Injector, HTTP Custom, HA Tunnel Plus |
| `--mode ssl --sni-mismatch` | SNI-based tunneling (Stunnel, Shadowsocks) |
| `--mode direct --proxy` | Proxy-based tunneling |
| `--mode port --tunnel-ports` | Finding open ports for tunnel configs |

---

## Examples

### Scan with multiple methods and ports

```bash
python -m bugscanner hosts.txt --method GET,HEAD --port 80,443,8080 --threads 50
```

### Scan only HTTPS

```bash
python -m bugscanner hosts.txt --ssl --port 443 --validate-200
```

### Filter by response header

```bash
python -m bugscanner hosts.txt --validate-header "server:cloudflare"
```

### Filter by response body

```bash
python -m bugscanner hosts.txt --validate-body "Welcome" --port 80
```

### Quick port scan on known hosts

```bash
python -m bugscanner hosts.txt --mode port --port 80,443,8080,8443 --threads 100
```

---

## Updating

```bash
cd bugscanner
git pull
pip install -r requirements.txt
```

---

## File Structure

```
bugscanner/
  bugscanner/
    __init__.py           # Terminal fix + imports
    __main__.py           # CLI entry point
    bug_scanner.py        # Base scanner class
    direct_scanner.py     # HTTP scanner + CDN detection
    ssl_scanner.py        # SSL/SNI scanner
    port_scanner.py       # TCP port scanner
    subdomain_enumerator.py  # Subdomain discovery
    proxy_scanner.py      # Proxy scanner
    udp_scanner.py        # UDP scanner
  bughosts.txt            # Well-known bug host domains
  requirements.txt        # Python dependencies
  setup.py               # Package setup
  README.md              # This file
```

---

## License

MIT License
