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
### Important
* *It is possible to display from January 1st to December 9999*
* *When using the Utility class, you must display the calendar at least once before using the Utility class*  
* *Default diary list can be registered from inspector of TsumioFireCalendar object*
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
![CalendarInspector](images/calendar-inspector.jpg "CalendarInspector")  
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
![CalendarSample](images/calendar-sample.jpg "CalendarSample")  
--

--
## Diary
### About
Each day can contain a diary.  
Player can see these diary freely in the diary mode.  
These diary can set by inspector or by script.
### Feature
* *ShowTwoDays*  
 -> Player can see the diary for two day, in other words, player can see the selected day and the next day diary on the same time.But when choosing the end of the month, the diary of the next day will be empty.
* *RuledLine*  
 -> You can set the display/non-display of ruled lines in the diary.
* *WriteInhibit*  
 -> Player can not write a diary.Only developer can write a diary freely.So, This program is for game developers, not for those who simply want to write a diary!
### Usage
1. Select a day that contains a diary.
2. Click(or touch) "Open Diary" button.
3. You can see the diary.
4. Click(or touch) "Close Diary" button when you want to end diary mode.
### Inspector
DiaryMode object has DiaryPage1 and DiaryPage2.  
Each object has a DiaryAnimation component.  
You should make the settings for this component appropriate.
![DiaryAnimation](images/diary-animation.jpg "DiaryAnimation")
#### SmoothTime
* *SmoothTime*
 -> Animation speed.1 is about 1 second.
#### ShouldMoveRight
* *ShouldMoveRight*
 -> Whether to move also to the right side.It is recommended not to change this setting.
### SampleImage
![DiaryOpen](images/diary-open.jpg "DiaryOpen")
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