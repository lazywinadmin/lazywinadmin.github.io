---
layout: single
title: Winter Scripting Games 2013 - Practice Event 1
description: "My PowerShell solution to Winter Scripting Games 2013 Practice Event 1: Get-DiskSizeInfo, an advanced function that queries disk size via WMI or CIM."
excerpt:
permalink: /2013/02/winter-scripting-games-2013-practice.html
tags:
- scripting games
- functions
- powershell
published: true
comments: true
---

![The Scripting Games logo: a PowerShell icon inside a laurel wreath](/images/2013/20130430_Scripting_Games_2013_-_Advanced_Event_1_-_An_Archival_Atrocity/PowerShell-Scripting-Games-Logo__1155158921__-171x200.png){: .align-left loading="lazy" width="171" height="200"}
The Winter Scripting Games 2013 started last week with the first practice event.

Unfortunately for me, I was not able to post my script on time. The first Practice event was due on the Tuesday, 5th of February... 11:59 PM GMT! I assume I had until midnight my time..... (My timezone is East GMT-5) 😆

If you want to join the Winter Scripting Games, check the following <a href="http://thescriptinggames.com/" target="_blank">TheScriptingGames</a> website for more information and the Competitor Guide (no longer online).

## Summary: Practice Event 1 - Sizing up the Disks

> You have been asked to create a Windows PowerShell advanced function named Get-DiskSizeInfo. It must accept one or more computer names, and use WMI or CIM to query each computer. For each computer, it must display the percentage of free space, drive letter, total size in gigabytes, and free space in gigabytes. If a specified computer cannot be contacted, the function must log the computer name to C:\Errors.txt and display no error message.

* Minimum Requirements: n/a
* Optional Criteria
  * Display optional verbose output showing the computer name being contacted

## My code

```powershell
Function Get-DiskSizeInfo {
<#
.DESCRIPTION
Check the Disk(s) Size and remaining freespace.

.PARAMETER ComputerName
Specify the computername(s)

.INPUTS
System.String

.OUTPUTS
System.Management.Automation.PSObject

.EXAMPLE
Get-DiskSizeInfo

Get the drive(s), Disk(s) space, and the FreeSpace (GB and Percentage)

.EXAMPLE
Get-DiskSizeInfo -ComputerName SERVER01,SERVER02

Get the drive(s), Disk(s) space, and the FreeSpace (GB and Percentage)
on the Computers SERVER01 and SERVER02

.EXAMPLE
Get-Content Computers.txt | Get-DiskSizeInfo

Get the drive(s), Disk(s) space, and the FreeSpace (GB and Percentage)
for each computers listed in Computers.txt

.NOTES
NAME  : Get-DiskSizeInfo
AUTHOR: Francois-Xavier Cat
DATE  : 2013/02/05

.LINK
http://lazywinadmin.com
#>

[CmdletBinding()]
param(
    [Parameter(ValueFromPipeline=$True)]
    [string[]]$ComputerName = $env:COMPUTERNAME
)
BEGIN {# Setup
    }
PROCESS {
    Foreach ($Computer in $ComputerName) {

      Write-Verbose -Message "ComputerName: $Computer - Getting Disk(s) information..."
      try {
          # Set all the parameters required for our query
          $params = @{'ComputerName'=$Computer;
                      'Class'='Win32_LogicalDisk';
                      'Filter'="DriveType=3";
                      'ErrorAction'='SilentlyContinue'}
          $TryIsOK = $True

          # Run the query against the current $Computer
          $Disks = Get-WmiObject @params
      }#Try

      Catch {
          "$Computer" | Out-File -Append -FilePath c:\Errors.txt
          $TryIsOK = $False
      }#Catch

      if ($TryIsOK) {
          Write-Verbose -Message "ComputerName: $Computer - Formating information for each disk(s)"
          foreach ($disk in $Disks) {

              # Prepare the Information output
              Write-Verbose -Message "ComputerName: $Computer - $($Disk.deviceid)"
              $output = @{
                  'ComputerName'=$computer;
                  'Drive'=$disk.deviceid;
                  'FreeSpace(GB)'=("{0:N2}" -f($disk.freespace/1GB));
                  'Size(GB)'=("{0:N2}" -f($disk.size/1GB));
                  'PercentFree'=("{0:P2}" -f(($disk.Freespace/1GB) / ($disk.Size/1GB)))}

              # Create a new PowerShell object for the output
              $object = New-Object -TypeName PSObject -Property $output
              $object.PSObject.TypeNames.Insert(0,'Report.DiskSizeInfo')

              # Output the disk information
              Write-Output -InputObject $object

          }#foreach ($disk in $disks)

      }#if ($TryIsOK)

  }#Foreach ($Computer in $ComputerName)

}#PROCESS
END {# Cleanup
    }
}#Function Get-DiskSizeInfo
```

{% capture wmicimupdate %}
**Update 2026/11:** `Get-WmiObject` was removed in PowerShell 6 and later. The function above is unchanged. The challenge already allowed WMI or CIM; on PowerShell 7 you must use `Get-CimInstance`. The splat key is `ClassName`, not `Class`. `DriveType`, `DeviceID`, `FreeSpace`, and `Size` are the same properties on `Win32_LogicalDisk`.
{% endcapture %}
{{wmicimupdate}}{: .notice--info}

```powershell
$params = @{
    ComputerName = $Computer
    ClassName    = 'Win32_LogicalDisk'
    Filter       = "DriveType=3"
    ErrorAction  = 'SilentlyContinue'
}
$Disks = Get-CimInstance @params
```

## Using the function

By default, if you do not specify a computername, the function will query the localhost: $env:computername
![PowerShell window running Get-DiskSizeInfo, showing the drive, computer name, free space, percent free and size for C:](/images/2013/20130210_Winter_Scripting_Games_2013_-_Practice_Event_1/WinterScriptingGames-Event1-01__1207834562__-485x284.png){: loading="lazy" decoding="async" width="485" height="284"}
{: .full}

### Getting some Help

```powershell
Get-Help Get-DiskSizeInfo -Full
```

The Function's help has been wrote between the <b>lines 2 and 39</b>.
More information on technet: <a href="https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_comment_based_help" target="_blank">about_Comment_Based_Help</a>

![Get-Help output for the Get-DiskSizeInfo function in a PowerShell window](/images/2013/20130210_Winter_Scripting_Games_2013_-_Practice_Event_1/WinterScriptingGames-Event1-02__757978919__-685x1040.png){: loading="lazy" decoding="async" width="685" height="1040"}
{: .full}

### Use the Verbose switch

```powershell
Get-DiskSizeInfo -ComputerName XAVIER -Verbose
```

![PowerShell window running Get-DiskSizeInfo -ComputerName Xavier -Verbose, with three verbose messages above the disk information](/images/2013/20130210_Winter_Scripting_Games_2013_-_Practice_Event_1/WinterScriptingGames-Event1-03__1499822209__-613x326.png){: loading="lazy" decoding="async" width="613" height="326"}
{: .full}

The verbose switch is available since we use the `[CmdletBinding()]` at the line 41.
Check the nice article from the scripting guy: <a href="https://devblogs.microsoft.com/scripting/weekend-scripter-cmdletbinding-attribute-simplifies-powershell-functions/" target="_blank">CmdletBinding Attribute Simplifies PowerShell Functions</a>