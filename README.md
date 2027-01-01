# SM-S9180 OEM Bootloader Unlock — China hardware + TGY firmware

> **Branch `tgy` (default): SM-S9180 (CHC/China hardware, `dm3q`) running TGY firmware `S9180ZHS8FZF5`**
> A bilingual, step-by-step record of how this device was actually unlocked on 2026-12-31, plus the adapted artifacts and tooling.
>
> **分支 `tgy`（默认分支）：国行 SM-S9180 硬件 + 港版 TGY 固件 `S9180ZHS8FZF5`**
> 本文档中英双语，记录 2026-12-31 在本机上真实完成的解锁流程、适配后的镜像与工具。

---

## Status / 状态

| Field | Value (after unlock) |
|---|---|
| Model | `SM-S9180` (Galaxy S23 Ultra, `dm3q`, China hardware) |
| Firmware / build | TGY `S9180ZHS8FZF5` · `BP4A.251205.006.S9180ZHS8FZF5` (Android 16 / One UI 8.5) |
| Bootloader prop | `ro.boot.bootloader=S9180ZHS4CXG2` (TGY CXG2 LinuxLoader image running from `toolsfv`, not from the `abl` partition) |
| `ro.boot.flash.locked` | **`0`** ✅ |
| `ro.boot.vbmeta.device_state` | **`unlocked`** ✅ |
| `ro.boot.verifiedbootstate` | `orange` (expected after unlock) |
| `ro.boot.ulcnt` | `1` right after unlock; `2` after the second unlock on 2027-01-01 |
| `ro.boot.warranty_bit` | `0` (the unlock itself did not blow the Knox fuse); becomes `1` after flashing the Magisk-patched `init_boot` |
| `ro.boot.bootreason` | `reboot,factory_reset` (unlock wipes userdata) |
| `toolsfv` | **must be restored to the full image (`toolsfv_unlock_full.bin`, 214 blocks) after unlock** — the minimal image has no Odin app, so Download mode flashes and immediately reboots (see Step 8) |
| Root | Magisk `31.1 (31100)` patched `init_boot` (see Step 9); `su -c id` → `uid=0(root) … context=u:r:magisk:s0`, survives reboot |

**Verified on real hardware**: one SM-S9180 (serial logged in private notes). After the process the phone booted Android with `flash.locked=0` and an orange verified-boot state.

> ⚠️ Unlocking wipes all userdata. Back up first. The `tgy` branch is for **CHC hardware flashed with TGY firmware**; other firmware branches (e.g. CHC `ZCS` builds) are maintained separately.

---

## 1. What this is / 这是什么

