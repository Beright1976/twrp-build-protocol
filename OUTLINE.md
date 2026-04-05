################################################################################
#
#   TWRP — BUILD CONTROL OUTLINE
#
#   One document. Complete. Device-agnostic.
#   Fill every slot with verified device values.
#   Pass every validation rule.
#   Build is guaranteed.
#
#   Built from TWRP source outward.
#   No device assumptions. No borrowed values.
#   Raw binary is the only authority for boot image values.
#
#   STATUS MARKERS:
#   [ ] = not yet filled
#   [✓] = filled and validated
#   [!] = blocked — dependency not yet resolved
#
################################################################################


████████████████████████████████████████████████████████████████████████████████
█  SECTION 0 — BUILD ENVIRONMENT
█  Every host and source variable must be recorded before any other section
█  is filled. A passing device configuration on a broken host does not build.
████████████████████████████████████████████████████████████████████████████████

┌─ 0.1  HOST SYSTEM ───────────────────────────────────────────────────────────┐
│  Record exact versions. Do not approximate.                                  │
└──────────────────────────────────────────────────────────────────────────────┘

  Host OS distribution                 = ___________________________
  Host OS version                      = ___________________________
        (Ubuntu 20.04 LTS is the verified baseline for AOSP 10 builds)
  Kernel uname -r                      = ___________________________
  Available RAM (GB)                   = ___________________________  (16 GB minimum — 32 GB recommended)
  Available disk space (GB)            = ___________________________  (100 GB minimum)
  CPU core count (nproc)               = ___________________________  (used for -j flag)

  Python version (python3 --version)   = ___________________________
  Make version (make --version)        = ___________________________
  Git version (git --version)          = ___________________________
  repo version (repo --version)        = ___________________________
  OpenJDK version (java -version)      = ___________________________  (not required for TWRP — record N/A if absent)

┌─ 0.2  REQUIRED HOST PACKAGES ────────────────────────────────────────────────┐
│  Each package below must be installed and confirmed present.                 │
│  Verify: dpkg -l <package> | grep ^ii                                        │
└──────────────────────────────────────────────────────────────────────────────┘

  build-essential                      [ ] confirmed
  git                                  [ ] confirmed
  git-core                             [ ] confirmed
  gnupg                                [ ] confirmed
  flex                                 [ ] confirmed
  bison                                [ ] confirmed
  gperf                                [ ] confirmed
  zip                                  [ ] confirmed
  curl                                 [ ] confirmed
  zlib1g-dev                           [ ] confirmed
  libc6-dev                            [ ] confirmed
  libncurses5-dev                      [ ] confirmed
  x11proto-core-dev                    [ ] confirmed
  libx11-dev                           [ ] confirmed
  lib32z1-dev                          [ ] confirmed
  libgl1-mesa-dev                      [ ] confirmed
  libxml2-utils                        [ ] confirmed
  xsltproc                             [ ] confirmed
  unzip                                [ ] confirmed
  python3                              [ ] confirmed
  python3-pip                          [ ] confirmed
  python-is-python3                    [ ] confirmed  (or python2.7 — whichever repo requires)
  bc                                   [ ] confirmed
  lzop                                 [ ] confirmed
  pngcrush                             [ ] confirmed
  schedtool                            [ ] confirmed
  rsync                                [ ] confirmed
  libssl-dev                           [ ] confirmed
  ccache                               [ ] confirmed  (optional — record if used)

  CCACHE enabled                       = ___________________________  (yes/no)
  CCACHE size configured               = ___________________________  (GB — if used)

┌─ 0.3  GIT IDENTITY ──────────────────────────────────────────────────────────┐
│  repo requires git identity. Both values must be set globally.               │
└──────────────────────────────────────────────────────────────────────────────┘

  git config --global user.name        = ___________________________
  git config --global user.email       = ___________________________
  git config --global color.ui         = ___________________________  (false — recommended for clean logs)

┌─ 0.4  SOURCE TREES ──────────────────────────────────────────────────────────┐
│  Record exact branch and commit hash at build time for reproducibility.      │
└──────────────────────────────────────────────────────────────────────────────┘

  TWRP manifest URL                    = ___________________________
  TWRP manifest branch                 = ___________________________
  TWRP HEAD commit hash                = ___________________________  (git -C bootable/recovery log --oneline -1)
  AOSP base tag / branch               = ___________________________
  repo sync mirror / manifest source   = ___________________________  (TUNA or other mirror — record URL)
  repo init flags used                 = ___________________________  (--depth, --no-clone-bundle, etc.)

┌─ 0.5  BUILD IDENTITY ────────────────────────────────────────────────────────┐

  lunch combo                          = ___________________________  (twrp[device]-eng)
  Device codename                      = ___________________________
  Device tree path in source           = ___________________________  (device/[manufacturer]/[codename])
  Build timestamp                      = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘


████████████████████████████████████████████████████████████████████████████████
█  SECTION 1 — BOARDCONFIG.MK
█  Every variable the Android build system and TWRP consume from this file.
████████████████████████████████████████████████████████████████████████████████

┌─ 1.1  ARCHITECTURE ──────────────────────────────────────────────────────────┐

  TARGET_ARCH                          = ___________________________
  TARGET_ARCH_VARIANT                  = ___________________________
  TARGET_CPU_VARIANT                   = ___________________________
  TARGET_BOARD_PLATFORM                = ___________________________
  TARGET_CPU_ABI                       = ___________________________
  TARGET_CPU_ABI2                      = ___________________________
  TARGET_2ND_ARCH                      = ___________________________
  TARGET_2ND_ARCH_VARIANT              = ___________________________
  TARGET_2ND_CPU_VARIANT               = ___________________________
  TARGET_2ND_CPU_ABI                   = ___________________________
  TARGET_2ND_CPU_ABI2                  = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.2  BOOT IMAGE ────────────────────────────────────────────────────────────┐
