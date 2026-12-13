---
description: "If you follow my blog, you might have noticed that I recently started to post about SCSM. We just finished to migrate to a new SCSM environment in Azure…"
layout: single
title: PowerShell/SCSM - Install and Config the SMlets Module
excerpt: 
permalink: /2014/09/powershell-scsm-install-and-config.html
tags:
- powershell
- orchestrator
- scsm
published: true
comments: true
---

 
 <a href="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/SCSM_128x128x32__630048673__-128x128.png" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="SCSM 128x128x32" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/SCSM_128x128x32__630048673__-128x128.png" width="128" height="128" /></a>If you follow my blog, you might have noticed that I recently started to post <a href="{{ site.url }}/tags/#scsm" target="_blank">about SCSM</a>. We just finished to migrate to a new SCSM environment in Azure (Iaas) while using Cireson Portal as a front end.

Of course of lot of the automation part is handled by SCORCH in the background which rely on a lot of PowerShell :-) (We don't use SMA yet, but I will soon look into it)

Anyway I just wanted to post a quick article on how to configure SMlets on a workstation to be able to query SCSM.


<b><u>First, if you don't have the SCSM console installed locally, you'll need to install the SDK</u></b>
<u>
</u><u>Download:</u> http://msdn.microsoft.com/en-us/windows/desktop/bg162891.aspx

Make sure to select only the feature: .NET Framework 4.5.1 during the installation
<u>
</u>
<a href="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/Windows8.1_SDK__43774700__-775x575.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Windows8.1 SDK" loading="lazy" decoding="async" border="0" height="237" src="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/Windows8.1_SDK__1209726335__-320x238.png" width="320" /></a><u>
</u><u>
</u><u>Browse to one of the following locations</u>:

```text
\\<SCSM_SERVERNAME>\c$\Program Files\Microsoft System Center\Service Manager 2010\SDK Binaries\
```


<b>or</b>


```text
\\<SCSM_SERVERNAME>\c$\Program Files\Microsoft System Center 2012 R2\Service Manager\SDK Binaries\
```


<u>And copy the following files to the <b>C:\Windows\Assembly</b> directory</u>

```text
Microsoft.EnterpriseManagement.Core.dll
Microsoft.EnterpriseManagement.ServiceManager.dll
```


You can use the following command (make sure to run powershell as admin)

```powershell
Get-ChildItem *core*, *service* | Copy-Item -dest C:\Windows\assembly
```

<a href="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/smlets_copy_dll__992054084__-757x280.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="smlets copy dll" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/smlets_copy_dll__992054084__-757x280.png" width="757" height="280" /></a>

<u><b>Register the DLL</b></u>
<a href="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/Smlets_register_dlls__1557911730__-896x255.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Smlets register dlls" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/Smlets_register_dlls__1557911730__-896x255.png" width="896" height="255" /></a>

<b><u>Download and Install the SMlets module from the following link</u></b>:
<a href="https://github.com/SMLets/SMLets">https://github.com/SMLets/SMLets</a>

<b><u>Once installed, Edit the following file</u></b> (<b><i>make sure you do Run As Admin</i></b>)
<span style="background-color: yellow;">C:\Program Files\Common Files\SMLets\Smlets.psm1

<b><u>Comment the lines 4 to 6:</u></b>
<a href="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/9-8-2014%2B10-49-30%2BPM__2123744846__-775x613.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Install and Config the SMlets Module&quot; (1)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/9-8-2014%2B10-49-30%2BPM__2123744846__-775x613.png" width="775" height="613" /></a>

<b><u>Comment the line 46 and add the following line</u></b>

```powershell
$GLOBAL:smdefaultcomputer = "SCSM_SERVER_FQDN"
```
<a href="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/9-8-2014%2B10-50-10%2BPM__994127369__-775x613.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Install and Config the SMlets Module&quot; (2)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/9-8-2014%2B10-50-10%2BPM__994127369__-775x613.png" width="775" height="613" /></a>


<b><u>Finally we can test to use the SMlets module</u></b>


```powershell
# Import the SMlets Module
Import-Module -Name SMLets

# Query an Incident ticket
Get-SCSMObject -Class (Get-SCSMClass -Name System.WorkItem.Incident$) -filter "DisplayName -like 'IR31437*'"

```

<a href="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/9-8-2014%2B11-20-49%2BPM__1677607133__-772x318.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Install and Config the SMlets Module&quot; (3)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140908_PowerShellSCSM_-_Install_and_Config_the_SMlets_Module/9-8-2014%2B11-20-49%2BPM__1677607133__-772x318.png" width="772" height="318" /></a>

## Related posts

- [PowerShell/SCSM - My first steps]({% post_url 2014/2014-08-23-PowerShellSCSM_-_My_first_steps %})
- [PowerShell/SCSM - Retrieving Active Directory Object Classes]({% post_url 2014/2014-08-24-PowerShellSCSM_-_Retrieving_Active_Directory_Object_Classes %})
- [PowerShell/SCSM - Finding the GUID of an object]({% post_url 2014/2014-09-09-PowerShellSCSM_-_Finding_the_GUID_of_an_object %})
- [PowerShell/SCSM - Change the Status of a Manual Activity or a Service Request.]({% post_url 2015/2015-01-17-PowerShellSCSM_-_Change_the_Status_of_a_Manual_Activity_or_a_Service_Request. %})
- [PowerShell/SCSM - Get the Work Item parent of an Activity]({% post_url 2016/2016-02-23-PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity %})
- [PowerShell/SCSM - Get Manual Activities Completed in the last month]({% post_url 2016/2016-03-08-PowerShellSCSM_-_Get_Manual_Activities_Completed_in_the_last_month %})
- [PowerShell/SCSM - Get Manual Activities Completed per Assigned user in the last month]({% post_url 2016/2016-03-09-PowerShellSCSM_-_Get_Manual_Activities_Completed_per_Assigned_user_in_the_last_month %})
- [PowerShell/SCSM - Get Review Activities Rejected in the last 60 days]({% post_url 2016/2016-03-10-PowerShellSCSM_-_Get_Review_Activities_Rejected_in_the_last_60_days %})
