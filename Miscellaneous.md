## No hosting devices fix

Update 2023: you can try [this Magisk module](https://github.com/overzero-git/DriveDroid-fix-Magisk-module)

Tested on Google Pixel 5a (Android 12-13). Got these lines from [here](https://github.com/InfoSecREDD/Termux-Helper-Script/blob/main/on-boot.sh). You can get the script for Termux [here](https://github.com/flameshikari/ddrg/blob/master/misc/fix_drivedroid.sh).

Settings will be lost after restarting the phone. You can add the script to Termux Boot if you wish.

```bash
setprop sys.usb.config cdrom
setprop sys.usb.configfs 1
rm /config/usb_gadget/g1/configs/b.1/f* &> /dev/null
mkdir -p /config/usb_gadget/g1/functions/mass_storage.0/lun.0/ \
         /config/usb_gadget/g1/configs/b.1/strings/0x409
getprop sys.usb.config > /config/usb_gadget/g1/configs/b.1/strings/0x409/configuration
touch /config/usb_gadget/g1/functions/mass_storage.0/lun.0/file
echo $1 > /config/usb_gadget/g1/functions/mass_storage.0/lun.0/file
ln -s /config/usb_gadget/g1/functions/mass_storage.0 /config/usb_gadget/g1/configs/b.1/f99
getprop sys.usb.controller > /config/usb_gadget/g1/UDC
setprop sys.usb.state cdrom
```

**Notice**: I discovered that DriveDroid may not display the CD-ROM when you click on an .iso, but if you click somewhere in the .iso size area, it will start to display all the options. Here is [a video example](https://i.imgur.com/rUzeIEZ.mp4) of how the menu is displayed when you click on different areas.

## nginx rewrite for okhttp

Use this snippet if you decided to self-host a repository with a website and you wanna access repo.json only by hostname via DriveDroid app since DriveDroid uses okhttp as an HTTP client. Place it in server section of your config.

```nginx
location = / {
  if ($http_user_agent ~* 'okhttp') {
    rewrite ^/(.*)$ /repo.json break;
  }
}
```