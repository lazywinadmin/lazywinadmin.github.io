---
description: "Find which process is listening on a TCP or UDP port with PowerShell, using Get-NetTCPConnection and Get-Process or the original netstat method."
layout: single
title: PowerShell - How to find running processes and their port number
seo_title: "PowerShell: Find Which Process Is Using a Port"
excerpt: 
permalink: /2011/02/how-to-find-running-processes-and-their.html
tags:
- networking
- powershell
published: true
comments: true
last_modified_at: 2027-01-02
---
{% capture portprocessupdate %}
**Update 2027/01:** On Windows, `Get-NetTCPConnection` and `Get-NetUDPEndpoint` from the NetTCPIP module return TCP connections and UDP endpoints as objects, so you can filter by port without parsing `netstat` text. `Get-NetTCPConnection -LocalPort` returns connections for that local port. Each connection has an `OwningProcess` property with the PID of the owning process; pass that PID to `Get-Process -Id`. `Get-NetUDPEndpoint -LocalPort` lists UDP endpoints on that local port. The original `netstat` walkthrough below is unchanged. The `Get-NetworkStatistics` function is unchanged except that `New-ObjectPSObject` is corrected to `New-Object -TypeName PSObject`. To parse `netstat` output into objects, see [PowerShell - Parse this - NetStat.exe](/2014/08/powershell-parse-this-netstatexe.html).
{% endcapture %}
{{ portprocessupdate }}{: .notice--info}

Find which process is using TCP port 80:

```powershell
Get-NetTCPConnection -LocalPort 80 | ForEach-Object { Get-Process -Id $_.OwningProcess }
```

To list TCP sockets listening on port 80:

```powershell
Get-NetTCPConnection -LocalPort 80 -State Listen
```

A copyable view of local port 80, including the owning PID:

```powershell
Get-NetTCPConnection -LocalPort 80 |
    Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State, OwningProcess
```

UDP endpoints on local port 53:

```powershell
Get-NetUDPEndpoint -LocalPort 53
```

The *netstat* command line utility displays protocol statistics and current TCP/IP network connections. If we want to display the associated process identifier (PID) of each process we add the `-o` parameter.

![Command prompt output of netstat -ano listing active TCP connections with their PIDs]({{ site.url }}/images/2011/20110215_How_to_find_running_processes_and_their_port_number/image_thumb_2576CA4D__161054948__-720x365.png){: .align-center loading="lazy" width="720" height="365"}

This filter the result we need to pipe to the `Find.exe` utility and again, the result is text!.

In PowerShell we can get the same information with the following command, however the process PID is missing and the connections in `LISTENING` state are not included by default.

```powershell
PS > [System.Net.NetworkInformation.IPGlobalProperties]::GetIPGlobalProperties().GetActiveTcpConnections()
```

With the `Get-NetworkStatistics` function we can get the same information but each returned connection is an object.

`Get-NetworkStatistics` parses only TCP/UDP connections (entries that starts with `[::` are ignored). Each connection is divided into two columns.

For example, if the `Local Address` column has a value of `0.0.0.0:80` the IP address will be shown in the LocalAddress property (e.g 0.0.0.0) and the port number in the LocalPort property (e.g 80).

The name of each process is also added to the result. This should make filtering much more easier when we pipe the result to the [Where-Object](http://go.microsoft.com/fwlink/?LinkID=113423) cmdlet, allowing us to filter on any property of a connection.

```powershell
function Get-NetworkStatistics
{
 $properties = 'Protocol','LocalAddress','LocalPort'
 $properties += 'RemoteAddress','RemotePort','State','ProcessName','PID'

 netstat -ano |Select-String -Pattern '\s+(TCP|UDP)' | ForEach-Object {

 $item = $_.line.split(" ",[System.StringSplitOptions]::RemoveEmptyEntries)

 if($item[1] -notmatch '^\[::')
 {
 if (($la = $item[1] -as [ipaddress]).AddressFamily -eq 'InterNetworkV6')
 {
 $localAddress = $la.IPAddressToString
 $localPort = $item[1].split('\]:')[-1]
 }
 else
 {
 $localAddress = $item[1].split(':')[0]
 $localPort = $item[1].split(':')[-1]
 }

 if (($ra = $item[2] -as [ipaddress]).AddressFamily -eq 'InterNetworkV6')
 {
 $remoteAddress = $ra.IPAddressToString
 $remotePort = $item[2].split('\]:')[-1]
 }
 else
 {
 $remoteAddress = $item[2].split(':')[0]
 $remotePort = $item[2].split(':')[-1]
 }

New-Object -TypeName PSObject -Property @{
 PID = $item[-1]
 ProcessName = (Get-Process -Id $item[-1] -ErrorAction SilentlyContinue).Name
 Protocol = $item[0]
 LocalAddress = $localAddress
 LocalPort = $localPort
 RemoteAddress =$remoteAddress
 RemotePort = $remotePort
 State = if($item[0] -eq 'tcp') {$item[3]} else {$null}
 } |Select-Object -Property $properties
 }
 }
}
```

```powershell
Get-NetworkStatistics |Format-Table
```

![Get-NetworkStatistics output in PowerShell: a table of protocol, local and remote address, state, process name and PID]({{ site.url }}/images/2011/20110215_How_to_find_running_processes_and_their_port_number/image_thumb_147D9573__300040902__-722x413.webp){: .align-center loading="lazy" width="722" height="413"}

To get all processes running on a local port 80:

![Get-NetworkStatistics filtered on local port 80, showing one listening entry owned by the System process]({{ site.url }}/images/2011/20110215_How_to_find_running_processes_and_their_port_number/image_thumb_45EDE432__1624800143__-717x114.png){: .align-center loading="lazy" width="717" height="114"}

Or find a connection information by filtering on ProcessName:

![Get-NetworkStatistics filtered on the OUTLOOK process, showing its established TCP and UDP connections]({{ site.url }}/images/2011/20110215_How_to_find_running_processes_and_their_port_number/image_thumb_5DB11380__591248035__-724x139.png){: .align-center loading="lazy" width="724" height="139"}