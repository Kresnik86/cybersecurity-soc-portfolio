# Incident Report: NetSupport RAT C2 Activity (`93.152.209.36:443`)

## Executive Summary
On **2026-11-10 at 18:22:07**, network traffic associated with **NetSupport RAT** command-and-control (C2) communication was observed originating from an internal Windows workstation (`10.11.10.147`) to external IP `93.152.209.36` over TCP port `443`.

## Affected Asset & User
- **IP Address:** `10.11.10.147`
- **MAC Address:** `00:03:31:c4:58:2d`
- **Host Name:** `DESKTOP-5OMVI3L`
- **User Account:** `edward.winslow` (identified via Kerberos traffic)
- **Domain:** `theluckyturkey.com` (DC: `10.11.10.10`)

## Indicators of Compromise (IoCs)
- **C2 IP / Port:** `93.152.209.36:443`
- **Source IP:** `10.11.10.147`
- **Source MAC:** `00:03:31:c4:58:2d`

## Recommended Containment & Remediation
1. **Isolate Host:** Disconnect `DESKTOP-5OMVI3L` (`10.11.10.147`) from the network and block `93.152.209.36` at the perimeter firewall/proxy.
2. **Investigate & Remediate:** Check persistence mechanisms (scheduled tasks, startup entries, installed binaries) and perform a forensic triage / re-image if active RAT control is confirmed.
3. **Credential Reset:** Reset credentials for `edward.winslow` and monitor for lateral movement across `10.11.10.0/24`.
