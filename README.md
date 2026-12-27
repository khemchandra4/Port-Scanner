# Port-Scanner

A small Python TCP port-scanning coursework exercise using `socket` and `termcolor`.

> **Authorized use only:** Run this script only against systems you own or have explicit written permission to test (for example, `127.0.0.1` or an isolated lab network).

## What it does

- Prompts for one or more comma-separated target hosts/IPs and a port count (`1` to `ports - 1`).
- Attempts a TCP `connect()` to each port sequentially and prints open ports.

## Requirements & usage

```bash
pip install termcolor
python portscanner.py
```

## Known limitations

This is an introductory learning script, not a replacement for `nmap`:

- Sequential blocking connects with no socket timeout (`sock.settimeout()`), so filtered ports stall.
- Uses `range(1, ports)`, so the final port number entered is excluded.
- Uses a bare `except:` block that silently hides connection errors, DNS failures, and interrupts.
- Does not validate input or handle host/service banner grabbing.
