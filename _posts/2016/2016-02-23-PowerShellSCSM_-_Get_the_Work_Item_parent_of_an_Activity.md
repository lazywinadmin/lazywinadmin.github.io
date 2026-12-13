---
description: "In the last couple of months, I have been busy on some projects involving System Center Service Manager (SCSM), System Center Orchestrator (SCORCH) and…"
layout: single
title: PowerShell/SCSM - Get the Work Item parent of an Activity
excerpt: 
permalink: /2016/02/powershellscsm-get-work-item-parent-of.html
tags:
- orchestrator
- powershell
- scsm
published: true
comments: true
---

 
 <a href="{{ site.url }}/images/2016/20160223_PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity/SCSM_128x128x32__859657984__-128x128.png" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="SCSM 128x128x32" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2016/20160223_PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity/SCSM_128x128x32__109657511__-128x128.png" width="128" height="128" /></a>
In the last couple of months, I have been busy on some projects involving System Center Service Manager (SCSM), System Center Orchestrator (SCORCH) and Cireson Portal/Asset Management and I had to script a couple of repetitive tasks using PowerShell.

The following solution allows you to retrieve the parent Work Item of an Activity.

This is useful when you are using a Runbook Activity in your workflow that will invoke a Runbook inside System Center Orchestrator.

Example: In the case where you have a Work Item, a Service Request for instance, with bunch of activities (`Review Activity (RA)`, `Manual Activity (MA)`, `Runbook Activity (RBA)`, etc... ). You could have a `Runbook Activity (RBA)` calling a System Center Orchestrator runbook.


<img alt="SCSM ParentWorkItem2" loading="lazy" decoding="async" border="0" height="280" src="{{ site.url }}/images/2016/20160223_PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity/SCSM_ParentWorkItem2__184109716__-523x459.png" width="50%" />

From a SCORCH perspective it would be useful to find which Work Item the runbook activity belongs to if you want to perform some actions on the Work Item itself and other Activities.

Example:
* Edit the Work Item Title,
* Add a reviewer,
* Skip any Activities with a particular stage, etc...

Here is a PowerShell function that can just do this job for you: `Get-SCSMWorkItemParent`.





## Get-SCSMWorkItemParent

```powershell
# Load the function in your PS
. .\Get-SCSMWorkItemParent.ps1

# Or just copy the function in your powershell
```

<img alt="Get SCSMWorkItemParent01" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2016/20160223_PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity/Get-SCSMWorkItemParent01__1014006979__-774x260.png" width="774" height="260" />



## Find the Work Item parent from an SMObject
```powershell
# Get a Runbook Activity from SCSM
$RunbookActivity = Get-SCSMobject -Class (Get-SCSMClass -Name Microsoft.SystemCenter.Orchestrator.RunbookAutomationActivity$) -filter 'ID -eq RB12813'
# Get the RunbookActivity's WorkItem (parent)
Get-SCSMWorkItemParent -WorkItemObject $RunbookActivity
```

<img alt="Get SCSMWorkItemParent02" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2016/20160223_PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity/Get-SCSMWorkItemParent02__776952508__-776x362.png" width="776" height="362" />


## Find the Work Item parent from a GUID

```powershell
# Retrieve the runbook Activity GUID
$RunbookActivity.get_id()
# Get the RunbookActivity's WorkItem (Parent) from the object GUID
Get-SCSMWorkItemParent -WorkItemGUID $RunbookActivity.get_id()
```

<img alt="Get SCSMWorkItemParent03" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2016/20160223_PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity/Get-SCSMWorkItemParent03__774232314__-773x400.png" width="773" height="400" />



## Download on github

[Get-SCSMWorkItemParent on GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/SCSM-Get-SCSMWorkItemParent)


## Resources

* <a href="{{ site.url }}/2014/09/powershell-scsm-install-and-config.html" target="_blank">PowerShell/SCSM - Install and Config the SMlets Module</a>
* <a href="{{ site.url }}/2014/08/powershell-scsm-my-first-steps.html" target="_blank">PowerShell/SCSM - Getting Started with Smlets</a>
* <a href="{{ site.url }}/2014/09/powershellscsm-finding-guid-of-object.html" target="_blank">PowerShell/SCSM - Finding the GUID of an object</a>

## Related posts

- [PowerShell/SCSM - My first steps]({% post_url 2014/2014-08-23-PowerShellSCSM_-_My_first_steps %})
- [PowerShell/SCSM - Retrieving Active Directory Object Classes]({% post_url 2014/2014-08-24-PowerShellSCSM_-_Retrieving_Active_Directory_Object_Classes %})
- [PowerShell/SCSM - Install and Config the SMlets Module]({% post_url 2014/2014-09-08-PowerShellSCSM_-_Install_and_Config_the_SMlets_Module %})
- [PowerShell/SCSM - Finding the GUID of an object]({% post_url 2014/2014-09-09-PowerShellSCSM_-_Finding_the_GUID_of_an_object %})
- [PowerShell/SCSM - Change the Status of a Manual Activity or a Service Request.]({% post_url 2015/2015-01-17-PowerShellSCSM_-_Change_the_Status_of_a_Manual_Activity_or_a_Service_Request. %})
- [PowerShell/SCSM - Get Manual Activities Completed in the last month]({% post_url 2016/2016-03-08-PowerShellSCSM_-_Get_Manual_Activities_Completed_in_the_last_month %})
- [PowerShell/SCSM - Get Manual Activities Completed per Assigned user in the last month]({% post_url 2016/2016-03-09-PowerShellSCSM_-_Get_Manual_Activities_Completed_per_Assigned_user_in_the_last_month %})
- [PowerShell/SCSM - Get Review Activities Rejected in the last 60 days]({% post_url 2016/2016-03-10-PowerShellSCSM_-_Get_Review_Activities_Rejected_in_the_last_60_days %})
