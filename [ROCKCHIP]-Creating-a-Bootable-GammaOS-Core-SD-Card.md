# GammaOS Core: Creating a Bootable SD Card

- IF USING MIYOO FLIP, FOLLOW THIS FIRST: https://github.com/TheGammaSqueeze/GammaOSCore/wiki/Miyoo-Flip-Install
- IF USING GKD BUBBLE, FOLLOW THIS FIRST: https://github.com/TheGammaSqueeze/GammaOSCore/wiki/Flashing-the-SPI-NOR-Firmware-on-the-GKD-Bubble-Linux-Gaming-Device

## **Recommended SD Card**
A **32GB A2 spec microSD card** is required, with performance equivalent to:
- [Samsung Pro Plus](https://www.samsung.com/uk/memory-storage/memory-card/memory-card-pro-plus-microsd-card-128gb-mb-md128sa-eu/)
- [SanDisk Extreme Gaming](https://shop.sandisk.com/en-gb/products/memory-cards/microsd-cards/sandisk-extreme-uhs-i-for-mobile-gaming-microsd?sku=SDSQXAH-064G-GN6GN)

### **DO NOT USE AMAZON BASICS OR CHEAP BRANDS. These are unreliable. **

Using low-quality cards may result in poor performance or boot failures.
![image](https://github.com/user-attachments/assets/4be88f0d-71b4-4d09-a916-27866b364135)

----------------------------

## Instructions (Windows Only)

### **Important Notes**
- **Do NOT use DD, Win32DiskImager, or balenaEtcher** etc. Tools like these will not work. Only use the supplied SDDiskTool.
- Ensure you have **7-Zip** installed to extract files.

### Steps
1. **Download Required Files**:
   - GammaOS Core image for your device: [Releases](https://github.com/TheGammaSqueeze/GammaOSCore/releases).
   - `SDDiskTool_v1.69.zip`.

2. **Extract Files**:
   - Extract `SDDiskTool_v1.69.zip`.
   - Extract `GammaOS_Core_BetaX_XXX.7z` using the password provided.

3. **Insert SD Card**:
   - Use a reliable card reader to insert your microSD card.

4. **Open SD Firmware Tool**:
   - Launch `SD_Firmware_Tool.exe` from the `SDDiskTool_v1.69` folder.
![image](https://github.com/user-attachments/assets/69547640-cba5-4944-a7e8-6cb8896368bf)


5. **Select Options**:
   - Choose **SD Boot** in the application.
   - Click **Firmware** and select the extracted `.img` file from the GammaOS Core archive.
![image](https://github.com/user-attachments/assets/d431dfb4-5048-4cf7-a135-0522f188613e)


6. **Create the Bootable Card**:
   - Click **Create**. This may take a few attempts to succeed.
![image](https://github.com/user-attachments/assets/1b81959c-8938-4340-ab6b-8f77d75f336f)


7. **Finish**:
   - Eject the microSD card once completed.
   - Insert the card into your device and boot as you would with any Linux OS.
