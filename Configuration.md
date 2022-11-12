Configuration is straight forward. 
Everything you need to know is already commented out and explained.

### Permissions
- venturacalendar.command.venturacalendar - Permission to the base command
- venturacalendar.command.reload - Permission to the reload the config
- venturacalendar.command.calendar - Permission to the calendar command
- venturacalendar.command.changetime - Permission to the add/subtract time, set starting year

### Placeholders

**Built-in Placeholders**
- %tick%             - displays the current tick.
- %second%           - displays the current second.
- %minute%           - displays the current minute.
- %hour%             - displays the current hour.
- %day%              - displays the day of the item.
- %week%             - displays the week of the item.
- %month%            - displays the current month.
- %year%             - displays the current year.
- %era%              - displays the current era.
- %dayName%          - displays the name of the day.
- %monthName%        - displays the current month name.
- %eraName%          - displays the current era name.
- %eventName%        - displays the name of the current event.
- %eventDescription% - displays the description of the current event.

**PlaceholderAPI Placeholders**
* %venturacalendar_month_\<month-name\>_season% - displays the season of specified month.
* %venturacalendar_month_\<month-name\>_days% - displays the amount of days of the specified month.
* %venturacalendar_event_\<event-config-name\>_start% - displays the starting day of the specified event.
* %venturacalendar_event_\<event-config-name\>_end% - displays the end day of the specified event.
* %venturacalendar_event_\<event-config-name\>_description% - displays the description of the specified event.
* %venturacalendar_newday_message% - displays the new day message.
* %venturacalendar_actionbar_message% - displays the actionbar message.
* %venturacalendar_date_event_name% - displays the name of the event on the current day.
* %venturacalendar_date_event_description% - displays the description of the event on the current day.
* %venturacalendar_date_tick% - displays the current tick.
* %venturacalendar_date_second% - displays the current second.
* %venturacalendar_date_minute% - displays the current minute.
* %venturacalendar_date_hour% - displays the current hour.
* %venturacalendar_date_day% - displays the current day of the month.
* %venturacalendar_date_day_name% - displays the name of the current day.
* %venturacalendar_date_dayofweek% - displays the day number of the week.
* %venturacalendar_date_week% - displays the number of the week.
* %venturacalendar_date_month% - displays current month number.
* %venturacalendar_date_month_name% - displays current month name.
* %venturacalendar_date_season_name% - displays current season name.
* %venturacalendar_date_year% - displays current year.
* %venturacalendar_date_era% - displays current era.
* %venturacalendar_date_era_name% - displays current era name.

IDs for block color/type ids you can find here:  
http://minecraft.gamepedia.com/Data_values

Formatting codes can be used with &\<code\>.
You can find a list with all formatting codes here:  
http://minecraft.gamepedia.com/Formatting_codes

In the commands section you can use the following actions:  
- [MESSAGE] or [TEXT] -> this will send a direct message to the player.
- [PLAYER] -> a command will be sent by the player.
- [CONSOLE] or none -> a command will be sent by the console.
- [TITLE] -> will show a title to a player. A more detailed usage below.
- [SOUND] -> this will play a sound to the player.

To display a title, you have a few different options:  
([TITLE] \<title\>, \<subtitle\>, \<fade-in\>, \<stay\>, \<fade-out\>)
1. '[TITLE] This is a title, This is a subtitle, 20, 60, 20'
2. '[TITLE] This is a title with times, 20, 60, 20'
3. '[TITLE] This is title, only with a subtitle'
4. '[TITLE] This is only a title'

If times are not defined - the default ones will be used. (20, 60, 20)

> Use UTF-8 encoding. Use Notepad++ or Visual Studio Code are strongly recommended.

### [BaseConfig.yml](https://github.com/M0diis/VenturaCalendar/blob/master/src/main/resources/BaseConfig.yml)

This is the main configuration file. You can control all settings within this file, and it will automatically be updated when you install a newer version of this plugin.

