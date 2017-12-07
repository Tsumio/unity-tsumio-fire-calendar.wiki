How To Use
====
--
## Overview
### Outline
* [Calendar](#calendar)
* [Diary](#diary)
* [Data Search](#data-search)
* [Save Diary](#save-diary)
### Brief Summary
* *It is possible to display from January 1st to December 9999*  
 -> Specification of DateTime structure rather than my program, please see MSDN for details.
* *Display current year and month in the upper center of the screen*
* *When you enter a date in the search box, it jumps to that date*  
 -> Besides "1991/3" and others, supports inputs such as "平成3年".
* *It is possible to move to the previous month and the next month by button operation*
* *It is possible to write a diary*
* *When viewing a diary, it displays the day you are viewing + the diary of the next day*  
 -> But when choosing the end of the month, the diary of the next day will be empty.
* *It is possible to save diary data in JSON format*
* *When using the Utility class, you must display the calendar at least once before using the Utility class*  
 -> To get the initial data.
* *Default diary list can be registered from inspector of TsumioFireCalendar object*  
 -> This function is being executed by the CurrentCalendar script.  
### 特に重要なこと
* ・1年1月から9999年12月までの表示が可能
* ・Utilityクラスを使用する場合、Utilityクラスの使用以前に必ず一度はカレンダーを表示していなければならない
* ・TsumioFireCalendarオブジェクトのインスペクターから日記の初期値を登録可能（CurrentCalendarスクリプト）
--

--
## Calendar
### About
Main System.  
This calendar can show from January 1st to December 9999.  
And can have a diary data of each day.
### Feature
* *Simple appearance*
 -> User can recognized at a glance that this is a calendar.
* *Contains diary data*
 -> Each day can have a diary data.A preview of the contents of the diary is prepared under the calendar.
* *Ceheck mark*
 -> A check mark will be displayed on today or the selected day or on the day with the diary.User can easily recognize.
### Usage
To set up TsumioFireCalendar, you can use this calendar.  
The calendar is the foundation of this program, and all programs of this asset work from the calendar as a starting point.
If you want to use TsumioFireCalendar, you should set up this calendar.
### Inspector
TsumioFireCalendar object has CurrentCalendar script component.  
You should make the settings for this component appropriate.
![CalendarInspector](wiki/images/calendar-inspector.JPG "CalendarInspector")  
#### InspectorDate
* *CanUseInspectorData*  
 ->If it is true, you can use InspectorDate settings.If it is false, all settings of InspectorDate are ignored.
* *Year*
* *Month*
* *Day*  
 These are the initial day.  
 When open the calendar, the date set here will be displayed first.  
 But `SetDefaultDate()` setting has priority. 
#### CanUseOtherMonthDay
* *CanUseOtherMonthDay*
 If it is true, other month day area can show other month day(But not selectable).  
 If it is false, other month day area don't show anything.
### SampleImage
![CalendarSample](wiki/images/calendar-sample.JPG "CalendarSample")  
--

--
## Diary
### About
hoge
### Feature
hoge
### Usage
hoge
### Inspector
hoge
### SampleImage
--

--
## Data Search
### About
hoge
### Feature
hoge
### Usage
hoge
### Inspector
hoge
### SampleImage
--

--
## Save Diary
### About
hoge
### Feature
hoge
### Usage
hoge
### Inspector
hoge
### SampleImage
--