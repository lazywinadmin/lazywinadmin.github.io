---
layout: single
title: PowerShell/SCSM - Get Manual Activities Completed per Assigned user in the last month
description: "Building on the previous post, a PowerShell snippet that lists which users closed the most Service Manager Manual Activities in the last month."
seo_title: "PowerShell/SCSM: Manual Activities Completed per User"
excerpt: 
permalink: /2016/03/powershellscsm-get-manual-activities_9.html
tags:
- powershell
- scsm
published: true
comments: true
---

 
 <img alt="SCSM 128x128x32" loading="lazy" decoding="async" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;" border="0" src="{{ site.url }}/images/2016/20160309_PowerShellSCSM_-_Get_Manual_Activities_Completed_per_Assigned_user_in_the_last_month/SCSM_128x128x32__1666586661__-128x128.png" width="128" height="128" /> I wanted to expend a bit on [the previous post]({{ site.url }}/2016/03/powershellscsm-get-manual-activities.html) which retrieved all the Manual Activities completed in the last month.

I want to go a step further and get the top Users who closed the most Manual Activities in that period.


```powershell
# Smlets Module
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

# AssignedUser RelationshipClass
$RelationshipClass_AssignedUser = Get-SCSMRelationshipClass -Name System.WorkItemAssignedToUser$

# Search for Manual Activities, show the Ticket ID and the AssignedTo User's displayname
# Group per AssignedTo User and sort per Count
Get-SCSMObject -criteria $CriteriaObject|
    Select-Object -property Name, @{
        Label="AssignedTo";
        E={
            (Get-ScsmRelatedObject -SMObject $_ -Relationship $RelationshipClass_AssignedUser).displayname
        }
    }|
    Group-Object -Property AssignedTo |
    Sort-Object -Property Count -Descending
```



<i>This gives me the top users who closed Manual Activities</i>

<img alt="SCSM RA Completed Count Per AssignedUser Last30Days" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2016/20160309_PowerShellSCSM_-_Get_Manual_Activities_Completed_per_Assigned_user_in_the_last_month/SCSM-RA_Completed_Count_Per_AssignedUser_Last30Days__1509159500__-772x438.png" width="772" height="438" />

## Related posts

- [PowerShell/SCSM - My first steps]({% post_url 2014/2014-08-23-PowerShellSCSM_-_My_first_steps %})
- [PowerShell/SCSM - Retrieving Active Directory Object Classes]({% post_url 2014/2014-08-24-PowerShellSCSM_-_Retrieving_Active_Directory_Object_Classes %})
- [PowerShell/SCSM - Install and Config the SMlets Module]({% post_url 2014/2014-09-08-PowerShellSCSM_-_Install_and_Config_the_SMlets_Module %})
- [PowerShell/SCSM - Finding the GUID of an object]({% post_url 2014/2014-09-09-PowerShellSCSM_-_Finding_the_GUID_of_an_object %})
- [PowerShell/SCSM - Change the Status of a Manual Activity or a Service Request.]({% post_url 2015/2015-01-17-PowerShellSCSM_-_Change_the_Status_of_a_Manual_Activity_or_a_Service_Request. %})
- [PowerShell/SCSM - Get the Work Item parent of an Activity]({% post_url 2016/2016-02-23-PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity %})
- [PowerShell/SCSM - Get Manual Activities Completed in the last month]({% post_url 2016/2016-03-08-PowerShellSCSM_-_Get_Manual_Activities_Completed_in_the_last_month %})
- [PowerShell/SCSM - Get Review Activities Rejected in the last 60 days]({% post_url 2016/2016-03-10-PowerShellSCSM_-_Get_Review_Activities_Rejected_in_the_last_60_days %})
