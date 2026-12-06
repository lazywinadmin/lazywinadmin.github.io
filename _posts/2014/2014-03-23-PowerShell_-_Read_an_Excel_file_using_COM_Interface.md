---
description: "Last week, I worked on a small PowerShell script to read a custom excel file sheet with a lot of information in different columns and rows."
layout: single
title: PowerShell - Read an Excel file using COM Interface
excerpt: 
permalink: /2014/03/powershell-read-excel-file-using-com.html
tags:
- csv
- powershell
published: true
comments: true
toc: true
toc_label: "Table of Content"
---

<a href="{{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_8-57-33_PM.png" imageanchor="1" style="clear: left; float: left; margin-bottom: 1em; margin-right: 1em;"><img alt="Screenshot from &quot;PowerShell - Read an Excel file using COM Interface&quot; (1)" loading="lazy" decoding="async" border="0" src="{{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_8-57-33_PM.png" width="131" height="145" /></a>Last week, I worked on a small PowerShell script to read a custom excel file sheet with a lot of information in different columns and rows. Unfortunately, you'll have to adapt the script to your needs. However I thought this might be helpful to understand how this work.

Here is the sample Excel file I worked with:

![SampleExcel]({{ site.url }}{{ site.baseurl }}/images/2014/20140323_PowerShell_-_Read_an_Excel_file_using_COM_Interface/VIDEOSERVER02__918066707__-691x852.png){: loading="lazy" width="691" height="852"}

## COM interface: Excel.Application

<b>Layers</b>
To access an Excel file data, you have to be aware of the hierarchy of each elements/layers.
The first element will be the <u>application class</u> (at the the top) that contains <u>one or more workbooks</u>, each workbooks contains<u> one or more worksheets</u>, inside each of the worksheet you can access <u>ranges</u>. Each element can access down to some of the other layers.

![Read_an_Excel_file_using_COM_Interface01]({{ site.url }}{{ site.baseurl }}/images/2014/20140323_PowerShell_-_Read_an_Excel_file_using_COM_Interface/Excel_layers__1122444821__-672x596.png){: loading="lazy" width="672" height="596"}

**Application layer**
This will open a new instance of excel on my computer as you can see below:

```powershell
$objExcel = New-Object -ComObject Excel.Application
```

