**Do not touch** inside the config.yml file 
> \# Visit www.github.com/MrIvek/CommandRecords/wiki and learn to configure the file.

**Default config.yml file**
````YAML
log:
  chat:
    enabled: true
    display: '%date% %time% %player_name%: %message%'
    date-format: 'yyyy-MM-dd'
    time-format: 'hh:mm:ss a'
  commands:
    enabled: true
    display: '%date% %time% %player% %command%'
    date-format: 'yyyy-MM-dd'
    time-format: 'hh:mm:ss a'
````
**Formating date and time**
````
y   = year   (yy or yyyy)
M   = month  (MM)
d   = day in month (dd)
h   = hour (0-12)  (hh)
H   = hour (0-23)  (HH)
m   = minute in hour (mm)
s   = seconds (ss)
a   = AM or PM

Examples: 
yyyy-MM-dd --> 2019-01-29          
yyyy MM dd --> 2019 01 29
dd-MM-yyyy --> 29-01-2019
````