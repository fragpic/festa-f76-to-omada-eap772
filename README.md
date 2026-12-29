# TP-Link Festa F76 (v1.0) → Official Stock Omada EAP772 (v2.0) Conversion Guide

A verified, step-by-step technical guide for converting a **TP-Link Festa F76 (HW 1.0)** cloud-only Wi-Fi 7 access point to run **genuine, official stock TP-Link Omada EAP772 (HW 2.0) firmware** (verified up to `1.5.6 Build 20261112`), unlocking standalone local EAP Web UI, local Omada SDN controller adoption, and LAN SSH — **without opening the case or soldering UART**.

> **Credit:** This conversion builds directly on [**`liqili/eap772_gpl_code`**](https://github.com/liqili/eap772_gpl_code), which merged TP-Link's official GPL releases for Omada EAP772 / EAP723 and Festa F76 and uncovered the `product-info` / `SupportList` mechanics.
>
> **Disclaimer:** Flashing firmware carries risk of bricking your hardware. Always take full configuration and flash backups before proceeding. No proprietary TP-Link firmware files are redistributed here — download official EAP772 v2.0 firmware directly from TP-Link.

---

## Why This Works (Hardware Equivalence)
- FCC filings confirm **Festa F76 v1.0** ([FCC ID `2BCGWF76`](https://fccid.io/2BCGWF76)) and **Omada EAP772 v2.0** ([FCC ID `2BCGWEAP772V2`](https://fccid.io/2BCGWEAP772V2)) share identical IPQ53xx Wi-Fi 7 hardware, RF calibration data (`caldata`), and native RSA firmware signing keys.
- Direct flashing of official EAP772 firmware onto a stock Festa F76 fails only because:
  1. Stock Festa F76 checks firmware signatures and `SupportList` (official EAP772 images list `EAP772` / `EAP723`, not `Festa F76`).
  2. Official EAP772 FIT images expect `config_name=config@EAP772_2_0_0` and EAP772 `product-info`.

---

## High-Level Upgrade Path (Verified Live)

```text
Stock Festa F76 (1.0.0)
  │  (1. Disable signature check via Festa cloud terminal: /usr/bin/cliclientd stopcs)
  │  (2. Flash liqili/eap772_gpl_code F76-identity build via Custom Upgrade)
  ▼
liqili GPL Build 1.0.1 (Standalone EAP UI + Root SSH unlocked)
  │  (3. Escape reset.html portal if stuck, take full backups!)
  │  (4. Stage 1 — REVERSIBLE: switch product-info to EAP772 v2.0, verify with nvrammanager -c, flash official EAP772 1.2.2 into inactive slot)
  ▼
Official Stock Omada EAP772 v2.0 — 1.2.2 (Reversible checkpoint!)
  │  (5. Stage 2 — IRREVERSIBLE: flashes both APPSBL bootloaders)
  │      1.2.2 → Official Stock 1.3.2 → Official Stock 1.5.6
  ▼
Official Stock Omada EAP772 v2.0 — 1.5.6 (Standalone EAP UI + Omada SDN + SSH)
```

---

## Step-by-Step Guide

### Step 1: Unlock Signature Check & Flash the `liqili` Bridge Build
1. Build (or obtain) the `F76`-identity upgrade image from [`liqili/eap772_gpl_code`](https://github.com/liqili/eap772_gpl_code). Its `SupportList` includes `Festa F76`, `EAP772`, and `EAP723`, so stock Festa F76 accepts it once signature checking is paused.
2. In the **Festa Cloud Controller**, open **Tools → Terminal** on your F76 and run:
   ```sh
   /usr/bin/cliclientd stopcs
   ```
   This returns `Success.` and creates `/tmp/stopcs` on ramfs, temporarily disabling the firmware signature check until the next reboot.
3. Immediately upload the `liqili` F76 upgrade image via the Festa controller's **Custom Upgrade**.
   - *Note:* The Festa controller progress bar may appear stuck at `99%` once the AP reboots into standalone Omada mode — that's expected! Check the AP's local HTTPS IP (`https://<ap-ip>/`).

### Step 2: Unlock Standalone EAP UI & Root SSH (Escaping `reset.html`)
If the local web UI shows a **"reset required" (`reset.html`)** screen because the AP still holds a cloud controller ID:
- `httpd_portal` displays `reset.html` whenever `Controller.controller.id` is non-empty and not equal to `md5("default")` (`c21f969b5f03d33d43e04f8f136e7682`).
- Patch `user-config` so `Controller.controller.id` and `omadacId` are set to `c21f969b5f03d33d43e04f8f136e7682` with `cloudEnable: false`, restore/apply, and reboot.
- Enable **SSH** in the standalone EAP web UI. In the `liqili` build, `ssh -o HostKeyAlgorithms=+ssh-rsa admin@<ap-ip>` opens a **root shell**!
- **STOP AND BACK UP EVERYTHING NOW** (full config backup + MTD/caldata dumps) before touching Stage 1.

### Step 3: Stage 1 — `liqili 1.0.1` → Official Stock EAP772 `1.2.2` (Reversible)
1. Download official **Omada EAP772 v2.0** firmware versions **`1.2.2`**, **`1.3.2`**, and **`1.5.6`** from TP-Link's official support site.
   - *Why `1.2.2` first?* Official `1.5.6` requires `>= 1.3.2` and is irreversible. Stepping onto `1.2.2` first writes to the inactive slot without touching U-Boot (`APPSBL`), leaving your `liqili` slot intact as a safety net!
2. Using your root shell on the `liqili` build:
   - Update `product-info` to the official `EAP772_2_0` identity (`EAP772(TP-Link|UN|BE11000-T):2.0`, `config_name=config@EAP772_2_0_0` — reference `EAP772_2_0/productinfo.bin` in `liqili/eap772_gpl_code`).
   - **Dry-run verify** the official `1.2.2` firmware image with `nvrammanager -c` and confirm RSA, MD5, and `SupportList` all pass cleanly before writing.
3. Flash official stock **EAP772 `1.2.2`** and reboot.
4. Verify at `https://<ap-ip>/`:
   - `deviceModel`: `EAP772`, `hardwareVersion`: `2.0`, firmware `1.2.2`
   - Standalone EAP Web UI, Wi-Fi (2.4 / 5 / 6 GHz), VLANs, and SSH (`admin`, now standard non-root stock EAP shell) all work cleanly.

### Step 4: Stage 2 — Official Stock `1.2.2` → `1.3.2` → `1.5.6` (Irreversible)
> **Warning:** Upgrading from `1.2.2` → `1.3.2` → `1.5.6` flashes **both `APPSBL` bootloader slots** and is **irreversible** (you cannot downgrade back to `1.2.2` or `liqili` via web UI afterward). Only proceed once Stage 1 is 100% verified!

1. From the standard Omada EAP web UI (System → Firmware Upgrade), flash official stock **`1.3.2`** (`Build 20260128`), wait for reboot, and verify.
2. Then flash official stock **`1.5.6`** (`Build 20261112`), wait for reboot, and verify.
3. Take a fresh `1.5.6` configuration backup.

---

## Known Caveats & Notes
- **6 GHz AFC & Online Update Check on `1.5.6`:** On a converted F76 running official EAP772 `1.5.6`, 6 GHz AFC may fail with `code 1182 (errMain -2, errDetail -1)` and the cloud online update check may return `cloudFwVer 0.0.0` (likely because the factory partition still identifies the unit as Festa F76 to TP-Link's cloud API). Standard 6 GHz LPI (Low Power Indoor) Wi-Fi 7, 5 GHz, 2.4 GHz, VLANs, standalone UI, and manual firmware upgrades work normally.
- **Keep backups safe:** Store your pre-conversion `caldata` and config backups off the device.

## License
MIT
