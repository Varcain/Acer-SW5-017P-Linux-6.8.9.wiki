# **Some general notes about running Linux (Arch btw) on this hardware:**

## **Working cmdline:**
snd-intel-dspcfg.dsp_driver=2 mitigations=off intel_pstate=active intel_idle.max_cstate=2

**snd-intel-dspcfg.dsp_driver=2** - this disables SOF firmware, without this audio won't work properly

**mitigations=off intel_pstate=active intel_idle.max_cstate=2** - some optimizations to squeeze some more CPU power out of this small thing

## **Tablet mode auto switch:**
on Arch drivers fail to pick up tablet mode gpio from ACPI, here's a small dirty hack I am using to workaround:

```
$ cat /etc/udev/rules.d/99-tablet-mode.rules
ACTION=="add", SUBSYSTEM=="input", ENV{ID_VENDOR_ID}=="06cb", ENV{ID_MODEL_ID}=="73f6", RUN+="/usr/local/bin/usb_tablet_mode.sh connect"
ACTION=="remove", SUBSYSTEM=="input", ENV{ID_VENDOR_ID}=="06cb", ENV{ID_MODEL_ID}=="73f6", RUN+="/usr/local/bin/usb_tablet_mode.sh disconnect"
```

usb_tablet_mode.sh
```
#!/bin/bash

set -x

PID_FILE="/run/tablet_mode_daemon.pid"
LOCK_DIR="/run/tablet_mode"
DEBOUNCE_MS=750

mkdir -p "$LOCK_DIR"

if [ ! -f "$PID_FILE" ]; then
    echo "Tablet mode daemon PID file not found"
    exit 1
fi

PID=$(cat "$PID_FILE")

if [ "$1" = "connect" ]; then
    # Cancel any pending disconnect
    rm -f "$LOCK_DIR/pending_disconnect"
    kill -USR2 "$PID"
    # Reset orientation to normal for active graphical session
    while read -r SESSION_ID; do
        USER_NAME=$(loginctl show-session "$SESSION_ID" -p Name --value)
        USER_ID=$(id -u "$USER_NAME")
        SESSION_TYPE=$(loginctl show-session "$SESSION_ID" -p Type --value)
        if [ "$SESSION_TYPE" = "wayland" ] || [ "$SESSION_TYPE" = "x11" ]; then
            su - "$USER_NAME" -c "
                export DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$USER_ID/bus
                export XDG_RUNTIME_DIR=/run/user/$USER_ID
                python /usr/local/bin/reset-orientation.py
            " &
            break
        fi
    done < <(loginctl list-sessions --no-legend | awk '{print $1}')
elif [ "$1" = "disconnect" ]; then
    # Mark disconnect as pending
    touch "$LOCK_DIR/pending_disconnect"
    sleep "0.${DEBOUNCE_MS}"
    # Only signal if still pending (no reconnect happened)
    if [ -f "$LOCK_DIR/pending_disconnect" ]; then
        rm -f "$LOCK_DIR/pending_disconnect"
        kill -USR1 "$PID"
    fi
fi
```
This basically detects base USB keyboard connection/disconnection from head unit and toggles tablet mode with some debouncing (usb connection is often dropping with minor movements of the laptop).


## **Touchscreen orientation matrix fix:**
```
$ cat /etc/udev/hwdb.d/60-sensor.hwdb
sensor:modalias:*
 ACCEL_MOUNT_MATRIX=0, 1, 0; 1, 0, 0; 0, 0, 1
```

## Rear camera rotation (pipewire + gnome camera app)
```
cat ~/.config/wireplumber/wireplumber.conf.d/50-atomisp-rotation.conf
monitor.v4l2.rules = [
  {
    matches = [
      {
        api.v4l2.cap.driver = "atomisp"
      }
    ]
    actions = {
      update-props = {
        meta.videotransform.transform = "180"
      }
    }
  }
]

```