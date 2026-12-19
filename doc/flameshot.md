# flameshot

install v15 by download [artifact](https://github.com/flameshot-org/flameshot/releases/download/v15.0.0/flameshot-v15.0.0+git0.f4f2e4e-artifact-ubuntu-24.04-amd64.zip)

to make flameshot work with capture follow screen pointer need a support script

```sh
nano ~/scripts/get-active-screen.sh
```

```sh
#!/bin/bash

# 1. Ask KWin over D-Bus for the output name where the mouse cursor is
ACTIVE_OUTPUT=$(qdbus6 org.kde.KWin /KWin activeOutputName)

# 2. Get the ordered list of enabled output names from kscreen-doctor
# (Strips ANSI color codes and extracts connector names)
mapfile -t OUTPUTS < <(kscreen-doctor -o | sed -r "s/\x1B\[[0-9;]*[mK]//g" | awk '/Output:/ {print $3}')

# 3. Match the active output name to its 0-based index
for i in "${!OUTPUTS[@]}"; do
    if [[ "${OUTPUTS[$i]}" == "$ACTIVE_OUTPUT" ]]; then
        echo "$i"
        exit 0
    fi
done

echo "0"
```

```sh
chmod +x ~/scripts/get-active-screen.sh
```

then create a launch script to take screenshoot from the current screen

```sh
nano ~/scripts/flameshot-gui
```

```sh
#!/bin/bash

currentscreen="$(~/scripts/get-active-screen.sh)"

/usr/bin/flameshot screen -n $currentscreen -e
```

now u can create a shortcut from settings to the program by browsing and selecting flameshot-gui
