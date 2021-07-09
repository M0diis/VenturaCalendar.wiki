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
new-day:
  message:
    enabled: true
    text:
      - '&aGood morning everyone.'
      - '&aToday is a new day.'
  title:
    enabled: true
    text: 'A new day arises'
    subtitle: '%day% %month% %year%'
    fade-in: 20
    stay: 60
    fade-out: 20
messages:
  prefix: "&a&lVenturaCalendar &2» &a"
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