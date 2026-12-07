# Ubuntu Live USB — eGPU Detection Test

## 1. Create a bootable USB

1. Download [Ubuntu Desktop](<https://ubuntu.com/download/desktop>).
2. Download [Rufus](<https://rufus.ie/>).
3. Insert an empty USB drive (8 GB minimum).
4. Open Rufus.
5. Select your USB drive.
6. Select the Ubuntu ISO.
7. Partition scheme: **GPT**.
8. Target system: **UEFI**.
9. Click **Start**.

## 2. Boot Ubuntu

1. Shut down Windows.
2. Leave the Thunderbolt cable disconnected.
3. Turn on the laptop and press **F12** repeatedly.
4. Select your USB drive under UEFI boot devices.
5. Select **Try Ubuntu**, not Install Ubuntu.

## 3. Test the eGPU

1. Once Ubuntu has loaded, connect the Thunderbolt cable.
2. Open Terminal (`Ctrl + Alt + T`).
3. Run:

bash

```bash
lspci -nn | grep -Ei 'NVIDIA|VGA|3D|Display'
```

## 4\. Interpret the result

- **GTX 1660 SUPER appears:** Investigate Windows.
- **Only 940MX appears:** Investigate Thunderbolt/PCIe enumeration and firmware compatibility.