│  All values must come from raw binary hex dump of the boot partition.        │
│  Never trust tool output alone. Verify every offset against raw bytes.       │
└──────────────────────────────────────────────────────────────────────────────┘

  BOARD_BOOTIMG_HEADER_VERSION         = ___________________________
  BOARD_KERNEL_BASE                    = ___________________________
  BOARD_KERNEL_OFFSET                  = ___________________________
  BOARD_RAMDISK_OFFSET                 = ___________________________
  BOARD_TAGS_OFFSET                    = ___________________________
  BOARD_KERNEL_PAGESIZE                = ___________________________
  BOARD_DTB_OFFSET                     = ___________________________  (header v2+ — omit if not used)
  BOARD_OS_VERSION                     = ___________________________
  BOARD_OS_PATCH_LEVEL                 = ___________________________

  ── BOOT IMAGE RAW HEX VERIFICATION (fill from xxd of boot partition) ──────
  ── Authoritative header layout — do not reorder, do not skip ───────────────

  kernel_size   raw bytes at offset 0x08-0x0B (little-endian) = _______________
  kernel_addr   raw bytes at offset 0x0C-0x0F (little-endian) = _______________
  ramdisk_size  raw bytes at offset 0x10-0x13 (little-endian) = _______________
  ramdisk_addr  raw bytes at offset 0x14-0x17 (little-endian) = _______________
  second_size   raw bytes at offset 0x18-0x1B (little-endian) = _______________  (N/A if unused)
  second_addr   raw bytes at offset 0x1C-0x1F (little-endian) = _______________  (N/A if unused)
  tags_addr     raw bytes at offset 0x20-0x23 (little-endian) = _______________
  page_size     raw bytes at offset 0x24-0x27 (little-endian) = _______________
  header_ver    raw bytes at offset 0x28-0x2B (little-endian) = _______________

  NOTE: Rules 1–4 in Section 9 compare BOARD_ offsets against these raw values.
        If any raw value above does not match the corresponding BOARD_ value
        via the offset math, the boot image will be misconfigured and not boot.

┌─ 1.3  KERNEL IMAGE ──────────────────────────────────────────────────────────┐

  BOARD_KERNEL_IMAGE_NAME              = ___________________________
        (zImage / Image / Image.gz / Image.gz-dtb / Image-dtb)
  TARGET_PREBUILT_KERNEL               = ___________________________  (path — prebuilt)
  BOARD_INCLUDE_DTB_IN_BOOTIMG         = ___________________________  (true/false)
  BOARD_PREBUILT_DTBIMAGE_DIR          = ___________________________  (path — if separate DTB)
  BOARD_KERNEL_SEPARATED_DTBO          = ___________________________  (true/false)

  BOARD_MKBOOTIMG_ARGS                += ___________________________
  ── Syntax note: use += for each additional argument on its own line.
  ── Example:
  ──   BOARD_MKBOOTIMG_ARGS += --dtb $(TARGET_PREBUILT_DTB)
  ──   BOARD_MKBOOTIMG_ARGS += --header_version $(BOARD_BOOTIMG_HEADER_VERSION)
  ── Do not place all args on one line. Each += appends to the list correctly.

  BOARD_RAMDISK_USE_LZ4                = ___________________________  (true/false — if LZ4 compressed)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.4  RECOVERY PARTITION ────────────────────────────────────────────────────┐

  BOARD_RECOVERYIMAGE_PARTITION_SIZE   = ___________________________  (bytes — from /proc/partitions × 1024)
  TARGET_NO_RECOVERY                   = ___________________________
  BOARD_USES_RECOVERY_AS_BOOT          = ___________________________
  TARGET_RECOVERY_FSTAB                = ___________________________  (path to fstab file in device tree)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.5  PARTITION SCHEME ──────────────────────────────────────────────────────┐
│  Declare A-only or A/B. This determines recovery layout, slot handling,     │
│  and whether BOARD_USES_RECOVERY_AS_BOOT is structurally required.           │
└──────────────────────────────────────────────────────────────────────────────┘

  Partition scheme                     = ___________________________  (A-only / A/B)

  ── IF A/B (slot-based) ──────────────────────────────────────────────────────
  AB_OTA_UPDATER                       = ___________________________  (true — required for A/B)
  AB_OTA_PARTITIONS                   += ___________________________  (boot system vendor product)
  BOARD_USES_RECOVERY_AS_BOOT          = ___________________________  (true — recovery folded into boot on A/B)
  TARGET_NO_RECOVERY                   = ___________________________  (true — no separate recovery partition on A/B)

  ── IF A-only ────────────────────────────────────────────────────────────────
  AB_OTA_UPDATER                       = ___________________________  (false or omit)
  BOARD_USES_RECOVERY_AS_BOOT          = ___________________________  (false — separate recovery partition)

  NOTE: A/B and A-only are mutually exclusive structures. Mixing values from
        both produces a structurally inconsistent build that will not flash
        or boot correctly. Declare one scheme and apply it consistently.

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.6  DYNAMIC PARTITIONS ────────────────────────────────────────────────────┐

  BOARD_SUPER_PARTITION_SIZE           = ___________________________  (bytes)
  BOARD_SUPER_PARTITION_GROUPS         = ___________________________  (group name e.g. main)
  BOARD_[GROUP]_SIZE                   = ___________________________  (bytes — max size of group)
  BOARD_[GROUP]_PARTITION_LIST         = ___________________________  (e.g. system vendor product)
  BOARD_USES_METADATA_PARTITION        = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.7  FILESYSTEM ────────────────────────────────────────────────────────────┐

  TARGET_USERIMAGES_USE_EXT4           = ___________________________
  TARGET_USERIMAGES_USE_F2FS           = ___________________________
  BOARD_USERDATAIMAGE_FILE_SYSTEM_TYPE = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.8  SECURITY ──────────────────────────────────────────────────────────────┐

  BOARD_AVB_ENABLE                     = ___________________________
  BOARD_VNDK_VERSION                   = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.9  PLATFORM ──────────────────────────────────────────────────────────────┐

  PLATFORM_VERSION                     = ___________________________
  PLATFORM_SECURITY_PATCH              = ___________________________
  PLATFORM_VERSION_LAST_STABLE         = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 1.10 KERNEL CMDLINE ────────────────────────────────────────────────────────┐
│  Exact string from live /proc/cmdline. Copy verbatim. Add USB controller.   │
│  Use line continuation (\) for multi-line values in the Makefile.            │
└──────────────────────────────────────────────────────────────────────────────┘

  BOARD_KERNEL_CMDLINE                 = ___________________________
                                         ___________________________
                                         ___________________________
                                         ___________________________
                                         ___________________________

  USB controller addition              = androidboot.usbcontroller=_______________
  androidboot.hardware value           = ___________________________
        (must match TARGET_BOARD_PLATFORM exactly — see Rule 29)

