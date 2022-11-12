If you have successfully installed and configured the plugin, you will find some useful information on how you can use this plugin.

### Permissions
- venturacalendar.command.venturacalendar - Permission to the base command (`/venturacalendar`, `/vc`)
- venturacalendar.command.reload - Permission to the reload the config. (`/vc reload`)
- venturacalendar.command.calendar - Permission to the calendar command. (`/calendar`)
- venturacalendar.command.changetime - Permission to the add/subtract time, set starting year.

### Commands

Argument aliases are separated by `/`.  
<> - required, [] - optional.

#### /calendar  
Needs `venturacalendar.calendar` permission.

The command has no additional arguments.

#### /venturacalendar, /vc
Needs `venturacalendar.command.venturacalendar` permission.

`/vc reload` - reloads the configuration files.

---

`/vc fastforward/ff/rewind/rew <time>` - fast-forwards or rewinds the time in a gradual way, instead of setting it instantly.  
\<time\> - ex. `1d1h1m1s`. 1 day in Minecraft is 24000 ticks.

_Cannot be used when real-time is enabled._

---

`/vc set date <YYYY/MM/DD>` - tries to set the current world time by the specified date.

This will reset the current world time to match the date specified.

_Cannot be used when real-time is enabled._

---

`/vc set worldticks/fulltime <ticks>` - tries to set the current world time by the specified date.

This will set the current world time to match ticks specified.

_Cannot be used when real-time is enabled._

---

`/vc set startyear/startingyear <year>` - sets the starting year, defined in [TimeConfig.yml](https://github.com/M0diis/VenturaCalendar/blob/main/src/main/resources/TimeConfig.yml)  

_Cannot be used when real-time is enabled._

---

`/vc set offset seconds/minutes/hours/days/weeks/months/years <value>` - sets the real-time offset by the specified criteria, defined in [TimeConfig.yml](https://github.com/M0diis/VenturaCalendar/blob/main/src/main/resources/TimeConfig.yml)  

_Can only be used when real-time is enabled._

---

`/vc add/subtract seconds/minutes/hours/days/weeks <time>` - adds or subtracts the time by the specified criteria.  
\<time\> - 1 day in Minecraft is 24000 ticks, 1 second is 20 ticks.

_Cannot be used when real-time is enabled._