MSDN reference: [Microsoft.Office.Interop.Excel.ApplicationClass](http://msdn.microsoft.com/en-us/library/microsoft.office.interop.excel.applicationclass(v=office.11).aspx)

![A new Excel Instance is created]({{ site.url }}{{ site.baseurl }}/images/2014/20140323_PowerShell_-_Read_an_Excel_file_using_COM_Interface/Microsoft.Office.Interop.Excel.ApplicationClass__1553930306__-852x394.png){: loading="lazy" width="852" height="394"}

A new Excel Instance is created.

**Workbook layer**
In the second step, we are opening the workbook inside the Excel Instance.

```powershell
$WorkBook = $objExcel.Workbooks.Open("C:\VIDEOSERVER01-BuildSpecs.xlsx")
```

![A new Excel Instance is created]({{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_8-06-40_PM.png){: loading="lazy" decoding="async" width="852" height="538"}

We can verify that the workbook is opened using the following line

```powershell
$objExcel.WorkBooks | Select-Object -Property name, path, author
```

Then see the properties and methods that can be used

```powershell
$objExcel.WorkBooks | Get-Member
```

![Get-Member]({{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_8-12-14_PM.png){: loading="lazy" decoding="async" width="852" height="458"}

In the following example, I hold the data inside the $WorkBook variable.

```powershell
$WorkBook = $objExcel.Workbooks.Open("C:\VIDEOSERVER01-BuildSpecs.xlsx")
```

I then look for any member (property, method, or event) that contains the word "sheet".

```powershell
$WorkBook | Get-Member -Name *sheet*
```

![Get-Member_Sheet]({{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_8-22-51_PM.png){: loading="lazy" decoding="async" width="852" height="570"}

My WorkBook contains 2 worksheets as you can see in the first image of the article, "BuildSpecs" and "Sheet2", PowerShell can retrieve this information using the "sheets" property.

```powershell
$WorkBook.sheets | Select-Object -Property Name
```

![Select Name]({{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_8-24-02_PM.png){: loading="lazy" decoding="async" width="837" height="203"}

**WorkSheet layer**
We select the sheet BuildSpecs and are now able to start working on the data

```powershell
$WorkSheet = $WorkBook.sheets.item("BuildSpecs")
```

![BuildSpecs]({{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_8-30-11_PM.png){: loading="lazy" decoding="async" width="852" height="298"}

## Loading and getting the Data

Loading the file in PowerShell can be done with just a few lines.

```powershell
# Specify the path to the Excel file and the WorkSheet Name
$FilePath = "C:\VIDEOSERVER01-BuildSpecs.xlsx"
$SheetName = "BuildSpecs"

# Create an Object Excel.Application using Com interface
$objExcel = New-Object -ComObject Excel.Application

# Disable the 'visible' property so the document won't open in excel
$objExcel.Visible = $false

# Open the Excel file and save it in $WorkBook
$WorkBook = $objExcel.Workbooks.Open($FilePath)

# Load the WorkSheet 'BuildSpecs'
$WorkSheet = $WorkBook.sheets.item($SheetName)
```

Let's get the ComputerName value which is `VIDEOSERVER01` is this example.
If you look at the sheet "<b>BuildSpecs</b>" below, you'll see the ComputerName information in the C3 cell. We can also refer to it using the coordinate-systems: Third column/third row.

![BuildSpecs]({{ site.url }}{{ site.baseurl }}/images/2014/20140323_PowerShell_-_Read_an_Excel_file_using_COM_Interface/VIDEOSERVER03__186302990__-691x852.png){: loading="lazy" width="691" height="852"}

Different methods are possible to retrieve the information from the sheet, I found the following ones:

```powershell
$worksheet.Range("C3").Text
$worksheet.Range("C3:C3").Text
$worksheet.Range("C3","C3").Text
$worksheet.cells.Item(3, 3).text
$worksheet.cells.Item(3, 3).value2
$worksheet.Columns.Item(3).Rows.Item(3).Text
$worksheet.Rows.Item(3).Columns.Item(3).Text
$worksheet.UsedRange.Range("c3").Text
```

Finally we can create a PowerShell object to output the information we want to extract from the Excel file.

```powershell
$Output = [pscustomobject][ordered]@{
    ComputerName = $WorkSheet.Range("C3").Text
    Project = $WorkSheet.Range("C4").Text
    Ticket = $WorkSheet.Range("C5").Text
    Role = $WorkSheet.Range("C8").Text
    RoleType = $WorkSheet.Range("C9").Text
    Environment = $WorkSheet.Range("C10").Text
    Manufacturer = $WorkSheet.Range("C12").Text
    SiteCode = $WorkSheet.Range("C15").Text
    isDMZ = $WorkSheet.Range("C16").Text
    OperatingSystem = $WorkSheet.Range("C18").Text
    ServicePack = $WorkSheet.Range("C19").Text
    OSKey = $WorkSheet.Range("C20").Text
    Owner = $WorkSheet.Range("C22").Text
    MaintenanceWindow = $WorkSheet.Range("C23").Text
    NbOfProcessor = $WorkSheet.Range("C26").Text
    NbOfCores = $WorkSheet.Range("C27").Text
    MemoryGB = $WorkSheet.Range("C29").Text
}
```

![BuildSpecs]({{ site.url }}/images/2014/PowerShell_-_Read_an_Excel_file_using_COM_Interface/2014-03-22_9-14-51_PM.png){: loading="lazy" decoding="async" width="852" height="458"}

## Script example

Here is an example with all the pieces together.

```powershell
#Specify the path of the excel file
$FilePath = "C:\LazyWinAdmin\VIDEOSERVER01-BuildSpecs.xlsx"

#Specify the Sheet name
$SheetName = "BuildSpecs"

# Create an Object Excel.Application using Com interface
$objExcel = New-Object -ComObject Excel.Application
# Disable the 'visible' property so the document won't open in excel
$objExcel.Visible = $false
# Open the Excel file and save it in $WorkBook
$WorkBook = $objExcel.Workbooks.Open($FilePath)
# Load the WorkSheet 'BuildSpecs'
$WorkSheet = $WorkBook.sheets.item($SheetName)

[pscustomobject][ordered]@{
    ComputerName = $WorkSheet.Range("C3").Text
    Project = $WorkSheet.Range("C4").Text
    Ticket = $WorkSheet.Range("C5").Text
    Role = $WorkSheet.Range("C8").Text
    RoleType = $WorkSheet.Range("C9").Text
    Environment = $WorkSheet.Range("C10").Text
    Manufacturer = $WorkSheet.Range("C12").Text
    SiteCode = $WorkSheet.Range("C15").Text
    isDMZ = $WorkSheet.Range("C16").Text
    OperatingSystem = $WorkSheet.Range("C18").Text
    ServicePack = $WorkSheet.Range("C19").Text
    OSKey = $WorkSheet.Range("C20").Text
    Owner = $WorkSheet.Range("C22").Text
    MaintenanceWindow = $WorkSheet.Range("C23").Text
    NbOfProcessor = $WorkSheet.Range("C26").Text
    NbOfCores = $WorkSheet.Range("C27").Text
    MemoryGB = $WorkSheet.Range("C29").Text
}
```

## Download

* <a href="https://github.com/lazywinadmin/PowerShell/tree/master/TOOL-Read-ExcelFile" target="_blank">GitHub</a>
* <a href="https://github.com/lazywinadmin/PowerShell/tree/master/TOOL-Read-ExcelFile" target="_blank">Technet Gallery</a>

## Other References

* <a href="https://web.archive.org/web/20160125135641/http://blogs.technet.com/b/heyscriptingguy/archive/2008/09/11/how-can-i-read-from-excel-without-using-excel.aspx" style="font-family: '';" target="_blank">Hey, Scripting Guy! How Can I Read from Excel Without Using Excel?</a>
* <a href="http://import-powershell.blogspot.ca/2012/03/excel-part-1.html" style="font-family: '';" target="_blank">Josh Miller - Excel part1</a>
* <a href="http://import-powershell.blogspot.ca/2012/04/excel-part-2-import-excel.html" target="_blank">Josh Miller - Excel part2</a>
* <a href="http://msdn.microsoft.com/en-us/library/bb149081.aspx" target="_blank">Excel Automation Model</a>