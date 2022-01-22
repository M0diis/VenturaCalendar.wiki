#### [MonthEventDayEvent](https://github.com/M0diis/VenturaCalendar/blob/main/src/main/java/me/M0dii/venturacalendar/base/events/MonthEventDayEvent.java)
Event is called when the new day (at 00:00) has some event scheduled on it.
```java
@EventHandler
public void onEventDay(MonthEventDayEvent event)
{
    MonthEvent event = event.getMonthEvent();
}
```
 
#### [NewDayEvent](https://github.com/M0diis/VenturaCalendar/blob/main/src/main/java/me/M0dii/venturacalendar/base/events/NewDayEvent.java)
Event is called on every new day at 00:00. (0 day ticks)
```java
@EventHandler
public void onNewDay(NewDayEvent event)
{
    TimeSystem timeSystem = event.getTimeSystem();
}
```

#### [CalendarClickEvent](https://github.com/M0diis/VenturaCalendar/blob/main/src/main/java/me/M0dii/venturacalendar/base/events/CalendarClickEvent.java)
Event is called when player clicks on an item in the GUI.

```java
@EventHandler
public void onCalendarClick(CalendarClickEvent event)
{
    Player player = event.getPlayer();
    ItemStack item = event.getItem();
    Inventory inventory = event.getInventory();
    Calendar calendar = event.getCalendar();
}
```
#### [CalendarCloseEvent](https://github.com/M0diis/VenturaCalendar/blob/main/src/main/java/me/M0dii/venturacalendar/base/events/CalendarCloseEvent.java)
Event is called when player closes the calendar.

```java
@EventHandler
public void onCalendarClose(CalendarCloseEvent event)
{
    Player player = event.getPlayer();
    Inventory inventory = event.getInventory();
    Calendar calendar = event.getCalendar();
}
```

#### [CalendarOpenEvent](https://github.com/M0diis/VenturaCalendar/blob/main/src/main/java/me/M0dii/venturacalendar/base/events/CalendarOpenEvent.java)
Event is called when player opens the calendar.

```java
@EventHandler
public void onCalendarOpen(CalendarOpenEvent event)
{
    Player player = event.getPlayer();
    Inventory inventory = event.getInventory();
    Calendar calendar = event.getCalendar();
}
```