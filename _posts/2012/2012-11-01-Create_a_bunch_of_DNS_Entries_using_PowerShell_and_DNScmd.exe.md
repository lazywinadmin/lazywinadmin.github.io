---
layout: single
title: Create a bunch of DNS Entries using PowerShell and DNScmd.exe
description: "Add DNS A and PTR records with PowerShell using Add-DnsServerResourceRecordA, one at a time or from a CSV, plus the original dnscmd.exe bulk steps."
seo_title: "PowerShell: Add DNS Records (A and PTR) Individually or from CSV"
excerpt: 
permalink: /2012/10/create-dns-entries-using-powershell-and.html
tags:
- csv
- networking
- powershell
published: true
comments: true
last_modified_at: 2027-01-02
---
<a href="{{ site.url }}/images/2012/20121101_Create_a_bunch_of_DNS_Entries_using_PowerShell_and_DNScmd.exe/DNS__367348001__-450x361.jpg" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="DNS" loading="lazy" decoding="async" border="0" height="160" src="{{ site.url }}/images/2012/20121101_Create_a_bunch_of_DNS_Entries_using_PowerShell_and_DNScmd.exe/DNS__1762928334__-200x160.jpg" width="200" /></a>
<div style="clear: both;"></div>
{% capture dnsupdate %}
**Update 2027/01: Add DNS records with the DnsServer module**
The `dnscmd.exe` samples below are unchanged. Current [dnscmd](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/dnscmd) documentation lists `/recordadd` as `dnscmd [<servername>] /recordadd <zonename> <nodename> <rrtype> <rrdata>`. To add an A record and its PTR together with PowerShell, use [`Add-DnsServerResourceRecordA`](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecorda) `-CreatePtr`. The DNS server creates the matching PTR when the reverse lookup zone exists on that server.
{% endcapture %}
{{dnsupdate}}{: .notice--info}

The [DnsServer module](https://learn.microsoft.com/en-us/powershell/module/dnsserver/) is included with the DNS Server role, or with the DNS Server Tools from RSAT. On Windows Server:

```powershell
Install-WindowsFeature -Name RSAT-DNS-Server
```

On Windows 10 or Windows 11:

```powershell
Add-WindowsCapability -Online -Name Rsat.Dns.Tools~~~~0.0.1.0
```

Microsoft lists the DnsServer module as [natively compatible with PowerShell 7](https://learn.microsoft.com/en-us/powershell/windows/module-compatibility?view=windowsserver2025-ps) on Windows Server 1809 or later with the DNS role or `RSAT-DNS-Server`, and on Windows 10 1809 or later with `Rsat.Dns.Tools`.

Add one A record and the associated PTR:

```powershell
Add-DnsServerResourceRecordA -ComputerName dc01 -ZoneName contoso.com -Name server01 -IPv4Address 192.0.2.10 -CreatePtr
```

The CSV later in this post uses the columns `name`, `ip`, `type`, `zone`, and `dnsserver`. This loop uses that same file and handles A rows only:

```powershell
Import-CSV -Path "c:\DNSEntries.csv" |
    Where-Object { $_.type -eq 'A' } |
    ForEach-Object {
        Add-DnsServerResourceRecordA -ComputerName $_.dnsserver -ZoneName $_.zone -Name $_.name -IPv4Address $_.IP -CreatePtr
    }
```

Other record types have their own cmdlets. For example, [`Add-DnsServerResourceRecordAAAA`](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecordaaaa) adds an AAAA record (`-IPv6Address`, and `-CreatePtr` is available), and [`Add-DnsServerResourceRecordCName`](https://learn.microsoft.com/en-us/powershell/module/dnsserver/add-dnsserverresourcerecordcname) adds a CNAME (`-HostNameAlias`).

The requirement line below originally named `RSAT-ADDS-Tools`. Those are the AD DS snap-ins and command-line tools. DNS Server Tools on Windows Server are `RSAT-DNS-Server`.

> Update 2019/06/28: Add example to add the same entries to multiple zones.

Today I needed to create approx. ~50 DNS A entries.
Each of those also need to have a PTR entry.

Lazy as i am... a quick search for PowerShell DNS module did return some interesting things but none who can create both `A` and< `PTR` DNS entries at the same time.

So I decided to finally use `DNSCMD.exe` (<a href="https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc772069(v=ws.10)" target="_blank">full syntax on technet</a>) with powershell.

**Requirement**: `DNSCmd.exe` is part of the DNS Server Tools and needs to be installed prior to use it. On Windows Server you can install those tools with `Install-WindowsFeature -Name RSAT-DNS-Server`.

Here is a quick syntax overview of the Dnscmd.exe that we will be using.

```text
dnscmd.exe <DNSServer> /RecordAdd <DNSZone> <NewEntryName> /CreatePTR A <IPAddress>
```

**First Step:**
Create a CSV with all the information (in Excel or via PowerShell)
here is an example, save it as DNSEntries.csv (in my case at the root of the C: drive)

<a href="{{ site.url }}/images/2012/20121101_Create_a_bunch_of_DNS_Entries_using_PowerShell_and_DNScmd.exe/DNSCMD-CSVFILE__404817523__-637x615.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="DNSCMD CSVFILE" loading="lazy" decoding="async" border="0" qea="true" src="{{ site.url }}/images/2012/20121101_Create_a_bunch_of_DNS_Entries_using_PowerShell_and_DNScmd.exe/DNSCMD-CSVFILE__547032139__-637x615.png" width="637" height="615" /></a>

**Second Step:** The PowerShell one-liner:

```powershell
Import-CSV -Path "c:\DNSEntries.csv" |
ForEach-Object {
  dnscmd.exe $_.dnsserver /RecordAdd $_.zone $_.name /createPTR $_.type $_.IP
}
```

And the output should look like the following:

<a href="{{ site.url }}/images/2012/20121101_Create_a_bunch_of_DNS_Entries_using_PowerShell_and_DNScmd.exe/DNSCMD-OUTPUT__1945553717__-692x322.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="DNSCMD OUTPUT" loading="lazy" decoding="async" border="0" qea="true" src="{{ site.url }}/images/2012/20121101_Create_a_bunch_of_DNS_Entries_using_PowerShell_and_DNScmd.exe/DNSCMD-OUTPUT__866050784__-692x322.png" width="692" height="322" /></a>


## Extra: Adding the same entries to multiple zones.

One user asked in the comments how to add the same DNS entries to multiple zones.

This could be accomplished uing the following approach:

**Note: I did not try this**

### First step

1. create a csv file, similar to the previous example and remove the `zone` property. (just remove the column `zone` and save the file)
1. create a text file that contains the list of your zones.

### Second step

```powershell
# Assuming you want to create the same entries for
# multiple zone, here is the approach you would do

# Get the DNS entries from dnsentries.csv
$DNSEntries = Import-CSV -Path "c:\DNSEntries.csv"

# Get the zones from the zones.txt file
$MyZones = Import-CSV -Path "c:\zones.txt"

# For each DNS Entries
$DNSEntries | ForEach-Object {
	# Capture current DNS Entry to process
	$CurrentDNSEntry = $_
	
	# Foreach Zones
	$MyZones | ForEach-Object {
		# Capture current DNS Entry to process
		$CurrentZone = $_
		
		# Create "CurrentDNSEntry" in "$CurrentZone"
		"[Zone: $currentzone] Entry name $($CurrentDNSEntry.name)"
		dnscmd.exe $CurrentDNSEntry.dnsserver /RecordAdd $CurrentZone $CurrentDNSEntry.name /createPTR $CurrentDNSEntry.type $CurrentDNSEntry.IP
	}
}
```



