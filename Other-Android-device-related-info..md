## LOCATION OF THE APK AND DATA OF AN APP

System apps can be found at /system/app
Apps in the internal storage at /data/app [root required]
Apps data at /data/data [root required]
Apps on the sd card /mnt/asec
Apps data on the sdcard /mnt/asec

## RINGTONES, NOTIFICATIONS AND ALARMS

There are two places where ringtones are stored. In the system and in the sd card.

Ringtones in system /system/media/audio/ringtones
Notifications in system /system/media/audio/notifications
Alarms in system /system/media/audio/alarms
Remember: You can only pull from system unless you have root permissions

Ringtones in sd card /sdcard/media/ringtones
Notifications in sdcard /sdcard/media/notifications
Alarms in sd card /sdcard/media/alarms

## HOW TO MAKE YOUR OWN RINGTONE AVAILABLE IN SETTINGS

Simply copy the audio file to /sdcard/media/ringtone. Or if it is a notification then to /
sdcard/media/notifications.