┌─ 1.11 ADDITIONAL BUILD FLAGS ────────────────────────────────────────────────┐
│  Set these only if the device requires them. Record N/A if not applicable.  │
└──────────────────────────────────────────────────────────────────────────────┘

  BOARD_FLASH_BLOCK_SIZE               = ___________________________
        (must be a power of 2 and ≥ BOARD_KERNEL_PAGESIZE — see Rule 31)
        (typically: BOARD_KERNEL_PAGESIZE × 64)

  BOARD_ROOT_EXTRA_FOLDERS             = ___________________________  (space-separated paths — e.g. carrier efs)
        (N/A if no extra mount points needed in recovery root)

  BOARD_ROOT_EXTRA_SYMLINKS            = ___________________________  (target:link pairs — e.g. /vendor/lib/dsp:/dsp)
        (N/A if no symlinks needed)

  TARGET_COPY_OUT_VENDOR               = ___________________________  (vendor — set if Soong vendor staging needed)

  BUILD_BROKEN_DUP_RULES               = ___________________________  (true — only if build system requires it)

└──────────────────────────────────────────────────────────────────────────────┘


████████████████████████████████████████████████████████████████████████████████
█  SECTION 2 — TWRP FLAGS  (TW_ variables)
█  Every flag defined in TWRP source. Each controls a specific capability.
█  Fill or explicitly decide every entry. No skipping.
████████████████████████████████████████████████████████████████████████████████

┌─ 2.1  DISPLAY ───────────────────────────────────────────────────────────────┐

  TW_THEME                             = ___________________________
        (portrait_hdpi / portrait_mdpi / landscape_hdpi / landscape_mdpi / watch_mdpi)
  TARGET_SCREEN_WIDTH                  = ___________________________  (pixels)
  TARGET_SCREEN_HEIGHT                 = ___________________________  (pixels)
  TARGET_RECOVERY_PIXEL_FORMAT         = ___________________________
        (RGBX_8888 / RGBA_8888 / RGB_565 / BGRA_8888)
  TW_BRIGHTNESS_PATH                   = ___________________________  (full sysfs path)
  TW_MAX_BRIGHTNESS                    = ___________________________  (integer — from sysfs)
  TW_DEFAULT_BRIGHTNESS                = ___________________________  (integer — safe usable value)
  TW_SCREEN_BLANK_ON_BOOT              = ___________________________  (true/false)
  TW_NO_SCREEN_BLANK                   = ___________________________  (true/false)
  TW_NO_SCREEN_TIMEOUT                 = ___________________________  (true/false)
  TW_INCLUDE_FB2PNG                    = ___________________________  (true/false)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.2  TOUCH INPUT ───────────────────────────────────────────────────────────┐
│  Confirm axis orientation by running getevent on device. Do not guess.      │
└──────────────────────────────────────────────────────────────────────────────┘

  TW_TOUCHSCREEN_SWAP_XY               = ___________________________  (true/false)
  TW_TOUCHSCREEN_FLIP_X                = ___________________________  (true/false)
  TW_TOUCHSCREEN_FLIP_Y                = ___________________________  (true/false)
  TW_INPUT_BLACKLIST                   = ___________________________  (pipe-separated node names — non-touch input to ignore)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.3  CRYPTO / FBE ──────────────────────────────────────────────────────────┐

  TW_INCLUDE_CRYPTO                    = ___________________________
  TW_INCLUDE_CRYPTO_FBE                = ___________________________
  TW_INCLUDE_FBE_METADATA_DECRYPT      = ___________________________
  TW_CRYPTO_USE_SYSTEM_VOLD            = ___________________________  (TWRP version dependent)
  TW_CRYPTO_SYSTEM_VOLD_MOUNT          = ___________________________  (path — if using system vold)
  TW_CRYPTO_SYSTEM_VOLD_DEBUG          = ___________________________  (true/false)
  TW_FORCE_KEYMASTER_VER               = ___________________________  (integer — if needed)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.4  STORAGE ───────────────────────────────────────────────────────────────┐

  TW_INCLUDE_NTFS_3G                   = ___________________________
  TW_INCLUDE_EXFAT                     = ___________________________
  RECOVERY_SDCARD_ON_DATA              = ___________________________
  TW_EXTERNAL_STORAGE_PATH             = ___________________________
  TW_EXTERNAL_STORAGE_MOUNT_POINT      = ___________________________
  TW_DEFAULT_EXTERNAL_STORAGE          = ___________________________
  TW_NO_USB_STORAGE                    = ___________________________
  TW_HAS_NO_RECOVERY_PARTITION         = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.5  PLATFORM BEHAVIOR ─────────────────────────────────────────────────────┐

  TW_HAS_DOWNLOAD_MODE                 = ___________________________
  TW_FORCE_CPUINFO_FOR_DEVICE_ID       = ___________________________
  TW_EXCLUDE_SUPERSU                   = ___________________________
  TW_EXCLUDE_DEFAULT_USB_INIT          = ___________________________
        (true for most non-Qualcomm platforms — verify by confirming the USB
         controller driver in Section 3.2 is built-in and that the platform
         does NOT use Qualcomm USB init scripts. Cross-reference Section 3.2
         USB controller entry before setting this flag.)
  BOARD_SUPPRESS_SECURE_ERASE          = ___________________________
        (true — required on most MTK platforms to prevent recovery hang on wipe)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.6  HARDWARE PATHS ────────────────────────────────────────────────────────┐
│  Only set if the default sysfs path does not exist on this platform.        │
└──────────────────────────────────────────────────────────────────────────────┘

  TW_CUSTOM_CPU_TEMP_PATH              = ___________________________  (full sysfs path / N/A if default works)
  TW_CUSTOM_BATTERY_PATH               = ___________________________  (full sysfs path / N/A if default works)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.7  TOOLS ─────────────────────────────────────────────────────────────────┐

  TW_USE_TOOLBOX                       = ___________________________
  TW_EXTRA_LANGUAGES                   = ___________________________
  TW_INCLUDE_RESETPROP                 = ___________________________
  TW_INCLUDE_LIBRESETPROP              = ___________________________
  TW_INCLUDE_REPACKTOOLS               = ___________________________
  TW_INCLUDE_BASH                      = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.8  DYNAMIC PARTITION TOOLS ───────────────────────────────────────────────┐