The files will be located in the `/server_directory/plugins/VenturaCalendar/` directory.

```yaml
## VenturaCalendar
## by M0dii
rewards:
  enabled: true
  commands:
    - '[CONSOLE] give %player% diamond 1'
  #  - '[PLAYER] this will be executed by player'
  redeemable-months:
    enabled: true
    January: '1-7'
action-bar:
  enabled: true
  text: '&a%dayName% &2| &a%hour%&2:&a%minute%&2:&a%second%'
new-day:
  messages:
    - '&aGood morning everyone.'
  title:
    enabled: true
    text: 'A new day arises'
    subtitle: '%year%-%month%-%day%'
    fade-in: 20
    stay: 60
    fade-out: 20
  # Remove [] if you want to define commands below.
  commands: []
  #  - '[PLAYER] this will be executed by player'
  #  - '[CONSOLE] this will be executed by console'
  #  - '[MESSAGE] this will send a message to the player'
messages:
  prefix: "&a&lVenturaCalendar &2» &a"
  redeemed: "&cYou have already redeemed your daily reward."
  unknown-command: '&4Unknown command! Try /calendar.'
  player-only: 'Calendar cannot be opened in the console.'
  no-permission: '&4You do not have permission to do that!'
  config-reloaded: '&aConfig reloaded.'
  real-time-set: '&aCannot edit time in real time mode.'

translations:
  # These are translations for the real-time calendar.
  real-time:
    # Day names must be exactly from Monday to Sunday and
    # in the same order.
    # Same goes for month names. Names must be from January to December in the exact order.
    day-names:
      - 'Monday'
      - 'Tuesday'
      - 'Wednesday'
      - 'Thursday'
      - 'Friday'
      - 'Saturday'
      - 'Sunday'
    month-names:
      - 'January'
      - 'February'
      - 'March'
      - 'April'
      - 'May'
      - 'June'
      - 'July'
      - 'August'
      - 'September'
      - 'October'
      - 'November'
      - 'December'
    # These are the names for seasons.
    # From January to March is Winter, from April to June is Spring,
    # from July to September is Summer and from October to December is Autumn.
    season-names:
      - 'Spring'
      - 'Summer'
      - 'Autumn'
      - 'Winter'

debug: false
update-check: true
```

### [CalendarConfig.yml](https://github.com/M0diis/VenturaCalendar/blob/master/src/main/resources/CalendarConfig.yml)

This config is used to configure the appearance of the GUI.

```yaml
## VenturaCalendar
## by M0dii
#  
#  A list of all available block materials can be found here:
#  https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
#  
#  Information:
#    'size' will be the minimum size of the inventory.
#    'toggle' if you set this to false the item will not be displayed.
#    'amount' The amount can also be a placeholder.
#    'lore' if you remove this parameter there will be no lore displayed.
#
#   You can also add it again. (Don't leave it there with no value it will cause errors)
title: '%dayName%, %day%. %monthName% - %year%'
size: 9
items:
  # Item display for current day.
  today:
    toggle: true
    name: '&2%day% %eventName%'
    material: LIME_STAINED_GLASS_PANE
    amount: '%day%'
    # Example lore:
    # lore:
    #   - '&7Today is %dayName%.'
    #   - '&7It is the %week% week of the %monthName%.'
    lore:
      - '&r%dayName%'
  passed:
    toggle: true
    name: '&2%day% %eventName%'
    material: WHITE_STAINED_GLASS_PANE
    amount: '%day%'
    lore:
      - '&r%dayName%'
  future:
    toggle: true
    name: '&2%day% %eventName%'
    material: WHITE_STAINED_GLASS_PANE
    amount: '%day%'
    lore:
      - '&r%dayName%'
  week:
    toggle: true
    name: '&3Week %week%'
    material: BLACK_STAINED_GLASS_PANE
    amount: '%week%'
```

### [TimeConfig.yml](https://github.com/M0diis/VenturaCalendar/blob/master/src/main/resources/TimeConfig.yml)

