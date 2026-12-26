---
layout: single
title: LazyWinAdmin v0.4 released
description: "LazyWinAdmin v0.4, a PowerShell script built with PowerShell Studio 2012 that creates a WinForms GUI to check, query and manage local or remote computers."
excerpt: 
permalink: /2012/06/lazywinadmin-v04-released.html
tags:
- tools
- winforms
- powershell
published: true
comments: true
---

> UPDATE 2016/04/26: Lazywinadmin is now open source, see here: https://github.com/lazywinadmin/LazyWinAdmin_GUI

LazyWinAdmin is a PowerShell Script that generates a GUI/WinForms loaded with a tons of tools

![LazyWinAdmin v0.4 GUI window with a toolbar of admin tool buttons and a console output pane](/images/2012/20120614_LazyWinAdmin_v0.4_released/14-06-2012%208-38-47%20pm__1893929869__-720x462.png){: .align-center loading="lazy" width="720" height="462"}

The Form was created using [Sapien Powershell Studio 2012](http://www.sapien.com/software/powershell_studio).

## Main Features

* Verify the connectivity and information for a specified computer (Test-Connection, Test-Path, RDP, PowerShell Remoting, Os Version and Uptime)
* Launch tools against a remote machine (Shutdown/Restart, GPupdate, Remote Assistance, Remote Desktop Connection,...)
* Query processes, services, shares, disks,...
* Run External Tools and Scripts (SYDI-Server.vbs , WMIExplorer.ps1, Qwinsta/Rwinsta,

## Requirements

* PowerShell v2+
* Permissions on the targeted machine(s)

## External Tools (Optional)
The following tools are not included in the zip file

* AdExplorer -  https://learn.microsoft.com/en-us/sysinternals/downloads/adexplorer
* PSExec - https://learn.microsoft.com/en-us/sysinternals/downloads/psexec
* PAExec - http://www.poweradmin.com/PAExec/
* WMIExplorer.ps1 - https://web.archive.org/web/20201031193801/http://gallery.technet.microsoft.com/scriptcenter/89c759b7-20b4-49e8-98a8-3c8fbdb2dd69
* SYDI-Server.vbs - http://sydiproject.com/products/sydi-server/

## Download

https://github.com/lazywinadmin/LazyWinAdmin_GUI

