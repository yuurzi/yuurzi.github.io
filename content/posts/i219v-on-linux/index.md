---
title: "I219-V on Linux"
description: ""
date: '2026-12-27T14:35:28+07:00'
tags: ["linux"]
draft: false
cover:
    image: ""
    responsiveImage: true
---

Around June this year, my school started gradually switching to Linux.
![img1](1.jpeg)

They decided to use Ubuntu, but for some reason, they eventually switched back to Windows. My friend told me that they ran into some kind of issue that they couldn't fix, so they had no choice but to go back to Windows.

So I decided to try installing Linux myself to see what the problem was.

The school's computers use an H610 motherboard (which has an I219-V Ethernet Card), Core i5-13400, 16GB of RAM, and integrated graphics.

I installed Linux as usual. After the installation, I thought, "What's the problem? Everything seems fine." But I quickly realized that the machine wasn't detecting Ethernet. `ip link` didn't even show an Ethernet interface.

I searched online and found that the I219-V has quite a few issues with Linux. The specific error I encountered was `The NVM Checksum Is Not Valid`, occurring with the `e1000e` driver.
![img2](2.jpg)

I tried pretty much every solution I could find online: adding `options e1000e allow_bad_nvm=1` to modprobe config, recompiling the `e1000e` kernel module, reflashing the firmware using Intel's `bootutil`, and even reflashing the BIOS. None of them worked.

Just when I was about to give up on this Ethernet controller, I stumbled upon a post on the [CachyOS forum](https://discuss.cachyos.org/t/eth-not-working-on-fresh-install/13764). The author had managed to fix the issue simply by toggling Network Stacking in the BIOS (Go to BIOS > Enable Network Stacking > Save and reboot into BIOS > Disable Network Stacking > Save).
![img3](3.png)

LOLOL. I spent DAYS trying to figure out how to fix this, only to discover that it could be solved in literally ONE MINUTE using a method I would never have thought of.

![img4](4.png)