This config is used to configure the timesystems, time, such as seconds, hours, days, weeks, etc.

Here you can set up different time-systems.  
The time-system time will be used by specified world name.  
If set to "current" it will use the current world the player is in.  
If you don't want players with '/time set 0' command to accidentally reset the time - create a new world and set its name there.

If you enable real-time calendar, non-real-time options, such as `ticks-per-second`, `ticks-per-minute` will be ignored.

```yaml
## VenturaCalendar
## by M0dii
#
# Here you can set up your time-system.
main-time-system:
  real-time:
    enabled: false
    offsets:
      second: 0
      minute: 0
      hour: 0
      day: 0
      week: 0
      month: 0
      year: 0
    # If set to true, first day in calendar will show up as "Sunday".
    first-day-sunday: false
    # If sync is enabled, in-game time will be synced with real-time.
    # This means if it's noon, it will be noon in-game.
    # This will also set DO_DAYLIGHT_CYCLE gamerule to false in all worlds.
    # It regulates the world time ticks (which you can find with '/time query daytime')
    # with equation 'ticks = (24000 - currentHour * 1000 + currentMinutes * 1000 / 60)'.
    sync: true
  ticks-per-second: 20
  seconds-per-minute: 5
  minutes-per-hour: 10
  hours-per-day: 24
  days-per-week: 7
  months-per-year: 12
  # You can set the time offsets here.
  # For example:
  # If the world is new (world time = 0), you can off-set the month by 1
  # and the calendar will start from the second month as if one month has passed.
  month-offset: 0
  week-offset: 0
  day-offset: 0
  # If the world is not set to real-time, it will use this starting year.
  # When the world is new, or you use /minecraft:time set 0,
  # it will use this value as starting year.
  starting-year: 0
  days:
    - 'Monday'
    - 'Tuesday'
    - 'Wednesday'
    - 'Thursday'
    - 'Friday'
    - 'Saturday'
    - 'Sunday'
  months:
  # The values are split by ', '
  # - 'Month Name, Days, Season Name'
    - 'January, 31, Winter'
    - 'February, 28, Winter'
    - 'March, 31, Winter'
    - 'April, 30, Spring'
    - 'May, 31, Spring'
    - 'June, 30, Spring'
    - 'July, 31, Summer'
    - 'August, 31, Summer'
    - 'September, 30, Summer'
    - 'October, 31, Autumn'
    - 'November, 30, Autumn'
    - 'December, 31, Autumn'
    - 'January, 30, Winter'
  eras:
  # The values are split by ', '
  # - 'Era Name, Start Year, End Year'
    - 'Bronze Age, -3000, -1050'
    - 'Iron Age, -1049, -500'
```

### [Events.yml](https://github.com/M0diis/VenturaCalendar/blob/master/src/main/resources/Events.yml)

This config is used to configure the events.
To add another event, just add another section under `events` with your desired event.

```yaml
events:
  new-year:
    # This will appear in the name of the display item.
    name: '&a| &2New Year''s day'
    month: 'January'
    day: 1
    # This will appear in the lore of the event day.
    description:
      - "&6Happy new year!"
    # Will override current days display
    display-material:
      current: GREEN_STAINED_GLASS_PANE
      passed: RED_STAINED_GLASS_PANE
      future: YELLOW_STAINED_GLASS_PANE
    # Leave empty if you don't want to execute any commands:
    # commands: []
    commands:
      - '[PLAYER] this will be executed by player'
      - '[CONSOLE] this will be executed by console'
  my-event:
    name: '&a| &2Weekend'
    month: 'Any'
    # Or you can define multiple months:
    # months:
    # - 'January'
    # - 'February'
    # Event will be displayed on these specific days, on January
    day-names:
      - 'Friday'
      - 'Saturday'
      - 'Sunday'
    description:
      - "&6Weekend is here!"
    display-material: LIGHT_BLUE_STAINED_GLASS_PANE
    commands: []
```