│  Required for Android 10+ dynamic partition support in TWRP.                │
└──────────────────────────────────────────────────────────────────────────────┘

  TW_INCLUDE_LPTOOLS                   = ___________________________  (true — required for dynamic partition resizing)
  TW_INCLUDE_FASTBOOTD                 = ___________________________  (true/false — fastbootd support)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.9  LIBRARY LINKING ───────────────────────────────────────────────────────┐
│  Use when additional shared libraries must be present in the recovery        │
│  ramdisk for blob or HAL resolution. Specify full paths to .so files.       │
└──────────────────────────────────────────────────────────────────────────────┘

  TW_RECOVERY_ADDITIONAL_RELINK_LIBRARY_FILES += ___________________________
                                                  ___________________________
                                                  ___________________________
        (N/A if no additional library relinking required)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.10 KERNEL MODULE LOADING ─────────────────────────────────────────────────┐
│  Only applicable if device requires kernel modules loaded at recovery time.  │
└──────────────────────────────────────────────────────────────────────────────┘

  TW_LOAD_VENDOR_MODULES               = ___________________________  (space-separated .ko paths / N/A)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.11 HAPTICS ───────────────────────────────────────────────────────────────┐

  TW_NO_HAPTICS                        = ___________________________  (true — set if haptic driver absent or causes crash)
  TW_HAPTICS_TSPDRV                    = ___________________________  (true — only for Immersion TSPDRV haptic IC)

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 2.12 VERSIONING ────────────────────────────────────────────────────────────┐

  TW_DEVICE_VERSION                    = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘


████████████████████████████████████████████████████████████████████████████████
█  SECTION 3 — KERNEL
████████████████████████████████████████████████████████████████████████████████

┌─ 3.1  KERNEL BINARY ─────────────────────────────────────────────────────────┐

  Strategy                             = ___________________________  (prebuilt / source)
  Kernel binary path                   = ___________________________
  Kernel image format                  = ___________________________
  DTB strategy                         = ___________________________  (appended / separate / DTBO only)
  DTB path (if separate)               = ___________________________

└──────────────────────────────────────────────────────────────────────────────┘

┌─ 3.2  REQUIRED KERNEL CAPABILITIES ──────────────────────────────────────────┐
│  Every item below must be built-in (=y) or confirmed present in the kernel.  │
│  Modules (=m) are NOT sufficient for items marked built-in required.         │
│  Verify each against /proc/config.gz or the kernel .config used to build.   │
└──────────────────────────────────────────────────────────────────────────────┘

  ── HARDWARE DRIVERS ─────────────────────────────────────────────────────────

  Display panel driver                 [ ] present  name=___________________________
  Framebuffer driver                   [ ] present  name=___________________________
  Touch controller driver              [ ] present  name=___________________________
  USB controller — BUILT-IN NOT MOD   [ ] present  name=___________________________
  Battery / fuel gauge driver          [ ] present  name=___________________________
  Charger IC driver                    [ ] present  name=___________________________
  Platform coprocessor driver          [ ] present  name=___________________________
  Any other platform-specific driver   [ ] present  name=___________________________

  ── FILESYSTEMS ──────────────────────────────────────────────────────────────

  ext4 filesystem                      [ ] present
  f2fs filesystem                      [ ] present  (required if userdata is f2fs)
  SquashFS                             [ ] present  (required if any partition uses squashfs)

  ── DEVICE MAPPER / CRYPTO LAYER ─────────────────────────────────────────────

  Device mapper (dm)                   [ ] present
  dm-crypt                             [ ] present  (required for FDE / FBE crypto layer)
  Overlay filesystem                   [ ] present

  ── FBE KERNEL SUPPORT ───────────────────────────────────────────────────────
  ── All items in this block are required for FBE to function.               ──
  ── A missing item here produces silent /data decrypt failure — not a       ──
  ── kernel panic. The device boots, TWRP loads, and /data fails to mount.  ──

  CONFIG_FS_ENCRYPTION                 [ ] present  (core FBE kernel support — =y mandatory)
  CONFIG_FHANDLE                       [ ] present  (vold uses file handles for key operations — =y mandatory)
  CONFIG_KEYS                          [ ] present  (kernel keyring — required by FBE key derivation — =y)
  CONFIG_ENCRYPTED_KEYS                [ ] present  (encrypted keyring type — required for FBE — =y)

  ── INLINE ENCRYPTION (platform-specific — check stock kernel config) ────────

  CONFIG_BLK_INLINE_ENCRYPTION         [ ] present / [ ] N/A  (required if device uses inline crypto engine)
  CONFIG_BLK_INLINE_ENCRYPTION_FALLBACK [ ] present / [ ] N/A (software fallback — set if inline crypto present)

  ── CRYPTO PRIMITIVES ────────────────────────────────────────────────────────
  ── These are the cipher and hash implementations FBE uses at runtime.     ──
  ── If any is absent, key derivation silently fails and /data stays        ──
  ── encrypted and unmountable.                                             ──

  CONFIG_CRYPTO_AES                    [ ] present  (AES block cipher — base requirement)
  CONFIG_CRYPTO_AES_XTS                [ ] present  (XTS mode — used by FBE for data encryption)
  CONFIG_CRYPTO_SHA256                 [ ] present  (SHA-256 — used in HKDF key derivation)
  CONFIG_CRYPTO_SHA512                 [ ] present  (SHA-512 — used in HKDF key derivation)
  CONFIG_CRYPTO_HMAC                   [ ] present  (HMAC construction — required by key derivation)
  FBE crypto cipher in use             [ ] present  cipher=_________________________
        (confirm this cipher is built-in — matches fileencryption= value in fstab)

  ── SYSTEM SERVICES SUPPORT ──────────────────────────────────────────────────

  configfs (USB gadget)                [ ] present
  SELinux                              [ ] present  mode=___________________________  (enforcing/permissive)
  CONFIG_CGROUPS                       [ ] present  (required by vold and system services)
  CONFIG_NAMESPACES                    [ ] present  (required by vold mount namespace isolation)

