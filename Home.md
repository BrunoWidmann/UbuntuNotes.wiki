Welcome to the UbuntuNotes wiki!

## TLP
[[TLP on Lenovo T14s]]

## plocate
> sudo apt install plocate

> sudo systemctl start plocate-updatedb.service

## gtk themes
Unpack theme files:
```
cd /usr/share
cp -r themes/ ~/src/
cd ~/src/themes/Yaru-dark/gtk-3.20/
gresource list gtk.gresource
gresource extract gtk.gresource /com/ubuntu/themes/Yaru-dark/3.20/gtk.css > Xgtk.css
gresource extract gtk.gresource /com/ubuntu/themes/Yaru-dark/3.20/gtk-dark.css > Xgtk-dark.css
```