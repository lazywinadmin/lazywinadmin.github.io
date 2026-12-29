---
description: "A quick and dirty way to resolve a DNS entry in PowerShell with the .NET System.Net.Dns class, in a single line of code."
layout: single
title: "Resolve a DNS Entry with PowerShell"
excerpt: "Quick and dirty way to resolve a DNS entry"
permalink:
tags:
- powershell
- tips
- networking
published: true
comments: true
author_profile: false
header:
  image: images/headers/Code01_1920x500.webp
  caption: ""
  teaserlogo: images/2017/2017-03-29-ResolveDNSEntry/http.png
---

Here is one way to resolve a DNS Entry using .NET

```powershell
[System.net.DNS]::resolve('SERVER')
```
