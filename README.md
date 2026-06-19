# http-protologist

**http-protologist** is a small CLI tool that checks which HTTP protocol versions work on a target server, from old **HTTP/0.9-style** responses to **HTTP/3**.

A quick protocol examination. It looks where most scanners politely avoid.

```bash
./http-protologist https://example.com/
```

## What it checks

* HTTP/0.9-style raw response
* HTTP/1.0
* HTTP/1.1
* HTTP/2
* HTTP/3, when supported by your local `curl`
* `Alt-Svc` header, useful for HTTP/3 advertisement

## Usage

```bash
./http-protologist <url>
```

Examples:

```bash
./http-protologist https://example.com/
./http-protologist http://192.168.1.1/
./http-protologist example.com
```

If no scheme is provided, `https://` is used by default.

## Example output

```text
────────────────────────────────────────────────────────────────────────────
http-protologist — HTTP protocol version report
────────────────────────────────────────────────────────────────────────────
URL:               https://example.com/
Host:              example.com
Port:              443
Scheme:            https
────────────────────────────────────────────────────────────────────────────
Version            Result     content_length   status   Details
────────────────────────────────────────────────────────────────────────────
HTTP/1.0           OK         1256             200      negotiated HTTP/1
HTTP/1.1           OK         1256             200      negotiated HTTP/1.1
HTTP/2             OK         1256             200      negotiated HTTP/2
HTTP/3 only        SKIP       n/a              n/a      curl not built with HTTP3 support
HTTP/0.9-style     MAYBE      1256             n/a      normal HTTP status line received, not a pure HTTP/0.9 body
────────────────────────────────────────────────────────────────────────────
Alt-Svc
No Alt-Svc header found
────────────────────────────────────────────────────────────────────────────
```

## Install

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/http-protologist.git
cd http-protologist
```

Run directly:

```bash
./http-protologist https://example.com/
```

Optional system-wide install:

```bash
sudo install -m 0755 http-protologist /usr/local/bin/http-protologist
```

Then:

```bash
http-protologist https://example.com/
```

## Requirements

Required:

* Bash
* `curl`
* common Unix tools: `sed`, `grep`, `wc`, `head`, `tr`

Optional:

* `openssl`, for HTTPS HTTP/0.9-style probing
* `nc`, for plain HTTP HTTP/0.9-style probing
* `timeout`, to avoid hanging raw probes

HTTP/2 and HTTP/3 support depend on your local `curl` build:

```bash
curl -V
```

Look for `HTTP2` or `HTTP3`.

## Output fields

| Field            | Meaning                                       |
| ---------------- | --------------------------------------------- |
| `Version`        | Protocol version being tested                 |
| `Result`         | `OK`, `MAYBE`, `FAIL`, or `SKIP`              |
| `content_length` | Number of body bytes received                 |
| `status`         | HTTP status code, or `n/a` for HTTP/0.9-style |
| `Details`        | Negotiation or failure details                |

For HTTP/0.9-style probing, there is no status line, so `status` is always `n/a`.

## Notes

`http-protologist` is not a vulnerability scanner. It is a quick protocol support probe for reconnaissance, debugging, and pentest triage.

Run it only against systems you own or are authorized to test.

## License

MIT
