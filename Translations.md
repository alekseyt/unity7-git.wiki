* https://launchpad.net/ubuntu/+source/language-pack-gnome-fr-base
* https://launchpad.net/ubuntu/+source/language-pack-gnome-it-base
* https://launchpad.net/ubuntu/+source/language-pack-gnome-de-base
* https://launchpad.net/ubuntu/+source/language-pack-gnome-es-base
* https://launchpad.net/ubuntu/+source/language-pack-gnome-ru-base
* https://launchpad.net/ubuntu/+source/language-pack-gnome-zh-hans-base
* https://launchpad.net/ubuntu/+source/language-pack-gnome-ja-base

etc.

po2mo:

```
#!/bin/sh

for f in *.po; do
	msgfmt $f -o "$(basename "$f" .po).mo"
done
```

