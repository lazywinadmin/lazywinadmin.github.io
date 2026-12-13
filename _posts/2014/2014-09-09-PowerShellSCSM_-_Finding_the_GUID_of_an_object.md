---
description: "Retrieving the GUID of an object in SCSM using PowerShell is sometime a bit challenging. For the WorkItems, this piece of information is not present in any…"
layout: single
title: PowerShell/SCSM - Finding the GUID of an object
excerpt: 
permalink: /2014/09/powershellscsm-finding-guid-of-object.html
tags:
- powershell
- scsm
published: true
comments: true
---

 
 <a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/SCSM_128x128x32__115304754__-128x128.png" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="SCSM 128x128x32" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/SCSM_128x128x32__115304754__-128x128.png" width="128" height="128" /></a>Retrieving the GUID of an object in SCSM using PowerShell is sometime a bit challenging. For the WorkItems, this piece of information is not present in any Property available, you have to invoke the get_id method to retrieve it.

There is an 'ID' property which is misleading, it contains the number of the request, for example IR123456.

And for some other type of objects, such as the DomainUser or Enumeration objects the GUID is the..... ID property.


<u>Note</u>: I'm using the module SMlets, available here: <a href="https://github.com/SMLets/SMLets" target="_blank">https://github.com/SMLets/SMLets</a>

## Getting the GUID for a WorkItem

If you look at the property of an Incident for example, you will notice that there is no property that contains the GUID

<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-30-26%2BAM__2126266851__-772x298.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (1)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-30-26%2BAM__2126266851__-772x298.png" width="772" height="298" /></a>
You will have to use the method get_id() to retrieve this information

<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-01-56%2BAM__2133589236__-772x418.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (2)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-01-56%2BAM__2133589236__-772x418.png" width="772" height="418" /></a>

<b><u>Incident Request</u></b>

```powershell
# Get a specific Incident Request
$IncidentRequest = Get-SCSMObject -Class (Get-SCSMClass -Name System.WorkItem.Incident$) -filter "ID -eq IR31437"

# Getting the GUID of this Work Item
$IncidentRequest.get_id()

```
<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-29-01%2BAM__2017127624__-772x278.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (3)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-29-01%2BAM__2017127624__-772x278.png" width="772" height="278" /></a>



<b><u>Service Request</u></b>

```powershell
# Get a specific Service Request
$ServiceRequest = Get-SCSMObject -Class (Get-SCSMClass -Name System.WorkItem.ServiceRequest$) -filter "ID -eq SR31467"

# Getting the GUID of this Work Item
$ServiceRequest.get_id()
```

<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-44-23%2BAM__1266271804__-772x278.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (4)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-44-23%2BAM__1266271804__-772x278.png" width="772" height="278" /></a>

<b><u>Review Activity</u></b>

```powershell
# Get a specific review activity
$ReviewActivity = Get-SCSMObject -Class (Get-SCSMClass -Name System.WorkItem.Activity.ReviewActivity$) -filter "ID -eq RA31724"

# Get the GUID of this Work Item
$ReviewActivity.get_id()
```

<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B10-40-30%2BPM__1790051538__-772x278.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (5)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B10-40-30%2BPM__1790051538__-772x278.png" width="772" height="278" /></a>

<b><u>ManualActivity</u></b>

```powershell
# Get a specific manual activity
$ManualActivity = Get-SCSMObject -Class (Get-SCSMClass -Name System.WorkItem.Activity.ManualActivity$) -filter "ID -eq MA45345"

# Get the GUID of this Work Item
$ManualActivity.get_id()
```



<b><u>Runbook Activity</u></b>

```powershell
# Get a Runbook Activity
$RunbookActivity = Get-SCSMObject -Class (Get-SCSMClass -Name Microsoft.SystemCenter.Orchestrator.RunbookAutomationActivity$) -filter 'ID -eq RB30579'

# Retrieve the ID property
$RunbookActivity.id

# Retrieve the GUID
$RunbookActivity.get_id()
```

<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B11-27-10%2BPM__1914218625__-772x278.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (6)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B11-27-10%2BPM__1914218625__-772x278.png" width="772" height="278" /></a>




## Getting the GUID for other objects


<b><u>Domain User</u></b>

```powershell
# Query a Domain User from the CMDB
$DomainUser = Get-SCSMObject -Class (Get-SCSMClass -Name Microsoft.AD.User$) -Filter "LastName -eq Cat"

# Get the GUID of this CI
$DomainUser.id
```

<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-55-54%2BAM__483067059__-772x418.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (7)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B12-55-54%2BAM__483067059__-772x418.png" width="772" height="418" /></a>

<b><u>Domain Computer</u></b>

```powershell
# Get a computer object from the CMDB
$ComputerObject = Get-SCSMObject -Class (Get-SCSMClass -Name Microsoft.Windows.Computer$) -Filter "Displayname -eq MTLLAP8500"

# Retrieve the ID
$ComputerObject.id

# Retrieve the ID using the Get_ID() method.
$ComputerObject.get_id()
```

<a href="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B11-13-56%2BPM__481123987__-772x378.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell/SCSM - Finding the GUID of an object&quot; (8)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140909_PowerShellSCSM_-_Finding_the_GUID_of_an_object/9-9-2014%2B11-13-56%2BPM__481123987__-772x378.png" width="772" height="378" /></a>

## Related posts

- [PowerShell/SCSM - My first steps]({% post_url 2014/2014-08-23-PowerShellSCSM_-_My_first_steps %})
- [PowerShell/SCSM - Retrieving Active Directory Object Classes]({% post_url 2014/2014-08-24-PowerShellSCSM_-_Retrieving_Active_Directory_Object_Classes %})
- [PowerShell/SCSM - Install and Config the SMlets Module]({% post_url 2014/2014-09-08-PowerShellSCSM_-_Install_and_Config_the_SMlets_Module %})
- [PowerShell/SCSM - Change the Status of a Manual Activity or a Service Request.]({% post_url 2015/2015-01-17-PowerShellSCSM_-_Change_the_Status_of_a_Manual_Activity_or_a_Service_Request. %})
- [PowerShell/SCSM - Get the Work Item parent of an Activity]({% post_url 2016/2016-02-23-PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity %})
- [PowerShell/SCSM - Get Manual Activities Completed in the last month]({% post_url 2016/2016-03-08-PowerShellSCSM_-_Get_Manual_Activities_Completed_in_the_last_month %})
- [PowerShell/SCSM - Get Manual Activities Completed per Assigned user in the last month]({% post_url 2016/2016-03-09-PowerShellSCSM_-_Get_Manual_Activities_Completed_per_Assigned_user_in_the_last_month %})
- [PowerShell/SCSM - Get Review Activities Rejected in the last 60 days]({% post_url 2016/2016-03-10-PowerShellSCSM_-_Get_Review_Activities_Rejected_in_the_last_60_days %})
