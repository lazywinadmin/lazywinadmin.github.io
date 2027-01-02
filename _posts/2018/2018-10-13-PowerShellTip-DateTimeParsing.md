---
layout: single
classes: wide
title: "PowerShell Tip: Parse a date inside a string"
seo_title: "PowerShell ParseExact: Convert a Date String to DateTime"
description: "Convert date strings to DateTime in PowerShell with [datetime]::ParseExact, handle several formats and cultures, and use TryParseExact to skip invalid dates."
excerpt: "I was recently parsing a bunch of logs where the date and time were in a format that Get-Date couldn't interpret..."
permalink:
tags:
- powershell
- tips
- parsing
published: true
comments: true
author_profile: false
header:
  teaserlogo:
  teaser: ''
  image: images/headers/Code01_1920x500.webp
  caption:
gallery:

  - image_path: ''
    url: ''
    title: ''
toc: true
toc_label: "Table of content"
last_modified_at: 2027-01-02
---

_Tested on PowerShell Core 6.1.0 (Microsoft Windows 10.0.17763)_
{: .notice--info}

Recently I had to parse a bunch of log files for one of my projects, but the date format what not really ideal for sorting per date.

As an example, here is one of the log format.

![Notepad showing a log file where each line starts with a timestamp such as 20181002134401 followed by INF](/images/2018/2018-10-13-PowerShellTip-DateTimeParsing/PowerShellTip-DateTimeParsing01.jpg){: .align-center loading="lazy" width="801" height="278"}

## Parsing the file using Import-CSV

Since we have a delimiter available between each values `;`, we can leverage `Import-CSV` to parse the file and assigned the different values to properties with the `-Header` parameter.

```powershell
import-csv -Path .\ScriptExample-20181002134401.log -Delimiter ';' -header 'Date','Type','Message'
```

Output:

```text
Date           Type Message
----           ---- -------
20181002134401 INF  +----------------------------------------------------------------------------------------+
20181002134401 INF  Script fullname          : C:\FX\script_example.ps1
20181002134401 INF  Current user             : DEMOCOMP\FX
20181002134401 INF  Current computer         : DEMOCOMP
20181002134401 INF  Operating System         : Microsoft Windows 10 Entreprise 2016 LTSB
20181002134401 INF  OS Architecture          : 64 bits
20181002134401 INF  +----------------------------------------------------------------------------------------+
20181002134401 INF  Connect to database 'SQLSERVER01'
20181002134401 INF  Create splatting
20181002134401 INF  Append parameters
```

<!---
![Import-Csv of the log file with a semicolon delimiter and custom headers, showing the Date column still as the raw 20181002134401 value](/images/2018/2018-10-13-PowerShellTip-DateTimeParsing/PowerShellTip-DateTimeParsing02.jpg){: .align-center loading="lazy" width="979" height="288"}--->

## Problem and Solution

However the first column `Date` is not interpreted as a DateTime type. For this you can leverage the Method `ParseExact` from the `[datetime]` class.

You'll need to pass the value and the format. The format strings available can be found in the [Microsoft Docs article on standard date and time format strings](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-date-and-time-format-strings).
* `yyyy`  : Year
* `MM`    : Month
* `dd`    : Day
* `HH`    : Hour (`HH` for 24 hours format and `hh` for 12 hours format)
* `mm`    : Minute
* `ss`    : Seconde

Here is an example:

```powershell
[datetime]::ParseExact("20181010134412",'yyyyMMddHHmmss',$null)
```

Output:

```text
October 10, 2018 1:44:12 PM
```

This method accept different values as input

```text
OverloadDefinitions
-------------------
static datetime ParseExact(string s, string format, System.IFormatProvider provider)
static datetime ParseExact(string s, string format, System.IFormatProvider provider, System.Globalization.DateTimeStyles style)
static datetime ParseExact(System.ReadOnlySpan[char] s, System.ReadOnlySpan[char] format, System.IFormatProvider provider, System.Globalization.DateTimeStyles style)
static datetime ParseExact(string s, string[] formats, System.IFormatProvider provider, System.Globalization.DateTimeStyles style)
static datetime ParseExact(System.ReadOnlySpan[char] s, string[] formats, System.IFormatProvider provider, System.Globalization.DateTimeStyles style)
```

## Result

Now I can just convert the date string into an actual DateTime object using `Select-Object`.
Using a hash table with Name and Expression keys. The value of the Expression key is a script blocks that gets the Date property of each log entry (line) and convert them using the `ParseExact` method we saw above.

```powershell
import-csv .\ScriptExample-20181002134401.log -Delimiter ';' -header 'Date','Type','Message' |
Select-Object -Property @{
    Name='Date';
    Expression={
        [datetime]::ParseExact($($_.date),'yyyyMMddHHmmss',$null)}
    },Type,Message
```

Output:

