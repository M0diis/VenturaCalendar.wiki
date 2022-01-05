Configuration is straight forward. 
Everything you need to know is already commented out and explained.

> Use UTF-8 encoding. Use Notepad++ or Visual Studio Code are strongly recommended.

### [BaseConfig.yml](https://github.com/M0diis/VenturaCalendar/blob/master/src/main/resources/BaseConfig.yml)

This is the main configuration file. You can control all settings within this file, and it will automatically be updated when you install a newer version of this plugin.

The files will be located in the `/server_directory/plugins/VenturaCalendar/` directory.

```yaml
## VenturaCalendar
## by M0dii
#
#   Formatting codes can be used with &<code>.
#   Here you will find a list with all formatting codes:
#   http://minecraft.gamepedia.com/Formatting_codes
# 
#  Permissions:
#    venturacalendar.command.venturacalendar - Permission to the base command
#    venturacalendar.command.reload - Permission to the reload the config
#    venturacalendar.command.calendar - Permission to the calendar command
#    venturacalendar.command.changetime - Permission to the add/subtract time, set starting year
#
#  Placeholders:
#    - %tick%      - displays the current tick.
#    - %second%    - displays the current second.
#    - %minute%    - displays the current minute.
#    - %hour%      - displays the current hour.
#    - %day%       - displays the day of the item.
#    - %week%      - displays the week of the item.
#    - %month%     - displays the current month.
#    - %year%      - displays the current year.
#    - %era%       - displays the current era.
#  
#    - %dayName%   - displays the name of the day.
#    - %monthName% - displays the current month name.
#    - %eraName%   - displays the current era name.
#
# fade-in, stay and fade-out are defined in ticks
# 20 ticks = 1 second
#
# If redeemable months are disabled, you will be able to redeem
# on all days and months.
#
# The defined days are inclusive.
rewards:
  enabled: true
  timesystem: "default"
  commands:
    - '[CONSOLE] give %player% diamond 1'
  #  - '[PLAYER] this will be executed by player'
  redeemable-months:
    enabled: true
    January: "10-20" # If you want only one day, do ex. "1-1"
new-day:
  message:
    enabled: true
    text:
      - '&aGood morning everyone.'
      - '&aToday is a new day.'
  title:
    enabled: true
    text: 'A new day arises'
    subtitle: '%year%-%month%-%day%'
    fade-in: 20
    stay: 60
    fade-out: 20
messages:
  prefix: "&a&lVenturaCalendar &2» &a"
  redeemed: "&cYou have already redeemed your daily reward."
  unknown-command: '&4Unknown command! Try /calendar &c<timesystem>'
  player-only: 'Calendar cannot be opened in the console.'
  no-permission: '&4You do not have permission to do that!'
  unknown-timesystem: '&4Unknown timesystem!'
  config-reloaded: '&aConfig reloaded.'
```

### [CalendarConfig.yml](https://github.com/M0diis/VenturaCalendar/blob/master/src/main/resources/BaseConfig.yml)

This config is used to configure the appearance of the GUI.

```yaml
## VenturaCalendar
## by M0dii
# 
#   IDs for block color/type ids you can find here: http://minecraft.gamepedia.com/Data_values
#   Formatting codes can be used with &<code>.
#   Here you will find a list with all formatting codes:
#   http://minecraft.gamepedia.com/Formatting_codes
#     
#  Placeholders:
#    - %tick%      - displays the current tick.
#    - %second%    - displays the current second.
#    - %minute%    - displays the current minute.
#    - %hour%      - displays the current hour.
#    - %day%       - displays the day of the item.
#    - %week%      - displays the week of the item.
#    - %month%     - displays the current month.
#    - %year%      - displays the current year.
#    - %era%       - displays the current era.
#
#    - %dayName%   - displays the name of the day.
#    - %monthName% - displays the current month name.
#    - %eraName%   - displays the current era name.
# 
#  A list of all available block materials can be found here:
#  https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html
#  
#  Information:
#    'size' will be the minimum size of the inventory.
#    'toggle' if you set this to false the item will not be displayed.
#    'amount' The amount can also be a placeholder.
#    'lore' if you remove this parameter there will be no lore displayed.
#   You can also add it again. (Don't leave it there with no value it will cause errors)
#
title: '%dayName%, %day%. %monthName% - %year%'
size: 9
items:
  today:
    toggle: true
    name: '&2%day%'
    material: LIME_STAINED_GLASS_PANE
    amount: '%day%'
    lore:
      - '&r%dayName%'
  day:
    toggle: true
    name: '&2%day%'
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

```yaml
### TimeConfig.yml
## VenturaCalendar
## by M0dii
#
# Here you can set up different time-systems.
#
# The time-system time will be used by specified world name.
# If set to "current" it will use the current world the player is in.
#
# If you want to use real-life calendar:
#
# make sure the months and their days are equal to real life ones
# set the starting year to 1970
#
# ticksPerSecond: 20
# secondsPerMinute: 60
# minutesPerHour: 60
time-systems:
  default:
    world-name: 'world'
    real-time:
      enabled: false
      # If set to false, real-time will use local machine time
      use-time-zone: false
      time-zone: 'Europe/Germany'
    ticks-per-second: 20
    seconds-per-minute: 5
    minutes-per-hour: 10
    hours-per-day: 24
    days-per-week: 7
    months-per-year: 12
    # You can set the time offsets here.
    # Example:
    # If the world is new (time = 0), you can off-set the month by 1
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
      '1':
        name: 'Bronze Age'
        startYear: -3000
        endYear: -1050
      '2':
        name: 'Iron Age'
        startYear: -1049
        endYear: -500
```