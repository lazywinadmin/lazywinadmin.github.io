---
description: "Microsoft just updated the page “What’s New in PowerShell” to include information about Windows PowerShell 4.0."
layout: single
title: What's New in Windows PowerShell 4.0
excerpt: 
permalink: /2013/06/whats-new-in-windows-powershell-40.html
tags:
- dsc
- powershell
- windows server
- powershell versions
published: true
comments: true
---
Microsoft just updated the page "<a href="https://web.archive.org/web/20130630034510/http://technet.microsoft.com/en-us/hh857339.aspx" target="_blank">What's New in PowerShell</a>" to include information about Windows PowerShell 4.0. They also added a page about <a href="https://web.archive.org/web/20140810075448/http://technet.microsoft.com/en-us/library/dn249918.aspx" target="_blank">Desired State Configuration</a>.

You can try PowerShell 4.0 by either downloading the <a href="https://web.archive.org/web/20130702231509/http://technet.microsoft.com/en-us/evalcenter/dn205292.aspx" target="_blank">Windows Server 2012 R2 </a>Preview which has been release just a few hours ago, or by doing the <a href="http://channel9.msdn.com/Events/TechEd/NorthAmerica/2013/MDC-H310" target="_blank">Desired State Configuration Lab</a> from Channel9.

I highly encourage you to check-out this documentation. From my point of view, the following features are very interesting:

* <b>Windows PowerShell Desired State Configuration (DSC)</b> which is a new management system in Windows PowerShell 4.0 that enables the deployment and management of configuration data for software services, and the environment in which these services run. For more information about DSC, see <a href="https://web.archive.org/web/20140810075448/http://technet.microsoft.com/en-us/library/dn249918.aspx" target="_blank">Get Started with Windows PowerShell Desired State Configuration</a>.

* VIDEO: <a href="http://channel9.msdn.com/%28A%28H0OfysEUzQEkAAAAYTU1NjNiYzItMTJlMi00MGU2LTlkZTctNmQyNjFiNDllOWQ5boZb8JPaYs0BqzTEXn8zWWaKcuM1%29%29/Events/TechEd/NorthAmerica/2013/MDC-B302#fbid=THgnlu93Qj3" target="_blank">Desired State Configuration in Windows Server 2012 R2 PowerShell</a>

* LAB: <a href="http://channel9.msdn.com/Events/TechEd/NorthAmerica/2013/MDC-H310" target="_blank">Desired State Configuration in Windows Server 2012 PowerShell</a>

* <a href="http://redmondmag.com/blogs/it-decision-maker/2013/06/desired-state-configuration.aspx" target="_blank">Article from Don Jones on Redmondmag.com </a>
<a href="{{ site.url }}/images/2013/20130626_What%27s_New_in_Windows_PowerShell_4.0/dsc01__993013490__-1081x615.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;What's New in Windows PowerShell 4.0&quot; (1)" loading="lazy" decoding="async" border="0" height="363" src="{{ site.url }}/images/2013/20130626_What%27s_New_in_Windows_PowerShell_4.0/dsc01__1773073123__-640x364.png" width="640" /></a>


<a href="{{ site.url }}/images/2013/20130626_What%27s_New_in_Windows_PowerShell_4.0/dsc02__1308151124__-1079x615.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;What's New in Windows PowerShell 4.0&quot; (2)" loading="lazy" decoding="async" border="0" height="364" src="{{ site.url }}/images/2013/20130626_What%27s_New_in_Windows_PowerShell_4.0/dsc02__618164306__-640x365.png" width="640" /></a>
<a href="{{ site.url }}/images/2013/20130626_What%27s_New_in_Windows_PowerShell_4.0/dsc03__2114821367__-1079x615.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;What's New in Windows PowerShell 4.0&quot; (3)" loading="lazy" decoding="async" border="0" height="364" src="{{ site.url }}/images/2013/20130626_What%27s_New_in_Windows_PowerShell_4.0/dsc03__2097888369__-640x365.png" width="640" /></a>

* The default Execution Policy on Windows Server 2012 R2 Preview is <b>RemoteSigned</b>

* A new common parameter, <b>PipelineVariable </b>that lets you save the results of a piped command (or part of a piped command) as a variable that can be passed through the remainder of the pipeline.

* <b>#Requires</b> statements now let users require Administrator access rights, if needed.

* The <b>Import-Csv</b> cmdlet now ignores blank lines.

* A <b>UserName</b> property has been added to <b>Get-Process </b>output objects.

* <a href="https://web.archive.org/web/20130630034510/http://technet.microsoft.com/en-us/hh857339.aspx" target="_blank">Check-out the Complete list...</a> 

## Related posts

- [PowerShell 4.0 is now available]({% post_url 2013/2013-10-26-PowerShell_4.0_is_now_available %})
- [PowerShell - PowerShell v5 "Preview" available]({% post_url 2014/2014-04-06-PowerShell_-_PowerShell_v5_Preview_available %})
- [Windows Management Framework (WMF) 5.0 RTM released (again)]({% post_url 2016/2016-02-24-Windows_Management_Framework_(WMF)_5.0_RTM_released_(again) %})
- [PowerShell 10th Anniversary - Open Source / Running on Linux and Mac OS X]({% post_url 2016/2016-08-18-PowerShell_10th_Anniversary_-_Open_Source__Running_on_Linux_and_Mac_OS_X %})
- [PowerShell 7 - What's new ?]({% post_url 2020/2020-03-23-powershell7_whatsnew %})
