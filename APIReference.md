API Reference
====
## DiaryDataUtility Class
### Properties
* [DefaultDate](#defaultdate)
### Methods
* [AddDiaryData(DateTime date, string text)](#adddiarydata-datetime)
* [AddDiaryData(int year, int month, int day, string text)](#adddiarydata)
* [GetSaveFile()](#getsavefile)
* SetNewDiaryList(List<DiaryData> newDiaryList)
* SetDefaultDate(DateTime date)
* SetDefaultDate(int year, int month,int day)
* ResetDefaultDate()
* ToJson(string fileName)
* FromJson(string fileName)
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
 The date to add the diary.
* *text*  
 The text to add in the date.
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
 The year of diary data to add.
* *month*  
 The month of diary data to add.
* *day*  
 The day of diary data to add.
* *text*  
 The text to add in the date.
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
#### <a name="setnewdiarylist">SetNewDiaryList(List<DiaryData> newDiaryList)</a>
Set a new diary list.  
When you want to set loaded diary data, use this method.
##### Parameters
* *newDiaryList*  
 A diary list to set.
##### Declaration
```csharp
public static void SetNewDiaryList(List<DiaryData> newDiaryList);
```
--