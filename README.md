# Convert TP-Link Festa F76 (v1.0) → Official Stock Omada EAP772 (v2.0)

Turn your cloud-only **TP-Link Festa F76 (HW 1.0)** Wi-Fi 7 access point into a **genuine, official stock TP-Link Omada EAP772 (HW 2.0)** running official firmware (`1.5.6`) — with **local standalone Web UI, Omada SDN controller support, and SSH**, **without opening the case or soldering anything**.

> **Credit:** Built on top of [**`liqili/eap772_gpl_code`**](https://github.com/liqili/eap772_gpl_code), which merged TP-Link's official GPL releases for EAP772 / EAP723 and Festa F76.
>
> **Disclaimer:** Flashing firmware always carries brick risk. Take full backups before touching flash. No proprietary TP-Link firmware files are hosted here — download official EAP772 v2.0 `.bin` files directly from TP-Link.

---

## Easy 4-Step Walkthrough (Start Here)

### What You Need Before Starting
1. A **Festa F76 v1.0** currently adopted in the Festa Cloud Controller (so you can open **Tools → Terminal**).
2. The **F76-identity bridge image** built from [`liqili/eap772_gpl_code`](https://github.com/liqili/eap772_gpl_code).
3. Three **official TP-Link Omada EAP772 v2.0** firmware files from TP-Link's website:
   - **`1.2.2`** (reversible stepping stone)
   - **`1.3.2`** (required intermediate step)
   - **`1.5.6`** (latest target firmware)

---

### Step 1: Unlock Festa & Flash the `liqili` Bridge Firmware
1. In the **Festa Cloud Controller**, go to your F76 → **Tools → Terminal** and run:
   ```sh
   /usr/bin/cliclientd stopcs
   ```
   Wait for `Success.` — this temporarily turns off the signature check until the AP reboots.
2. Right away (do **not** reboot!), use the Festa controller's **Custom Upgrade** to upload the `liqili` F76 bridge `.bin`.
3. **Don't panic when the Festa progress bar freezes at `99%`!** That just means the AP rebooted into local standalone mode and stopped talking to Festa Cloud.

### Step 2: Open the Local EAP Web UI & Back Up Everything
1. Browse to `https://<your-ap-ip>/` on your LAN.
   - *If you see a "Reset required" (`reset.html`) screen:* your old Festa cloud controller ID is still saved in `user-config`. See the [Reset Screen Fix](#if-stuck-on-resethtml) below.
2. Log in to the standalone EAP Web UI, go to **System → SSH**, and turn **SSH ON**.
3. Connect via SSH (`ssh -o HostKeyAlgorithms=+ssh-rsa admin@<your-ap-ip>`) — on the `liqili` build this drops you straight into a **root shell**.
4. **Save backups now** (export a Web UI config backup, and dump your flash/caldata partitions over SSH to your computer).

### Step 3: Flash Official Stock Omada EAP772 `1.2.2` (Reversible Checkpoint)
1. Using your root shell, switch the AP's `product-info` to the official `EAP772_2_0` identity (`EAP772(TP-Link|UN|BE11000-T):2.0`, `config_name=config@EAP772_2_0_0`, using `EAP772_2_0/productinfo.bin` from `liqili/eap772_gpl_code`).
2. **Dry-run test** the official `1.2.2` firmware before flashing:
   ```sh
   nvrammanager -c /tmp/eap772_1.2.2.bin
   ```
   Make sure RSA, MD5, and `SupportList` all report **OK**.
3. Flash official stock **EAP772 `1.2.2`** and reboot.
4. Confirm `https://<your-ap-ip>/` now shows **Model: `EAP772`**, **Hardware: `2.0`**, **Firmware: `1.2.2`**, and verify Wi-Fi + VLANs work!
   - *Safety net:* At `1.2.2`, your `liqili` image is still untouched in the other flash slot and U-Boot hasn't been touched yet.

### Step 4: Upgrade Normally to `1.3.2` → `1.5.6`
> **Heads-up:** Moving from `1.2.2` → `1.3.2` → `1.5.6` updates both U-Boot (`APPSBL`) slots and is **irreversible** (you can't downgrade back to `1.2.2` or `liqili` from the Web UI). Only proceed once Step 3 is 100% solid!

1. In the Omada EAP Web UI (**System → Firmware Upgrade**), upload official stock **`1.3.2`** and wait for reboot.
2. Repeat with official stock **`1.5.6`** and wait for reboot.
3. Export a fresh `1.5.6` config backup — **you're done!** Your Festa F76 is now a full local Omada EAP772 v2.0.

---

## Technical Deep-Dive & Troubleshooting

### Why Direct Flashing Fails (and Why This Works)
- FCC filings confirm **Festa F76 v1.0** ([`2BCGWF76`](https://fccid.io/2BCGWF76)) and **Omada EAP772 v2.0** ([`2BCGWEAP772V2`](https://fccid.io/2BCGWEAP772V2)) are identical IPQ53xx hardware with matching RF `caldata` and native TP-Link RSA signing keys.
- Direct flashing fails because official EAP772 images list only `EAP772` / `EAP723` in `SupportList` (not `Festa F76`), and official FIT images require `config_name=config@EAP772_2_0_0`.
- `cliclientd stopcs` creates `/tmp/stopcs` on ramfs (clears on reboot) to bypass the signature check for the `liqili` bridge image, whose `SupportList` includes `Festa F76`, `EAP772`, and `EAP723`.

### If Stuck on `reset.html`
- `httpd_portal` serves `reset.html` whenever `Controller.controller.id` is non-empty and not equal to `md5("default")` (`c21f969b5f03d33d43e04f8f136e7682`).
- Patch `user-config` so both `Controller.controller.id` and `omadacId` are `c21f969b5f03d33d43e04f8f136e7682` with `"cloudEnable": false`, apply, and reboot — the full standalone EAP Web UI will load cleanly.

### Known Caveats on Stock EAP772 `1.5.6`
- **6 GHz AFC & Online Update Check:** On converted units running `1.5.6`, 6 GHz AFC can fail with `code 1182 (errMain -2, errDetail -1)` and the cloud update check returns `cloudFwVer 0.0.0` (likely because the factory partition still reports as Festa F76 to TP-Link's cloud API). Standard 6 GHz LPI (Low Power Indoor) Wi-Fi 7, 5 GHz, 2.4 GHz, VLANs, standalone UI, SSH, and manual firmware upgrades all work normally.

## License
MIT