```text
Date                  Type Message
----                  ---- -------
2018-10-02 1:44:01 PM INF  +----------------------------------------------------------------------------------------+
2018-10-02 1:44:01 PM INF  Script fullname          : C:\FX\script_example.ps1
2018-10-02 1:44:01 PM INF  Current user             : DEMOCOMP\FX
2018-10-02 1:44:01 PM INF  Current computer         : DEMOCOMP
2018-10-02 1:44:01 PM INF  Operating System         : Microsoft Windows 10 Entreprise 2016 LTSB
2018-10-02 1:44:01 PM INF  OS Architecture          : 64 bits
2018-10-02 1:44:01 PM INF  +----------------------------------------------------------------------------------------+
2018-10-02 1:44:01 PM INF  Connect to database 'SQLSERVER01'
2018-10-02 1:44:01 PM INF  Create splatting
2018-10-02 1:44:01 PM INF  Append parameters
```

Screenshot in action:

![Import-Csv of the log file piped to Select-Object with a calculated Date property using ParseExact, showing real dates such as 2018-10-02 1:44:01 PM](/images/2018/2018-10-13-PowerShellTip-DateTimeParsing/PowerShellTip-DateTimeParsing03.jpg){: .align-center loading="lazy" width="979" height="326"}

## Update 2027/01

{% capture parseexactupdate %}
**Update 2027/01:** The samples above are unchanged. `[datetime]::ParseExact` throws when the string does not match the format. `[datetime]::TryParseExact` returns `$false` instead, so an invalid date can be skipped. The provider argument is the culture used to read the string: `$null` uses the current culture, and `[Globalization.CultureInfo]::InvariantCulture` keeps a fixed format that does not depend on the session culture. `yyyyMMddHHmmss` is a custom format string; the specifiers are listed in the [custom date and time format strings](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) documentation. See also [`DateTime.ParseExact`](https://learn.microsoft.com/en-us/dotnet/api/system.datetime.parseexact) and [`DateTime.TryParseExact`](https://learn.microsoft.com/en-us/dotnet/api/system.datetime.tryparseexact). The samples below were run on PowerShell 7.5.4.
{% endcapture %}
{{parseexactupdate}}{: .notice--info}

Use the invariant culture when the format is fixed:

```powershell
$culture = [Globalization.CultureInfo]::InvariantCulture
$parsed = [datetime]::ParseExact('20181010134412', 'yyyyMMddHHmmss', $culture)
$parsed.ToString('yyyy-MM-dd HH:mm:ss', $culture)
```

Output:

```text
2018-10-10 13:44:12
```

`ParseExact` also accepts an array of formats. The string must match one of them exactly:

```powershell
$culture = [Globalization.CultureInfo]::InvariantCulture
$styles = [Globalization.DateTimeStyles]::None
$formats = [string[]]@(
    'yyyyMMddHHmmss'
    'yyyy-MM-dd HH:mm:ss'
    'yyyy-MM-dd'
)

foreach ($value in '20181002134401', '2018-10-02 13:44:01', '2018-10-02') {
    $parsed = [datetime]::ParseExact($value, $formats, $culture, $styles)
    '{0} -> {1}' -f $value, $parsed.ToString('yyyy-MM-dd HH:mm:ss', $culture)
}
```

Output:

```text
20181002134401 -> 2018-10-02 13:44:01
2018-10-02 13:44:01 -> 2018-10-02 13:44:01
2018-10-02 -> 2018-10-02 00:00:00
```

Month names follow the culture you pass. `02 octobre 2018` parses with the French (`fr-FR`) culture:

```powershell
$culture = [Globalization.CultureInfo]::InvariantCulture
$fr = [Globalization.CultureInfo]::GetCultureInfo('fr-FR')
[datetime]::ParseExact('02 octobre 2018', 'dd MMMM yyyy', $fr).ToString('yyyy-MM-dd', $culture)
```

Output:

```text
2018-10-02
```

The same string does not match `dd MMMM yyyy` with the invariant culture:

```powershell
$culture = [Globalization.CultureInfo]::InvariantCulture
try {
    [datetime]::ParseExact('02 octobre 2018', 'dd MMMM yyyy', $culture)
}
catch {
    $_.Exception.InnerException.Message
}
```

Output:

```text
String '02 octobre 2018' was not recognized as a valid DateTime.
```

`TryParseExact` returns `$false` instead of throwing, which is useful when some log lines have an invalid date:

```powershell
$culture = [Globalization.CultureInfo]::InvariantCulture
$styles = [Globalization.DateTimeStyles]::None
$formats = [string[]]@(
    'yyyyMMddHHmmss'
    'yyyy-MM-dd HH:mm:ss'
    'yyyy-MM-dd'
)

foreach ($value in '20181002134401', '2018-10-02 13:44:01', 'not-a-date', '2018-10-02') {
    $parsed = [datetime]::MinValue
    if ([datetime]::TryParseExact($value, $formats, $culture, $styles, [ref]$parsed)) {
        'parsed {0} -> {1}' -f $value, $parsed.ToString('yyyy-MM-dd HH:mm:ss', $culture)
    }
    else {
        'skipped {0}' -f $value
    }
}
```

Output:

```text
parsed 20181002134401 -> 2018-10-02 13:44:01
parsed 2018-10-02 13:44:01 -> 2018-10-02 13:44:01
skipped not-a-date
parsed 2018-10-02 -> 2018-10-02 00:00:00
```