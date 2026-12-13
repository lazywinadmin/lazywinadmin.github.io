---
layout: single
title: PowerShell/SCSM - Get Manual Activities Completed in the last month
description: "How to get all the Manual Activities completed in the last 30 days in System Center Service Manager with SMlets, using a single criteria filter."
seo_title: "PowerShell/SCSM: Manual Activities Completed Last Month"
excerpt: 
permalink: /2016/03/powershellscsm-get-manual-activities.html
tags:
- powershell
- scsm
published: true
comments: true
---

 
<img alt="SCSM 128x128x32" loading="lazy" decoding="async" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;" border="0" src="{{ site.url }}/images/2016/20160308_PowerShellSCSM_-_Get_Manual_Activities_Completed_in_the_last_month/SCSM_128x128x32__596339289__-128x128.png" width="128" height="128" /> I got an interested question from a reader that asked how he could get all the Manual Activities completed in the last 30 days using one Filter.

I got some trouble working with ```Get-SCSMObject``` and multiple conditions in the ```-Filter``` parameter, but got it working using the ```-Criteria``` parameter. Hope this help!


```powershell
# Import Smlets Module
Import-module -name Smlets

# Get the Manual Activity Class
$MAClass = Get-SCSMClass -Name System.WorkItem.Activity.ManualActivity$

# Get the Manual Activity Completed Status Enumeration
$MAStatusCompleted = Get-SCSMEnumeration -Name ActivityStatusEnum.Completed$

# Get the starting date from where we are searching
$MAModifiedDay = (Get-date).Adddays(-30)

# Get the Criteria Class
$CriteriaClass = "Microsoft.EnterpriseManagement.Common.EnterpriseManagementObjectCriteria"

# Define the Filter
$Filter = "Status = '$($MAStatusCompleted.Id)' AND LastModified > '$MAModifiedDay'"

# Create de Criteria Object
$CriteriaObject = new-object $CriteriaClass $Filter, $MAClass

# Search for Manual Activities
Get-SCSMObject -criteria $CriteriaObject
```

<img alt="SCSM MA Completed Last30Days" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2016/20160308_PowerShellSCSM_-_Get_Manual_Activities_Completed_in_the_last_month/SCSM-MA_Completed_Last30Days__1591645324__-772x418.png" width="772" height="418" />

## Related posts

- [PowerShell/SCSM - My first steps]({% post_url 2014/2014-08-23-PowerShellSCSM_-_My_first_steps %})
- [PowerShell/SCSM - Retrieving Active Directory Object Classes]({% post_url 2014/2014-08-24-PowerShellSCSM_-_Retrieving_Active_Directory_Object_Classes %})
- [PowerShell/SCSM - Install and Config the SMlets Module]({% post_url 2014/2014-09-08-PowerShellSCSM_-_Install_and_Config_the_SMlets_Module %})
- [PowerShell/SCSM - Finding the GUID of an object]({% post_url 2014/2014-09-09-PowerShellSCSM_-_Finding_the_GUID_of_an_object %})
- [PowerShell/SCSM - Change the Status of a Manual Activity or a Service Request.]({% post_url 2015/2015-01-17-PowerShellSCSM_-_Change_the_Status_of_a_Manual_Activity_or_a_Service_Request. %})
- [PowerShell/SCSM - Get the Work Item parent of an Activity]({% post_url 2016/2016-02-23-PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity %})
- [PowerShell/SCSM - Get Manual Activities Completed per Assigned user in the last month]({% post_url 2016/2016-03-09-PowerShellSCSM_-_Get_Manual_Activities_Completed_per_Assigned_user_in_the_last_month %})
- [PowerShell/SCSM - Get Review Activities Rejected in the last 60 days]({% post_url 2016/2016-03-10-PowerShellSCSM_-_Get_Review_Activities_Rejected_in_the_last_60_days %})
