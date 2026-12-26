---
description: "In the following post I demonstrate how you can retrieve all the rejected Review Activities from the last 60 days."
layout: single
title: PowerShell/SCSM - Get Review Activities Rejected in the last 60 days
seo_title: "PowerShell/SCSM: Review Activities Rejected in Last 60 Days"
excerpt: 
permalink: /2016/03/powershellscsm-get-review-activities.html
tags:
- powershell
- scsm
published: true
comments: true
---


<img alt="SCSM 128x128x32" loading="lazy" decoding="async" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;" border="0" src="{{ site.url }}/images/2016/20160310_PowerShellSCSM_-_Get_Review_Activities_Rejected_in_the_last_60_days/SCSM_128x128x32__1472339523__-128x128.png" width="128" height="128" /> In the following post I demonstrate how you can retrieve all the rejected Review Activities from the last 60 days. I also include the DisplayName, the Decision and the Comment of the Reviewer.

Hope this help some people out there.

```powershell
# Smlets Module
Import-module -name smlets

# Capture the SR Failed Status
$RAStatusFailed = Get-SCSMEnumeration -Name ActivityStatusEnum.Failed$

# Capture the date from where we are searching
$RAModifiedDay = (get-date).Adddays(-60)

# Get the Manual Activity Class
$RAClass = Get-SCSMClass -Name System.WorkItem.Activity.ReviewActivity$

# Get the Criteria Class
$CriteriaClass = “Microsoft.EnterpriseManagement.Common.EnterpriseManagementObjectCriteria”

# Define the filter
$Filter = "Status = '$($RAStatusFailed.Id)' AND LastModified > '$RAModifiedDay'"

# Create the Criteria Object
$CriteriaObject = new-object $CriteriaClass $Filter,$RAClass

# Get the Reviewer relationship classes
$RAHasReviewerClass = Get-SCSMRelationshipClass System.ReviewActivityHasReviewer$
$ReviewerIsUserClass = Get-SCSMRelationshipClass System.ReviewerIsUser$

# Get the RA rejected in the last 60 days
Get-SCSMObject -criteria $CriteriaObject |
ForEach-Object -Process {

  # Current Review Activity
  $RA = $_

  # Get the rejected review(s) on this RA
  $RejectedReview = Get-SCSMRelatedObject -SMObject $RA -Relationship $RAHasReviewerClass | Where {$_.decision.displayname -eq 'Rejected'}

  foreach ($item in $RejectedReview)
  {
    # Get the reviewer information
    $ReviewerObj = Get-SCSMRelatedObject -SMObject $Item -Relationship $ReviewerIsUserClass

    # Create a new PowerShell Object
    [pscustomobject][ordered]@{
        ReviewActivityName = $RA.Name
        ReviewerDisplayName = $ReviewerObj.displayname
        Decision = $item.decision.displayname
        Comments = $item.comments -as [string]
    }
  }
}#| Format-List
```

<img alt="SCSM RA Rejected Last60Days" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2016/20160310_PowerShellSCSM_-_Get_Review_Activities_Rejected_in_the_last_60_days/SCSM-RA_Rejected_Last60Days__1508608342__-772x397.png" width="772" height="397" />

## Related posts

- [PowerShell/SCSM - My first steps]({% post_url 2014/2014-08-23-PowerShellSCSM_-_My_first_steps %})
- [PowerShell/SCSM - Retrieving Active Directory Object Classes]({% post_url 2014/2014-08-24-PowerShellSCSM_-_Retrieving_Active_Directory_Object_Classes %})
- [PowerShell/SCSM - Install and Config the SMlets Module]({% post_url 2014/2014-09-08-PowerShellSCSM_-_Install_and_Config_the_SMlets_Module %})
- [PowerShell/SCSM - Finding the GUID of an object]({% post_url 2014/2014-09-09-PowerShellSCSM_-_Finding_the_GUID_of_an_object %})
- [PowerShell/SCSM - Change the Status of a Manual Activity or a Service Request.]({% post_url 2015/2015-01-17-PowerShellSCSM_-_Change_the_Status_of_a_Manual_Activity_or_a_Service_Request. %})
- [PowerShell/SCSM - Get the Work Item parent of an Activity]({% post_url 2016/2016-02-23-PowerShellSCSM_-_Get_the_Work_Item_parent_of_an_Activity %})
- [PowerShell/SCSM - Get Manual Activities Completed in the last month]({% post_url 2016/2016-03-08-PowerShellSCSM_-_Get_Manual_Activities_Completed_in_the_last_month %})
- [PowerShell/SCSM - Get Manual Activities Completed per Assigned user in the last month]({% post_url 2016/2016-03-09-PowerShellSCSM_-_Get_Manual_Activities_Completed_per_Assigned_user_in_the_last_month %})
