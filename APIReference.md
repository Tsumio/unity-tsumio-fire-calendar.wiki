API Reference
====
## DiaryDataUtility Class
### Properties
* [DefaultDate](#defaultdate)
### Methods
* [AddDiaryData(DateTime date, string text)](#adddiarydata-date)
* AddDiaryData(int year, int month, int day, string text)
* GetSaveFile()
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
#### AddDiaryData(DateTime date, string text)
Add a diary data to current diary list.
##### Parameters
* *date*  
 The date to add the diary.
* *text*  
 The text to add in the date.
##### Declaration
```csharp
public static void AddDiaryData(DateTime date, string text);
```