└──────────────────────────────────────────────────────────────────────────────┘


████████████████████████████████████████████████████████████████████████████████
█  SECTION 4 — TWRP FSTAB
█
█  TWRP fstab format (5 columns, all required):
█  <block device>  <mount point>  <fs type>  <mount flags>  <twrp flags>
█
█  TWRP flags (column 5) — key ones:
█    display="Name"          label in TWRP UI
█    backup=1 / backup=0     include / exclude from NANDroid
█    wipeingui               show in wipe menu
█    canbewiped              allow wipe operation
█    wipeduringfactoryreset  wipe on factory reset
█    removable               external / removable media
█    logical                 dynamic partition (Android 10+)
█    fileencryption=         FBE type — must match stock fstab exactly
█    forceencrypted=         force encryption flag path — must match stock fstab exactly
█    voldmanaged=            managed external storage
█    fsflags=""              additional filesystem mount flags
█
████████████████████████████████████████████████████████████████████████████████

  BASE BLOCK DEVICE PATH (prefix for all by-name entries)
  /dev/block/platform/___________________________/by-name/

  ── DYNAMIC LOGICAL PARTITIONS ────────────────────────────────────────────────

  /system
    block   = ___________________________
    type    = ext4
    mflags  = ro
    twrp    = logical,display="System",backup=1

  /vendor
    block   = ___________________________
    type    = ext4
    mflags  = ro
    twrp    = logical,display="Vendor",backup=1

  /product
    block   = ___________________________
    type    = ext4
    mflags  = ro
    twrp    = logical,display="Product",backup=1

  ── FBE SUPPORT ───────────────────────────────────────────────────────────────

  /metadata     ← MUST APPEAR BEFORE /data IN FSTAB
    block   = ___________________________
    type    = ext4
    mflags  = ___________________________
    twrp    = display="Metadata",backup=0,wipeduringfactoryreset

  /data
    block   = ___________________________
    type    = ext4
    mflags  = ___________________________
    twrp    = display="Data",wipeingui,forceencrypted=___________________________
    FBE     = fileencryption=___________________________  ← copy exactly from stock fstab
    ── Both forceencrypted= and fileencryption= values must match stock exactly.
    ── See Rules 9 and 9b. A single character difference in either value
    ── produces silent decrypt failure. Copy from stock — do not retype.

  ── WRITABLE PARTITIONS ───────────────────────────────────────────────────────

  /cache
    block   = ___________________________
    type    = ext4
    mflags  = ___________________________
    twrp    = display="Cache",backup=1,wipeingui,canbewiped

  ── PROTECT PARTITIONS ────────────────────────────────────────────────────────
  ── READ-ONLY — ABSOLUTE — canbewiped=0 — wipeingui=0 — NO EXCEPTIONS ────────

  /mnt/vendor/protect_f
    block   = ___________________________
    type    = ext4
    mflags  = ro
    twrp    = display="Protect F",backup=1,canbewiped=0,wipeingui=0

  /mnt/vendor/protect_s
    block   = ___________________________
    type    = ext4
    mflags  = ro
    twrp    = display="Protect S",backup=1,canbewiped=0,wipeingui=0

  ── VENDOR DATA ───────────────────────────────────────────────────────────────

  /mnt/vendor/nvdata
    block   = ___________________________
    type    = ext4
    mflags  = ro
    twrp    = display="NVData",backup=1

  /mnt/vendor/nvcfg
    block   = ___________________________
    type    = ext4
    mflags  = ro
    twrp    = display="NVCfg",backup=1

  ── EMMC PARTITIONS (NANDroid targets) ────────────────────────────────────────

  /boot          block=___________________________  type=emmc  twrp=display="Boot",backup=1
  /recovery      block=___________________________  type=emmc  twrp=display="Recovery",backup=1
  /vbmeta        block=___________________________  type=emmc  twrp=display="VBMeta",backup=1
  /vbmeta_system block=___________________________  type=emmc  twrp=display="VBMeta System",backup=1
  /vbmeta_vendor block=___________________________  type=emmc  twrp=display="VBMeta Vendor",backup=1
  /dtbo          block=___________________________  type=emmc  twrp=display="DTBO",backup=1
  /logo          block=___________________________  type=emmc  twrp=display="Logo",backup=1
  /nvram         block=___________________________  type=emmc  twrp=display="NVRAM",backup=1
  /persistent    block=___________________________  type=_____  twrp=display="Persist",backup=1
  /misc          block=___________________________  type=emmc  twrp=display="Misc",backup=1
  /expdb         block=___________________________  type=emmc  twrp=display="ExpDB",backup=0
  /otp           block=___________________________  type=emmc  twrp=display="OTP",backup=1
        (OTP partition is present on many MTK devices — confirm by checking
         /dev/block/by-name/ on the running device. Record N/A if absent.)

  ── ADDITIONAL PLATFORM PARTITIONS (add any device-specific partitions) ───────

  /___________   block=___________________________  type=emmc  twrp=display="___________",backup=___
  /___________   block=___________________________  type=emmc  twrp=display="___________",backup=___
  /___________   block=___________________________  type=emmc  twrp=display="___________",backup=___

  ── EXTERNAL STORAGE ──────────────────────────────────────────────────────────

  SD card
    block   = ___________________________
    mount   = ___________________________
    type    = auto
    twrp    = display="MicroSD",removable,storage,wipeingui,voldmanaged=___________________________

  USB OTG
    block   = ___________________________
    mount   = ___________________________
    type    = auto
    twrp    = display="USB OTG",removable,storage,wipeingui,voldmanaged=___________________________


