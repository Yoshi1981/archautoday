# archautoday

ideal for catostv, etc :

ssh Connect:

```sh
cd ..
```

```sh
cd ..
```

```sh
sudo nano /usr/local/bin/update-archive-mirror.sh
```

```sh
#!/bin/bash
SNAPSHOT_DATE=$(date -u +%Y/%m/%d)
HOST="archive.archlinux.org"
echo "Server = https://${HOST}/repos/${SNAPSHOT_DATE}/\$repo/os/\$arch" > /etc/pacman.d/mirrorlist
```

```sh
sudo chmod +x /usr/local/bin/update-archive-mirror.sh
```

++++++++++++

```sh
sudo nano /etc/systemd/system/archive-mirror.service
```

```sh
[Unit]
Description=Arch Linux Archive Mirror Datum aktualisieren

[Service]
Type=oneshot
ExecStart=/usr/local/bin/update-archive-mirror.sh
```

+++++++++

```sh
sudo nano /etc/systemd/system/archive-mirror.timer
```

```sh
[Unit]
Description=Tägliche Aktualisierung des Arch Archive Mirror-Datums

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
```

+++++++++++++++

```sh
sudo systemctl daemon-reload
sudo systemctl enable --now archive-mirror.timer
sudo systemctl start archive-mirror.service
```

prüfen:

```sh
cat /etc/pacman.d/mirrorlist
```

++++++++++++

```sh
sudo pacman -Syy
```

```sh
sudo pacman -Syyu
```


!!!!!!!!!!!!!!!!


Info : UK USA can add

```sh
#!/bin/bash
SNAPSHOT_DATE=$(date -d "today" +%Y/%m/%d)
HOST="archive.archlinux.org"
echo "Server = https://${HOST}/repos/${SNAPSHOT_DATE}/\$repo/os/\$arch" > /etc/pacman.d/mirrorlist
```

!!!!!!!!!!!!!!!!!!

