
# No WIFI
## Question

**A620M-PLUS WIFI** motherboard doesn't detect WIFI due to a known compatibility issue between this motherboard and the Linux Kernel.

I have connected to the internet via Ethernet or USB Tethering and then installed Ubuntu, then did:

sudo apt-update -y # About 5 minutes
sudo apt-upgrade -y # About 20 minutes
sudo reboot

Still not WIFI.

## Answer

The motherboard's antenna was not installed.

# No middle-click autoscrolling
## Question

n Ubuntu 26.4.1 I am browsing long webpages with my native web browser Firefox.

When I try to do quick vertical scrolling by pressing the mouse scrolling button and moving the mouse down and up, nothing happens.

Why, in Windows 11 Home I can have this behavior out of the box but in Ubuntu I don't have it at all and how to deal with this situation? Short answer.

## Answer

You're looking for system-wide middle-click autoscrolling, equivalent to Windows.

Unfortunately, Ubuntu/GNOME does not provide this behaviour natively as a universal desktop feature.

Solution: Install Scroll Goblin.

    System-wide autoscrolling.
    Works with Wayland and X11.
    Supports browsers and other applications.
    Designed to reproduce Windows-style middle-button scrolling.

---

## Caps Lock continues to work after being turned Off
## Question

---

Ubuntu 26.4.1 doesn't immediately switch to lowercase after I click Caps Lock.

For example, in WIndows 11 Home, if I write the word `Hello` anywhere in the operating system:
The `H` part would appear uppercase with Caps Lock On, and the `ello` part would appear lowercase with Caps Lock Of.
But, in Ubuntu, what usually happens anywhere in the system is that under the same circumstances I get `HELlo` or `HEllo` instead of `Hello`.

It seems to me that Ubuntu "ignores", for some small time, my desire to fully terminate Caps lock immediately and continues to implement it for a bit longer even though I have expressively turned it Off.

I assume, based on past experience that this is a widely known issue for people used to WIndows or other OSs, including Linux based, that don't have this behavior.

How would you name this problem and how to solve it?

Very short answer less focused on explaining what happens and more focused on how to solve this problem in practicality.

Installing the GUI program GNOME Tweaks, then opening it, then Keyboard > Additional Layout Options > Compatibility options > Both Shifts together enable Caps Lock --- didn't solve the problem.

## Answer 1 - workaround Wayland via `keyd` - didn't work

Find out your Ubuntu graphical session:

```
echo $XDG_SESSION_TYPE
```

> Wayland

For Wayland, use keyd, a well known third party tool, considered safer than messing around with Ubuntu's keyboard built-in settings.

sudo apt update
sudo apt install git keyd
git clone https://github.com/wleeaf/capslock-nodelay.git
cd ~/capslock-nodelay
sudo ./install.sh
sudo reboot

## Answer 2 - Modify Wayland

### Verifications

echo "$XDG_SESSION_TYPE"
> Wayland

gnome-shell --version
> GNOME Shell 50.1

echo "=== LIBXKBCOMMON ==="
dpkg -l libxkbcommon0 | grep libxkbcommon

echo "=== XKB MODIFICATION ==="
grep -n 'unlockOnPress' /usr/share/xkeyboard-config-2/compat/caps
> ii libxkbcommon0:amd64 1.13.1-1 amd64 library interface to the XKB compiler - shared library

echo "=== DIVERSION STATUS ==="
dpkg-divert --list /usr/share/xkeyboard-config-2/compat/caps
> NO OUTPUT

echo "=== SYSTEMD OVERRIDE ==="
cat ~/.config/systemd/user/gnome-shell@ubuntu.service.d/disable-xwayland.conf
> [Service]
> ExecStart=
> ExecStart=/usr/bin/gnome-shell --mode=ubuntu --no-x11

echo "=== SYSTEMD UNIT ==="
systemctl --user cat gnome-shell@ubuntu.service
> No files found for gnome-shell@ubuntu.service.

### Code to run

mkdir -p ~/.config/systemd/user/gnome-shell@ubuntu.service.d

cat > ~/.config/systemd/user/gnome-shell@ubuntu.service.d/disable-xwayland.conf <<'EOF'
[Service]
ExecStart=
ExecStart=/usr/bin/gnome-shell --mode=ubuntu --no-x11
EOF

sudo sed -i 's/modifiers = Lock/modifiers = Lock, unlockOnPress=true/' /usr/share/xkeyboard-config-2/compat/caps

sudo reboot


#### If it doesn't work

echo "=== SESSION ==="
echo "$XDG_SESSION_TYPE"
> SAVE THE OUTPUT

echo "=== GNOME ==="
gnome-shell --version
> SAVE THE OUTPUT

echo "=== XKB ==="
grep -n 'unlockOnPress' /usr/share/xkeyboard-config-2/compat/caps
> SAVE THE OUTPUT

echo "=== GNOME LOGS ==="
journalctl --user -b -u gnome-shell@ubuntu.service --no-pager -n 100
> SAVE THE OUTPUT

echo "=== XWAYLAND PROCESSES ==="
pgrep -af Xwayland
> SAVE THE OUTPUT

---

## Copy-pasting in Ubuntu terminal when it is in idle state
## Question

If I want to ccopy-paste in Ubuntu Terminal, I have to do:

```
CTRL + Shift + X
CTRL + Shift + C
CTRL + Shift + V
```

But I want to do just **CTRL+C** or **CTRL+V** as in Windows.

How could I achieve that? Very short answer.

## Answer

Ubuntu's default terminal emulators GNOME or the GNOME based Ptyxis, don't provide this behaviour by default.

In CLUI terminals on GUI operating systems, there are two states: **idle state** and **execution state**.
In execution state, just like in Linux terminals, **CTRL+C** is the interrupt signal.
IN Windows terminals (CMD/PowerShell), in idle state, we can use CTRL+C to copy though.

A workaround is using a third party terminal emulator called Terminator that supports **Smart Copy** which reflects the desired behavior.

---

sudo apt update
sudo apt install linux-firmware
sudo apt install build-essential dkms
sudo reboot

```shell
lspci -nnk | grep -A3 -i network
```

```
8:00.0 Network controller [0280]: MEDIATEK Corp. MT7902 802.11ax PCIe Wireless Network Adapter [Filogic 310] [14c3:7902]
	Subsystem: AzureWave Device [1a3b:6040]
09:00.0 USB controller [0c03]: Advanced Micro Devices, Inc. [AMD] A620 Series Chipset USB 3.1 Controller [1022:43fa] (rev 01)
	Subsystem: ASMedia Technology Inc. Device [1b21:1142]
```

Found the problem. Your Wi-Fi card is MediaTek MT7902 (14c3:7902).
Recommended: Install Linux kernel 7.1 or newer, which includes upstream MT7902 support.

```
uname -r

```

> 7.0.0-48-generic

modinfo mt7921e | grep -i 7902
sudo apt install git dkms build-essential linux-headers-$(uname -r)
cd ~
git clone https://github.com/abdullaabdullazade/mt7902_driver.git
cd mt7902_driver
sudo ./install.sh

All of these actions that's solve the case it hand; Wifi was temproarily recognized but failed to connected; there were also some booting problems after restart and then - after successful boot, no WIFI detection at all.

Conclusion, as of December 2026, latest Ubuntu, fully updated and upgraded, is still lacking on support of pro-gaming-inclined-hardware, even on basic things like WIFI connection; though it may robust with Ethernet or Tethering.
