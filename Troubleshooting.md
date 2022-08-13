This page summarizes what you should try when you encounter performance or stability issues.

If your situation does not improve by trying the solutions here, or if you cannot find the cause of your issue, it may be an issue on Synology's side (USB xHCI host controller hardware or its driver). In that case, there is no solution at this time.

Reports from other users may helpful in guessing whether the problem is on the Synology side.

* [Compatibility of r8152-based hardwares](https://github.com/bb-qq/r8152/wiki/Compatibility)
* [Compatibility of aqc111-based hardwares](https://github.com/bb-qq/aqc111/wiki/Compatibility)

# Stability Issues

## Change the USB port to be connected

Front ports tend to be more stable, but some users have reported they got better stability with rear ports

## Use a self-powered USB hub or Y cable

In some environments, the power supply of USB ports may be insufficient. It causes forcing the device into the slow/low-power mode or stopping.

For example, the following products would be good (I don't actually have any.)

* [StarTech.com 4 Port USB 3.0 Hub SuperSpeed 5Gbps ST4300MINI](https://amzn.to/3PejwoX)
* [ANRANK USB 3.0 Female to Dual USB Male Extra Power Data Extension Cord Adapter Splitter Y-Cable Black](https://amzn.to/3JN8s0X)

## Do not use USB adapters with L-shaped connectors or USB extension cables.

Synology's USB ports are sensitive to noise, so you should not use these accessories even if they are of acceptable quality for PC use.

## Reverse the orientation of the Type-C connector.

Some dongles have a USB Type-C port and are shipped with a Type-C to Type-A converter cable, but some of these cables may result in a USB 2.0 connection if the wrong side is used.

## Try a direct connection to a PC

Some switches sometimes fail to auto-negotiate the Multi-Giga link or may cause compatibility issues with the SFP transceiver module. Connecting without a Switch eliminates this possibility.

## Use the latest drivers and firmware

Your NIC, switch, or router may have a newer version of firmware or drivers than the version that came with it when it shipped. Also, the version available on the vendor's page is often newer than the version distributed via Windows Update.

* [Marvell(Aquantia) Drivers & Firmwares](https://www.marvell.com/support/downloads.html#)
  * The Latest firmware for QNAP QNA-UC5G1T and other AQC111U-based products is also available.
* [Realtek Drivers](https://www.realtek.com/ja/downloads)
* [Intel® Network Adapter Driver for Windows® 10](https://www.intel.co.jp/content/www/jp/ja/download/18293/intel-network-adapter-driver-for-windows-10.html)
* [TP-Link Download Center](https://www.tp-link.com/us/support/download/)
* [MikroTik Software Downloads](https://mikrotik.com/download)
* [ASUS - How to update the firmware](https://www.asus.com/support/FAQ/1008000/)

# Performance issues

## Try a different ethernet cable

Changing configurations can cause cable quality issues even if there are no problems with other hardware. 
Category 5e/6/6A cables are required in a Multi-Giga environment. Category 7 cables are almost a scam and should not be used.

In the balance of quality and cost, I personally recommend the following products:

* [Cat6A Ethernet Patch Cable](https://amzn.to/3QrFGoW) by Monoprice 
* [Cat6 Ethernet Patch Cable](https://store.ui.com/collections/unifi-accessories/products/unifi-ethernet-patch-cable-with-bendable-booted-rj45) by Ubiquiti Networks 

## Increase MTU

USB transactions consume a lot of CPU power and have a high overhead. Transmitting more data in a single packet at a time may reduce this overhead and improve performance.

## Measuring performance with iperf

In addition to the driver and physical layer, performance degradation can also be caused by the protocol layer (e.g., SMB) and server software. It is important to measure performance at the pure TCP/IP level to isolate these.

iperf for Synology can be easily installed from [SynoCommunity](https://synocommunity.com/package/synocli-monitor).