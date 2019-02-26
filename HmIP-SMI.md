# Paramset Channel: 0 MASTER

|Param|Param Name CCU (DE)|Value|Value Meaning|
|:----|:-------------|:---:|:-----------:|
|ARR_TIMEOUT|?|NUM|?|
|CYCLIC_INFO_MSG|Zyklische Statusmeldung|0-1|0:Aus 1:Ein|
|CYCLIC_INFO_MSG_DIS|Anzahl der auszulassenden Statusmeldungen|0-255|Anzahl|
|CYCLIC_INFO_MSG_DIS_UNCHANGED|Anzahl der auszulassenden, unveränderten Statusmeldungen|0-255|Anzahl|
|CYCLIC_INFO_MSG_OVERDUE_THRESHOLD|?|1-x|?|
|DUTYCYCLE_LIMIT|?|1-x|?|
|ENABLE_ROUTING|Routing aktiv|True/False|?|
|LOCAL_RESET_DISABLED|Reset per Gerätetaste sperren|True/False|?|
|LOW_BAT_LIMIT|Low-Bat.-Schwelle|0.00 - 25.20|Volt|

# Paramset Channel: 1 MASTER

|Param|Param Name CCU (DE)|Value|Value Meaning|
|:----|:-------------|:---:|:-----------:|
|BRIGHTNESS_FILTER|?|NUM|?|
|CAPTURE_WITHIN_INTERVAL|?|NUM|?|
|COND_TX_THRESHOLD_LO|?|NUM|?|
|EVENT_FILTER_NUMBER|Empfindlichkeit, Auslösen bei x Sensor-Impulsen innerhalb EVENT_FILTER_PERIOD Sekunden|1-15|Anzahl Impulse|
|EVENT_FILTER_PERIOD|Empfindlichkeit, Auslösen bei EVENT_FILTER_NUMBER Sensor-Impulsen innerhalb x Sekunden|1-7.5|Anzahl Sekunden|
|MIN_INTERVAL|Mindestabstand|0-6|Mindestabstand zwischen zwei erkannten Bewegungen. 0:15s 1:30s 2:1min 3:2min 4:4min 5:8min 6:16min
|MOTION_ACTIVE_TIME|?|NUM|?|
|PIR_OPERATION_MODE|?|NUM|?|