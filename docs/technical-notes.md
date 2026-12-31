# Technical notes / 技术笔记 — SM-S9180 TGY (S9180ZHS8FZF5) unlock run

This file records the engineering evidence behind the `tgy` branch. Dates are 2026-12-31 (local, Asia/Shanghai). Device serial omitted.

## 1. Device before / after

| | Before | After unlock |
|---|---|---|
| `ro.boot.bootloader` | `S9180ZHS8FZF5` | `S9180ZHS4CXG2` |
| `ro.boot.flash.locked` | `1` | `0` |
| `ro.boot.vbmeta.device_state` | `locked` | `unlocked` |
| `ro.boot.verifiedbootstate` | `green` | `orange` |
| `ro.boot.ulcnt` | `0` | `1` |
| `ro.boot.warranty_bit` | `0` | `0` |
| `ro.boot.bootreason` | — | `reboot,factory_reset` |
| userdata | intact | wiped |

Temporary root (DirtyFrag v1.19 + diabl0w KernelSU samsung-v2.2, `context=u:r:ksu:s0`) worked at every stage before unlock; it is lost after each reboot and after the wipe.

## 2. Images written to partitions (dd, 4 KiB blocks)

| Partition | File | Blocks | Bytes | SHA-256 written = read back |
|---|---|---:|---:|---|
| `uefi` | `artifacts/uefi_tgy_cxg2_5m.img` | 1280 | 5,242,880 | `e7c1f1aeaf01b6c26efce28d86c4048b23df141398762ed120efc5d5b07dcfdf` |
| `toolsfv` | `artifacts/toolsfv_unlock.bin` | 158 | 647,168 | prefix `17893d4206cb01c4…`; tail ≥ `0x9e000` preserved; whole-partition sha after write `4df4a9a0617acb18…` |
| `uefivarstore` | `artifacts/uefivarstore_linuxloader.img` | 128 | 524,288 | `0d5dd3aa123b16b830f5a5f7867a464e0b414c36ef2bb78a8b3b223fe2b4e0c4` |
| `param` block 2304 | Kparam sector (DLOW→DMID, 3 bytes changed) | 1 | 4,096 | magic `DMID` |
| `param` block 2048 | qparam latch (`0x1e8` at 0x800000) | 1 | 4,096 | `[0x28]=5`, `[0x34]=0xFFFFFFFF` |
| `logfs` block 136 | quest_param data at `0x88000` | 1 | 4,096 | same latch bytes; FAT entry size updated to 488 |
| `persist.sqt.activated` | `setprop persist.sqt.activated true` | — | — | reads `true` |

Stock hashes saved before writing: `uefi.img` `222c4ba3…`; `uefivarstore.img` `ea5bb583…`; `toolsfv.img` `3dce34d1…` (two Samsung "SignerVer02" containers, first at 0x90000 "SM-S9180_CHN_TGY_QKEY2…quest.fv", second at 0xa0000 "FAT0_S9180FAU1AWA3" 2023-01-10). Full stock dumps were captured to host before writing.

`abl`, `xbl`, `xbl_config`, `persistent`, `devinfo`, `misc` were **not** modified. On the successful boot `abl.img` partition hash remained the stock value `6fc2c07c…` (the loader running is the embedded TGY CXG2 LinuxLoader file, not the abl partition).

## 3. Boot-by-boot evidence (`/proc/last_kmsg` XBL/ABL log)

