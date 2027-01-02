---
layout: single
title: PowerShell/Active Directory - Retrieve Groups managed by a User
description: "Get the Active Directory groups a user belongs to, including nested membership, and the groups a user manages through ManagedBy, using PowerShell."
seo_title: "PowerShell: Get AD Groups for a User (Member Of and Managed By)"
excerpt: 
permalink: /2015/04/powershellactive-directory-retrieving.html
tags:
- active directory
- adsi
- powershell
published: true
comments: true
last_modified_at: 2027-01-02
---

{% capture adgroupsmemberupdate %}
**Update 2027/01:** This post originally listed the groups a user **manages** (`ManagedBy`). If you need the groups a user **belongs to**, or a list of groups in the domain, see [Get the AD groups a user belongs to](#get-the-ad-groups-a-user-belongs-to) and [List all AD groups](#list-all-ad-groups) below. The original samples are unchanged.
{% endcapture %}
{{adgroupsmemberupdate}}{: .notice--info}

<a href="{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/Manager-icon__1421794936__-96x96.png" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="Manager icon" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/Manager-icon__1421794936__-96x96.png" width="96" height="96" /></a>I recently had an interesting request at work:
<b>Finding a way to list all the groups a specific user was managing.</b>

If you look into the properties of an Active Directory group object, you will find under the tab `ManagedBy` the name of a user or group who is managing the group and possibly its members if the `Manager can update membership list` is checked.

Group object properties / Managed By tab:
{% assign ImageText = 'Example using the TimeSpan parameter' %}
{% capture ImageUrl %}
{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/ManagerdBy_Tab__678788052__-432x477.png
{% endcapture %}
{% capture SourceUrl %}
{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/ManagerdBy_Tab__678788052__-432x477.png
{% endcapture %}
[![{{ImageText}}]({{ImageUrl}}){: loading="lazy" decoding="async" width="432" height="477"}]({{SourceUrl}})

This is nice for one group.... what if the user manage tons of them ?



## Using the Active Directory Module and some LDAP Filtering

Using the PowerShell Cmdlet `Get-ADGroup` (from the Active Directory Module), I am using a LDAP filter to find groups that contain the user `DistinguishedName` in the `ManagedBy` attribute.

```powershell
# Retrieve the groups managed by the current user
Get-ADGroup -LDAPFilter "(ManagedBy=$((Get-ADuser -Identity $env:username).distinguishedname))"
```

{% assign ImageText = 'Example using the TimeSpan parameter' %}
{% capture ImageUrl %}
{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/Get-ADObject__2038758211__-852x508.png
{% endcapture %}
{% capture SourceUrl %}
{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/Get-ADObject__2038758211__-852x508.png
{% endcapture %}
[![{{ImageText}}]({{ImageUrl}}){: loading="lazy" decoding="async" width="852" height="508"}]({{SourceUrl}})

For better performance and depending on the size of your Active Directory, I would also recommend to use the `-SearchBase` to better scope the search range of your query... and possibly use the `-ResultSize` if you expect a long list of groups.

Example:

```powershell
# Retrieve the groups managed by the current user
# and only search from "OU=Groups,DC=FX,DC=Lab"
Get-ADGroup -LDAPFilter "(ManagedBy=$((Get-ADuser -Identity $env:username).distinguishedname))" -SearchBase "OU=Groups,DC=FX,DC=Lab" -ResultSetSize 50
```


## Using ADSI/LDAP

If you don't want to rely on the Active Directory Module, you can also use ADSI.
Using the same above LDAP filter, we can query Active Directory this way:

```powershell
# Distinguished Name of the user
$DN = "CN=TestUser,OU=User,DC=FX,DC=Lab"

# Retrieve the groups managed by this user
([ADSISearcher]"(&(objectCategory=group)(ManagedBy=$DN))").findall()
```
{% assign ImageText = 'Example using the TimeSpan parameter' %}
{% capture ImageUrl %}
{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/ManagedByGet-ADSI_LDAP__124834729__-852x202.png
{% endcapture %}
{% capture SourceUrl %}
{{ site.url }}/images/2015/20150412_PowerShellActive_Directory_-_Retrieve_Groups_managed_by_a_User/ManagedByGet-ADSI_LDAP__124834729__-852x202.png
{% endcapture %}
[![{{ImageText}}]({{ImageUrl}}){: loading="lazy" decoding="async" width="852" height="202"}]({{SourceUrl}})


You will then need to select the properties that you want to output.

For example:

```powershell
([ADSISearcher]"(&(objectCategory=group)(ManagedBy=$DN))").findall().properties |
ForEach-Object -Process {

    # Output the current object with only Name, DN and ManagedBy properties
    [pscustomobject][ordered]@{
        GroupName = $Psitem.name -as [string]
        GroupDistinguishedName = $Psitem.distinguishedname -as [string]
        GroupManagedby = $Psitem.managedby -as [string]
    }
}
```

<br>

## Extra: Get all the groups that contains a manager

```powershell
# Retrieve the groups managed by the current user
Get-ADGroup -LDAPFilter "(ManagedBy=*)" -SearchBase "OU=Groups,DC=FX,DC=Lab" -Properties ManagedBy
```
<br>

## Get the AD groups a user belongs to

{% capture adgroupsmembersection %}
**Update 2027/01:** The samples above look at `ManagedBy`: groups a user manages. The queries below list the groups a user belongs to.
{% endcapture %}
{{adgroupsmembersection}}{: .notice--info}

`MemberOf` holds the distinguished names of the groups the user is a direct member of. `Get-ADUser` returns a default set of properties, so request `MemberOf` with `-Properties`, then pass those names to `Get-ADGroup`:

```powershell
# Direct group memberships for jdoe
(Get-ADUser jdoe -Properties MemberOf).MemberOf | Get-ADGroup | Select-Object Name
```

`MemberOf` lists direct membership only. It does not include nested groups, and it does not include the user's primary group (Domain Users by default). See [User Security Attributes](https://learn.microsoft.com/en-us/windows/win32/ad/security-properties).

`Get-ADPrincipalGroupMembership` returns the Active Directory groups that have the specified user as a member. This cmdlet requires a global catalog. The [Microsoft Learn example](https://learn.microsoft.com/en-us/powershell/module/activedirectory/get-adprincipalgroupmembership) for Administrator includes Domain Users, which is the default primary group:

```powershell
Get-ADPrincipalGroupMembership -Identity jdoe
```

For nested membership, use the LDAP matching rule `LDAP_MATCHING_RULE_IN_CHAIN` (`1.2.840.113556.1.4.1941`). `$DN` is the user's `DistinguishedName`:

```powershell
$DN = (Get-ADUser -Identity jdoe).DistinguishedName
Get-ADGroup -LDAPFilter "(member:1.2.840.113556.1.4.1941:=$DN)"
```

That filter walks the `member` chain, so it returns groups the user belongs to directly and through nested groups. See [Search Filter Syntax](https://learn.microsoft.com/en-us/windows/win32/adsi/search-filter-syntax). The `member` attribute does not list users whose primary group is that group.

## List all AD groups

To list groups in the domain, use `Get-ADGroup` with `-Filter *`:

```powershell
Get-ADGroup -Filter *
```

`-Filter *` returns every group in the search scope. Use `-SearchBase` to limit the search, as in the `ManagedBy` examples above.

## Other Resources

* [about_ActiveDirectory_Filter](https://learn.microsoft.com/en-us/previous-versions/windows/server/hh531527(v=ws.10))
  * Describes the syntax and behavior of the search filter supported by the Active Directory module for Windows PowerShell.