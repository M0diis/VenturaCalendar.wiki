**MonthEventDayEvent**  
Event is called when the new day (at 00:00) has some event scheduled on it.
Code (Java):

```java
@EventHandler
public void onEventDay(MonthEventDayEvent event)
{
    MonthEvent event = event.getMonthEvent();
}
```
 
**NewDayEvent**  
Event is called on every new day. (at 00:00)
Code (Java):
```java
@EventHandler
public void onNewDay(NewDayEvent event)
{
    TimeSystem timeSystem = event.getTimeSystem();
}
```

**CalendarClickEvent**  
Event is called when player clicks on an item in the GUI.

```java
@EventHandler
public void onCalendarClick(CalendarClickEvent event)
{
    Player player = event.getPlayer();
    ItemStack item = event.getItem();
    Calendar calendar = event.getCalendar(); // The GUI itself
}
```