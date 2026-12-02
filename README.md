# Hackintosh

> **It's the End of Times for Hackintosh.**
We knew this day would come. _Hackintosh is dead. Long live the Hackintosh!_ But we'll see the sun rise for the Hackintosh one last time with **MacOS Tahoe**.

This is the guide for **OpenCore 1.0.8** Hackintosh build based on i7 9700KF | ASUS B360-G Gaming | Radeon RX 6600XT | 32GB RAM | running **MacOS 26.7.3 Tahoe** like a **Mac Pro** _(MacPro7,1 SMBIOS)_.

## Table of Contents

- [Hackintosh](#hackintosh)
	- [Table of Contents](#table-of-contents)
	- [Warning](#warning)
	- [Why use Mac Pro model](#why-use-mac-pro-model)
	- [Hardware](#hardware)
	- [BIOS settings](#bios-settings)
	- [Display settings](#display-settings)
	- [MacOS 26 Tahoe setup](#macos-26-tahoe-setup)
	- [USB Ports](#usb-ports)
	- [Sleep](#sleep)
	- [Windows Notes](#windows-notes)
	- [Final Steps](#final-steps)
	- [Cleaning the EFI](#cleaning-the-efi)

## Warning 
**Please read** the [OpenCore Guide](https://dortania.github.io/OpenCore-Install-Guide/) to **understand the process** and make any changes if you require different settings.

> **Warning!**
Custom configuration for this _specific CPU, motherboard, graphics card and NVMe listed below_. If your computer's components are different, **DO NOT USE THIS CONFIGURATION AND MAKE YOUR OWN ONE ACCORDING TO YOUR HARDWARE**.

> **Audio!**
Motherboard audio has been **disabled on MacOS Tahoe**. Please use audio through the HDMI or DisplayPort connectors on your dedicated graphics card.

## Why use Mac Pro model
- **The last standing Intel's desktop Macintosh**
- **AMD GPU** for full performance;
- **h264** and **h265** video **encoding** and **decoding** working;
- **No DRM issues** _(you can use Apple TV+ and Safari for Netflix and PrimeVideo)_.

## Hardware

|       Type       | Item                                                                                                                                                                                             |
| :--------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|     **CPU**      | **[Intel i7 9700KF](https://www.intel.com.br/content/www/br/pt/products/sku/190885/intel-core-i79700kf-processor-12m-cache-up-to-4-90-ghz/specifications.html)** 9th gen 8 core 3,6GHz with Turbo Boost up to 4,9GHz          |
| **Motherboard**  | **[ASUS ROG STRIX B360-G Gaming](https://rog.asus.com/motherboards/rog-strix/rog-strix-b360-g-gaming-model/)** Micro ATX see **[recommended settings](#bios-settings)**                                                                                               |
|     **RAM**      | **2 x [Kingston KVR26N19D8/16](https://www.kingston.com/datasheets/KVR26N19D8_16.pdf)** 32GB DDR4 2666MHz _(native jedec speed without XMP profile)_                                                                   |
|     **GPU**      | **[Sapphire RX 6600XT 8GB](https://www.sapphiretech.com/en/consumer/pulse-radeon-rx-6600-xt-8g-gddr6)** Dedicated Video Card                                                                         |
|     **NVMe**     | **[SSSTC CA5-8D256](https://www.ssstc.com)** 256GB PCIe NVMe                                               |
|     **Bluetooth**     | **[TP-Link UB400 version 1.0](https://www.tp-link.com/en/home-networking/bluetooth-adapter/ub400/)** Bluetooth 4.0 USB adapter _(connected to HS07 USB port as internal)_                                               |
|  **Coolers**  | **[Montech DT24](https://www.montechpc.com/en/products_detail.php?nid=299&s_ok2=)** CPU air cooler<br />**3 x [Fractal Aspect 12](https://www.fractal-design.com/products/fans/aspect/aspect-12/black/)** 120mm silent air case cooler _(System Fan 1, 2 and 2b)_                                                                                                      |
| **Power Supply** | **[Corsair CX550](https://www.corsair.com/br/pt/p/psu/cp-9020121-ww/cx-series-cx550-550-watt-80-plus-bronze-certified-atx-psu-ww-cp-9020121-ww)**  _(use **[this link](https://www.corsair.com/ww/en/s/power-supply-calculator)** to calculate your power supply need)_                                           |
|     **Case**     | **[Fractal Pop Mini Silent](https://www.fractal-design.com/products/cases/pop/pop-mini-silent/black-tg-clear/)** Very silent Micro ATX case                |
|     **Display**     | **[Samsung LU28R55](https://www.samsung.com/br/monitors/high-resolution/uhd-monitor-28-inch-lu28r550uqlmzd/)** 28,5 inch 4K (3840x2160) see **[recommended settings](#display-settings)**               |

## BIOS settings

ASUS ROG STRIX B360-G Gaming using **BIOS version 3101** settings for MacOS:

- Exit &gt; **Load Optimized Defaults**
- Advanced &gt; Platform Misc Configuration &gt; PCI Express Native Power Management &gt; **Enabled**
- Advanced &gt; Platform Misc Configuration &gt; Native ASPM &gt; **Enabled**
- Advanced &gt; Platform Misc Configuration &gt; PCH DMI ASPM &gt; **Auto**
- Advanced &gt; Platform Misc Configuration &gt; ASPM 0 &gt; **Auto**
- Advanced &gt; Platform Misc Configuration &gt; L1 Substates &gt; **Disabled**
- Advanced &gt; Platform Misc Configuration &gt; PCI Express Clock Gating &gt; **Enabled**
- Advanced &gt; Platform Misc Configuration &gt; DMI Link ASPM Control &gt; **Disabled**
- Advanced &gt; Platform Misc Configuration &gt; PEG - ASPM &gt; **Disabled**
- Advanced &gt; CPU Configuration &gt; Software Guard Extensions (SGX) &gt; **Disabled**
- Advanced &gt; CPU Configuration &gt; Intel (VMX) Virtualization Technology &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; Intel SpeedStep &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; Intel SpeedShift Technology &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; Turbo Mode &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CPU C-states &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; Enhanced C-states &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CPU C3 Report &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CPU C6 Report &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CPU C7 Report &gt; **CPU C7s**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CPU C8 Report &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CPU C9 Report &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CPU C10 Report &gt; **Enabled**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; Package C State Limit &gt; **CPU Default**
- Advanced &gt; CPU Configuration &gt; CPU Power Management Control &gt; CFG Lock &gt; **Disabled**
- Advanced &gt; System Agent (SA) Configuration &gt; VT-d &gt; **Enabled**
- Advanced &gt; PCH Configuration &gt; System Time and Alarm Source &gt; **Legacy RTC**
- Advanced &gt; PCH Storage Configuration &gt; SATA &gt; **Disabled**
- Advanced &gt; Onboard Devices Configuration &gt; HD Audio &gt; **Disabled**
- Advanced &gt; Onboard Devices Configuration &gt; Serial Port Configuration &gt; **Off**
- Advanced &gt; PCI Subsystem Settings &gt; Above 4G Decoding &gt; **Enabled**
- Advanced &gt; PCI Subsystem Settings &gt; Re-Size BAR Support &gt; **Auto**
- Advanced &gt; PCI-FW Configuration &gt; TPM Device Selection &gt; **PTT**
- Advanced &gt; Trusted Computing &gt; Secure Device Support &gt; **Disabled**
- Advanced &gt; USB Configuration &gt; XHCI Hand-off &gt; **Enabled**
- Boot &gt; CSM (Compatibility Support Module) &gt; Launch CSM &gt; **Disabled**
- Boot &gt; Secure Boot &gt; OS Type &gt; **Other OS**
- Boot &gt; Fast Boot &gt; **Disabled**
- Exit &gt; **Save Changes & Reset**

## Display Settings

Samsung 28,5" 4K model LU28R550UQLMZD **Firmware version 1007.1** settings for MacOS:

- System &gt; FreeSync &gt; **Off**

## MacOS 26 Tahoe setup

- Download the full installer directly from Apple on a MacOS computer with `softwareupdate --list-full-installers` and `softwareupdate --fetch-full-installer --full-installer-version 26.x.x` _(or use the links on **[OSXDaily downloads](https://osxdaily.com/where-download-macos-installers/)**)_;
- The installer is saved to **`/Applications/Install macOS Tahoe.app`**. There is no need to run it;
- Make a **USB** install disk _(the example below uses a USB device named USB and makes Tahoe installation disk)_:
```bash
sudo /Applications/Install\ macOS\ Tahoe.app/Contents/Resources/createinstallmedia --volume /Volumes/USB
```
- After creating the USB install drive, close the MacOS installer app if it is open;
- **Download** the **[git repo sources](http://github.com/elieserme/hackintosh/zipball/main/)** and use the **EFI** folder **or clone it** with following command:

```bash
git clone git@github.com:elieserme/hackintosh.git
```

The tools below need Python 3. Install it with **`xcode-select --install`** _(Command Line Tools)_ or the **[Python installer](https://www.python.org/downloads/)**. Copies of **ProperTree** and **MountEFI** are also included in the **`scripts`** folder of this repo.

Download **[ProperTree](https://github.com/corpnewt/ProperTree/zipball/master/)** to edit the **`config.plist`** file and change **PlatformInfo** values to your own machine:
- **MLB**, **SystemSerialNumber** and **SystemUUID** can be generated by downloading and use **[GenSMBIOS utility](https://github.com/corpnewt/GenSMBIOS/zipball/master/)**;
- Before use a generated **SystemSerialNumber**, check it on **[Apple Database](https://checkcoverage.apple.com)** _(If it is valid, generate another and repeat if necessary until find an invalid and unused one)_; 
- **ROM** is the Mac address of the **en0** network adapter _(Intel i219v gigabit port)_. Use the **Network Settings > Advanced > Hardware** panel to copy the Mac address _(only numbers and letters, without the : chars)_;
- Inside the **`config.plist`** search and replace **AAAAAAAAAAAA** with your generated _SystemSerialNumber_ value, **BBBBBBBBBBBBBBBBBB** with _MLB_ value and **CCCCCCCC-CCCC-CCCC-CCCC-CCCCCCCCCCCC** with _SystemUUID_ value;
- **ROM** is a `<data>` field, so **do not** search and replace **DDDDDDDD** in a text editor: the XML stores it as Base64 and pasting a Mac address there produces wrong bytes. Edit the **ROM** value **in ProperTree**, which shows data fields as hex, and type the 12 hex digits of the Mac address _(e.g. `001122AABBCC`)_:
```xml
<key>PlatformInfo</key>
<dict>
	<key>Automatic</key>
	<true/>
	<key>CustomMemory</key>
	<false/>
	<key>Generic</key>
	<dict>
		<key>MaxBIOSVersion</key>
		<false/>
		<key>AdviseFeatures</key>
		<true/>
		<key>SystemMemoryStatus</key>
		<string>Auto</string>
		<key>MLB</key>
		<string>BBBBBBBBBBBBBBBBBB</string>
		<key>ProcessorType</key>
		<integer>3841</integer>
		<key>ROM</key>
		<data>DDDDDDDD</data>
		<key>SpoofVendor</key>
		<true/>
		<key>SystemProductName</key>
		<string>MacPro7,1</string>
		<key>SystemSerialNumber</key>
		<string>AAAAAAAAAAAA</string>
		<key>SystemUUID</key>
		<string>CCCCCCCC-CCCC-CCCC-CCCC-CCCCCCCCCCCC</string>
	</dict>
	<key>UpdateDataHub</key>
	<true/>
	<key>UpdateNVRAM</key>
	<true/>
	<key>UpdateSMBIOS</key>
	<true/>
	<key>UpdateSMBIOSMode</key>
	<string>Create</string>
	<key>UseRawUuidEncoding</key>
	<false/>
</dict>
```
- Mount the **EFI partition** of the **USB** disk with **[MountEFI](https://github.com/corpnewt/MountEFI/zipball/master/)** utility and **copy your EFI folder** to **`/Volumes/EFI`**
- **Boot** the target machine with **USB** disk you just made
- Use **Clear NVRAM** and reboot to make a clean install
- Use **Disk Utility** to erase a **APFS / GUID Partition Map** volume and **install MacOS**
- Finish **normal** MacOS setup

## USB Ports

The included **`USBMap.kext`** with USB mapping is for the **ASUS ROG STRIX B360-G Gaming and MacPro7,1 SMBIOS only** with all external **USB 3** ports enabled.

Keep in mind that **you have to choose what ports to enable**, because **MacOS has a 15 logical ports limit** and each port has 2 logical ports _(one physical port has one USB 2 and one USB 3 personality... so **2 logical ports for each USB 3.0 port**)_.

![Motherboard](/images/motherboard.png)

## Sleep
Sometimes after sleep the computer will **wake every few minutes**. Normal Macs do this for several reasons, like other devices near. If you require a deep sleep without random wakeups, use the commands below to **disable these features**:
```bash
sudo pmset proximitywake 0
```
This is a desktop machine, you may want to **disable hibernation**:
```bash
sudo pmset hibernatemode 0
```
If you want to **restore the default** factory settings:
```bash
sudo pmset -a restoredefaults
```

You know that **Power Button can turn on and wake the computer** from Sleep and Hibernate modes. But you can make the Power Button **turn off the display and sleep like a real Mac too** with the following command:
```bash
defaults write com.apple.loginwindow PowerButtonSleepsSystem -bool yes
```

To **verify the current values** on your computer and **see what services are preventing the system to sleep**, use the following command:
```bash
pmset -g live
```

The commands above **work on a real Mac** computer too, if you want deep sleeps just follow the same steps.

All of these power settings are applied at once by **[`scripts/power.sh`](scripts/power.sh)**.

## Windows Notes
  
- **Download [Apple TimeCapsule Driver](https://raw.github.com/elieserme/hackintosh/main/b360-g/drivers/AirPortSetup.exe) _(optional)_**
- **Download [Windows EFI Mounter](https://raw.github.com/elieserme/hackintosh/main/b360-g/drivers/WinEFIMounter-static.exe) _(optional)_**

> **TimeCapsule on Windows:**
To use TimeCapsule driver, first enable the **SMB 1.0/CIFS** on Windows (use the _**Turn Windows features on or off**_ dialog for this). The same apply if you have a Windows file server that will be accessed by a MacOS machine or vice-versa.

## Final Steps

The EFI folder configuration already comes with SecureBootModel disabled by default. After successfully installing MacOS you can enable it as below.

> **MacOS Updates:**
Using Sonoma 14.4 and later, every time you update MacOS, you need to first disable SecureBootModel (Disabled). After the update, you can enable it again (Default). Remember to **Clear NVRAM** each time you enable or disable this settings.

- Enable the **SecureBootModel** in **`config.plist`**:
```diff
	<key>SecureBootModel</key>
-	<string>Disabled</string>
+	<string>Default</string>
```

## Cleaning the EFI

- If you **do not want** the **Boot Menu**, disable it in **`config.plist`** to boot like a real Mac:
```diff
	<key>ShowPicker</key>
-	<true/>
+	<false/>
```

- After **disable FileVault 2** you can remove the patch enabled by default:

```diff
<dict>
	<key>Arguments</key>
	<string></string>
	<key>Comment</key>
	<string>apfs_aligned.efi</string>
	<key>Enabled</key>
-	<true/>
+	<false/>
	<key>LoadEarly</key>
	<false/>
	<key>Path</key>
	<string>apfs_aligned.efi</string>
</dict>
```

and

```diff
	<key>EnableJumpstart</key>
-	<false/>
+	<true/>
```
