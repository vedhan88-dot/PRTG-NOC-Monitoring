# PRTG Network Monitoring — NOC Lab

Home lab, not employment. PRTG used the way a NOC monitors a
server: add the device, add a sensor, watch it stay Up — and
know what is actually being monitored, and what is not.

Instance: `vedhan-noc.my-prtg.com` (PRTG Hosted, version
26.4.126.1843+). Account: vedhan88@gmail.com. Free hosted
trial — 10 days, then the instance is deleted, so the
screenshots in this repo are the lasting proof.

## Setup

- Cloud PRTG cannot see the lab network directly, so a
  **Remote Probe (VEDHAN)** was installed on the host laptop
  and approved in PRTG. Probe Health 100%, Connected.
- **DC01** (Windows Server 2022, domain controller for
  `vedhanlab.local`) was added under the VEDHAN probe at
  **192.168.56.103**. DC01 must be powered on in VirtualBox
  for monitoring to work.

## Result (26 Nov 2026) — Ping Up, 1 msec, 0% loss

DC01 has **1 sensor only: Ping**.

- Status: **Up / OK**
- Ping Time: **1 msec** (last value)
- Maximum: **2 msec**, Minimum: **1 msec**
- Packet Loss: **0%**
- Ping Time range seen: 0–4 msec

That is the whole DC01 monitoring result — one Ping sensor,
healthy, no packet loss.

## What was NOT added — stated honestly

- **No CPU sensor on DC01.** WMI CPU Load was attempted and
  not completed — it needs Windows credentials set up on the
  device in PRTG, which was not done in this session.
- **No Memory sensor on DC01.**
- **No Disk Free sensor on DC01.**
- PRTG showed "no sensor recommendations" for DC01 at the
  time of the screenshots.

The devices tree also shows a **Disk Free sensor in alarm
(red) on the VEDHAN Probe Device** (the host laptop), and
System Health 50% on that probe device. That is the probe
host, not DC01 — it is shown in the screenshot as observed,
not hidden, and not claimed as a DC01 finding.

## Structure

- `findings/triage-notes.md` — full notes with the exact
  values from each screenshot
- `screenshots/` — Devices tree (VEDHAN + DC01), DC01 sensor
  list, Ping sensor overview

## Tools

PRTG Hosted (my-prtg.com) + Classic Remote Probe on the host
laptop. No on-prem PRTG install — the download form rejects
Gmail addresses, so hosted was used instead.
