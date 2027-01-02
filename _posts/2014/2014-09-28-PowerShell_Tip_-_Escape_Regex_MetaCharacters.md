---
description: "PowerShell escape character: use the backtick to escape $ in strings, and [regex]::Escape() when -match, -replace, or Select-String need a literal pattern."
layout: single
title: PowerShell Tip - Escape Regex MetaCharacters
excerpt: 
permalink: /2014/09/powershell-tip-escape-regex.html
tags:
- powershell
- tips
- regex
published: true
comments: true
last_modified_at: 2027-01-02
---


<a href="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/powershell_logo__1414163941__-144x109.png" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="powershell logo" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/powershell_logo__1414163941__-144x109.png" width="144" height="109" /></a>
Last week I worked on a Scorch PowerShell script that is looking for duplicate Incident Requests inside SCSM by checking new incoming request and existing ticket already in the system.

One of the script step is to look for a match between two strings, something similar to the following:

```powershell
$String1 = "Title:[PowerShell Rocks!]"
$String2 = "Title:[PowerShell Rocks!]"

$String1 -match $String2
```

Straight forward you would think! And at first I was surprised to see the result `$FALSE` ... yep...to "ass-u-me"...

<table align="center" cellpadding="0" cellspacing="0" class="tr-caption-container" style="margin-left: auto; margin-right: auto; text-align: center;"><tbody><tr><td style="text-align: center;"><a href="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/string_match_string__1798984695__-692x170.png" imageanchor="1" style="margin-left: auto; margin-right: auto;"><img alt="string match string" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/string_match_string__1798984695__-692x170.png" width="692" height="170" /></a></td></tr><tr><td class="tr-caption" style="text-align: center;">What !?</td></tr></tbody></table>
After taking another golp of coffee... I realized that the match operator was interpreting the `:`,`[` and `]` as regex metacharacters.

## Using BackSlash character to ignore metacharacters

I could easily escape those characters by placing a backslash `\` character to ignore those

```powershell
$String1 = "Title:[PowerShell Rocks!]"
$String2 = "Title:\[PowerShell\ Rocks!]"

$String1 -match $String2
```

<a href="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/2014-09-29_21-40-22__1259397774__-692x170.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell Tip - Escape Regex MetaCharacters&quot; (1)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/2014-09-29_21-40-22__1259397774__-692x170.png" width="692" height="170" /></a>


## Using the [Regex]::Escape() method

Since my script might received very different type of text inputs with some other metacharacters, another technique is to use the method ESCAPE() that comes with the <a href="http://msdn.microsoft.com/en-us/library/system.text.regularexpressions.regex(v=vs.110).aspx" target="_blank">System.Text.RegularExpressions.Regex</a> class, we can use the [regex] accelerator type to call it.

```powershell
$String1 = "Title:[PowerShell Rocks!]"
$String2 = "Title:[PowerShell Rocks!]"

# Using the full classname
$String1 -match [System.Text.RegularExpressions.Regex]::Escape($String2)

# Using the Accelerator type
$String1 -match [Regex]::Escape($String2)
```

<a href="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/string_match_Regex_Escape_string3__1669152075__-692x234.png" imageanchor="1" style="margin-left: 1em; margin-right: 1em;"><img alt="string match Regex Escape string3" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/20140928_PowerShell_Tip_-_Escape_Regex_MetaCharacters/string_match_Regex_Escape_string3__1669152075__-692x234.png" width="692" height="234" /></a>

If you look on <a href="http://msdn.microsoft.com/en-us/library/system.text.regularexpressions.regex.escape(v=vs.110).aspx" target="_blank">MSDN documentation</a>, you find the following details:

> <b><u>Regex.Escape Method </u></b>
Escapes a minimal set of characters (\, *, +, ?, |, {, [, (,), ^, $,., #, and white space) by replacing them with their escape codes. This instructs the regular expression engine to interpret these characters literally rather than as metacharacters.

{% capture escapeupdate %}
**Update 2027/01:** Added the section below on PowerShell's backtick escape character versus `[regex]::Escape()`. The original examples above are unchanged.
{% endcapture %}
{{escapeupdate}}{: .notice--info}

## Backtick vs [regex]::Escape()

The backtick (`` ` ``) is PowerShell's escape character. In a double-quoted string it starts special sequences such as `` `n `` (newline) and `` `t `` (tab), and `` `$ `` stops `$` from expanding a variable. Escape sequences are interpreted only in double-quoted strings. To include a literal `$`, prefix it with a backtick in double quotes, or use single quotes.

```powershell
$i = 5
"The value of `$i is $i."
'The value of $i is $i.'
"`$HOME"
'$HOME'
"Line1`nLine2"
```

Output from PowerShell 7.7.1:

```powershell
The value of $i is 5.
The value of $i is $i.
$HOME
$HOME
Line1
Line2
```

`[regex]::Escape()` is for regex patterns, not ordinary strings. Use it with `-match`, `-replace`, `-split`, and `Select-String` when text must match literally. It prefixes regex metacharacters with a backslash. It does not stop PowerShell from expanding `$` in a double-quoted string.

A backtick can put a literal `$` into a string, but that same `$` is still the regex end anchor if the string is used as a `-match` pattern. For a literal `$` in regex, use `\$` or `[regex]::Escape()`. Prefer single quotes for patterns that contain `$`.

```powershell
[regex]::Escape('Price: $5')
'Price: $5' -match "Price: `$5"
'Price: $5' -match [regex]::Escape('Price: $5')
'Price: $5' -replace [regex]::Escape('$5'), 'USD 5'
'a.b.c' -split [regex]::Escape('.')
$pattern = [regex]::Escape('$5')
(Select-String -InputObject 'Price: $5' -Pattern $pattern).Matches.Value
```

Output from PowerShell 7.7.1:

```powershell
Price:\ \$5
False
True
Price: USD 5
a
b
c
$5
```

Common cases:

- Literal `$` in a double-quoted string: `` "`$HOME" `` returns `$HOME`
- Literal `$` with no expansion: `'$HOME'` returns `$HOME`
- Newline or tab in a double-quoted string: `` "`n" `` or `` "`t" ``
- Literal metacharacters in `-match`, `-replace`, `-split`, or `Select-String`: `[regex]::Escape($text)`
- End-of-string anchor in a regex: leave `$` unescaped, and use single quotes so PowerShell does not treat `$` as a variable
