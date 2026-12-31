# 🎯 ROB RUN HWID Spoofer — Standalone UI Preview

### 🚨 VAULT | HWID Viewer, Profiles & Session Log | Windows PC (Steam)

<p align="center">
  <strong>🎯 ROB RUN HWID SPOOFER 🎯</strong>
</p>

<p align="center">
  <a href="https://store.steampowered.com/app/4262460/ROB_RUN/"><img src="assets/btn.svg" alt="Get ROB RUN from the Steam store" width="520"></a>
</p>

<p align="center">
  <strong>Device Name • Hardware ID • Profile Preview • Session Status</strong>
</p>

## 🔥 Overview

VAULT is a standalone HWID spoofer UI concept for ROB RUN on Windows. The layout splits the panel into three modules. The viewer lists hardware IDs by device, the comparison view puts two profiles side by side, and the session log records the order in which those profiles appear.

The reason for separate status flags is simple. Two profiles can differ on one device and still match on every other one. Twelve seconds into the sample session, the system ID changes while the drive ID stays the same. A single status light for the whole profile would hide that distinction.

The trade-off is screen space. Two full-length hardware IDs can push the status flag off the right edge of a narrow panel. VAULT uses short sample IDs to keep each pair on one line. This static preview has no access to your hardware. The download button opens the game's official Steam store page.

## 🎯 Modules

- 🎯 **HWID Viewer** — Lists the system and drive identifiers in a fixed order so each device occupies the same row in both profiles.
- ⚙️ **Profile Comparison** — Shows the original value first, the alternate value second and the result at the end of each row.

## 💾 Hardware Profiles

- 🖥️ **System ID** — SYS-28A4 → SYS-28F4 · Changed
- 💽 **Drive ID** — DRV-61B9 → DRV-61B9 · Unchanged

## ⏱️ Session Log

- ⏱️ **00:00 · Profile A** — The original system and drive IDs serve as the baseline for this session.
- 🧩 **00:12 · Profile B** — The second profile appears alongside the first, with one change across two devices.

## 🧩 Compatibility & Information

- **Related game** — ROB RUN (Kefir, Steam)
- **Target platform** — Windows 10 / 11, x64
- **Category** — Standalone HWID spoofer UI concept
- **Release status** — Static mockup with sample data. No executable or driver.
- **Developer affiliation** — Independent project, unaffiliated with Kefir

ROB RUN HWID Spoofer | VAULT Heist Edition | Hardware ID Viewer | Device Profile Comparison | Session Log | Windows 10 and Windows 11