A port of the **SM-S918B** unlock chain by [`notawhoree/S23-oem-unlock`](https://github.com/notawhoree/S23-oem-unlock) (CVE-2026-25302, original toolsfv method credited to @rabaimor and `keyarr/oems24-audit`) to **SM-S9180 TGY firmware**, using **TGY's own signed `S9180ZHS4CXG2` UEFI** instead of 918B CXGA.

将 918B 的解锁链移植到 **SM-S9180 港版（TGY）固件**，改用 **港版官方签名的 `S9180ZHS4CXG2` UEFI**（而不是 918B 的 CXGA）。

```
XBL → TGY S9180ZHS4CXG2 UEFI (written to `uefi`)
    → QcomBds QuestLoadDebugToolsFv  (CVE-2026-25302)
    → toolsfv partition → unsigned outer FV → our DXE driver
    → driver mounts embedded TGY CXG2 LinuxLoader FV (GUID 046fae99…)
    → LinuxLoader with the legacy OEM unlock gate → OEM unlocking toggle appears
    → blue three-line chooser → long-press Volume Up → Device unlock mode → confirm
    → wipe → flash.locked=0
```

### Why TGY `S9180ZHS4CXG2` and not 918B `CXGA`?

| Item | TGY CXG2 | 918B CXGA | TGY FZF5 (stock) |
|---|---|---|---|
| `uefi.elf` inner FV (QcomBds/FvDxe code) | identical except **13 bytes** (build string) to 918B CXGA | — | FZF5 inner FV is a different build (no `QuestLoadDebugToolsFv`) |
| MBN v7 OEM metadata `anti_rollback_version` (ARB) | **1** | 1 | 1 |
| `QuestLoadDebugToolsFv` / `MountDesiredFVFromPartition` strings | present | present | **removed** |
| `abl` LinuxLoader file (GUID `f536d559…`) | `0x1f3038` bytes, contains legacy | `0x1f3038` bytes, contains legacy | `0x1e3f38` bytes (gate stubbed) |

The `uefi.elf` ARB field lives in the ELF hash segment at `0x2e1000` → OEM metadata v7 at offset `0x40`: `u32 major=2, u32 minor=0, u32 anti_rollback_version=1`. Every S9180 `uefi` build checked (AWD5, AWBE, CXG2, CXGA-equivalent, FZF1, ZK2, FZF5) has **ARB = 1**, identical to the device's `xbl_config.img` (also ARB 1). The TGY CXG2 image was accepted by XBL on the locked FZF5 phone without tripping rollback/warranty.

---

## 2. Repository layout / 仓库结构

```
artifacts/
  uefi_tgy_cxg2_5m.img          5,242,880 B   TGY CXG2 uefi.elf + 0xaf padding (1280 × 4096)
  toolsfv_unlock.bin              647,168 B   minimal toolsfv, 158 × 4096 (driver + CXG2 LinuxLoader-only FV 0x200000)
  toolsfv_unlock_full.bin         876,544 B   full toolsfv, 214 × 4096 (embedded FV 0x3bf000: LinuxLoader + 4 apps incl. Odin)
  uefivarstore_linuxloader.img    524,288 B   stock TGY FZF5 varstore + LoadAutoImageInPILFlag=1 in active stores
tools/
  unlock_tgy.py                               device writer (adapted from upstream unlock.py; prepare / unlock / with-odin)
  unlock_helper.c / unlock_helper_full.c      DXE driver sources (only DYI3_FV_LENGTH changed)
  unlock_helper.efi / unlock_helper_full.efi  compiled driver PEs (LLVM 23.1.7 clang/lld-link, aarch64-pc-win32-coff)
  inner_min.bin / inner_full.bin              embedded FVs
  upstream_orig/                              unmodified upstream driver sources for diff
docs/
  technical-notes.md                          detailed findings & log evidence (bilingual)
  img/                                        screenshots from the successful run
SHA256SUMS
```

### Hashes / 校验和

```
e7c1f1aeaf01b6c26efce28d86c4048b23df141398762ed120efc5d5b07dcfdf  artifacts/uefi_tgy_cxg2_5m.img
17893d4206cb01c439c4b2fbb32078e49d9e051f26a551ab41201e744f11d724  artifacts/toolsfv_unlock.bin
ee759f754ea77d0184adcb104749c9c23c4b66dabaae579543e7ea0ab5a8a809  artifacts/toolsfv_unlock_full.bin
0d5dd3aa123b16b830f5a5f7867a464e0b414c36ef2bb78a8b3b223fe2b4e0c4  artifacts/uefivarstore_linuxloader.img
```

Stock reference hashes on the tested device: `uefi.img` (5 MiB) `222c4ba34d745e5f275057338478b70f4e83920cdfbf259da76d581dd00a3537`; `uefivarstore.img` `ea5bb5833319a1eb…`.

---

## 3. Requirements / 前置条件

- SM-S9180 (CHC hardware) on **TGY `S9180ZHS8FZF5`** (`BP4A.251205.006.S9180ZHS8FZF5`), locked, stock boot chain.
- Working **temporary root** before starting: *DirtyFrag v1.19* (`df.root`) + *diabl0w KernelSU `samsung-v2.2`* manager (`me.weishu.kernelsu`). `su -c id` → `uid=0`.
- USB cable + ADB (`adb devices` shows the phone).
- Battery: upstream asks ≥ 50 %; the unlock step **wipes userdata and reboots twice** — charge first. (This run started at ~28 % while charging.)
- Backups made (see `docs/technical-notes.md` for what was backed up in this run).

---

## 4. Procedure / 操作步骤

> Commands below are the exact operations that succeeded on the tested unit. `tools/unlock_tgy.py` automates the same steps (`prepare`, `unlock`, `with-odin`); the manual commands are given so the process is transparent.

### Step 0 — Backup / 备份

Back up userdata (shared storage + Google account data + app data). The unlock wipes everything.

### Step 1 — Get temporary root / 获取临时 root

Install/open **DirtyFrag v1.19** (`df.root`) and press the exploit button; wait until `adb shell "su -c id"` prints `uid=0 … context=u:r:ksu:s0`. *(After every reboot the temp root is gone — re-open DirtyFrag and press the button again.)*

### Step 2 — `prepare`: flash the three images and set Kparam/sqt / 写入三个镜像并设置 K 参数

```bash
# 1) uefi (5 MiB, 1280 blocks)
adb push artifacts/uefi_tgy_cxg2_5m.img /data/local/tmp/unlock_uefi.img
adb shell "su -c 'dd if=/data/local/tmp/unlock_uefi.img of=/dev/block/by-name/uefi bs=4096 count=1280 conv=fsync'"
adb shell "su -c 'sha256sum /dev/block/by-name/uefi'"
# must print e7c1f1ae…

# 2) toolsfv (minimal, 158 blocks = 0x9e000; the rest of the 2 MiB partition is preserved)
adb push artifacts/toolsfv_unlock.bin /data/local/tmp/unlock_toolsfv.bin
adb shell "su -c 'dd if=/data/local/tmp/unlock_toolsfv.bin of=/dev/block/by-name/toolsfv bs=4096 count=158 conv=fsync'"
# readback: prefix == image, bytes >= 0x9e000 == previous content

# 3) uefivarstore (128 blocks)
adb push artifacts/uefivarstore_linuxloader.img /data/local/tmp/unlock_varstore.img
adb shell "su -c 'dd if=/data/local/tmp/unlock_varstore.img of=/dev/block/by-name/uefivarstore bs=4096 count=128 conv=fsync'"
adb shell "su -c 'sha256sum /dev/block/by-name/uefivarstore'"
# must print 0d5dd3aa…

# 4) Kparam: param block 2304, first 4 bytes DLOW -> DMID
adb exec-out "su -c 'dd if=/dev/block/by-name/param bs=4096 skip=2304 count=1 2>/dev/null'" > kparam.bin
# change bytes 0..3 to "DMID"
adb push kparam_new.bin /data/local/tmp/unlock_kparam.bin
adb shell "su -c 'dd if=/data/local/tmp/unlock_kparam.bin of=/dev/block/by-name/param bs=4096 seek=2304 count=1 conv=fsync'"

# 5) sqt flag
adb shell "su -c 'setprop persist.sqt.activated true; getprop persist.sqt.activated'"
# -> true
```

`python tools/unlock_tgy.py prepare` does all of the above (requires ≥ 50 % battery unless `ALLOW_LOW_BATTERY=1`; it also backs up partitions to `tools/backup_tgy/` first).

### Step 3 — Reboot into the Quest path / 重启进入 Quest 路径

```bash
adb reboot user_quefi_quest
```

Wait ~1–2 min for Android to come back. Check:

```bash
adb shell getprop ro.boot.bootloader
# -> S9180ZHS4CXG2
```

At this point Android's **Developer options shows the "OEM unlocking" toggle** (see `docs/img/01-oem-unlock-option.png`). If `ro.boot.bootloader` is still `S9180ZHS8FZF5`, Kparam/sqt were not applied: the log shows `Current Reset Reason Value : 0x14` and no `USER QUEFI QUEST will be started`.

> Root is lost on every reboot; re-open DirtyFrag if you need `su` again.
> `adb shell dumpsys account` / app data is now still intact until the final unlock wipe.

### Step 4 — `unlock`: install the `quest_param` latch / 写入 quest_param latch

This makes **normal reboots** (PON `0x14`) take the Quest path: `QcomBds step 5 → reset reason 0x41 → Dispatch → toolsfv → driver → LinuxLoader`. Upstream logic (byte-exact):

- `param` offset `0x800000`, size `0x1e8` (the `qparam` block, 4096-block 2048):
  `[0]=1`, `[0x28]=5`, `[0x2c]=0`, `[0x30]=0`, `[0x34]=0xFFFFFFFF`, `[0x38]=0`, `[0x3c]=0`, `[0x13c]=0` (only `0x28` and `0x34..0x37` actually differ from stock).
- `logfs`: the `quest_param` file (FAT12 root entry, long name `quest_param`, cluster 131 → data offset `0x88000` on the tested unit): write the same `0x1e8` bytes, set its directory-entry size from `440` to `488`.

`python tools/unlock_tgy.py unlock` performs the same (after verifying Kparam=DMID and `persist.sqt.activated=true`), then a normal reboot. Manual block writes used in this run:

```
param: block 2048 (0x800000)
logfs: block 136 (0x88000)   [+ dir entry if size needs updating]
```

### Step 5 — Normal reboot check / 普通重启验证

```bash
adb reboot
```

Expected in `/proc/last_kmsg` (XBL log):

```
[QUEST] QuestLoadDebugToolsFv : MountDesiredFVFromPartition returned Success
[QUEST] Current Reset Reason Value : 0x14
[QUEST] quefi will be started
[QUEST] SetResetReason: update resetreason 0x41
FvImage on FvHandle … has the same FvNameGuid 046FAE99-CF2E-49ED-A6A8-A1488B7E80D3
[ ABL ] Loader Build Info: Jul  4 2024 18:29:37        ← TGY CXG2 LinuxLoader
[ ABL ] [OEM]Oem unlock value is 1
[ ABL ] [FRP][OEM] init succeed!
[ AR ] K8,8,8,8,8,8 S4
```
Android comes back with `ro.boot.bootloader=S9180ZHS4CXG2` and the OEM unlocking toggle still present.

### Step 6 — Device Unlock Mode (the real unlock) / 进入设备解锁模式（真正解锁）

> **Key point that confused us first:** the **blue three-line screen** is a **pre-download-mode chooser** (the page *before* Download/Odin mode). It is not Download mode itself and not the unlock screen. The **yellow warning** screen that follows is the actual bootloader-unlock confirmation.
>
> * On the blue screen, **each key does a different thing**:
>   * **Tap Volume Up** → **Download (Odin) mode**
>   * **Long-press Volume Up** → **Device unlock mode** (unlock flow → yellow warning → confirm → wipe)
>   * **Press Volume Down** → **cancel / reboot** (leaves the chooser and restarts the phone)
> * If you press **Power + Volume Down for 7 s** during boot you land on a **red "SS RDX (without Token) — User Preset keys for 7 sec"** screen. That is Samsung's RDX/upload (crash-dump) mode, **not** the unlock mode. Exit with **Volume Down + Power for ~3 s**.
> * `adb reboot bootloader` / KernelSU "reboot to bootloader" does nothing useful on Samsung (there is no fastboot); the phone just reboots to Android (`ro.boot.bootreason=bootloader`). Use the physical keys.

Steps that worked:

1. **Power off** the phone completely.
2. Unplug the USB cable and **wait ~10 seconds**.
3. Press and hold **Volume Up + Volume Down together**, then **plug in the USB cable** to the PC.
4. A **blue screen with three lines** appears (pre-download chooser):
   - **Tap Volume Up**: enter normal **Download (Odin) mode**
   - **Long-press Volume Up**: enter **Device unlock mode** (the unlock flow)  ← this is what we need
   - **Press Volume Down**: **cancel / reboot**
   - (Volume Up: tap = Download, long-press = unlock; Volume Down = cancel)
5. **Long-press Volume Up** → confirmation → **yellow warning screen** (this wipes all data) → confirm.
6. The phone erases userdata, reboots into Android (setup wizard / launcher). First boot takes a few minutes.

### Step 7 — Verify / 验证

```bash
adb shell getprop ro.boot.flash.locked            # 0
adb shell getprop ro.boot.vbmeta.device_state     # unlocked
adb shell getprop ro.boot.verifiedbootstate       # orange
adb shell getprop ro.boot.ulcnt                   # 1 (2 after the second unlock)
adb shell getprop ro.boot.warranty_bit            # 0 (becomes 1 after flashing Magisk-patched init_boot)
adb shell getprop ro.boot.bootloader              # S9180ZHS4CXG2
```

After unlock the user APKs are gone (including DirtyFrag/KSU). The phone is now unlocked; **continue with Step 8** to restore Download mode (full `toolsfv`) and Step 9 for permanent Magisk root. **Do not** flash stock FZF5 `BL`/`uefi`/`abl`/`toolsfv`/`uefivarstore`/`param`/`logfs` and do not install OTAs while using this chain — reading upstream notes: that loses the chain and may re-lock/soft-brick.

### Step 8 — Restore full `toolsfv` so Download/Odin mode works again / 写回完整版 toolsfv，恢复下载模式

> **This step was missing from the first write-up.** `prepare`/`unlock` write the **minimal** `toolsfv_unlock.bin` (158 blocks, LinuxLoader only, **no Odin app**). On that image, tapping Volume Up on the blue chooser enters Download mode for a split second and the phone immediately reboots. After unlock, write the **full** image back:

```bash
# root required (DirtyFrag + KernelSU temp root is enough)
adb push artifacts/toolsfv_unlock_full.bin /data/local/tmp/unlock_full_toolsfv.bin
adb shell "su -c 'sha256sum /data/local/tmp/unlock_full_toolsfv.bin'"
# must print ee759f754ea77d0184adcb104749c9c23c4b66dabaae579543e7ea0ab5a8a809
adb shell "su -c 'dd if=/data/local/tmp/unlock_full_toolsfv.bin of=/dev/block/by-name/toolsfv bs=4096 count=214 conv=fsync'"
adb shell "su -c 'sync'"
# readback: first 876544 bytes must equal the file, the rest of the 2 MiB partition is preserved
adb exec-out "su -c 'dd if=/dev/block/by-name/toolsfv bs=4096 count=512 2>/dev/null'" > toolsfv_after.img
adb reboot
```

`python tools/unlock_tgy.py with-odin` does the same (it checks `flash.locked=0`, `vbmeta.device_state=unlocked`, `param[0:4]=0` first, backs up and verifies the readback). After the reboot, tapping Volume Up on the blue chooser enters real Download/Odin mode (full TGY CXG2 FV with LinuxLoader + Odin + Cryptest + QuestSOD + QuestUSB).

### Step 9 — Permanent root with Magisk (optional) / 永久 root（Magisk，可选）

1. Patch `init_boot.img` from the AP package with Magisk v31.1 (the phone is Android 16 GKI: the ramdisk lives in `init_boot`, `boot.img` is kernel-only and stays untouched). Use Magisk's `boot_patch.sh` with the ARM64 `magiskboot`/`magiskinit`/`magisk`/`init-ld` from the APK; the result is an 8,388,608-byte image (header differs only in `ramdisk_size`).
2. Rebuild the AP `tar.md5` the way Magisk's `TarProcessor` does: `boot.img.lz4` → stock uncompressed `boot.img`, `init_boot.img.lz4` → Magisk-patched uncompressed `init_boot.img`, `userdata.img.lz4` skipped, all other entries copied byte-for-byte, then append `"<md5>  <tar name>\n"`.
3. In Odin put **only** the patched AP in the AP slot (BL/CP/CSC empty), flash, let it boot (a data wipe may be requested — accept).
4. Install the Magisk app (v31.1). After the first boot `magiskd` is running; `adb shell su -c id` shows `uid=0(root) … context=u:r:magisk:s0` and root survives reboots. First `su` call may show `Permission denied` until the Superuser entry is granted.

Flashing the unsigned `init_boot` trips the Knox warranty bit: `ro.boot.warranty_bit` becomes `1` (irreversible). The bootloader stays unlocked (`flash.locked=0`, `verifiedbootstate=orange`), `ulcnt=2`.

> **Do NOT use the KernelSU "reboot to download mode" / `adb reboot bootloader` option on this chain.** It does not enter Download mode; on 2027-01-01 this triggered a boot loop, and after two reboots the phone fell into recovery and **re-locked** (`flash.locked=1`, `vbmeta.device_state=locked`, green). Recovery → wipe data did not clear it. The fix was to redo the unlock: temp root → `adb reboot user_quefi_quest` → the OEM unlocking toggle reappears (KnoxGuard `Prenormal`/`Checking` clears after a while) → enable it → blue chooser → **long-press** Volume Up → yellow warning → confirm → wipe. Then immediately write the full `toolsfv` (Step 8) so Download mode is available again.

---

## 5. FAQ / 常见问题

**Q: Why did the first reboot after writing `uefi` show `MountDesiredFVFromPartition returned Invalid Parameter`?**
Because `toolsfv` was still stock (no `_FVH` outer FV). The TGY CXG2 UEFI was already running (XBL log showed `[QUEST]` and `UEFI Ver 6.0.240704…`). After writing `toolsfv_unlock.bin` the call returns `Success`.

**Q: Why did `ro.boot.bootloader` remain `S9180ZHS8FZF5` on the first tries?**
`ro.boot.bootloader` reflects the SBL/LinuxLoader build actually booted. With TGY CXG2 `uefi` but without `Kparam=DMID` + `persist.sqt.activated=true`, QcomBds did not enter Quest (`Reset Reason 0x14`, no `USER QUEFI QUEST will be started`) and the stock FZF5 `abl` (Loader Build Info `Jun 15 2026`) booted Android. After Kparam+sqt it enters Quest: `Reset Reason 0x51 → USER QUEFI QUEST will be started → SetResetReason 0x41 → 046fae99 FvImage → CXG2 LinuxLoader (Jul 4 2024)`, and `ro.boot.bootloader` becomes `S9180ZHS4CXG2`.

**Q: Does `uefi` ARB/rollback stop the downgrade?**
No. We parsed the Qualcomm MBN v7 hash-segment OEM metadata (`anti_rollback_version`) for TGY CXG2 `uefi.elf`: **1**; device `xbl_config.img` and every S9180 `uefi.elf` (AWD5/AWBE/CXG2/FZF1/ZK2/FZF5) are also **1**. XBL accepted the TGY CXG2 image on the FZF5 phone (locked, green) without tripping anything. Details and the parser logic in `docs/technical-notes.md`.

**Q: Are the international (918B) offsets different from TGY?**
The UEFI inner FV code is **identical** between TGY CXG2 and 918B CXGA (only 13 bytes of build string differ; whole `uefi.elf` differs 2.6 % = certificates/hashes). LinuxLoader (`abl`) differs ~11 % between TGY and 918B builds (build date/strings) but the chain never writes the `abl` partition — it embeds TGY CXG2's own LinuxLoader file (`f536d559…`, `0x1f3038` B) inside `toolsfv` and loads it through the CVE-2026-25302 path. The only binary offset that needed adapting was the DXE driver's embedded-FV length constant (`0x1e0000 → 0x200000` min, `0x3b7000 → 0x3bf000` full) because TGY's LinuxLoader file is `0x13000` bytes larger than 918B DYI3's. Everything else is GUID/structure driven (`c4be3b58…`, `046fae99…`, `f536d559…`).

**Q: Why is `uefivarstore_linuxloader.img` different from upstream?**
Upstream's patcher expects `DefaultBDSBootApp=QuestUSB` in the stock varstore. The TGY FZF5 varstore (`ea5bb583…`) has no such variable (active stores hold `MTC/QuestFVFlashed/BSPowerCycles`). Our image only appends `LoadAutoImageInPILFlag=1` (DWORD 1) to both active stores (`0x2000`, `0x19000`) under the Samsung GUID parent and a new EFI_GLOBAL parent, and updates the four `DStr` CRC pointers (`0xe14cf929→0x82850028`, `0xb344a968→0x6e19373d`). 172 bytes changed, all inside the allowed ranges.

**Q: `QuestSetVariableForFVflashed : SetVariable(Warning Unknown Glyph)` — is that fatal?**
No: it was present in every boot that reached `MountDesiredFVFromPartition returned Success`, including the successful Quest boot and the boot that showed the OEM unlocking toggle. It is `EFI_WARN_UNKNOWN_GLYPH` (status 7) from SetVariable and did not stop the flow.

**Q: Why does Download mode flash for a moment and then reboot?**
Because the minimal `toolsfv_unlock.bin` written by `prepare`/`unlock` contains only LinuxLoader — no Odin app. Tap Volume Up on the blue chooser enters Download mode, the FV has nothing to run, and the phone reboots. Write `toolsfv_unlock_full.bin` (214 blocks) as in Step 8 and reboot once; Download mode then stays up.

**Q: The phone re-locked after a boot loop / recovery wipe — what now?**
`ro.boot.flash.locked=1`, `vbmeta.device_state=locked`, `verifiedbootstate=green`, but `ro.boot.bootloader` is still `S9180ZHS4CXG2` and `ulcnt` is still `1`, so the Quest chain is intact. Redo the unlock: get temp root (DirtyFrag), run `adb reboot user_quefi_quest` (or the `prepare`/`unlock` latch), wait for the OEM unlocking toggle in Developer options, enable it, then blue chooser → **long-press Volume Up** → yellow warning → confirm. After the wipe, restore full `toolsfv` first (Step 8).

**Q: After flashing Magisk, does the warranty bit change?**
Yes: `ro.boot.warranty_bit` goes `0 → 1` (irreversible). `flash.locked` stays `0`, `verifiedbootstate` stays `orange`, and `ro.boot.ulcnt` becomes `2`.

---

## 6. Credits & provenance / 致谢与来源

- Upstream chain: [`notawhoree/S23-oem-unlock`](https://github.com/notawhoree/S23-oem-unlock) — CVE-2026-25302, `QcomBds QuestLoadDebugToolsFv` path, `unlock_helper*.c` DXE driver, `build.py`/`unlock.py`.
- Original toolsfv method & CVE analysis: @rabaimor, `keyarr/oems24-audit`.
- Qualcomm MBN v7 OEM metadata (`anti_rollback_version`) layout: `CrackerCat/arb_inspector`, `syedinsaf/arbscan`.
- TGY `S9180ZHS4CXG2` firmware images (official Samsung BL package), TGY FZF5 stock dumps taken from the author's own SM-S9180.

No license file was present in the upstream repository; this repository is a research record and adaptation for SM-S9180 TGY. Use at your own risk — wrong images in `uefi`/`toolsfv` can leave a phone without Android or Download mode.

---

## 中文版

# SM-S9180 国行硬件 + 港版 TGY 固件 OEM 解锁（`tgy` 分支）

### 状态

- 机型：`SM-S9180`（国行硬件，`dm3q`），系统 TGY `S9180ZHS8FZF5`（`BP4A.251205.006.S9180ZHS8FZF5`）。
- 解锁后：`ro.boot.bootloader=S9180ZHS4CXG2`，`ro.boot.flash.locked=0`，`ro.boot.vbmeta.device_state=unlocked`，`ro.boot.verifiedbootstate=orange`，`ro.boot.ulcnt=1`，`ro.boot.warranty_bit=0`（解锁本身未熔断 Knox；后续刷未签名固件会熔断）。
- 解锁会清空用户数据，务必先备份。

### 原理

```
XBL → 写入 uefi 分区的 TGY S9180ZHS4CXG2 UEFI（带 QuestLoadDebugToolsFv）
    → QcomBds QuestLoadDebugToolsFv（CVE-2026-25302）
    → 读取 toolsfv 分区中未签名的外层 FV → 我们的 DXE driver
    → driver 挂载内嵌的 TGY CXG2 LinuxLoader FV（GUID 046fae99…）
    → 带旧版 OEM 解锁门的 LinuxLoader → 开发者选项出现 OEM 解锁
    → 蓝色三行选择页（下载模式前置页）→ 长按音量上 → Device unlock mode → 黄色警告确认
    → 清数据 → flash.locked=0
```

**为什么用港版 `S9180ZHS4CXG2`**：它的 `uefi.elf` 内层 FV 与 918B CXGA 仅差 13 字节（构建字符串），有 `QuestLoadDebugToolsFv` 与 `MountDesiredFVFromPartition`；其 `abl` 里的 LinuxLoader 文件（GUID `f536d559…`，`0x1f3038` 字节）也保留旧版 `Oem unlock value`/`Unlock buffer Allocate` 解锁门。而 FZF5 把两处都删了。

**ARB（anti-rollback）**：解析 `uefi.elf` 的 ELF hash segment（0x2e1000）→ OEM metadata v7（段内 0x40）：`major=2, minor=0, anti_rollback_version=1`。TGY CXG2 = 1；设备 `xbl_config.img` = 1；历版 S9180 `uefi.elf`（AWD5/AWBE/CXG2/ZK2/FZF5）全部 = 1。真机上 XBL 接受了 TGY CXG2 的 uefi，没有触发回滚/熔断。

**与国际版差异**：UEFI 代码段两边一致（不是内核那种“同漏洞不同偏移”的情况）。LinuxLoader 在 TGY 与 918B 间差 ~11%（构建日期/字符串），但本流程**不写 abl 分区**，只把 TGY CXG2 的 LinuxLoader 原样嵌进 toolsfv 通过 CVE 路径加载。唯一需要适配的偏移是 DXE driver 里内嵌 FV 长度常量：min `0x1e0000 → 0x200000`、full `0x3b7000 → 0x3bf000`（TGY 的 LinuxLoader 文件比 918B DYI3 大 `0x13000` 字节）。其余全部按 GUID/结构定位。`unlock_helper.c` 与上游 diff 各只有这一行。

### 文件（`artifacts/`）

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `uefi_tgy_cxg2_5m.img` | 5,242,880 (1280×4096) | `e7c1f1ae…7dcfdf` |
| `toolsfv_unlock.bin`（min，158 块） | 647,168 | `17893d42…11d724` |
| `toolsfv_unlock_full.bin`（full，214 块） | 876,544 | `ee759f75…a8a809` |
| `uefivarstore_linuxloader.img`（128 块） | 524,288 | `0d5dd3aa…b4e0c4` |

（完整哈希见 `SHA256SUMS`。设备原厂值：`uefi` `222c4ba3…`，`uefivarstore` `ea5bb583…`。）

### 步骤

**0. 备份**：解锁会清空全部数据（本次提前备份了共享存储、Google 账号数据 2.78 GB、各 app 数据）。

**1. 临时 root**：安装并打开 DirtyFrag v1.19（`df.root`）+ diabl0w KernelSU samsung-v2.2 manager，点提权，`adb shell "su -c id"` 出现 `uid=0`。重启后失效，每次重启都要重新点。

**2. 写镜像 + 设参数（prepare）**

```bash
adb push artifacts/uefi_tgy_cxg2_5m.img /data/local/tmp/unlock_uefi.img
adb shell "su -c 'dd if=/data/local/tmp/unlock_uefi.img of=/dev/block/by-name/uefi bs=4096 count=1280 conv=fsync'"
# 读回 sha256 应为 e7c1f1ae…
adb push artifacts/toolsfv_unlock.bin /data/local/tmp/unlock_toolsfv.bin
adb shell "su -c 'dd if=/data/local/tmp/unlock_toolsfv.bin of=/dev/block/by-name/toolsfv bs=4096 count=158 conv=fsync'"
adb push artifacts/uefivarstore_linuxloader.img /data/local/tmp/unlock_varstore.img
adb shell "su -c 'dd if=/data/local/tmp/unlock_varstore.img of=/dev/block/by-name/uefivarstore bs=4096 count=128 conv=fsync'"
# Kparam：param 第 2304 块前 4 字节 DLOW -> DMID
# sqt：
adb shell "su -c 'setprop persist.sqt.activated true'"
```

（也可用 `python tools/unlock_tgy.py prepare`，它还会先备份分区；默认要求电量 ≥50%，可设 `ALLOW_LOW_BATTERY=1`。）

**3. 重启进 Quest**：`adb reboot user_quefi_quest`，等 1–2 分钟，`getprop ro.boot.bootloader` 应为 `S9180ZHS4CXG2`，开发者选项里出现 **OEM 解锁** 开关（见 `docs/img/01-oem-unlock-option.png`）。若仍是 `S9180ZHS8FZF5`，说明 Kparam/sqt 没生效（日志里 Reset Reason 0x14、没有 `USER QUEFI QUEST will be started`）。重启后 root 会掉，需要再点 DirtyFrag。

**4. quest_param latch（unlock）**：让**普通重启**（PON 0x14）也走 Quest：`Reset reason 0x14 → step5 → 0x41 → Dispatch → toolsfv → driver → LinuxLoader`。

- `param` 偏移 `0x800000` 的 0x1e8 字节（qparam，4096 块 2048）：`[0]=1`、`[0x28]=5`、`[0x2c]=0`、`[0x30]=0`、`[0x34]=0xFFFFFFFF`、`[0x38]=0`、`[0x3c]=0`、`[0x13c]=0`（实际只改了 0x28 与 0x34..0x37）。
- `logfs` 里的 `quest_param` 文件（FAT12 根目录长名 `quest_param`，簇 131 → 实测偏移 `0x88000`）：写入同样 0x1e8 字节，目录项 size 440 → 488。

（`python tools/unlock_tgy.py unlock` 等价，然后普通重启。）

**5. 普通重启验证**：`adb reboot`。`/proc/last_kmsg` 的 XBL 段应出现：

```
[QUEST] Current Reset Reason Value : 0x14
[QUEST] quefi will be started
[QUEST] SetResetReason: update resetreason 0x41
FvImage on FvHandle … has the same FvNameGuid 046FAE99-…
[ ABL ] Loader Build Info: Jul  4 2024 18:29:37    ← TGY CXG2 LinuxLoader
[ ABL ] [OEM]Oem unlock value is 1
```

Android 回来后 `ro.boot.bootloader=S9180ZHS4CXG2`，OEM 解锁开关仍在。

**6. 进入 Device Unlock Mode（真正解锁）—— 关键操作**

> ⚠️ 我们先踩过的坑：
> - **三行蓝屏是“下载模式的前置选择页”**，它本身既不是下载模式也不是解锁界面；在这个界面上三个按键动作各不相同：**点按音量上 → 进入下载（Odin）模式**；**长按音量上 → 进入解锁流程（Device unlock mode）**；**按音量下 → 取消/重启**。黄色警告界面才是解锁确认。
> - 开机时同时按住 **电源 + 音量下 7 秒** 会进入红色 **“SS RDX (without Token) — User Preset keys for 7 sec”** 界面。那是三星的 RDX/上传（崩溃转储）模式，**不是**解锁模式。**音量下 + 电源 3 秒**退出。
> - `adb reboot bootloader` 或 KernelSU 的“重启到 bootloader”在三星上没用（没有 fastboot，只会普通重启回 Android）。

正确步骤（实测成功）：

1. 手机**完全关机**。
2. **拔掉数据线，等约 10 秒**。
3. 同时按住 **音量上 + 音量下**，再**插入数据线**连到电脑。
4. 出现**蓝色三行界面**（下载模式前置选择页）：
   - **点按音量上：进入下载（Odin）模式**
   - **长按音量上：进入 Device unlock mode（设备解锁模式 → 解锁流程）** ← 要选这个
   - **按音量下：取消 / 重启**
   - （音量上：点按 = 下载，长按 = 解锁；音量下 = 取消）
5. **长按音量上** → 确认 → **黄色警告界面**（提示会清空数据）→ 确认。
6. 手机清除 userdata → 重启进 Android（首次开机要几分钟）。

**7. 验证**

```bash
adb shell getprop ro.boot.flash.locked            # 0
adb shell getprop ro.boot.vbmeta.device_state     # unlocked
adb shell getprop ro.boot.verifiedbootstate       # orange
adb shell getprop ro.boot.ulcnt                   # 1（第二次解锁后为 2）
adb shell getprop ro.boot.warranty_bit            # 0（刷 Magisk 修补的 init_boot 后变 1）
adb shell getprop ro.boot.bootloader              # S9180ZHS4CXG2
```

解锁后原 app（包括 DirtyFrag/KSU）已被清空；手机已是解锁状态。**接着做第 8 步**写回完整版 `toolsfv` 恢复下载模式，第 9 步刷 Magisk 永久 root。**不要**再刷 FZF5 的 `BL`/`uefi`/`abl`/`toolsfv`/`uefivarstore`/`param`/`logfs`，不要装 OTA——会丢失这条链并可能回锁/变砖。

**8. 写回完整版 toolsfv，恢复下载模式（原文档漏掉的关键一步）**

> `prepare`/`unlock` 写的是**精简版** `toolsfv_unlock.bin`（158 块，只有 LinuxLoader，**没有 Odin app**）。所以三行蓝屏上点按音量上会“闪一下下载模式就重启”。解锁完成后必须把**完整版**写回去：

```bash
# 需要 root（DirtyFrag + KernelSU 临时 root 即可）
adb push artifacts/toolsfv_unlock_full.bin /data/local/tmp/unlock_full_toolsfv.bin
adb shell "su -c 'sha256sum /data/local/tmp/unlock_full_toolsfv.bin'"
# 应为 ee759f754ea77d0184adcb104749c9c23c4b66dabaae579543e7ea0ab5a8a809
adb shell "su -c 'dd if=/data/local/tmp/unlock_full_toolsfv.bin of=/dev/block/by-name/toolsfv bs=4096 count=214 conv=fsync'"
adb shell "su -c 'sync'"
# 读回 2 MiB：前 876544 字节应等于该文件，其余尾部保持不变
adb exec-out "su -c 'dd if=/dev/block/by-name/toolsfv bs=4096 count=512 2>/dev/null'" > toolsfv_after.img
adb reboot
```

`python tools/unlock_tgy.py with-odin` 等价（会先检查 `flash.locked=0`、`vbmeta.device_state=unlocked`、`param[0:4]=0`，备份并校验读回）。重启后点按音量上即可进入真正的 Download/Odin 模式（完整 TGY CXG2 FV：LinuxLoader + Odin + Cryptest + QuestSOD + QuestUSB）。

**9. 永久 root：Magisk v31.1 修补 `init_boot`（可选）**

1. 本机是 Android 16 GKI：ramdisk 在 `init_boot`（8 MiB），`boot.img` 只有 kernel 不用动。用 Magisk v31.1 的 `boot_patch.sh` + APK 内 ARM64 的 `magiskboot/magiskinit/magisk/init-ld` 在手机上修补原厂 `init_boot.img`，得到 8,388,608 字节镜像（头部只有 `ramdisk_size` 变化：1747593 → 1326116）。
2. 按 Magisk `TarProcessor` 的逻辑重打包 AP `tar.md5`：`boot.img.lz4` → 原厂未压缩 `boot.img`，`init_boot.img.lz4` → 修补后未压缩 `init_boot.img`，跳过 `userdata.img.lz4`，其余条目逐字节拷贝，末尾追加 `"<md5>  <tar 文件名>\n"`。
3. Odin 里**只**把修补后的 AP 放进 AP 槽（BL/CP/CSC 留空）刷入，按提示清数据后开机。
4. 安装 Magisk v31.1 App。开机后 `magiskd` 已在运行，`adb shell su -c id` 输出 `uid=0(root) … context=u:r:magisk:s0`，**重启不掉**（不需要 DirtyFrag）。首次 `su` 若提示 `Permission denied`，在 Magisk App 的超级用户页给 `Shell` 授权即可。

刷未签名的 `init_boot` 会熔断 Knox：`ro.boot.warranty_bit` 变 `1`（不可逆），`ro.boot.ulcnt` 变 `2`；`flash.locked` 仍为 `0`、`verifiedbootstate` 仍为 `orange`。

> **不要在 KernelSU 管理器里点“重启到下载模式”，也不要用 `adb reboot bootloader`。** 在这条链上它进不了下载模式：2027-01-01 实测会连续重启，两次后掉进 recovery，清数据后手机**回锁**（`flash.locked=1`、`vbmeta.device_state=locked`、green）。恢复方法是重新走解锁：临时 root → `adb reboot user_quefi_quest` → 等 `knox.kg.state` 从 `Prenormal` 变 `Checking`、开发者选项出现 OEM 解锁并打开 → 三行蓝屏**长按音量上** → 黄色警告确认 → 清数据；解锁后立刻按第 8 步写回完整版 `toolsfv`。

### 常见问题（中文）

- **第一次只写 uefi 时报 `MountDesiredFVFromPartition returned Invalid Parameter`**：因为 `toolsfv` 还是原厂（没有 `_FVH` 外层 FV）。此时 TGY CXG2 UEFI 其实已运行（日志有 `[QUEST]`、`UEFI Ver 6.0.240704…`）；写入 toolsfv 后变 `Success`。
- **`ro.boot.bootloader` 一直是 `S9180ZHS8FZF5`**：因为 `ro.boot.bootloader` 反映实际启动的 SBL/LinuxLoader 版本。只写 uefi/toolsfv/varstore 时，没设 `Kparam=DMID` + `persist.sqt.activated=true`，QcomBds 不进 Quest（`Reset Reason 0x14`，无 `USER QUEFI QUEST will be started`），由原厂 FZF5 `abl`（`Jun 15 2026`）启动 Android。补上 Kparam+sqt 后进入 Quest：`Reset Reason 0x51 → USER QUEFI QUEST will be started → SetResetReason 0x41 → 046fae99 FvImage → CXG2 LinuxLoader（Jul 4 2024）`，`ro.boot.bootloader` 变成 `S9180ZHS4CXG2`。
- **`QuestSetVariableForFVflashed : SetVariable(Warning Unknown Glyph)`**：`EFI_WARN_UNKNOWN_GLYPH`（status 7），在所有 `MountDesiredFVFromPartition returned Success` 的启动里都出现（包括成功进入 Quest 并显示 OEM 开关的那次），不致命。
- **为什么 varstore 和上游不一样**：上游要改 `DefaultBDSBootApp=QuestUSB`，而 TGY FZF5 的 varstore（`ea5bb583…`）根本没有这个变量；我们只对两个 active store（0x2000/0x19000）追加 `LoadAutoImageInPILFlag=1`（Samsung GUID parent + EFI_GLOBAL parent），并更新 4 个 `DStr` CRC 指针（`0xe14cf929→0x82850028`、`0xb344a968→0x6e19373d`），共改 172 字节，全部在允许范围内。
- **区域差异会不会导致偏移不对**：UEFI 代码完全相同（内层 FV 仅差 13 字节构建串）；LinuxLoader 在 TGY/918B 间差 11% 但本流程不写 abl 分区，用的是 TGY CXG2 自己的 LinuxLoader 文件，嵌在 toolsfv 里。唯一需改的常量是驱动里内嵌 FV 长度（min 0x200000 / full 0x3bf000），已在两份 C 源码中改好并经反汇编确认（`cmp x8, #0x200, lsl #12` / `#0x3bf, lsl #12`）。
- **为什么点按音量上进入下载模式会一闪而过然后重启？** 因为 `prepare`/`unlock` 写的是精简版 `toolsfv_unlock.bin`（只有 LinuxLoader，没有 Odin app）。按第 8 步写回 `toolsfv_unlock_full.bin`（214 块）并重启一次即可。
- **手机回锁了怎么办？** 只要 `ro.boot.bootloader` 仍是 `S9180ZHS4CXG2`、`ulcnt` 还在，Quest 链就还在：重新拿临时 root → `adb reboot user_quefi_quest` → 打开 OEM 解锁开关 → 长按音量上确认解锁。解锁后先写完整版 `toolsfv`。
- **刷 Magisk 后保修位变了吗？** 变了：`ro.boot.warranty_bit` 从 `0` 变 `1`（不可逆）；`flash.locked=0`、`verifiedbootstate=orange` 不变，`ro.boot.ulcnt` 变 `2`。

### 致谢

- 上游链路：[`notawhoree/S23-oem-unlock`](https://github.com/notawhoree/S23-oem-unlock)（CVE-2026-25302、`unlock_helper*.c`、`unlock.py`）；原始 toolsfv 方法与漏洞分析：@rabaimor、`keyarr/oems24-audit`。
- Qualcomm MBN v7 OEM metadata（`anti_rollback_version`）布局参考：`CrackerCat/arb_inspector`、`syedinsaf/arbscan`。
- 更详细的技术笔记、日志证据与构建/校验细节见 `docs/technical-notes.md`。