████████████████████████████████████████████████████████████████████████████████
█  SECTION 5 — PRODUCT MAKEFILE
████████████████████████████████████████████████████████████████████████████████

  PRODUCT_NAME                         = ___________________________
  PRODUCT_DEVICE                       = ___________________________
  PRODUCT_BRAND                        = ___________________________
  PRODUCT_MODEL                        = ___________________________
  PRODUCT_MANUFACTURER                 = ___________________________
  PRODUCT_RELEASE_NAME                 = ___________________________

  Device tree directory                = ___________________________
  vendorsetup.sh lunch combo           = twrp____________________________-eng

  ── BLOB WIRING ───────────────────────────────────────────────────────────────
  ── These lines connect Section 6 blobs into the actual build. ───────────────

  PRODUCT_PACKAGES                    += ___________________________  (keymaster HAL binary name)
  PRODUCT_COPY_FILES                  += ___________________________  (source:destination for each blob)
                                         ___________________________
                                         ___________________________
                                         ___________________________
  PRODUCT_SOONG_NAMESPACES            += ___________________________  (if blobs are Soong-built)

  ── PROPERTY OVERRIDES ────────────────────────────────────────────────────────
  ── Set only properties that are required to correct device behavior in     ──
  ── recovery context. Common use cases: display driver quirks, vold         ──
  ── behavior, keymaster HAL selection. Record N/A if not needed.            ──

  PRODUCT_PROPERTY_OVERRIDES          += ___________________________
                                         ___________________________
                                         ___________________________
        (N/A if no property overrides required)


████████████████████████████████████████████████████████████████████████████████
█  SECTION 6 — CRYPTO BLOBS
█  What TWRP needs from the device vendor partition to decrypt FBE.
████████████████████████████████████████████████████████████████████████████████

  KEYMASTER
  ────────────────────────────────────────────────────────────────────────────
  Keymaster version                    = ___________________________
  Keymaster HAL service binary         = ___________________________
  Keymaster HAL path in vendor         = ___________________________

  REQUIRED LIBRARIES
  All must be present, resolvable, and version-consistent with each other.
  ────────────────────────────────────────────────────────────────────────────
  libkeymaster[ver].so                 [ ] confirmed  path=___________________________
  libpuresoftkeymasterdevice.so        [ ] confirmed / [ ] N/A
        (present only on devices using software keymaster fallback — confirm
         by checking vendor/lib64/ on device. If hardware TEE keymaster is
         exclusive, this library will not exist and must not be listed as required.)
        path=___________________________
  libkeymaster_portable.so             [ ] confirmed  path=___________________________
  libkeymaster_messages.so             [ ] confirmed  path=___________________________
  libcrypto.so                         [ ] confirmed  path=___________________________  ver=_______
  libkeymaster[ver]support.so          [ ] confirmed  path=___________________________

  LINKER STRATEGY
  ────────────────────────────────────────────────────────────────────────────
  How blobs are exposed to TWRP        = ___________________________
  Destination path in build            = ___________________________

  VOLD (if TW_CRYPTO_USE_SYSTEM_VOLD = true)
  ────────────────────────────────────────────────────────────────────────────
  vold binary source path              = ___________________________
  Additional HAL libraries required    = ___________________________


████████████████████████████████████████████████████████████████████████████████
█  SECTION 7 — DEVICE TREE FILE SET
█  Every file that must exist before build.
████████████████████████████████████████████████████████████████████████████████

  Android.mk                           [ ] exists
  Android.bp                           [ ] exists / N/A   (required if tree uses Soong)
  AndroidProducts.mk                   [ ] exists
  BoardConfig.mk                       [ ] exists   (Section 1 + Section 2)
  twrp_[device].mk                     [ ] exists   (Section 5)
  vendorsetup.sh                       [ ] exists
  recovery.fstab                       [ ] exists   (Section 4)

  recovery/root/                       [ ] exists   (directory — init overlays and platform RC)

  init.recovery.[platform].rc          [ ] exists   ← CRITICAL FOR DECRYPTION
  ────────────────────────────────────────────────────────────────────────────
  │  This file lives in recovery/root/ and starts the TEE and keymaster       │
  │  services before TWRP attempts FBE decrypt. Without it /data will not     │
  │  decrypt regardless of correct crypto flags and blobs.                    │
  │                                                                            │
  │  TEE / mobicore service binary     = ___________________________          │
  │  Keymaster HAL service trigger     = ___________________________          │
  │  Any additional platform service   = ___________________________          │
  └────────────────────────────────────────────────────────────────────────────

  ueventd.[platform].rc                [ ] exists / [ ] N/A
        (required if device needs custom ueventd rules for device node
         permissions in recovery — e.g. /dev/block permissions for crypto.
         Place in recovery/root/. Record N/A if stock ueventd rules are sufficient.)

└──────────────────────────────────────────────────────────────────────────────┘


████████████████████████████████████████████████████████████████████████████████
█  SECTION 8 — HARDWARE RUNTIME VALUES
█  Values TWRP reads at runtime from the running device.
████████████████████████████████████████████████████████████████████████████████

  DISPLAY
  ────────────────────────────────────────────────────────────────────────────
  Framebuffer node                     = ___________________________
  All display device nodes required    = ___________________________
  Backlight sysfs node                 = ___________________________
  Hardware max brightness (sysfs)      = ___________________________

  TOUCH
  ────────────────────────────────────────────────────────────────────────────
  Input event device                   = ___________________________
  Touch X range                        = ___________________________
  Touch Y range                        = ___________________________

  USB
  ────────────────────────────────────────────────────────────────────────────
  UDC sysfs node                       = ___________________________
  USB Vendor ID                        = ___________________________
  USB Product ID                       = ___________________________

  COPROCESSOR / PLATFORM SPECIFIC
  ────────────────────────────────────────────────────────────────────────────
  Any coprocessor probe delay          = ___________________________
        (Document the expected delay duration in seconds. This is NOT a failure.
         On MTK platforms a coprocessor probe sequence runs before the UI
         renders — the screen may be black or static for 10–30 seconds.
         Do not interrupt power. Do not pull the battery. Wait for TWRP UI
         to render. If UI does not render after 60 seconds, that is a failure.)
  Any platform-specific boot behavior  = ___________________________


