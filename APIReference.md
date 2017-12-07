API Reference
====
--
## DiaryDataUtility Class
### Properties
* [DefaultDate](#defaultdate)
### Methods
* [AddDiaryData(DateTime date, string text)](#adddiarydata-datetime)
* [AddDiaryData(int year, int month, int day, string text)](#adddiarydata)
* [GetSaveFile()](#getsavefile)
* [SetNewDiaryList(List&lt;DiaryData> newDiaryList)](#setnewdiarylist)
* [SetDefaultDate(DateTime date)](#setdefaultdate-datetime)
* [SetDefaultDate(int year, int month, int day)](#setdefaultdate)
* [ResetDefaultDate()](#resetdefaultdate)
* [ToJson(string fileName)](#tojson)
* [FromJson(string fileName)](#fromjson)
## DiaryDataUtility Class
### Properties
--
#### DefaultDate
Get the default date.
##### Declaration  
```csharp
public static DateTime? DefaultDate{ get; }
```

### Methods
--
#### <a name="adddiarydata-datetime">AddDiaryData(DateTime date, string text)</a>
Add a diary data to current diary list.  
If data is already exist in the date, overwrite text.
##### Parameters
* *date*  
 -> The date to add the diary.
* *text*  
 -> The text to add in the date.
##### Declaration
```csharp
public static void AddDiaryData(DateTime date, string text);
```
--

--
#### <a name="adddiarydata">AddDiaryData(DateTime date, string text)</a>
Add a diary data to current diary list.  
If data is already exist in the date, overwrite text.  
Do the same thing as the DateTime version.
##### Parameters
* *year*  
 -> The year of diary data to add.
* *month*  
 -> The month of diary data to add.
* *day*  
 -> The day of diary data to add.
* *text*  
 -> The text to add in the date.
##### Declaration
```csharp
public static void AddDiaryData(int year, int month, int day, string text);
```
--

--
#### <a name="getsavefile">GetSaveFile()</a>
Get the save data.  
Save this data for global data if you want.
##### Declaration
```csharp
public static List<DiaryData> GetSaveFile();
```
--

--
#### <a name="setnewdiarylist">SetNewDiaryList(List&lt;DiaryData> newDiaryList)</a>
Set a new diary list.  
When you want to set loaded diary data, use this method.
##### Parameters
* *newDiaryList*  
 -> A diary list to set.
##### Declaration
```csharp
public static void SetNewDiaryList(List<DiaryData> newDiaryList);
```
--

--
#### <a name="setdefaultdate-datetime">SetDefaultDate(DateTime date)</a>
When open the calendar, the date set here will be displayed first.
##### Parameters
* *date*  
 -> The date you want to set for default day.
##### Declaration
```csharp
public static void SetDefaultDate(DateTime date);
```
--

--
#### <a name="setdefaultdate">SetDefaultDate(int year, int month, int day)</a>
When open the calendar, the date set here will be displayed first.  
Do the same thing as the DateTime version.
##### Parameters
* *year*  
 -> The year you want to set for default day.
* *month*  
 -> The month you want to set for default day.
* *day*  
 -> The day you want to set for default day.
##### Declaration
```csharp
public static void SetDefaultDate(int year, int month, int day);
```
--

--
#### <a name="resetdefaultdate">ResetDefaultDate()</a>
Reset the default date setting.  
When you execute this method, and open calendar, the date set in the inspector or real time date is displayed first.
##### Declaration
```csharp
public static void ResetDefaultDate();
```
--

--
#### <a name="tojson">ToJson(string fileName)</a>
Create diary list of json data to "persistentDataPath/calendar/fileName.json".
##### Parameters
* *fileName*  
 -> Save name.
##### Declaration
```csharp
public static void ToJson(string fileName);
```
--

--
#### <a name="fromjson">FromJson(string fileName)</a>
Load diary list of json data from "persistentDataPath/calendar/fileName.json".  
If the file does not exist, it throws an error log.
##### Parameters
* *fileName*  
 -> Name to load
##### Declaration
```csharp
public static void FromJson(string fileName);
```
--