| # | State on device when rebooted | Key log lines | Result |
|---|---|---|---|
| 1 | `uefi` = TGY CXG2 only; toolsfv/varstore stock; Kparam DLOW; sqt unset | `[QUEST] QuestLoadDebugToolsFv : MountDesiredFVFromPartition returned **Invalid Parameter**`; `Current Reset Reason Value : 0x14`; `ABL Loader Build Info: Jun 15 2026 17:48:37` | stock FZF5 ABL → Android. `ro.boot.bootloader` still FZF5. `warranty_bit=0`, `flash.locked=1`. **CXG2 UEFI accepted by XBL, Quest code ran.** |
| 2 | + `toolsfv` min + `uefivarstore`; Kparam still DLOW; sqt unset | `MountDesiredFVFromPartition returned **Success**`; `QuestSetVariableForFVflashed : SetVariable(Warning Unknown Glyph)`; `Reset Reason 0x14`; `Loader Build Info: Jun 15 2026` | stock FZF5 ABL → Android. param untouched (RLOP state at 0x400000 all zero). |
| 3 | + `Kparam=DMID` + `persist.sqt.activated=true` | `Reset Reason Value : 0x51`; **`USER QUEFI QUEST will be started`**; `quest_write_to_logfs_file: DeleteFile`; **`SetResetReason: update resetreason 0x41`**; `FvImage on FvHandle … same FvNameGuid 046FAE99…`; `UEFI Total : 4550 ms`; **`Loader Build Info: Jul  4 2024 18:29:37`**; `[ABL] BootReason: 0`; `[ABL] IsUnlocked : (0)`; `AUTHENTICATE Succeed Vbmeta/Kernel(boot)/Dtbo/Vendor_boot/Init_boot`; `sec_update_cmdline: QUEST TOKEN FAIL` | **CXG2 QcomBds → our DXE driver → embedded TGY CXG2 LinuxLoader → Android**. `ro.boot.bootloader=S9180ZHS4CXG2`. `logfs:quest_param` field at 0x28 written `0x08` by Quest code. **OEM unlocking toggle visible in Developer options (screenshot `docs/img/01-oem-unlock-option.png`).** |
| 4 | + `quest_param` latch installed (param block 2048 + logfs block 136), normal `adb reboot` | `Reset Reason Value : 0x14`; `quefi will be started`; `SetResetReason: update resetreason 0x41`; `FvImage … same FvNameGuid 046FAE99…`; `Loader Build Info: Jul  4 2024 18:29:37`; `BootReason: 0`; `[OEM]Oem unlock value is 1`; `[FRP][OEM] init succeed!`; `[AR] K8,8,8,8,8,8 S4`; AVB green | normal reboot works through latch; still locked; OEM toggle still present. |
| 5 | Key experiments that are **not** the unlock mode | `[KEY] ODIN Mode!` (`Launching odin`, `Pressed Volume Up!!`, `Press Volume Down!!`) → Download mode; `collect_rr_data : upload_cause = User press reset keys for 7 sec`, `RDX is locked. … skip [dram_cs0] files in case of RDX_LOCK`, `Upload Cause = (cafebabe)` → red **SS RDX (without Token) — User Preset keys for 7 sec** screen; `adb reboot bootloader` → `ro.boot.bootreason=bootloader`, kernel `reboot requested reason=bootloader`, init `Writing BCB cmd: bootonce-bootloader … failed to write /dev/block/by-name/misc: Operation not permitted` → simply rebooted to Android | exit SS RDX with **Vol Down + Power ~3 s**; `adb reboot bootloader` is useless on Samsung (no fastboot). |
| 6 | Physical key combo: power off, unplug USB, wait ~10 s, hold **Vol Up + Vol Down**, plug USB → **blue three-line chooser screen (pre-download page; Vol Up/Down pick the branch: long-press Vol Up → Device unlock mode, Vol Down → Continue into Download/Odin mode)** → **long-press Vol Up** → yellow warning → confirm | device rebooted to recovery (`adb devices` showed `recovery`), then wipe/reboot | **Unlocked**: `flash.locked=0`, `vbmeta.device_state=unlocked`, `verifiedbootstate=orange`, `ulcnt=1`, `warranty_bit=0`, bootloader `S9180ZHS4CXG2`; userdata wiped (apps incl. DirtyFrag/KSU gone; no `su`). Screenshot `docs/img/03-after-unlock-home.png`. |

Note: the "red SS RDX" screen was the user's "strange interface" after long-pressing Vol Down + Power; it is the RDX/upload crash-dump mode with `DebugLevel : 0x44494d44` (`DMID`) and `ForceUploadFlag : 0`, not a boot failure.

## 4. Firmware comparison (why TGY CXG2 works)

All values from the BL packages extracted locally; `uefi.elf` is ELF64 with three phdrs: ph0 PT_NULL (0xe8), ph1 PT_LOAD (off 0x1000, vaddr 0xa7000000, filesz 0x2e0000), ph2 PT_NULL (off 0x2e1000, filesz 0xf38 = MBN hash segment).

