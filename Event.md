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

    /// If an event is All-Day, then it will be shown at the top of calendarView
    public var isAllDay: Bool
}
```

 
## All-Day Event

If an event is All-Day, then it will be shown at the top of calendarView

New feature:
|name|type|explaination|
|:---|:---|:---|
|isAllDay| Bool|Whether an all-day event

## Customize All-Day Event
As mentioned above, we can customize our own events by inheriting from `JZAllDayEvent` in a new module, because `JZAllDayEvent` is defined as an open function

For example, here we add location and title fields here

``` swift
class AllDayEvent: JZAllDayEvent {

    var location: String
    var title: String

    init(id: String, title: String, startDate: Date, endDate: Date, location: String, isAllDay: Bool) {
        self.location = location
        self.title = title

        // If you want to have your custom uid, you can set the parent class's id with your uid or UUID().uuidString (In this case, we just use the base class id)
        super.init(id: id, startDate: startDate, endDate: endDate, isAllDay: isAllDay)
    }

    override func copy(with zone: NSZone?) -> Any {
        return AllDayEvent(id: id, title: title, startDate: startDate, endDate: endDate, location: location, isAllDay: isAllDay)
    }
}
```

In order to active all-day feature, there are only two things you need to do.

1. Inherit our Event class from `JZAllDayEvent` to ensure the `isAllDay` variable is added.
2. In your customized `CalendarViewWeekView`, override the `viewForSupplementaryElementOfKind` and use `updateView` in `AllDayHeader `to update your all-day view with your own views.

To add events into calendar view

In `JZCalendarWeekView`, the data model is using [Date: [Event]] dictionary because for each day (a section in collectionView), there might be some events.

A static function called `getIntraEventsByDate` provided in `JZWeekViewHelper` allows you to transform your events list into [Date: [Event]] dictionary.
```swift
open class func getIntraEventsByDate<T: JZBaseEvent>(originalEvents: [T]) -> [Date: [T]]
```