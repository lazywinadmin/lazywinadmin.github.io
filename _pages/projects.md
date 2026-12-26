---
description: "Open source PowerShell modules, scripts and tools by François-Xavier Cat, including AdsiPS, LazyWinAdmin GUI and other projects on GitHub."
breadcrumbs: false
title: "Scripts/Projects"
layout: single
permalink: /p/scripts.html
toc: true
---

Most of my public projects are hosted on [GitHub](https://github.com/lazywinadmin), and the PowerShell modules and scripts I published are on the [PowerShell Gallery](https://www.powershellgallery.com/profiles/lazywinadm). The sections below list the main repositories. Older scripts from 2011–2015, originally shared on the TechNet Gallery, are kept in the [Archive](#archive-legacy-scripts) at the bottom of this page.

## PowerShell scripts and modules

- [PowerShell](https://github.com/lazywinadmin/PowerShell): PowerShell functions and scripts (Azure, Active Directory, SCCM, SCSM, Exchange, O365, ...).
- [AdsiPS](https://github.com/lazywinadmin/AdsiPS): PowerShell module to interact with Active Directory using ADSI and the System.DirectoryServices namespace (.NET Framework). Also on the [PowerShell Gallery](https://www.powershellgallery.com/packages/AdsiPS/).
- [Monitor-ADGroupMembership](https://github.com/lazywinadmin/Monitor-ADGroupMembership): PowerShell script to monitor Active Directory groups and send an email when someone is changing the membership. See also the [dedicated page](/p/monitor-active-directory-group.html).
- [NetBackupPS](https://github.com/lazywinadmin/NetBackupPS): PowerShell module for Symantec NetBackup.
- [MVP](https://github.com/lazywinadmin/MVP): PowerShell Module to interact with the Microsoft MVP API (archived).
- [ScriptAnalyzerRulesLWA](https://github.com/lazywinadmin/ScriptAnalyzerRulesLWA): Opinionated PSScriptAnalyzer custom rules.
- [ModuleCommonFiles](https://github.com/lazywinadmin/ModuleCommonFiles): PowerShell module repository template.
- [nxtools](https://github.com/lazywinadmin/nxtools): PowerShell tools for Linux Operating System.
- [PowerShellDSC](https://github.com/lazywinadmin/PowerShellDSC): PowerShell Repository for Desired State Configuration (DSC).

## GUI tools

- [LazyWinAdmin_GUI](https://github.com/lazywinadmin/LazyWinAdmin_GUI): PowerShell Script that generates a GUI/WinForms loaded with tons of functions. Project page: [LazyWinAdmin GUI](https://lazywinadmin.com/LazyWinAdmin_GUI/).
- [LazyTS](https://github.com/lazywinadmin/LazyTS): PowerShell Script (GUI) to manage Terminal Sessions. Project page: [LazyTS](https://lazywinadmin.com/LazyTS/).
- [PowerShellGUI](https://github.com/lazywinadmin/PowerShellGUI): PowerShell scripts that generate Graphical User Interface (GUI).
- [WinFormPS](https://github.com/lazywinadmin/WinFormPS): PowerShell functions for Windows Forms controls.
- [WPFPS](https://github.com/lazywinadmin/WPFPS): PowerShell module to interact with Windows Presentation Foundation (or WPF) controls. Also on the [PowerShell Gallery](https://www.powershellgallery.com/packages/WPFPS/).

## REST API modules

- [SpaceX](https://github.com/lazywinadmin/SpaceX): PowerShell module to interact with api.spacexdata.com.
- [MeetupPS](https://github.com/lazywinadmin/MeetupPS): PowerShell module to interact with Meetup.com API.
- [CoinMarketCap](https://github.com/lazywinadmin/CoinMarketCap): CoinMarketCap is an MIT licensed PowerShell module providing an easy to use wrapper around the coinmarketcap API.
- [IPInfoPS](https://github.com/lazywinadmin/IPInfoPS): PowerShell module to retrieve public IP Information using the Restful API of ipinfo.io.
- [CountriesPS](https://github.com/lazywinadmin/CountriesPS): CountriesPS is a module to retrieve data about Countries using the https://restcountries.eu/ REST API.
- [CiresonPortalPS](https://github.com/lazywinadmin/CiresonPortalPS): PowerShell module to interact with the Cireson Portal API.
- [CiresonAssetManagementPS](https://github.com/lazywinadmin/CiresonAssetManagementPS): PowerShell module for Cireson Asset Management (CAM).

## Terraform, Ansible and other automation

- [terraform](https://github.com/lazywinadmin/terraform): Terraform playground.
- [ansible](https://github.com/lazywinadmin/ansible): Ansible playground.
- [python](https://github.com/lazywinadmin/python): Python playground.
- [k8s-web-hello](https://github.com/lazywinadmin/k8s-web-hello): kubernetes demo.

More on these topics on the blog: [Azure](/tags/#azure), [Terraform](/tags/#terraform) and [DevOps](/tags/#devops).

## Archive (Legacy Scripts)

These scripts and GUI tools were published between 2011 and 2015, mostly on the TechNet Gallery, which has since been retired. The TechNet links below point to Wayback Machine copies. Each entry keeps the anchor it had before, so older links to this page still work.

### GUI scripts and tutorials

- <a id="ADUserUnlocker"></a>**Active Directory User Unlocker** (WinForm): Unlock an Active Directory user account using PowerShell and ADSI (`[ADSISearcher]`), without the Active Directory module or the Quest Active Directory Snapin.  
  Blog post: [PowerShell/WinForm - Active Directory User Unlocker](/2013/04/powershellwinform-active-directory-user.html) (2013/04/02).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150912025806/https://gallery.technet.microsoft.com/WinForm-Active-Directory-a3771370).
- <a id="LazyTs"></a>**LazyTS** (WinForm): PowerShell script to manage sessions and processes on local or remote machines. It can disconnect or stop sessions and send an interactive message to one or more sessions. It uses the PSTerminalService module, which relies on the Cassia .NET library, and was built with Sapien PowerShell Studio 2014.  
  Blog post: [PowerShell GUI - LazyTS (Terminal Services Management)](/2014/10/powershell-gui-lazyts-terminal-services.html) (2014/10/04).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150912232706/http://gallery.technet.microsoft.com/LazyTS-d426e01d), [GitHub releases](https://github.com/lazywinadmin/LazyTS/releases), [LazyTS project page](https://lazywinadmin.com/LazyTS/).
- <a id="LazyWinAdmin"></a>**LazyWinAdmin Tool** (WinForm): PowerShell script that generates a GUI/WinForms loaded with tons of functions.  
  Source: [LazyWinAdmin_GUI](https://github.com/lazywinadmin/LazyWinAdmin_GUI).  
  Blog posts: [LazyWinAdmin v0.4 released](/2012/06/lazywinadmin-v04-released.html), [LazyWinAdmin v0.4 - Sneak Peek](/2012/06/lazywinadmin-v04-sneak-peek.html), [LazyWinAdmin v0.3.20120220](/2012/02/new-version-lazywinadmin-0320120220.html), LazyWinAdmin v0.3.20111002, [LazyWinAdmin v0.2](/2011/05/lazywinadmin-02.html).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150906102621/http://gallery.technet.microsoft.com/LazyWinAdmin-04-9da94d7f), [GitHub](https://github.com/lazywinadmin/LazyWinAdmin_GUI).
- <a id="TutorialCreatingaBasicGUI"></a>**Tutorial - Creating a Basic GUI** (WinForm): Demos how to create a basic graphical user interface with SAPIEN PowerShell Studio 2012, adding a couple of controls (buttons and a RichTextBox) and a few events to write in the RichTextBox when pressing the buttons.  
  Blog post: [PowerShell Studio 2012 - WinForms - Creating a basic GUI (Video)](/2013/10/powershell-studio-2012-winforms.html) (2013/10/06).  
  Video: [YouTube](https://www.youtube.com/watch?v=UeYGapCK78g).  
  Download: TechNet (link no longer available).
- <a id="TutorialToolMaking"></a>**Tutorial - ToolMaking** (WinForm): Demos how to create a tool using Sapien PowerShell Studio 2012 to query some information from a remote computer.  
  Blog post: [PowerShell Studio 2012 - WinForms - GUI ToolMaking](/2013/10/PowerShellStudio2012ToolMaking.html) (2013/10/11).  
  Video: [YouTube](https://www.youtube.com/watch?v=HmcWucxQeQE).  
  Download: TechNet (link no longer available).
- <a id="TutorialListViewControl"></a>**Tutorial - ListView Control - Fill my second column** (WinForm): Sample script that shows how to fill a second column using the WinForm ListView control and PowerShell scripting.  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20190919174621/http://gallery.technet.microsoft.com/WinForm-ListView-Control-995fa0eb).
- <a id="TutorialDataGridViewSorting"></a>**Tutorial - DataGridView Control - Sorting** (WinForm): Sample script that shows how to sort columns using the WinForm DataGridView control and PowerShell scripting.  
  Blog post: [PowerShell Studio 2014 - DataGridView Sorting](/2015/01/powershell-studio-2014-datagridview.html).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20210121115031/https://gallery.technet.microsoft.com/Winforms-DataGridView-28f9b521), [GitHub](https://github.com/lazywinadmin/PowerShellGUI/tree/master/_Examples/DataGridView/DataGridView_ColumnHeader_Sorting).

### Modules

- **AdsiPS Module**: [GitHub](https://github.com/lazywinadmin/AdsiPS).
- **WinFormPS Module**: PowerShell module to interact with Windows Form controls. [GitHub](https://github.com/lazywinadmin/WinFormPS).
- <a id="NetBackupPSModule"></a>**NetBackupPS Module**: PowerShell module for Symantec NetBackup. This module contains cmdlets that parse the output of regular CLI tools.  
  Blog post: [PowerShell - NetBackupPS: Module for Symantec NetBackup](/2014/09/powershell-netbackupps-module-for.html) (2014/09/21).  
  Download: [GitHub](https://github.com/lazywinadmin/NetBackupPS).
- <a id="SCCMAutomationModule"></a>**SCCMAutomation Module**: "*This Powershell module contains a collection of functions gathered from an assortment of scripts I use to automate SCCM software distribution. After spending way too many hours cutting and pasting from old scripts in order to automate a new task, I decided I needed to aggregate all of the bits of code from my collection of scripts into a reusable kit. This is the result of that decision*." - Andre Bocchini -  
  Blog post: [PowerShell SCCM 2007 Module - My contribution](/2013/06/powershell-sccm-2007-module-my.html) (2013/06/28).  
  Download: [GitHub](https://github.com/andrebocchini/sccm-powershell-automation-module).

### Active Directory scripts

- <a id="Add-ADSubnet"></a>**Add-ADSubnet** (ADSI Function): Function to add a subnet object in your Active Directory using ADSI.  
  Blog post: [PowerShell - Add AD Site Subnet](/2013/11/powershell-add-ad-site-subnet.html) (2013/11/11).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150911044847/http://gallery.technet.microsoft.com/Add-ADSISubnet-ADSI-d3f86e90), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/AD-SITE-Add-ADSubnet%28ADSI%29).
- <a id="Get-ADGPOReplication"></a>**Get-ADGPOReplication**: Retrieves the GPO version and Sysvol version across the domain for one or more Group Policies. This can help you troubleshoot replication issues.  
  Blog post: [PowerShell - Check the GPO Replication across your domain](/2014/10/powershell-check-gpo-replication.html) (2014/10/01).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20151230035455/http://gallery.technet.microsoft.com/Get-GPO-Replication-4db47c83), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/AD-GPO-Get-ADGPOReplication).
- <a id="Get-DomainComputer"></a>**Get-DomainComputer** (ADSI Function): Uses ADSI to query computer objects from the Active Directory. You can specify one or multiple names/patterns to search, and optionally a different domain to query and alternate credentials to use.  
  Blog post: [PowerShell - Get-DomainComputer (ADSI)](/2013/10/powershell-get-domaincomputer-adsi.html) (2013/10/31).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150915165958/http://gallery.technet.microsoft.com/Get-DomainComputer-ADSI-3d531db7), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/AD-COMPUTER-Get-DomainComputer).
- <a id="MonitorADGroup"></a>**Monitor Active Directory Group membership change**: Monitors one or more group memberships in Active Directory, using the PsSnapin from Quest, and sends an email when someone is added or removed from this/those group(s).  
  Dedicated page: [Monitor Active Directory Group membership change](/p/monitor-active-directory-group.html).  
  Blog posts: [PowerShell - Monitor and Report Active Directory Group Membership Change](/2013/11/update-powershell-monitor-and-report.html) (2013/11/27), [PowerShell - Monitor and Report Active Directory Group Membership Change](/2013/10/powershell-monitor-and-report-active.html) (2013/10/13), [Powershell - Monitor Active Directory Groups membership change](/2012/03/powershell-monitor-membership-change-to.html) (2012/03/14).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150914175853/http://gallery.technet.microsoft.com/Monitor-Active-Directory-4c4e04c7), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/AD-GROUP-Monitor_MemberShip).
- <a id="ReportActiveDirectoryMissingsubnets"></a>**Report Active Directory Missing subnets**: Reports the Active Directory missing subnets detected in the NetLogon file(s) of each domain controller.  
  Blog post: [PowerShell - Report the AD Missing Subnets from the NETLOGON.log](/2013/10/powershell-report-ad-missing-subnets.html) (2013/10/21).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150919113409/http://gallery.technet.microsoft.com/Report-Active-Directory-008cd9eb), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/AD-SITE-Find_Missing_Subnets).

### VMware scripts

- <a id="Disable-VMCopyPaste"></a>**Disable-VMCopyPaste**: Allows you to disable copy/paste operations between a virtual machine and your local machine.  
  Blog post: [How to Enable Copy/Paste Operations Between GuestOS and Remote Console on vSphere 5.1 (GUI and PowerCli)](/2013/07/how-to-enable-copypaste-operations.html) (2013/07/01).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150919080330/http://gallery.technet.microsoft.com/Disable-VMCopyPaste-b7e770b6).
- <a id="Enable-VMCopyPaste"></a>**Enable-VMCopyPaste**: Allows you to enable copy/paste operations between a virtual machine and your local machine.  
  Blog post: [How to Enable Copy/Paste Operations Between GuestOS and Remote Console on vSphere 5.1 (GUI and PowerCli)](/2013/07/how-to-enable-copypaste-operations.html) (2013/07/01).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20151001015401/http://gallery.technet.microsoft.com/Enable-VMCopyPaste-39d785a4).
- <a id="Set-VMChangeBlockTracking"></a>**Set-VMChangeBlockTracking**: Sets the Change Block Tracking setting on each VM you specify. It can be run against one or more computers and requires PowerShell version 3 (for `#requires`). Changed Block Tracking (CBT) is a VMware feature that helps perform incremental backups.  
  Blog post: [Enabling Change Block Tracking (CBT) on a vSphere 5.1 VM with PowerShell/PowerCli](/2013/07/enabling-change-block-tracking-cbt-on.html) (2013/07/02).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20210118235312/https://gallery.technet.microsoft.com/Set-VMChangeBlockTracking-b422af9a).

### Windows OS scripts

- <a id="Get-ComputerInfo"></a>**Get-ComputerInfo**: Returns information about the operating system name and version, memory (GB), and the number of processors, sockets and cores.  
  Blog post: [Scripting Games 2013 - Advanced Event 2 - An Inventory Intervention](/2013/05/scripting-games-2013-advanced-event-2.html) (2013/05/08).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20151005120127/http://gallery.technet.microsoft.com/Get-ComputerInformation-ecaa5cc9).
- <a id="Get-DiskSizeInfo"></a>**Get-DiskSizeInfo**: Winter Scripting Games - Practice Event #1 - Sizing up the Disks. An advanced function named Get-DiskSizeInfo that accepts one or more computer names and uses WMI or CIM to query each computer.  
  Blog post: [Winter Scripting Games 2013 - Practice Event 1](/2013/02/winter-scripting-games-2013-practice.html) (2013/02/10).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20151014213107/http://gallery.technet.microsoft.com/Get-DiskSizeInfo-d60eed65).
- <a id="GetLocalGroupAllMembers"></a>**Get-LocalGroupAllMembers**: Queries a local group on the localhost or a remote computer, and gathers all the local and domain members (direct and nested, users and groups).  
  Blog post: [Get-LocalGroupAllMembers](/2013/01/get-localgroupallmembers.html) (2013/01/07).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150919173033/http://gallery.technet.microsoft.com/Get-LocalGroupAllMembers-835c67cd).
- <a id="GetLocalGroupMembership"></a>**Get-LocalGroupMembership**: Gets the local group membership on a local or remote computer using ADSI/WinNT.  
  Blog post: [Get-LocalGroupMembership (Using ADSI/WinNT)](/2012/12/get-localgroupmembership-using-adsiwinnt.html) (2012/12/31).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150920001045/http://gallery.technet.microsoft.com/Get-LocalGroupMembership-87d10dd8).
- <a id="Get-NetStat"></a>**Get-NetStat**: Parses the output of the tool NETSTAT.EXE, to show how to parse standard tools so they can be used inside PowerShell.  
  Blog post: [PowerShell - Parse this: NetStat.exe](/2014/08/powershell-parse-this-netstatexe.html) (2014/08/17).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150919173146/http://gallery.technet.microsoft.com/Get-NetStat-872e0776), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/TOOL-Get-NetStat).
- <a id="Get-NetStatConvertFrom-String"></a>**Get-NetStat Using ConvertFrom-String**: Shows how to parse the output of the tool NETSTAT.EXE using the ConvertFrom-String cmdlet.  
  Blog post: [PowerShell - Playing with the new ConvertFrom-String cmdlet](/2014/09/powershell-playing-with-new-convertfrom.html) (2014/09/05).  
  Download: see the blog post.
- <a id="Get-NetStatConvertFrom-StringTemplateFile"></a>**Get-NetStat Using ConvertFrom-String -TemplateFile**: Shows how to parse the output of the tool NETSTAT.EXE using the ConvertFrom-String cmdlet and its `-TemplateFile` parameter, which lets you specify the pattern you are looking for.  
  Blog post: [PowerShell - ConvertFrom-String and the TemplateFile parameter](/2014/09/powershell-convertfrom-string-and.html) (2014/09/06).  
  Download: see the blog post.
- <a id="Get-NetworkLevelAuthentication"></a>**Get-NetworkLevelAuthentication (NLA)**: Gets the Network Level Authentication setting on one or more computers using CIM cmdlets/WMI (DCOM or WSMAN protocol).  
  Blog post: [PowerShell - Get/Set the Network Level Authentication Remotely (RDP Setting)](/2014/04/powershell-getset-network-level.html) (2014/04/04).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150919082042/http://gallery.technet.microsoft.com/Get-and-Set-NetworkLevelAut-fc8b6361), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/TOOL-Get-NetworkLevelAuthentication).
- <a id="Set-NetworkLevelAuthentication"></a>**Set-NetworkLevelAuthentication (NLA)**: Sets the Network Level Authentication setting on one or more computers using CIM cmdlets/WMI (DCOM or WSMAN protocol).  
  Blog post: [PowerShell - Get/Set the Network Level Authentication Remotely (RDP Setting)](/2014/04/powershell-getset-network-level.html) (2014/04/04).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150919082042/http://gallery.technet.microsoft.com/Get-and-Set-NetworkLevelAut-fc8b6361), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/TOOL-Set-NetworkLevelAuthentication).
- <a id="ReadExcelFileCOM"></a>**Read Excel File** (Using COM): Sample that shows how to use PowerShell and the COM interface to read an Excel file. The machine that runs the script needs Excel installed.  
  Blog post: [PowerShell - Read an Excel file using COM Interface](/2014/03/powershell-read-excel-file-using-com.html) (2014/03/23).  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20150912010122/http://gallery.technet.microsoft.com/Read-Excel-File-using-COM-809deb32), [GitHub](https://github.com/lazywinadmin/PowerShell/tree/master/TOOL-Read-ExcelFile).
- <a id="ListServiceswhereStartModeisAUTOMATICandNOTrunning"></a>**Services where StartMode is AUTOMATIC and NOT running**: Lists the services from a local or remote computer where the StartMode property is set to "Automatic" and the state is different from "Running".  
  Download: [TechNet Gallery (archived)](https://web.archive.org/web/20190919174540/http://gallery.technet.microsoft.com/dba0a313-5a74-464a-a98a-fac57ed28105).

### Other script repositories

- TechNet Script Repository (link no longer available)
- [GitHub: lazywinadmin/PowerShell](https://github.com/lazywinadmin/PowerShell)
