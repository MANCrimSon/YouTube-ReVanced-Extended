# YouTube & YT Music Mod Builder

Automated builds of modified **YouTube** and **YouTube Music** – on two patch sets:
[**lavinhoque33/revanced-patches**](https://github.com/lavinhoque33/revanced-patches) (ReVanced Extended, fork of anddea with built-in VoT) and
[**MorpheApp/morphe-patches**](https://github.com/MorpheApp/morphe-patches) (Morphe, with built-in VoT including Yandex voices).

Every build ships in two flavors – **NonRoot** (a plain APK) and **Root** (a Magisk/KernelSU/APatch module) – and gets
rebuilt automatically as soon as new patches are released.

Supports seamless **In-App Updates** and one-tap **Obtainium / ObtainX** auto-update profiles.

<!--release--><a href="../../releases/latest"><img src="https://img.shields.io/badge/release-v548-blue" alt="Latest release"></a><!--/release--> <!--downloads--><a href="../../releases"><img src="https://img.shields.io/badge/downloads-1.2M-success" alt="Downloads"></a><!--/downloads-->

## Download

The links below always point straight at the file, kept up to date automatically after every build (see full history
in [**Releases**](../../releases)). YouTube Music ships two architectures – pick the one matching your device.

> [!TIP]
> **Using [Obtainium](https://github.com/ImranR98/Obtainium) or [ObtainX](https://github.com/bikram-agarwal/ObtainX)?**  
> Tap **Import** in the table on your Android device to automatically add the app's update profile directly into Obtainium / ObtainX.

| App | NonRoot<br>(APK / Obtainium / ObtainX) | Root<br>(module) |
| :---: | :---: | :---: |
| **YouTube**<br>RVX (VoT) | <!--yt-rvx-apk-->[universal](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/547/youtube-revanced-extended-v21.49.128-all.apk)<!--/yt-rvx-apk--><br><br>[Import](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22anddea.youtube%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMANCrimSon%2FYouTube-ReVanced-Extended%22%2C%22author%22%3A%22MANCrimSon%22%2C%22name%22%3A%22YouTube%20RVX%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube-revanced-extended%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%2C%5C%22appName%5C%22%3A%5C%22YouTube%20RVX%5C%22%7D%22%7D) | <!--yt-rvx-zip-->[universal](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/547/youtube-revanced-extended-module-v21.49.128-all.zip)<!--/yt-rvx-zip--> |
| **YouTube Music**<br>RVX | <!--ytm-rvx-apk-arm64-->[arm64&#8209;v8a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/547/youtube-music-revanced-extended-v9.50.51-arm64-v8a.apk)<!--/ytm-rvx-apk-arm64--><br><!--ytm-rvx-apk-armv7-->[arm&#8209;v7a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/547/youtube-music-revanced-extended-v9.50.51-arm-v7a.apk)<!--/ytm-rvx-apk-armv7--><br><br>[Import](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22anddea.youtube.music%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMANCrimSon%2FYouTube-ReVanced-Extended%22%2C%22author%22%3A%22MANCrimSon%22%2C%22name%22%3A%22YT%20Music%20RVX%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube-music-revanced-extended%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%2C%5C%22appName%5C%22%3A%5C%22YT%20Music%20RVX%5C%22%7D%22%7D) | <!--ytm-rvx-zip-arm64-->[arm64&#8209;v8a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/547/youtube-music-revanced-extended-module-v9.50.51-arm64-v8a.zip)<!--/ytm-rvx-zip-arm64--><br><!--ytm-rvx-zip-armv7-->[arm&#8209;v7a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/547/youtube-music-revanced-extended-module-v9.50.51-arm-v7a.zip)<!--/ytm-rvx-zip-armv7--> |
| **YouTube**<br>Morphe (VoT) | <!--yt-morphe-apk-->[universal](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/548/youtube-morphe-v21.40.166-all.apk)<!--/yt-morphe-apk--><br><br>[Import](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.morphe.android.youtube%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMANCrimSon%2FYouTube-ReVanced-Extended%22%2C%22author%22%3A%22MANCrimSon%22%2C%22name%22%3A%22YouTube%20Morphe%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube-morphe%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Afalse%7D%22%7D) | <!--yt-morphe-zip-->[universal](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/548/youtube-morphe-module-v21.40.166-all.zip)<!--/yt-morphe-zip--> |
| **YouTube Music**<br>Morphe | <!--ytm-morphe-apk-arm64-->[arm64&#8209;v8a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/548/youtube-music-morphe-v9.40.51-arm64-v8a.apk)<!--/ytm-morphe-apk-arm64--><br><!--ytm-morphe-apk-armv7-->[arm&#8209;v7a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/548/youtube-music-morphe-v9.40.51-arm-v7a.apk)<!--/ytm-morphe-apk-armv7--><br><br>[Import](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.morphe.android.apps.youtube.music%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMANCrimSon%2FYouTube-ReVanced-Extended%22%2C%22author%22%3A%22MANCrimSon%22%2C%22name%22%3A%22YT%20Music%20Morphe%22%2C%22additionalSettings%22%3A%22%7B%5C%22includePrereleases%5C%22%3Atrue%2C%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22versionDetection%5C%22%3Afalse%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Eyoutube-music-morphe%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%7D%22%7D) | <!--ytm-morphe-zip-arm64-->[arm64&#8209;v8a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/548/youtube-music-morphe-module-v9.40.51-arm64-v8a.zip)<!--/ytm-morphe-zip-arm64--><br><!--ytm-morphe-zip-armv7-->[arm&#8209;v7a](https://github.com/MANCrimSon/YouTube-ReVanced-Extended/releases/download/548/youtube-music-morphe-module-v9.40.51-arm-v7a.zip)<!--/ytm-morphe-zip-armv7--> |

## NonRoot

<details>
<summary><b>Installation & Updating Guide</b></summary>

*For installation and auto-updates, you can use [**Obtainium**](https://github.com/ImranR98/Obtainium) or [**ObtainX**](https://github.com/bikram-agarwal/ObtainX) — the app automatically downloads and tracks new GitHub releases via the **Import** links in the table above.*

**1.** Install [**Morphe MicroG 8.0+**](https://github.com/MorpheApp/morphe-microg/releases/latest) ([Import into Obtainium / ObtainX](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22app.morphe.android.gms%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FMorpheApp%2Fmorphe-microg%22%2C%22author%22%3A%22MorpheApp%22%2C%22name%22%3A%22Morphe%20MicroG%22%2C%22additionalSettings%22%3A%22%7B%5C%22fallbackToOlderReleases%5C%22%3Atrue%2C%5C%22apkFilterRegEx%5C%22%3A%5C%22%5Emicrog%28%3F%21.%2Anoicon%29%5C%22%2C%5C%22autoApkFilterByArch%5C%22%3Atrue%7D%22%7D)) — required for **all** NonRoot builds (both RVX and Morphe) to run without Root and sign into your Google account.  
**2.** Download the APK from the table above for manual installation, or tap **Import** to install and enable auto-updates via Obtainium / ObtainX.  
**3.** You can update the build directly inside the app (`Settings` → `RVX` / `Morphe` → `Build update`) or automatically via Obtainium / ObtainX.

> [!IMPORTANT]
> **Upgrading from MicroG RE 7.x (`app.revanced.android.gms`)?**  
> **1.** Do **NOT** uninstall MicroG RE 7.x first — Morphe MicroG 8.0+ (`app.morphe.android.gms`) installs alongside it and automatically copies your accounts and settings on first use.  
> **2.** In **Obtainium / ObtainX**, remove the old `MicroG RE` entry and tap **Import** above to add `Morphe MicroG` (`app.morphe.android.gms`; repo was renamed from `MicroG-RE` to `morphe-microg`).  
> **3.** Install `Morphe MicroG 8.0+` and **disable battery optimization** for it in Android settings *(battery exclusions from 7.x do not carry over)*.  
> **4.** Update YouTube / YouTube Music and open the app once. After confirming your account is copied, you can uninstall old `MicroG RE 7.x` (Morphe MicroG will prompt you if no other app uses it).
>
> **Push notifications missing / empty `Cloud Messaging` tab?**  
> Export your settings first (`Settings` → `RVX` → `Settings & backup` → `Import / Export settings` → `Export settings`, or `Settings` → `Morphe` → `Settings & backup` → `Import / Export` → `Export to file`). In **Morphe MicroG**, confirm **Device Registration** and **Cloud Messaging** are enabled (**Connected**), notifications are allowed, and battery optimization is disabled. Clear **YouTube** app data *(not just cache)*, open **Morphe MicroG** → **Cloud Messaging**, then open **YouTube**, sign in / allow notifications, and import your settings backup.

</details>

<details>
<summary><b>Troubleshooting: Infinite Buffering / Playback Fix</b></summary>

### RVX – YouTube & YouTube Music

**Method 1: Spoof video streams (Recommended)**  
**1.** Go to `Settings` → `RVX` → `Advanced`.  
**2.** Turn **OFF** `PoToken provider`.  
**3.** Turn **ON** `Spoof video streams` *(on YouTube: `Spoof video streams` → `Spoof video streams`)* and select a suitable default client.  
**4.** Restart the app.

**Method 2: Built-in PoToken (Fallback)**  
**1.** Go to `Settings` → `RVX` → `Advanced`.  
**2.** Turn **OFF** `Spoof video streams` *(on YouTube: `Spoof video streams` → `Spoof video streams`)*.  
**3.** Turn **ON** `PoToken provider`.  
**4.** Restart the app *(if buffering persists, force stop **Morphe MicroG** in Android system settings)*.

> [!NOTE]
> Due to regional network restrictions or DPI blocking, playback may still be affected by ISP filters – verify your network bypass or VPN configuration if needed.

---

### Morphe – YouTube & YouTube Music

**Method 1: Morphe MicroG stream spoofing (Recommended / Default)**  
**1.** Make sure **Morphe MicroG 8.0+** (`app.morphe.android.gms`) is installed and **battery optimization is disabled** for it in Android settings.  
**2.** Go to `Settings` → `Morphe` → `Advanced` → `Spoof video streams` → `Morphe MicroG stream spoofing`.  
**3.** Keep the default mode (`Morphe MicroG local spoofing (recommended)` on YouTube, `Morphe MicroG API spoofing` on YouTube Music). On YouTube, you can switch to `Morphe MicroG API spoofing` as a backup if local spoofing fails.  
**4.** Restart the app *(if buffering persists, force stop **Morphe MicroG** in Android system settings)*.

**Method 2: Spoof video streams (Fallback)**  
**1.** Go to `Settings` → `Morphe` → `Advanced` → `Spoof video streams`.  
**2.** Set `Morphe MicroG stream spoofing` to **Disabled** *(this re-enables the `Spoof video streams` toggle)*.  
**3.** Turn **ON** `Spoof video streams` and select a `Default client`.  
**4.** Restart the app.

> [!NOTE]
> **PotHelper** (`External PoToken provider`) has been replaced by built-in **Morphe MicroG 8.0+** token support and can be uninstalled.  
> Due to regional network restrictions or DPI blocking, playback may still be affected by ISP filters – verify your network bypass or VPN configuration if needed.

</details>

## Root

<details>
<summary><b>Installation & Updating Guide</b></summary>

#### Installation
**1.** Flash the module zip archive via **Magisk**, **KernelSU**, or **APatch**.  
**2.** Reboot the device.

#### Updating
• **In Root Manager:** Tap the **Update** button in Magisk / KernelSU / APatch (modules check for updates automatically).  
• **Manually:** Flash the new zip archive on top of the existing one without uninstalling.

</details>

<details>
<summary><b>Detach from Google Play & Troubleshooting</b></summary>

#### Detach from Google Play (prevent automatic updates)
**1.** Enable **Zygisk** in Magisk settings (or install a standalone module for KernelSU / APatch: open-source [**ReZygisk**](https://github.com/PerformanC/ReZygisk/releases) or **Zygisk Next**).  
**2.** Flash the [**zygisk-detach**](https://github.com/j-hc/zygisk-detach/releases) module and install [**zygisk-detach-app**](https://github.com/j-hc/zygisk-detach-app/releases) APK, grant Root permissions → reboot the device.  
**3.** Open **zygisk-detach-app**, select your target app (**YouTube** / **YouTube Music**) → tap **Detach**.

#### Troubleshooting
• **KernelSU only (blank/stock app or launch issues):**  
Open `KernelSU App` → `Superuser` → select target app (**YouTube** / **YouTube Music**) → *(Custom, if present)* → set `Unmount modules` to **Off** → reboot the device.  
• **Mounting errors (*"Reflash needed"* / *"Suspicious mount detected"*):**  
Install the [**rvmm-zygisk-mount**](https://github.com/j-hc/rvmm-zygisk-mount) module to resolve overlayfs / mount namespace conflicts.  
• **Playback issues & buffering:**  
Go to `Settings` → `RVX` / `Morphe` → `Advanced` → `Spoof video streams`:  
**1.** Try turning **OFF** `Spoof video streams` and restart the app.  
**2.** If playback issues persist, turn **ON** `Spoof video streams`, change the **Default client**, and restart the app.

</details>

## Credits

This build system started as a fork of [**j-hc/revanced-magisk-module**](https://github.com/j-hc/revanced-magisk-module) –
huge thanks to [**j-hc**](https://github.com/j-hc) for the original builder, the module template, and the tooling
(`zygisk-detach`, `rvmm-zygisk-mount`) this repo still relies on.

Patches come from [**lavinhoque33**](https://github.com/lavinhoque33/revanced-patches) (fork of [**anddea**](https://github.com/anddea/revanced-patches)) and
[**MorpheApp**](https://github.com/MorpheApp/morphe-patches).