| Image | Inner FV size | vs TGY CXG2 | `QuestLoadDebugToolsFv` | `[QUEST]` strings | LinuxLoader file (GUID f536d559…) | `uefi` ARB | `abl` ARB (= package Bit) |
|---|---:|---:|---|---:|---|---:|---:|
| TGY `S9180ZHS4CXG2` (2024-07) | 4,583,432 | — | yes | 88 | `0x1f3038`, legacy gate present | **1** | 4 |
| 918B `S918BXXS6CXGA` | 4,583,432 | 13 bytes | yes | 88 | `0x1f3038` | 1 | 6 |
| TGY `S9180ZHS1AWD5` (2023) | ~4.1 MB | different build | yes | 85 | legacy gate present | 1 | 1 |
| TGY `S9180ZHS8FZF5` (stock on this unit) | 4,505,608 | FZF5 build | **no** | 30 | `0x1e3f38`, gate stubbed | 1 | 8 |
| 918B `S918BXXSAFZF5` | 4,505,608 | 12 bytes vs TGY FZF5 | no | 30 | `0x1e3f38` | 1 | 10 |
| CHC FZF5 / FZF1 / ZK2 | 4,505,608 | same family | no | 30 | `0x1e3f38` | 1 | 8 |
| device `xbl_config.img` | — | — | — | — | — | 1 | — |

Full-file differences: `uefi.elf` TGY CXG2 vs 918B CXGA 78,447 bytes (2.595 %) — concentrated in the trailer certificate chain; inner FV only 13 bytes. `uefi.elf` TGY FZF5 vs 918B FZF5 87,614 bytes (2.898 %). LinuxLoader FFS file TGY CXG2 vs 918B CXGA: 233,817 bytes (11.44 %); TGY FZF5 vs 918B FZF5: 233,085 bytes (11.76 %); TGY CXG2 vs TGY FZF5: 1,637,865 bytes (82.6 %, different code generation).

### MBN v7 hash segment / OEM metadata (ARB)

From public tooling (`CrackerCat/arb_inspector` `src/hash_segment/{header,metadata}.rs`; `syedinsaf/arbscan` `src/main.rs`): the non-executable `p_type=0` segment is a hash segment. Header (10 × u32): `reserved, version(=7), common_size, qti_size, oem_size, hash_table_size, qti_sig_size, qti_cert_size, oem_sig_size, oem_cert_size`. OEM metadata v7 (MetadataV20, 224 bytes) starts at `0x28 + common_size + qti_size` and begins `u32 major, u32 minor, u32 anti_rollback_version, u32 mrc_index, ...`.

For `uefi.elf`: header at file offset `0x2e1000` = `00 00 00 00 07 00 00 00 18 00 00 00 00 00 00 00 e0 00 00 00 90 00 00 00 …` → common 0x18, qti 0, oem 0xe0, hash table 0x90, oem sig 0x68, oem cert 0xd20; metadata at `0x2e1040`: `02 00 00 00 00 00 00 00 01 00 00 00 00 00 00 00` → major 2, minor 0, **ARB 1**, mrc 0, soc_hw0 0xa003. Identical for TGY CXG2, 918B CXGA, TGY AWD5, TGY FZF5, TGY FZG1, CHC ZK2, device `uefi.img` and device `xbl_config.img` (hash seg at 0x2d000, len 0x1028).

`abl.elf` ARB values equal the package Bit: AWD5/AWBE 1, TGY CXG2 4, 918B CXGA 6, CHC 7EZC1 7, TGY/CHC FZF5/FZF1/ZK2 8, 918B FZF5 10. `imagefv.elf` always 1. The chain does not write the `abl` partition.

## 5. Build adaptations (what differs from upstream S23-oem-unlock)

