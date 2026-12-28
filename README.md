# vpn-speed-tests

A log and template for recording VPN speed tests, currently covering Proton VPN and PopVPN. The goal is comparable numbers over time, not a one-off screenshot.

## Testing methodology

1. Use the same device, network, and location for every run in a session; note Wi-Fi vs wired.
2. Record a baseline first with the VPN off (download, upload, ping, jitter).
3. Connect to one server, wait 30 seconds, then run the test 3 times and record the median.
4. Test at least one nearby server and one distant server (e.g. US / EU) per provider.
5. Note the protocol (WireGuard, OpenVPN, IKEv2), server load if shown, and time of day.
6. Repeat at a busy hour and an off-peak hour before drawing conclusions.
7. Tools: speedtest.net, fast.com, or `speedtest-cli`; use the same tool within a session.

## Results template

Copy a row for each run:

| Date | Provider | Server / country | Protocol | Baseline down (Mbps) | VPN down (Mbps) | VPN up (Mbps) | Ping (ms) | Jitter (ms) | Notes |
|---|---|---|---|---:|---:|---:|---:|---:|---|
| 2026-12-28 | Proton VPN | _example: NL free_ | WireGuard |  |  |  |  |  | template row, replace with real run |
| 2026-12-28 | PopVPN | _example: US_ |  |  |  |  |  |  | template row, replace with real run |

## What to watch

- **Speed retention:** VPN download divided by baseline download, as a percentage.
- **Ping increase:** important for calls and gaming, less for downloads.
- **Consistency:** a provider that is fast once but collapses at peak hour is not fast.
- **Free-tier limits:** server choice, data caps, and speed caps differ between Proton VPN free and paid plans; record the plan used.

## Session notes template

```text
Date / time:
Network (ISP, wired/Wi-Fi):
Device:
Provider + plan:
Servers tested:
Observations:
```
