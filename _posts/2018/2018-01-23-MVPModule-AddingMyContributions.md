---
layout: single
title: "MVP Module - Adding multiple contributions"
excerpt: "Uploading your contributions in batch to the Microsoft MVP portal using the MVP PowerShell module."
permalink:
tags:
- modules
- powershell
- mvp
published: true
comments: true
author_profile: false
header:
  teaserlogo:
  teaser: ''
  image: images/headers/MVP01_1920x500.webp
  caption: ''
gallery:
  - image_path: ''
    url: ''
    title: ''
toc: true
toc_label: "Table of content"
---

In the following post I'll describe how to add multiple contributions on the Microsoft MVP portal using the MVP PowerShell module.

You might be interested to take a look at [my previous MVP PowerShell module post]({{ site.baseurl }}{% link _posts/2018/2018-01-22-MVPModule-BackupMyEntries.md %}) where I demoed how to backup all your entries into one or multiple files.

## Requirements

In order to use the MVP PowerShell module, you'll need to install it from the gallery and configure your connection to the Microsoft MVP Api webservice.

All this information is available on this post: [MVP PowerShell module post]({{ site.baseurl }}{% link _posts/2017/2017-05-04-MVP_Module.md %})

## Creating one contribution entry

To create an entry you can use the `New-MVPContribution` function. This function comes with the following parameters:

```text
[[-StartDate] <string>]
[[-Title] <string>]
[[-Description] <string>]
[[-ReferenceUrl] <string>]
[[-AnnualQuantity] <string>]
[[-SecondAnnualQuantity] <string>]
[[-AnnualReach] <string>]
[[-Visibility] <string>]
-ContributionTechnology <string>
-ContributionType <string>
```

For example we can do the following:

```powershell
New-MVPContribution -StartDate '2017/09/15' `
-ContributionTechnology PowerShell `
-ContributionType 'Conference (organizer)' `
-Title 'PowerShell Saturday (Paris/September2017)' `
-Description "Full day of PowerShell :)" `
-ReferenceUrl 'https://meetup.com/FrenchPSUG/events/239169341/'
```

__Output__

```text
ContributionId         : 810803
ContributionTypeName   : Conference (organizer)
ContributionType       : @{Id=ef6464de-179a-e411-bbc8-6c3be5a82b68; 
                         Name=Conference (organizer); EnglishName=Conference 
                         (organizer)}
ContributionTechnology : @{Id=7cc301bb-189a-e411-93f2-9cb65495d3c4; 
                         Name=PowerShell; AwardName=; AwardCategory=}
StartDate              : 2017-09-15T00:00:00
Title                  : PowerShell Saturday (Paris/September2017)
ReferenceUrl           : https://meetup.com/FrenchPSUG/events/239169341/
Visibility             : @{Id=100000000; Description=Microsoft and 
                         Contributor; LocalizeKey=}
AnnualQuantity         : 1
SecondAnnualQuantity   : 0
AnnualReach            : 0
Description            : Full day of PowerShell :)
```

This will create the following entry in the Microsoft MVP portal.

![Microsoft MVP portal Edit community activities form filled in with a conference (organizer) entry](/images/2018/2018-01-23-MVPModule-AddingMyContributions/MVP-AddContributions01.jpg){: .align-center loading="lazy" decoding="async" width="706" height="782"}

Now let's look at the important parameters.

### ContributionType and ContributionTechnology Parameters

The function `New-MVPContribution` contains two dynamic parameters for the parameters  `-ContributionType` and `-ContributionTechnology`.

This means that the possible values will show as you type them.

__`ContributionTechnology` parameter in action:__

![New-MVPContribution -ContributionTechnology with an autocomplete list of values such as ARM & DevOps on Azure, ASP.NET/IIS and Azure App Service](/images/2018/2018-01-23-MVPModule-AddingMyContributions/MVP-AddContributions02.jpg){: .align-center loading="lazy" decoding="async" width="748" height="365"}

__`ContributionType` parameter in action:__

![New-MVPContribution -ContributionType with an autocomplete list of values such as Article, Blog Site Posts and Book (Author)](/images/2018/2018-01-23-MVPModule-AddingMyContributions/MVP-AddContributions03.jpg){: .align-center loading="lazy" decoding="async" width="623" height="362"}

### Visibility parameter

When creating an entry you can choose who can see it. By default the value is set to `Microsoft`. Here are all the possible values:

* `EveryOne`, (Everyone can see)
* `Microsoft`, (Only Microsoft can see)
* `MVP Community`, (Microsoft and MVP Community can see)
* `Microsoft Only` (Seems to be similar to `Microsoft`)

## Creating multiple contribution entries

To make the creation of your multiple entries simple, we can use Excel to build our list of contributions. Make sure you have valid ContributionType, ContributionTechnology and Visibility values, and you should be good to go.

Note that your file need to be in CSV format so PowerShell can work with it.

Example of CSV file in Excel:

![sample.csv open in Excel with one contribution per row: start date, title, description, reference URL, quantities, visibility, type and technology](/images/2018/2018-01-23-MVPModule-AddingMyContributions/MVP-AddContributions04.jpg){: .align-center loading="lazy" decoding="async" width="1117" height="421"}

Here is the sample that I'm using (You can copy and paste it into notepad and save it as a CSV file. You should then be able to open and edit it in Excel).

```text
startdate,title,description,referenceurl,AnnualQuantity,SecondAnnualQuantity,AnnualReach,Visibility,ContributionType,ContributionTechnology
2017-12-01,Test1,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-02,Test2,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-03,Test3,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-04,Test4,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-05,Test5,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-06,Test6,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-07,Test7,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-08,Test8,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-09,Test9,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
2017-12-10,Test10,Some content,https://github.com/lazywinadmin/MVP,1,0,0,EveryOne,Blog Site Posts,PowerShell
```

We can validate the file load property by using `Import-CSV`

```powershell
Import-CSV .\Sample.csv
```

![Import-Csv of sample.csv in PowerShell, listing the contributions Test1, Test2 and Test3 as objects](/images/2018/2018-01-23-MVPModule-AddingMyContributions/MVP-AddContributions05.jpg){: .align-center loading="lazy" decoding="async" width="637" height="729"}

### Creating the entries

Finally we can import all our entries by piping the entries to `New-MVPContribution`

```powershell
# Importing multiple contributions at once
import-csv .\Examples\MultipleEntries.csv | New-MVPContribution
```

This should give you the following output:

![Import-Csv of sample.csv piped to New-MVPContribution in PowerShell, showing the created contributions with their ContributionId](/images/2018/2018-01-23-MVPModule-AddingMyContributions/MVP-AddContributions06.jpg){: .align-center loading="lazy" decoding="async" width="795" height="815"}

Here is the result on the Microsoft MVP website:

![Microsoft MVP portal Edit community activities list showing the new Blog Site Posts entries for PowerShell, Test2 to Test10](/images/2018/2018-01-23-MVPModule-AddingMyContributions/MVP-AddContributions07.jpg){: .align-center loading="lazy" decoding="async" width="696" height="630"}

## Related posts

- [MVP PowerShell module]({% post_url 2017/2017-05-04-MVP_Module %})
- [MVP Module - Backing up all your contributions]({% post_url 2018/2018-01-22-MVPModule-BackupMyEntries %})
- [Using the MVP PowerShell module (video)]({% post_url 2019/2019-03-26-using_the_mvp_powershell_module %})
- [Retrieving Youtube video information from Google APIs using PowerShell]({% post_url 2019/2019-04-10-retrieving_youtube_videos_information_with_powershell %})
