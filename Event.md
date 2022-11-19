## Base Event
|name|type|explaination|
|:---|:---|:---|
|id|String|customizable unique Id|
|startDate|Date|Start time and date|
|endDate| Date|Start time and date|
|intraStartDate|Date|The start time of the first date, if an event crosses two days|
|intraEndDate|Date|The end time of the first day, if an event crosses two days|

 If a event crosses two days, it should be devided into two events but with different intraStartDate and intraEndDate
 
eg. startDate = 2018.03.29 14:00 endDate = 2018.03.30 03:00, then two events should be generated: 1. 0329 14:00 - 23:59(IntraEnd) 2. 0330 00:00(IntraStart) - 03:00



1. `open` keyword: open can only be used on classes and overridable class members.
  - An open class is accessible and subclassable outside of the defining module. An open class member is accessible and overridable outside of the defining module.
  - A public class is accessible but not subclassable outside of the defining module. A public class member is accessible but not overridable outside of the defining module.
```swift
// Module JZBaseEvent

open class JZBaseEvent: NSObject, NSCopying
```
in this case, our JZBaseEvent class can be accessed and be added to some new features even in a new module (commonly, a new file)

For example, we add an allDay variable in its subclass in a new module
```swift
// Module JZAllDayEvent
open class JZAllDayEvent: JZBaseEvent {

    /// If a event is All-Day, then it will be shown at top of calendarView
    public var isAllDay: Bool
}
```

 
## All-Day Event

If a event is All-Day, then it will be shown at top of calendarView

New feature:
|name|type|explaination|
|:---|:---|:---|
|isAllDay| Bool|Whether an all day event