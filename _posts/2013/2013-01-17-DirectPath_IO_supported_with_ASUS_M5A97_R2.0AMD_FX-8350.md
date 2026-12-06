---
description: "How to enable VMware DirectPath I/O (IOMMU) on an ASUS M5A97 R2.0 motherboard with an AMD FX-8350 CPU for an ESXi home lab."
layout: single
title: DirectPath I/O supported with ASUS M5A97 R2.0/AMD FX-8350
excerpt: 
permalink: /2013/01/directpath-io-supported-with-asus.html
tags:
- vmware
- homelab
published: true
comments: true
---

Here is my [HomeLab]({% post_url 2012/2012-12-07-My_Home_Lab_! %}) configuration:

* MotherBoard: ASUS M5A97 R2.0
* CPU : AMD FX-8350 (8 Cores - 4.0Ghz)

## What is DirectPath IO ?

![Diagram of DirectPath I/O: the operating system is connected directly to the I/O device through the I/O MMU, next to the virtualization layer](/images/2013/20130117_DirectPath_IO_supported_with_ASUS_M5A97_R2.0AMD_FX-8350/3785268304_1ba845523e__879896625__-300x479.jpg){: .align-center loading="lazy" width="300" height="479"}

## How to configure it with an ASUS M5A97 R2.0

1. Enter into the BIOS and navigate to the Advanced Settings (using `F7`)
1. Under North Bridge Configuration
1. `IOMMU` is set to "Disabled" by default, set it to "Enabled"

![ASUS UEFI BIOS Utility, North Bridge Configuration, with IOMMU Mode set to Disabled](/images/2013/20130117_DirectPath_IO_supported_with_ASUS_M5A97_R2.0AMD_FX-8350/1-17-2013 10-26-22 PM__975122703__-640x278.png){: .align-center loading="lazy" width="640" height="278"}

Now save the configuration and boot under ESXi.

And you're done :slightly_smiling_face:

![vSphere client showing DirectPath I/O: Supported](/images/2013/20130117_DirectPath_IO_supported_with_ASUS_M5A97_R2.0AMD_FX-8350/DirectPathIO__17619342__-673x106.png){: .align-center loading="lazy" width="673" height="106"}