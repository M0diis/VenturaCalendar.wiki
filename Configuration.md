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
## VenturaCalendar
## by M0dii
#
# Here you can set-up different time-systems
#
# The timesystem time will be used by specified world name
# If set to "current" it will use the current world the player is in
#
Time-Systems:
  default:
    world-name: 'world'
    second:
      ticksPerSecond: 20
    minute:
      secondsPerMinute: 5
    hour:
      minutesPerHour: 10
    day:
      hoursPerDay: 24
      dayNames:
        '1':
          name: Monday
        '2':
          name: Tuesday
        '3':
          name: Wednesday
        '4':
          name: Thursday
        '5':
          name: Friday
        '6':
          name: Saturday
        '7':
          name: Sunday
    week:
      daysPerWeek: 7
    month:
      daysPerMonth:
        '1':
          name: January
          days: 31
        '2':
          name: February
          days: 28
        '3':
          name: March
          days: 31
        '4':
          name: April
          days: 30
        '5':
          name: May
          days: 31
        '6':
          name: June
          days: 30
        '7':
          name: July
          days: 31
        '8':
          name: August
          days: 31
        '9':
          name: September
          days: 30
        '10':
          name: October
          days: 31
        '11':
          name: November
          days: 30
        '12':
          name: December
          days: 31
    year:
      zero: 0
      monthsPerYear: 12
    era:
      eras:
        '1':
          name: 'Bronze Age'
          startYear: -3000
          endYear: -1050
        '2':
          name: 'Iron Age'
          startYear: -1049
          endYear: -500
  rome:
    world-name: 'world_nether'
    second:
      ticksPerSecond: 20
    minute:
      secondsPerMinute: 60
    hour:
      minutesPerHour: 60
    day:
      hoursPerDay: 24
      dayNames:
        '1':
          name: Dies solis
        '2':
          name: Dies lunae
        '3':
          name: Dies martis
        '4':
          name: Dies mercurii
        '5':
          name: Dies lovis
        '6':
          name: Dies veneris
        '7':
          name: Dies saturni
    week:
      daysPerWeek: 7
    month:
      daysPerMonth:
        '1':
          name: MARTIUS
          days: 31
        '2':
          name: APRILIS
          days: 30
        '3':
          name: MAIUS
          days: 31
        '4':
          name: IUNIUS
          days: 30
        '5':
          name: QUINTILIS
          days: 31
        '6':
          name: SEXTILIS
          days: 31
        '7':
          name: SEPTEMBER
          days: 31
        '8':
          name: OCTOBER
          days: 31
        '9':
          name: NOVEMBER
          days: 30
        '10':
          name: DECEMBER
          days: 31
        '11':
          name: IANUARIUS
          days: 31
        '12':
          name: FEBRUARIUS
          days: 28
    year:
      zero: -753
      monthsPerYear: 12
    era:
      eras:
        '1':
          name: Rome is founded
          startYear: -753
          endYear: -510
        '2':
          name: Rome becomes a Republic
          startYear: -509
          endYear: -219
        '3':
          name: Hannibal invades Italy
          startYear: -218
          endYear: -46
        '4':
          name: Julius Caesar the first dictator
          startYear: -45
          endYear: -45
```