████████████████████████████████████████████████████████████████████████████████
█  SECTION 9 — VALIDATION RULES
█
█  These are the mathematical and logical relationships between the values
█  you filled in above. Every rule must pass. A filled slot with a wrong
█  relationship still produces a broken build.
█  Work through every rule. Mark pass or fail. Fix before building.
████████████████████████████████████████████████████████████████████████████████

  ── BOOT IMAGE MATH ──────────────────────────────────────────────────────────

  RULE 1   BOARD_KERNEL_BASE + BOARD_KERNEL_OFFSET = kernel_addr (raw binary)
           _______________ + _______________ = _______________  [ ] PASS  [ ] FAIL

  RULE 2   BOARD_KERNEL_BASE + BOARD_RAMDISK_OFFSET = ramdisk_addr (raw at 0x14-0x17)
           _______________ + _______________ = _______________  [ ] PASS  [ ] FAIL

  RULE 3   BOARD_KERNEL_BASE + BOARD_TAGS_OFFSET = tags_addr (raw at 0x20-0x23)
           _______________ + _______________ = _______________  [ ] PASS  [ ] FAIL

  RULE 4   BOARD_KERNEL_BASE + BOARD_DTB_OFFSET = dtb_addr (raw binary — if used)
           _______________ + _______________ = _______________  [ ] PASS  [ ] FAIL  [ ] N/A

  RULE 5   BOARD_KERNEL_PAGESIZE must be a power of 2
           _______________ is a power of 2               [ ] PASS  [ ] FAIL

  ── PARTITION SIZE ───────────────────────────────────────────────────────────

  RULE 6   Output recovery.img size ≤ BOARD_RECOVERYIMAGE_PARTITION_SIZE
           (check after build — before flash)
           output size _______________ ≤ _______________ [ ] PASS  [ ] FAIL

  RULE 7   BOARD_[GROUP]_SIZE ≤ BOARD_SUPER_PARTITION_SIZE
           _______________ ≤ _______________             [ ] PASS  [ ] FAIL

  RULE 8   BOARD_SUPER_PARTITION_SIZE = physical super partition size exactly
           build value _______________ = hardware value _______________
                                                         [ ] PASS  [ ] FAIL

  ── ENCRYPTION ───────────────────────────────────────────────────────────────

  RULE 9   fileencryption= value in fstab is character-for-character identical
           to the fileencryption= value in the stock vendor fstab
           build fstab value : ___________________________
           stock fstab value : ___________________________
                                                         [ ] PASS  [ ] FAIL

  RULE 9b  forceencrypted= path in fstab is character-for-character identical
           to the forceencrypted= path in the stock vendor fstab
           build fstab value : ___________________________
           stock fstab value : ___________________________
                                                         [ ] PASS  [ ] FAIL
           ── Rule 9 and Rule 9b are independent checks. Both must pass.
           ── A mismatch in either produces identical symptom: /data will
           ── not decrypt. Both must be copied from stock — not retyped.

  RULE 10  TW_INCLUDE_CRYPTO_FBE requires TW_INCLUDE_CRYPTO = true
           TW_INCLUDE_CRYPTO = ___________________________[ ] PASS  [ ] FAIL

  RULE 11  TW_INCLUDE_FBE_METADATA_DECRYPT requires TW_INCLUDE_CRYPTO_FBE = true
           TW_INCLUDE_CRYPTO_FBE = _________________________[ ] PASS  [ ] FAIL

  RULE 12  If BOARD_USES_METADATA_PARTITION = true then /metadata entry
           must exist in fstab AND must appear before /data
           /metadata present: [ ] YES    before /data: [ ] YES   [ ] PASS  [ ] FAIL

  ── CRYPTO BLOBS ─────────────────────────────────────────────────────────────

  RULE 13  BOARD_VNDK_VERSION matches the version the keymaster blobs were
           compiled against
           build VNDK: _______________  blob target VNDK: _______________
                                                         [ ] PASS  [ ] FAIL

  RULE 14  All crypto blobs are version-consistent with each other
           (same OpenSSL libcrypto version used by all keymaster libs)
           libcrypto version: ___________________________
           all keymaster libs link same version: [ ] YES  [ ] PASS  [ ] FAIL

  RULE 15  If TW_FORCE_KEYMASTER_VER is set, it matches actual keymaster HAL ver
           TW_FORCE_KEYMASTER_VER = _____ HAL version = _____
                                                         [ ] PASS  [ ] FAIL  [ ] N/A

  ── DISPLAY ──────────────────────────────────────────────────────────────────

  RULE 16  TARGET_SCREEN_WIDTH and TARGET_SCREEN_HEIGHT match
           the actual framebuffer hardware resolution
           build: _______________ × _______________
           hardware: _______________ × _______________  [ ] PASS  [ ] FAIL

  RULE 17  TARGET_RECOVERY_PIXEL_FORMAT matches actual framebuffer pixel format
           build: ___________________________
           hardware: ___________________________         [ ] PASS  [ ] FAIL

  RULE 18  TW_DEFAULT_BRIGHTNESS ≤ TW_MAX_BRIGHTNESS
           _______________ ≤ _______________             [ ] PASS  [ ] FAIL

  RULE 19  TW_MAX_BRIGHTNESS ≤ hardware sysfs max_brightness value
           _______________ ≤ _______________             [ ] PASS  [ ] FAIL

  RULE 20  TW_THEME is appropriate for screen resolution and density
           Theme: _______________  Resolution: _______________ Density: _____ PPI
           (portrait_hdpi ≥ 240 PPI / portrait_mdpi < 240 PPI)
                                                         [ ] PASS  [ ] FAIL

  ── PLATFORM ─────────────────────────────────────────────────────────────────

  RULE 21  PLATFORM_VERSION matches BOARD_OS_VERSION
           PLATFORM_VERSION = _______________  BOARD_OS_VERSION = _______________
                                                         [ ] PASS  [ ] FAIL

  RULE 22  PLATFORM_SECURITY_PATCH matches BOARD_OS_PATCH_LEVEL
           PLATFORM_SECURITY_PATCH = _______________
           BOARD_OS_PATCH_LEVEL    = _______________     [ ] PASS  [ ] FAIL

  ── FSTAB INTEGRITY ──────────────────────────────────────────────────────────

  RULE 23  Every partition in BOARD_[GROUP]_PARTITION_LIST has
           a corresponding entry in the fstab
           List: ___________________________
           All have fstab entries: [ ] YES               [ ] PASS  [ ] FAIL

  RULE 24  Every block device path in the fstab resolves to an actual
           physical partition on the hardware
           All paths verified against /dev/block/by-name/: [ ] YES
                                                         [ ] PASS  [ ] FAIL

  RULE 25  protect partitions have ro mount flag. No exceptions.
           protect_f flag: _______________  contains ro: [ ] YES
           protect_s flag: _______________  contains ro: [ ] YES  [ ] PASS  [ ] FAIL

  ── KERNEL ───────────────────────────────────────────────────────────────────

  RULE 26  USB controller driver is built-in (=y) not a module (=m)
           Confirmed built-in: [ ] YES                   [ ] PASS  [ ] FAIL

  RULE 27  All required drivers listed in Section 3.2 are confirmed present
           All checkboxes in 3.2 checked: [ ] YES        [ ] PASS  [ ] FAIL

  RULE 28  Kernel cmdline androidboot.usbcontroller value matches
           the actual USB controller driver name
           cmdline value: _______________  driver name: _______________
                                                         [ ] PASS  [ ] FAIL

  ── PLATFORM IDENTITY ────────────────────────────────────────────────────────

  RULE 29  androidboot.hardware value in BOARD_KERNEL_CMDLINE matches
           TARGET_BOARD_PLATFORM exactly — controls which HAL paths the
           Android runtime opens. A mismatch causes silent keymaster failure.
           cmdline androidboot.hardware: _______________
           TARGET_BOARD_PLATFORM:        _______________
                                                         [ ] PASS  [ ] FAIL

  ── PARTITION SCHEME CONSISTENCY ─────────────────────────────────────────────

  RULE 30  A/B and A-only flags are internally consistent — not mixed
           If AB_OTA_UPDATER = true:
             BOARD_USES_RECOVERY_AS_BOOT must = true     [ ] confirmed
             TARGET_NO_RECOVERY must = true              [ ] confirmed
           If AB_OTA_UPDATER = false or omitted:
             BOARD_USES_RECOVERY_AS_BOOT must = false    [ ] confirmed
             BOARD_RECOVERYIMAGE_PARTITION_SIZE must be  [ ] confirmed  (separate partition — must be filled)
           Scheme declared consistent:                   [ ] PASS  [ ] FAIL

  ── FLASH BLOCK SIZE ─────────────────────────────────────────────────────────

  RULE 31  BOARD_FLASH_BLOCK_SIZE (if set) is a power of 2
           AND ≥ BOARD_KERNEL_PAGESIZE
           BOARD_FLASH_BLOCK_SIZE = _______________
           BOARD_KERNEL_PAGESIZE  = _______________
           Is power of 2: [ ] YES  Is ≥ pagesize: [ ] YES
                                                         [ ] PASS  [ ] FAIL  [ ] N/A


