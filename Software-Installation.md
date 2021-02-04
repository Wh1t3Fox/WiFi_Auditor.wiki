#### Dependencies
```bash
sudo pacman -S --noconfirm base-devel git go libpcap libnetfilter_queue libusb gpsd 
```

[yay](https://github.com/Jguer/yay)
```bash
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si
```

[archstrike](https://archstrike.org/)
```bash
sudo su -
echo -e '[archstrike]\nServer = https://mirror.archstrike.org/$arch/$repo' >> /etc/pacman.conf
pacman -Syy
pacman-key --init
dirmngr < /dev/null
pacman-key -r 9D5F1C051D146843CDA4858BDE64825E7CBC0D51
pacman-key --lsign-key 9D5F1C051D146843CDA4858BDE64825E7CBC0D51
pacman -S archstrike-keyring
pacman -S archstrike-mirrorlist
sed -i 's|Server = https://mirror.archstrike.org/$arch/$repo|Include = /etc/pacman.d/archstrike-mirrorlist|' /etc/pacman.conf
pacman -Syy
```