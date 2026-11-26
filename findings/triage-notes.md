# PRTG NOC Lab — Findings / Triage Notes

Date: 26 Nov 2026, ~22:26–22:28 IST (screenshots stamped 10:26–10:28
in PRTG)
Instance: vedhan-noc.my-prtg.com, PRTG 26.4.126.1843+
Account: vedhan88@gmail.com
Device monitored: DC01, 192.168.56.103, Windows Server 2022,
domain controller for vedhanlab.local
Probe: VEDHAN (Classic Remote Probe on host laptop), Connected

## 1. Devices tree — 01-prtg-devices.png

Root group shows:

- Hosted Probe / Probe Device: Core Health 100%, Probe Health
  100%, System Health 85%
- PRTG Core Server: Application Server 85%, Core Health 100%,
  Multi-Platform sensor Disabled
- **VEDHAN / Probe Device: Probe Health 100%, System Health
  50%, Disk Free in alarm (red, !!)**
- **VEDHAN / DC01Device: Ping 1 msec (green, Up)**

Note on the Disk Free alarm: it is on the VEDHAN Probe Device
(the host laptop), not on DC01. It was visible in the tree at
screenshot time. No Disk Free value for DC01 was recorded,
because no Disk sensor was added to DC01.

## 2. DC01 sensor list — 02-dc01-sensors.png

Device DC01Device, Overview tab:

- Sensor list: **1 to 1 of 1**
- Pos 1: **Ping — Status Up, Message OK**, graph Ping Time
  0 msec at that moment
- Recommended Sensors: "There are currently no sensor
  recommendations. Click on 'Recommend Now' to analyze this
  device."

So DC01 has exactly one sensor. Nothing else was monitoring it.

## 3. Ping sensor overview — 03-dc01-ping-overview.png

Sensor Ping, Status OK (Devices > VEDHAN > DC01Device > Ping):

- Ping Time gauge: **1 msec**
- Maximum: **2 msec**
- Minimum: **1 msec**
- Packet Loss: **0%**
- Channel table (Last / Minimum / Maximum):
  - Downtime: — / — / —
  - Maximum: 2 msec / 0 msec / 12 msec
  - Minimum: 1 msec / 0 msec / 2 msec
  - Packet Loss: 0% / 0% / 0%
  - Ping Time: 1 msec / 0 msec / 4 msec

Verdict: DC01 is reachable from the VEDHAN probe, responding
to ping in ~1 msec with no packet loss. That proves
reachability only — it does not prove CPU, memory, disk, or
any service on DC01 is healthy, because no sensor for those
was added.

## 4. What was attempted and not finished

- Ping sensor: created with Timeout 5 sec, Packet Size 32
  bytes, Ping Count 5, Ping Delay 5 ms. Created successfully.
- CPU sensor: attempted via WMI CPU Load. Not created — the
  sensor picker / credentials step was not completed. Do not
  claim a CPU sensor exists.
- Memory and Disk Free sensors for DC01: not added.

## 5. Limits of this lab

- PRTG Hosted trial lasts 10 days from signup, then the
  instance is deleted. These screenshots and notes are the
  record that remains.
- The on-prem PRTG free download was not used — Paessler's
  download form rejects gmail.com addresses.
- No probe access key is stored in this repo. The Classic
  Probe access key shown during probe setup is a secret —
  do not paste it in GitHub, chat logs, or screenshots.