████████████████████████████████████████████████████████████████████████████████
█  SECTION 10 — BUILD GATE
█  Every item must be checked before the make command is executed.
████████████████████████████████████████████████████████████████████████████████

  PRE-BUILD
  ────────────────────────────────────────────────────────────────────────────
  [ ] Section 0 — host environment verified, all packages confirmed, git identity set
  [ ] Section 1 — all BoardConfig.mk values filled including partition scheme
  [ ] Section 2 — all TW_ flags filled or decided
  [ ] Section 3 — kernel binary confirmed, all drivers present,
                   all FBE crypto primitives confirmed present in kernel
  [ ] Section 4 — every fstab line filled, all 5 columns present,
                   protect entries are ro, /metadata before /data
  [ ] Section 5 — product makefile complete including PRODUCT_PACKAGES,
                   PRODUCT_COPY_FILES, and PRODUCT_PROPERTY_OVERRIDES (or N/A)
  [ ] Section 6 — all crypto blobs confirmed present and version-consistent
  [ ] Section 7 — all device tree files exist on disk including
                   init.recovery.[platform].rc and ueventd.[platform].rc (or N/A)
  [ ] Section 8 — all hardware runtime values confirmed
  [ ] Section 9 — all 31 validation rules marked PASS

  POST-BUILD  (before flash)
  ────────────────────────────────────────────────────────────────────────────
  [ ] Output image size ≤ BOARD_RECOVERYIMAGE_PARTITION_SIZE  (Rule 6)
  [ ] xxd output image offset 0x00 = 414e 4452 4f49 4421  ("ANDROID!")
  [ ] xxd output image offset 0x28 matches BOARD_BOOTIMG_HEADER_VERSION
  [ ] xxd output image offset 0x24 matches BOARD_KERNEL_PAGESIZE
  [ ] xxd output image offset 0x0C matches kernel_addr  (Rule 1 confirmed in output)
  [ ] xxd output image offset 0x14 matches ramdisk_addr  (Rule 2 confirmed in output)
  [ ] xxd output image offset 0x20 matches tags_addr  (Rule 3 confirmed in output)
  [ ] All crypto blobs present in output vendor image
  [ ] init.recovery.[platform].rc present in output image ramdisk
        (extract ramdisk: mkdir /tmp/rd && cd /tmp/rd && lz4 -d <ramdisk.img> ramdisk.cpio
         && cpio -i -F ramdisk.cpio — then confirm file exists at expected path)

  POST-FLASH  (hardware verification)
  ────────────────────────────────────────────────────────────────────────────
  [ ] Device boots — no kernel panic
  [ ] Coprocessor probe delay completes — screen may be black or static for
      up to 30 seconds on MTK platforms — do not interrupt power, do not pull
      battery — wait for TWRP UI to render — if UI absent after 60 seconds
      that is a failure, not a delay
  [ ] TWRP UI renders — display functional
  [ ] Touch input responds — UI navigable
  [ ] All partitions mount — no errors in TWRP log
  [ ] /data decrypts — FBE chain functional
  [ ] Battery status correct — fuel gauge functional
  [ ] ADB accessible — USB functional
  [ ] NANDroid backup completes — all images non-zero
  [ ] Protect partitions NOT in wipe menu — ro confirmed on hardware
  [ ] Every value in this document traceable to physical hardware evidence


████████████████████████████████████████████████████████████████████████████████
█  ALL PRE-BUILD ITEMS CHECKED
█  ALL 31 VALIDATION RULES PASS
█  = BUILD IS GUARANTEED
████████████████████████████████████████████████████████████████████████████████

################################################################################
# Built from TWRP source outward. Device-agnostic.
# Fill with verified device values. Pass all rules. Build.
################################################################################
