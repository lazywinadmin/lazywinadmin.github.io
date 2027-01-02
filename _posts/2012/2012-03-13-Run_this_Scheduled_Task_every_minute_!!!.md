---
layout: single
title: Run this Scheduled Task every minute !!!
seo_title: "Run a Windows Scheduled Task Every Minute or Every 5 Minutes"
description: "Repeat a Windows scheduled task every minute, every 5 minutes, or hourly using PowerShell's ScheduledTasks module, schtasks.exe, or Task Scheduler."
excerpt: 
permalink: /2012/03/run-this-task-every-minute.html
tags:
- windows server
- tips
- automation
published: true
comments: true
last_modified_at: 2027-01-02
tldr: "Windows Server 2008 R2's Task Scheduler only offers repeat intervals of 5 minutes or more. You can run a task every minute with schtasks /create /sc minute /mo 1, or in the GUI by typing \"1 minutes\" into the editable Repeat task every box."
---
## Update 2027/01: Repeat a scheduled task every 1 or 5 minutes with PowerShell

{% capture taskrepeatupdate %}
**Update 2027/01:** On current Windows you can repeat a scheduled task every minute, every 5 minutes, or hourly with the ScheduledTasks module (`New-ScheduledTaskTrigger`, `New-ScheduledTaskAction`, and `Register-ScheduledTask`), with `schtasks.exe`, or in Task Scheduler. The Windows Server 2008 R2 steps below are unchanged.
{% endcapture %}
{{taskrepeatupdate}}{: .notice--info}

