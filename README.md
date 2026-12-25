<div align="center">

# Apex Hardware Spoofer

**Reset your hardware fingerprint and bypass HWID bans without driver installation.**

[![Windows](https://img.shields.io/badge/OS-Windows-blue)](https://shields.io/)
[![Category](https://img.shields.io/badge/Type-Spoofer-orange)](https://shields.io/)
[![License](https://img.shields.io/badge/License-MIT-green)](https://shields.io/)

</div>

You queue for Apex Legends and get kicked before the match starts. The error code confirms it: your hardware ID is blacklisted. You buy a new GPU but the ban follows you because the motherboard serial remains the same. This tool masks those unique identifiers temporarily so you can play on your current rig.

## 🚀 Quick start

1. Download the archive from the section at the bottom of this page.
2. Extract the contents to a folder on your desktop or documents.
3. Close Apex Legends, Easy Anti-Cheat, and any overlay software like Discord or MSI Afterburner.
4. Right-click the executable and select "Run as administrator".
5. Click "Spoof" in the interface, wait for the success message, then launch the game.

No compiler needed. No driver installation required. The tool operates in user-space and reverts changes after a reboot unless you choose to make them persistent.

## 🛡️ Before the first launch

*   **Disable Windows Defender:** Real-time protection often flags hardware manipulation tools as false positives. Add the extraction folder to your exclusions list before downloading.
*   **Close Overlays:** Discord, NVIDIA GeForce Experience, and RivaTuner Statistics Server can interfere with the spoofing process. Exit them completely from the system tray.
*   **Admin Rights:** The tool requires administrative privileges to access and modify registry keys associated with hardware IDs. Without admin rights, it will fail silently.
*   **Backup Important Data:** While rare, modifying system identifiers can cause activation issues with Windows or other software. Create a restore point before proceeding.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| 🖥️ **Disk Serial Masking** | Changes the volume serial number of your primary drive to a random hex value. |
| 🧠 **MAC Address Randomization** | Spoofs the physical address of your network adapter to break network-level tracking. |
| 📟 **GPU UUID Rotation** | Generates a new unique identifier for your graphics card, preventing GPU-based bans. |
| 📝 **Registry Cleaning** | Removes leftover traces of previous hardware configurations from the Windows Registry. |
| 🔌 **USB Device History** | Clears the USB device history that some anti-cheats use to fingerprint your peripheral setup. |
| 🔄 **One-Click Revert** | Restores your original hardware IDs instantly if you need to return to your main account. |

## ⚙️ Settings that matter

*   **Persistence Mode:** Off by default. If enabled, the spoofed IDs remain active after a reboot. Use this only if you plan to play exclusively on the spoofed identity. Leaving it off ensures your real hardware ID returns after a restart, keeping your main PC clean.
*   **Network Adapter Selection:** If you have multiple Ethernet or Wi-Fi adapters, ensure the correct one is selected in the dropdown. Spoofing the wrong adapter leaves your actual connection exposed.
*   **Drive Selection:** By default, the tool targets the C: drive. If your game is installed on a secondary SSD, you must manually select that drive letter to ensure its serial number is also masked.

## 🙋 Who it's for

*   **Banned Players:** Users who have received a HWID ban and want to play on their existing hardware without buying new components.
*   **Privacy Conscious Gamers:** Players who want to prevent games from collecting permanent hardware fingerprints for tracking purposes.
*   **Testers:** Developers or users who need to simulate different hardware environments for testing game compatibility or anti-cheat responses.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11 (64-bit) |
| **Runtime** | Microsoft Visual C++ Redistributable 2015-2022 |
| **Rights** | Administrator privileges required |
| **Anti-Cheat** | Compatible with Easy Anti-Cheat (user-mode only) |
| **Disk Space** | Less than 10 MB |

> **Warning:** Anti-cheat systems like Easy Anti-Cheat update frequently. While this tool operates in user-space and avoids kernel-level detection, there is no guarantee of safety. Always test on an account you are willing to lose. Using this tool on your main account is strongly discouraged.

## 💡 Tips

*   **Reboot After Spoofing:** Even if the tool says success, a full system reboot ensures all cached hardware IDs in memory are cleared before the anti-cheat loads.
*   **Check Game Files:** After spoofing, verify the integrity of your Apex Legends files through Steam or EA App. Corrupted config files can sometimes trigger additional flags.
*   **Avoid Pattern Changes:** Do not change your spoofed IDs every single session. Rapidly changing hardware signatures can look more suspicious to automated detection systems than a static, albeit fake, identity.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
There is always a risk. While this tool does not inject code into the game, manipulating hardware IDs is a violation of the Terms of Service. Easy Anti-Cheat may detect the discrepancy between reported and actual hardware. Use at your own risk.
</details>

<details>
<summary>Why does Windows Defender flag this?</summary>
Hardware spoofers modify system registries and identifiers, which is behavior commonly associated with malware. This is a false positive. You must add an exclusion for the folder to run the tool.
</details>

<details>
<summary>Does this require a reboot?</summary>
For the best results, yes. Some hardware IDs are cached by the operating system and the anti-cheat driver during boot. A reboot ensures the new IDs are read from the start.
</details>

<details>
<summary>Can I revert to my original IDs?</summary>
Yes. The tool includes a "Revert" button that restores the original hardware identifiers stored in a backup file created during the first spoof. Keep this backup file safe.
</details>

<details>
<summary>Does it work with Valorant or Call of Duty?</summary>
No. This tool is specifically tuned for Apex Legends and Easy Anti-Cheat. Valorant uses Vanguard (kernel-level) and Call of Duty uses Ricochet, which require different methods and carry higher risks.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Tool crashes on launch** | Ensure you have the latest VC++ Redistributables installed. Run as Admin. |
| **Game still detects ban** | You may have missed a drive or network adapter. Check all selections. Reboot your PC. |
| **Internet stops working** | The MAC address spoof may have conflicted with your router. Use the "Revert" function and restart your router. |

## 📥 Download

1.  Scroll to the link below.
2.  Click the button to get the archive.
3.  Extract and run.

👉 **[Get the latest build](https://apex.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Respawn Entertainment or Electronic Arts.
