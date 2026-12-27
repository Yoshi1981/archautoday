# archautoday

ideal for catostv, etc :

ssh Connect:

cd ..

cd ..

```sh
sudo nano /usr/local/bin/update-archive-mirror.sh
```


#!/bin/bash
SNAPSHOT_DATE=$(date -u +%Y/%m/%d)
HOST="archive.archlinux.org"
echo "Server = https://${HOST}/repos/${SNAPSHOT_DATE}/\$repo/os/\$arch" > /etc/pacman.d/mirrorlist


sudo chmod +x /usr/local/bin/update-archive-mirror.sh


++++++++++++


sudo nano /etc/systemd/system/archive-mirror.service


[Unit]
Description=Arch Linux Archive Mirror Datum aktualisieren

[Service]
Type=oneshot
ExecStart=/usr/local/bin/update-archive-mirror.sh


+++++++++


sudo nano /etc/systemd/system/archive-mirror.timer


[Unit]
Description=Tägliche Aktualisierung des Arch Archive Mirror-Datums

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target


+++++++++++++++


sudo systemctl daemon-reload
sudo systemctl enable --now archive-mirror.timer
sudo systemctl start archive-mirror.service


prüfen:

cat /etc/pacman.d/mirrorlist


++++++++++++


sudo pacman -Syy

sudo pacman -Syyu


!!!!!!!!!!!!!!!!


Info : UK USA can add

#!/bin/bash
SNAPSHOT_DATE=$(date -d "today" +%Y/%m/%d)
HOST="archive.archlinux.org"
echo "Server = https://${HOST}/repos/${SNAPSHOT_DATE}/\$repo/os/\$arch" > /etc/pacman.d/mirrorlist


!!!!!!!!!!!!!!!!!!