On current Windows, Task Scheduler can repeat a task every minute. [`RepetitionPattern.Interval`](https://learn.microsoft.com/en-us/windows/win32/taskschd/repetitionpattern-interval) allows a minimum of 1 minute and a maximum of 31 days.

### PowerShell (ScheduledTasks)

Create a one-time trigger that starts now and repeats every 5 minutes, attach an action, and register the task. [`New-ScheduledTaskTrigger`](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/new-scheduledtasktrigger?view=windowsserver2025-ps) takes `-RepetitionInterval` as a `TimeSpan`. [`New-TimeSpan -Minutes 5`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/new-timespan) builds that interval. [`New-ScheduledTaskAction`](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/new-scheduledtaskaction?view=windowsserver2025-ps) `-Execute` is the path to an executable file, and `-Argument` is optional. [`Register-ScheduledTask`](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/register-scheduledtask?view=windowsserver2025-ps) registers the definition on the local computer.

```powershell
$Trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Minutes 5)
$Action  = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -NonInteractive -File C:\Scripts\HelloWorld.ps1'
Register-ScheduledTask -TaskName 'HelloWorld' -Action $Action -Trigger $Trigger
Get-ScheduledTask -TaskName 'HelloWorld'
```

For every minute, use `(New-TimeSpan -Minutes 1)`. For hourly, use `(New-TimeSpan -Hours 1)`.

```powershell
$Trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Minutes 1)
```

```powershell
$Trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Hours 1)
```

`-RepetitionDuration` is optional on `New-ScheduledTaskTrigger`. The default value is none. The cmdlet reference says the interval cycle continues for the `RepetitionDuration` you specify. [`RepetitionPattern.Duration`](https://learn.microsoft.com/en-us/windows/win32/taskschd/repetitionpattern-duration) states that if no duration value is specified, the pattern repeats indefinitely, and that the minimum duration is one minute. If you specify a repetition duration, you must also specify the repetition interval.

To repeat every 5 minutes for 8 hours:

```powershell
$Trigger = New-ScheduledTaskTrigger -Once -At (Get-Date) -RepetitionInterval (New-TimeSpan -Minutes 5) -RepetitionDuration (New-TimeSpan -Hours 8)
```

By default, Task Scheduler [MultipleInstancesPolicy](https://learn.microsoft.com/en-us/windows/win32/taskschd/taskschedulerschema-multipleinstancespolicy-settingstype-element) is `IgnoreNew`: a new instance does not start if an existing instance of the task is still running. If `C:\Scripts\HelloWorld.ps1` can run longer than the repeat interval, set `-MultipleInstances` on [`New-ScheduledTaskSettingsSet`](https://learn.microsoft.com/en-us/powershell/module/scheduledtasks/new-scheduledtasksettingsset?view=windowsserver2025-ps) (`Parallel`, `Queue`, or `IgnoreNew`) and pass those settings to `Register-ScheduledTask`.

### schtasks.exe

Current [`schtasks /create`](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks-create) still accepts a minute schedule. `/mo` can be 1 through 1439 minutes; the default is 1 minute. For an hourly schedule, `/sc hourly` defaults to every 1 hour, and `/mo` can be 1 through 23 hours. By default, minute and hourly schedules have no end time and no maximum duration.

```powershell
schtasks /create /sc minute /mo 1 /tn "HelloWorld" /tr "C:\Scripts\HelloWorld.ps1"
schtasks /create /sc minute /mo 5 /tn "HelloWorldEvery5" /tr "C:\Scripts\HelloWorld.ps1"
schtasks /create /sc hourly /mo 1 /tn "HelloWorldHourly" /tr "C:\Scripts\HelloWorld.ps1"
```

If you need PowerShell in the current session to wait until specific clock times, see [PowerShell - Executing code at specific times](/2019/09/powershell_execute_at_specific_triggertimes.html). That approach does not use Task Scheduler.

## Legacy: Windows Server 2008 R2

<a href="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/Task-Scheduler__1187729876__-129x141.png" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="Task Scheduler" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/Task-Scheduler__1187729876__-129x141.png" width="129" height="141" /></a>
Description
This is a weird one... This post will show you how to configure a Scheduled task every single minute.

By default on Microsoft Windows Server 2008 R2, You have the options to run a task every:"5 minutes","10 minutes","15 minutes","30 minutes","1 hour".

How to Schedule a task to run every minute ?
Today I was configuring a new<i> Scheduled task</i> on Windows Server 2008 R2. In my case i wanted the task to run every minute...

<u><b>Using the CLI</b></u>
I know this is easily possible using the tool <i><b>Schtasks.exe </b></i>
The command would look like something like that


```text
schtasks /create /sc minute /mo 1 /tn "Hello World" /tr \\Server\scripts\helloworld.vbs
```

<i><b>
</b></i><i>See Technet: <a href="https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc725744(v=ws.10)" target="_blank">Schtasks.exe</a>for more details.</i>

<b><u>Using the GUI</u></b>
I realize that i couldn't set the task to repeat under 5 minutes ;-(

So here is <b><u>the trick</u></b>:

* Edit the Trigger of your task. And as you can see ... nothing below 5 minutes :-(

<a href="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/TaskScheduler-5minutes-c__537366515__-594x509.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="TaskScheduler 5minutes c" loading="lazy" decoding="async" border="0" height="340" src="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/TaskScheduler-5minutes-c__2146880799__-400x343.png" width="400" /></a>

* I realized the <i>Repeat Task Every</i>'s Textbox could be edited... All you need to do is to set the value to "<u>1 minute</u>" manually, (manually type "1 minutes") and press OK. VOILA! :-)

<a href="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/TaskScheduler-1Minute-a__1304695560__-594x506.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="TaskScheduler 1Minute a" loading="lazy" decoding="async" border="0" height="340" src="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/TaskScheduler-1Minute-a__1670170967__-400x341.png" width="400" /></a>
Verifying your Trigger settings

Here you can see the task repeat every minute.

<a href="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/TaskScheduler-1Minute-b__1604341881__-634x471.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="TaskScheduler 1Minute b" loading="lazy" decoding="async" border="0" height="295" src="{{ site.url }}/images/2012/20120313_Run_this_Scheduled_Task_every_minute_!!!/TaskScheduler-1Minute-b__1209500685__-400x297.png" width="400" /></a><a href="{{ site.url }}/images/2012/Run_this_Scheduled_Task_every_minute/3-13-2012_4-53-20_PM.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;">
</a>