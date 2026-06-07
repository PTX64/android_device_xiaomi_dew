## Root a Xiaomi device by patching init_boot.img with Magisk

**Warning:** Unlocking the bootloader and rooting can void your warranty, and may permanently brick your device. Back up all important data before proceeding.

---

### Prerequisites
- A computer (Windows/macOS/Linux) with adb and fastboot installed.
- USB drivers (Windows) or appropriate USB setup for macOS/Linux.
- An unlocked bootloader (Mi Unlock Tool). Unlocking wipes device data.
- The stock init_boot.img that exactly matches your current firmware build.
- Magisk APK (latest) downloaded from the official releases page: https://github.com/topjohnwu/magisk/releases

---

### Steps

#### 1. Prepare device and files
1. Download the Magisk APK and extract the correct stock init_boot.img.
2. Place init_boot.img in an easy-to-access folder on your computer. You can also copy init_boot.img to the device for patching.

#### 2. Enable developer options
1. Settings > About phone > Tap **Build number** 7 times to enable Developer options.  
2. Developer options > enable **USB debugging**.  

#### 3. Install Magisk app
1. On the device, allow installation from unknown sources if prompted.  
2. Install the Magisk APK.

#### 4. Patch the stock init_boot.img with Magisk
1. Open the Magisk app.  
2. Tap **Install** > **Install** > **Select and patch a file**.  
3. Select the stock init_boot.img (copy it to the device first if needed).  
4. Wait for Magisk to patch the file. The patched image (e.g., magisk_patched.img) will be saved to the device’s Download folder.

#### 5. Transfer patched image to computer
1. Using USB or adb, copy magisk_patched.img from the device to the computer into the folder where fastboot is available:
   ```
   adb pull /sdcard/Download/magisk_patched.img
   ```

#### 6. Reboot device to fastboot/bootloader
- Power off, then boot to fastboot (commonly Volume Down + Power), or run:
  ```
  adb reboot bootloader
  ```

#### 7. Flash the patched boot image with fastboot
1. In a terminal/command prompt where magisk_patched.img is located, verify the device:
   ```
   fastboot devices
   ```
2. Flash the patched image:
   ```
   fastboot flash boot magisk_patched.img
   ```
3. Reboot:
   ```
   fastboot reboot
   ```

#### 8. Verify root
1. Open the Magisk app — it should show Magisk is installed.  
2. Optional check via adb:
   ```
   adb shell
   su
   id
   ```

---

### Troubleshooting
- Bootloop after flashing: restore original boot:
  ```
  fastboot flash boot original_init_boot.img
  fastboot reboot
  ```
- Ensure the init_boot.img matches your exact firmware build.
- OTAs may fail or unroot the device; re-patch and re-flash after updates.
- Some devices have AVB/dm-verity or other protections requiring additional device-specific steps.

---

### Quick command summary
- Patch on device via Magisk app (creates magisk_patched.img).
- Pull patched image:
  ```
  adb pull /sdcard/Download/magisk_patched.img
  ```
- Reboot to bootloader:
  ```
  adb reboot bootloader
  ```
- Flash:
  ```
  fastboot flash boot magisk_patched.img
  fastboot reboot
  ```
