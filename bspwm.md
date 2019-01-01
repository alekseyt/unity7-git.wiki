1. `bspwmrc`

```shell
bspc config external_rules_command /<path>/bspwm_chromatic_rules
```

2. `bspwm_chromatic_rules`

```shell
#!/bin/sh

wid=$1
class=$2
instance=$3
title=$(xtitle "$wid")

if [ "$title" = Chromatic ]; then
	echo "state=floating"
        xdotool windowmove --sync $wid 0 0
fi
```

3. `chmod +x bspwm_chromatic_rules`