1. `uefi_tgy_cxg2_5m.img` = TGY CXG2 `uefi.elf` (3,023,160 B) + `0xaf` padding to 5 MiB (same layout as stock `uefi.img`).
2. Embedded FV (`046fae99…`) in toolsfv: inner_full = TGY CXG2 ABL inner FV (`0x3be1c0`) padded to `0x3bf000`; inner_min = pad FFS at 0x48 + LinuxLoader FFS record copied to `0x78` (size `0x1f3038`), zero-padded to `0x200000`.
3. DXE driver sources: `#define DYI3_FV_LENGTH 0x1e0000ULL → 0x200000ULL` (min) and `0x3b7000ULL → 0x3bf000ULL` (full); compiled with clang/lld-link 23.1.7 for `aarch64-pc-win32-coff`. Disassembly of the built PEs contains `cmp x8, #0x200, lsl #12 // =0x200000` / `cmp x8, #0x3bf, lsl #12 // =0x3bf000`. FAT-tar sum differences of the PE: 7168 bytes each; sha `e25a8463…` / `d44766f5…`.
4. toolsfv outer FV `c4be3b58…`: `0x9e000` (min, NumBlocks 1264 × 0x200) / `0xd6000` (full, 1712 × 0x200); outer FFS `d28b4d11…` type 0x0B; GUID LZMA section → inner FV `0x10000 + inner`; driver FFS at 0x78 (DEPEX `06 08` + PE32); everything after embedded FV is 0xFF. Raw LZMA1 (dict 1<<24, lc3 lp0 pb2) after the 13-byte props header decodes to a `04 00 00 19 … 17` section stream whose `04 00 21 17` header gives FV length `0x210000`/`0x3cf000`.
5. `uefivarstore_linuxloader.img`: upstream expects `DefaultBDSBootApp=QuestUSB` in stock varstore; TGY FZF5 stock varstore (`ea5bb583…`) has only `MTC / QuestFVFlashed (1) / BSPowerCycles (0x100)` in active stores 0x2000/0x19000, `RTCInfo/RunCycles/ConIn/ConOut/ErrOut/HwErrRecSupport` in 0x67000/0x6e000, and empty store 0x7a000. Our builder appends `LoadAutoImageInPILFlag` = DWORD 1 as subrecord to Samsung GUID parent of both active stores and a new EFI_GLOBAL parent, then updates the four `DStr` records at 0x1000/0x17000/0x18000/0x2e000 (`crc32(old used)` `0xe14cf929→0x82850028`, `0xb344a968→0x6e19373d`). 172 bytes changed, all inside active stores/DStr CRC fields; all 12 DStr CRCs valid; store used `0xb4 → 0x150` (total 0x15000).

## 6. Host-side verification done before flashing

- Deep structural verify of min/full toolsfv: FV headers/checksums, FFS header checksums, PE byte-identity with compiled `unlock_helper*.efi`, DEPEX/PE32 sections, embedded FV header/size/GUID/checksum, FFS file list (`aba3b456… 0x11602c`, LinuxLoader `0x1f3038`, `fb925ac7… 0x9e034`, `1f6ee9c8… 0xb034`, `9a70e61c… 0xc034` in full), 0xFF tails.
- Stub-adb dry-run of `unlock_tgy.py prepare` + `unlock` against the real partition dumps (rc=0, byte-level end state as expected).
- `install_quest_latch` dry-run against the real `param.img`/`logfs.img` dumps: FAT12 layout (bps 4096, root at 0x3000, data at 0x7000, cluster 131 → 0x88000); the upstream finder matches root entry #61 (long name `quest_param`, short `QUEST_~1`). Before the latch, `logfs` file data equals `param` qparam first 0x1b8 bytes; after writing qparam the diff is 5 bytes in param (0x28, 0x34..0x37) and 7 bytes in logfs.
- On-device: readbacks of all three images matched the written files; Kparam readback `DMID`; `toolsfv` tail preserved.

## 7. Backups made before wipe (not in this repo)

- Shared storage tar (2.53 GB), 43 third-party app APK+data tars.
- Google account data: `accounts_ce.db`/`accounts_de.db` + sync XML, GMS/GSF/Play/Gmail/Photos/YouTube/Maps/Drive/Messages/Duo/Google app/Chrome/TTS/Authenticator data tars (88 packages) + 87 APKs, 2.78 GB, SHA-256 verified. Account list before wipe: three `@gmail.com` Google accounts (names withheld here).
