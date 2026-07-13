# BIOS & Device Manager Exploration Lab

## Objective

The objective of this lab was to explore my computer's BIOS configuration and Windows Device Manager to better understand how hardware is identified, managed, and troubleshot within Windows.

---

## Computer Specifications

- Manufacturer: Hewlett-Packard
- Model: HP ProDesk 600 G1 SFF
- Operating System: Windows 10 Home
- Processor: Intel Core i5-4570 @ 3.20 GHz
- Installed RAM: 16 GB
- Graphics Adapter: Intel(R) HD Graphics 4600

---

## BIOS Findings

Using System Information (msinfo32), I discovered:

- BIOS Mode: Legacy
- BIOS Version: Hewlett-Packard L01 v02.21
- BIOS Date: December 17, 2013
- Secure Boot: Unsupported

### What I Learned

Because my computer is running in Legacy BIOS mode, Secure Boot is unavailable. Secure Boot is a security feature that requires UEFI firmware to verify trusted boot components before Windows starts.

---

## Device Manager Findings

Using Device Manager, I examined my graphics adapter.

Graphics Adapter:

- Intel(R) HD Graphics 4600

While exploring the device properties, I reviewed:

- Driver Information
- Driver Version
- Hardware Resources
- IRQ Assignments
- Memory Ranges

No hardware or driver errors were present.

---

## Troubleshooting Scenario

Scenario:

A customer reported that their display began flickering immediately after Windows installed updates.

My troubleshooting approach would be:

1. Open Device Manager.
2. Locate the graphics adapter.
3. Open Driver Properties.
4. Review the Driver tab.
5. If the issue began immediately after the update, investigate using the Roll Back Driver feature to restore the previous driver version.

---

## Skills Practiced

- Using System Information
- Identifying BIOS mode
- Understanding Secure Boot
- Navigating Device Manager
- Inspecting device drivers
- Understanding IRQs
- Understanding hardware resources
- Troubleshooting graphics drivers

---

## Reflection

This lab was the first time I explored BIOS and Device Manager on my own computer instead of only reading about them in my textbook. Seeing my actual hardware information made the concepts much easier to understand. I especially enjoyed learning how drivers, IRQs, and Secure Boot relate to troubleshooting because I can now picture how an IT technician would use these tools in a real support environment.