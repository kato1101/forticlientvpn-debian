# FortiClient VPN-Only 7.4.3 on Debian 13 (Trixie)

## Download Dependencies

```bash
wget http://ftp.debian.org/debian/pool/main/g/gconf/gconf2-common_3.2.6-8_all.deb
wget http://ftp.debian.org/debian/pool/main/g/gconf/libgconf-2-4_3.2.6-8_amd64.deb
wget http://ftp.debian.org/debian/pool/main/liba/libayatana-appindicator/libayatana-appindicator1_0.5.92-1_amd64.deb
wget http://ftp.debian.org/debian/pool/main/liba/libayatana-indicator/libayatana-indicator7_0.9.3-1_amd64.deb
wget http://ftp.debian.org/debian/pool/main/libd/libdbusmenu/libdbusmenu-gtk4_18.10.20180917~bzr492+repack1-3_amd64.deb
```

## Install Dependencies

```bash
sudo apt install \
  ./libayatana-appindicator1_0.5.92-1_amd64.deb \
  ./libayatana-indicator7_0.9.3-1_amd64.deb \
  ./libdbusmenu-gtk4_18.10.20180917~bzr492+repack1-3_amd64.deb \
  ./libgconf-2-4_3.2.6-8_amd64.deb \
  ./gconf2-common_3.2.6-8_all.deb
```

## Download FortiClient VPN-Only

```bash
wget https://filestore.fortinet.com/forticlient/downloads/forticlient_vpn_7.4.3.5411_amd64.deb
```

## Install FortiClient

```bash
sudo apt install ./forticlient_vpn_7.4.3.5411_amd64.deb
```

## Cleanup Installer Files

```bash
rm -f \
  libgconf-2-4_3.2.6-8_amd64.deb \
  gconf2-common_3.2.6-8_all.deb \
  libayatana-appindicator1_0.5.92-1_amd64.deb \
  libayatana-indicator7_0.9.3-1_amd64.deb \
  libdbusmenu-gtk4_18.10.20180917~bzr492+repack1-3_amd64.deb \
  forticlient_vpn_7.4.3.5411_amd64.deb
```

## Uninstall

```bash
sudo apt purge forticlient
sudo apt autoremove
```
