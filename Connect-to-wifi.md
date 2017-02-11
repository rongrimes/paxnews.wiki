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
(Look for the ":1"; if other, substitute ":2" (etc.) for the vnc link).
    1. Disconnect (Ctrl D). [Optional]

  1. Start the android app: VNC Viewer.
  1. Connect to: 192.168.42.42:1 (previously set up).
  1. login with VNC password (previously set up)

1. Using the VNC screen (on the Android), use the Network icon (usually top right corner) to set the AP.
1. Use the VNC Viewer keyboard to enter the password (if required).
1. Disconnect VNC Viewer (from the VNC Viewer panel).
1. Disconect the Android to CBNR USB cable

*Instructions equally good on an iOS device (probably...)



