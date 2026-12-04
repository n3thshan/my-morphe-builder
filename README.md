# my-morphe-builder

Fork of [j-hc/revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module) customized to build my personal set of APKs with community Morphe patches. 

## What it does

* On a daily schedule, the set of APKs are fetched and then built with their relevant Morphe patches automatically in the cloud. No need to locally build apps. It is recommended to use this repo with [[#Obtainium]]. 
* It currently builds the following apps:
	* **Facebook** – [SysAdminDoc/HushFacebook](https://github.com/SysAdminDoc/HushFacebook)
	* **Google Photos** – [Akash-Sriram/morphe-google-photos](https://github.com/Akash-Sriram/morphe-google-photos)
	* **Notesnook** – [hxreborn/morphe-patches](https://github.com/hxreborn/morphe-patches)
	* **Truecaller** – [heval99/Heval-Morphe-Patches](https://github.com/heval99/Heval-Morphe-Patches)
	* **WhatsApp** – [mich111discord/MightyMichs-Patches](https://github.com/mich111discord/MightyMichs-Patches)
* The project supports the **arm64-v8a** architecture only.
* Facebook is built from the Android 9+ build that APKPure serves: CI decodes its packed DEX files on the runner before patching (the patches officially target the Android 11+ build).
* Google Photos is built from the newest non-experimental APKPure version its patches support (currently 8.0.0.1011730683). The GmsCore support patch is on, so it installs as `app.morphe.android.apps.photos` and needs MicroG/GmsCore on the phone.
* Notesnook is built from the official 3.4.17 release, not the newest one. Its build code differs from the patch target, so CI force-applies the patches.
* WhatsApp uses the `com.whatsapp` package, so it replaces the official app (uninstall that one first). The "Typing indicator" patch is on. The patch author warns that protocol changes can risk a ban — try it with a secondary account first.

## Obtainium

<a href="./obtainium-import.json"><img src="https://wispydocs.pages.dev/images/badge_obtainium.png" alt="Get it on Obtainium" width="280"></a>

1. Click the above 
2. Download the `.json` file
3. Import it inside of Obtainium 

## Credits 
- https://github.com/j-hc/revanced-magisk-module
- https://github.com/EFForg/apkeep
