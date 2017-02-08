# Chocolate Box News Reader

## Operations
1. [News Operations](Home#news_operations)
1. [Configuration](Home#configuration)
1. Connecting to wifi 

***
<br/>
## Connecting the CBNR to wifi
1. Connect the Android box to the CBNR with a USB cable.
1. On the Android:
  1. Set Tethering mode.
  1. With JuiceSSH:
    1. Connect to the CBNR.
    1. Login.
    1. Start tightvncserver
    1. Look for:  
New 'X' desktop is raspberrypi3:1  

1. (This assumes you have tightvncserver (or similar) on the CBNR).
1. Start the android app: VxConnectBO (or equivalent) to VNC to the CBNR.
1. Connect to: 192.168.42.42:1 (previously set up).
1. login: pi<br/>password: ***
1. On the Android VNC screen, set the AP & password as required.
1. Disconnect:
  1. VNC connection.
  2. Unplug USB cable.
  3. Unset Tethering mode on the Android box.

*Instructions equally good on an iOS device (probably...)



