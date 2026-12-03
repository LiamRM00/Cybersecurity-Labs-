[kali-usb-wifi-lab.md](https://github.com/user-attachments/files/35823655/kali-usb-wifi-lab.md)
# Setting Up a USB Wi-Fi Adapter in Kali Linux

## Objective

Pass a USB Wi-Fi adapter through to a Kali Linux virtual machine, verify that Kali creates a wireless interface, and confirm that the adapter can capture Wi-Fi frames from my test access point in monitor mode.

## Lab setup

- **Host:** MacBook Pro running UTM
- **Guest:** Kali Linux
- **Hardware:** USB Wi-Fi adapter, including a Realtek adapter used for the troubleshooting exercise
- **Tools:** `lsusb`, `dmesg`, `ip`, `iw`, Aircrack-ng, and Wireshark

## 1. Attach the adapter and verify USB passthrough

1. Plug the adapter into the host and start Kali Linux.
2. In the running VM's USB device menu, select the adapter to attach it to Kali.
3. From a Kali terminal, verify that the guest sees the device.

   ```bash
   lsusb
   sudo dmesg | tail -n 40
   ```

   Look for the adapter in `lsusb` and any driver or firmware messages in the recent kernel logs.

4. Check whether Kali created a wireless interface.

   ```bash
   ip link
   iw dev
   ```

   The original lab also used `ifconfig` and `iwconfig`. If the adapter appears in `lsusb` but there is no wireless interface, follow the Realtek troubleshooting path below.

5. If the interface exists and is down, bring it up. Use the name reported by Kali if it differs from `wlan0`.

   ```bash
   sudo ip link set wlan0 up
   ip link show wlan0
   ```

## 2. Verify monitor mode and capture test traffic

1. Enable monitor mode and check the interface name.

   ```bash
   sudo airmon-ng start wlan0
   iw dev
   ```

   Look for an interface with `type monitor`. It may be named `wlan0mon`, or it may retain the original name. Use the name shown by `iw dev`.

2. Use `airodump-ng` to confirm that the adapter sees your test access point. Replace `<monitor-interface>` with the actual interface name.

   ```bash
   sudo airodump-ng <monitor-interface>
   ```

3. Stop the terminal capture with **Ctrl+C**. Open Wireshark and select that same monitor interface to start a new capture. Look for 802.11 frames, such as beacon frames from your test access point.

## 3. Troubleshoot the Realtek adapter in UTM

The Realtek adapter appeared in the USB checks, but Kali initially showed no wireless interface. After a reboot, the interface appeared. The next capture attempt detected the adapter but showed no packets.

1. Check the USB ID and kernel messages, then refresh package metadata and search for Realtek packages.

   ```bash
   lsusb
   sudo dmesg | tail -n 40
   ip link
   iw dev
   sudo apt update
   apt search realtek
   ```

   The exact package installed was not recorded. Use the adapter's USB ID and any missing-firmware or driver messages to identify the package for that chipset.

2. Reboot Kali and check `ip link` and `iw dev` again. In this lab, the wireless interface appeared after rebooting.
3. If the interface appears but the capture is empty, check that the USB device is still attached, confirm the monitor interface name, and verify that your test access point is broadcasting.
4. If the problem persists in UTM, shut down Kali, change the VM's USB setting to **USB 2.0**, and boot Kali again. Reattach the adapter to the guest.
5. Check the interface with `ip link` and `iw dev`, then repeat the monitor-mode and capture checks. In the final lab step, I selected the wireless interface in Wireshark.

## Results and takeaways

- **USB detected:** `lsusb` confirmed that Kali could see the Realtek adapter.
- **Interface detected:** The wireless interface appeared after rebooting.
- **Capture troubleshooting:** I switched UTM to USB 2.0 after an empty capture, reattached the adapter, and reopened the wireless interface in Wireshark. My notes do not record a packet count or confirm whether the final capture contained frames.
- **What I learned:** USB detection, wireless interface creation, and packet capture are separate checks. Testing each in order helped narrow down where the setup was failing.

## Reference

- [Kali Linux Aircrack-ng documentation](https://www.kali.org/tools/aircrack-ng/)
