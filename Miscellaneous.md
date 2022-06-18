## Android 12 fix

Tested on Google Pixel 5a. Got these lines from [here](https://github.com/InfoSecREDD/Termux-Helper-Script/blob/main/on-boot.sh).

```bash
setprop sys.usb.config cdrom
setprop sys.usb.configfs 1
rm /config/usb_gadget/g1/configs/b.1/f* &> /dev/null
mkdir -p /config/usb_gadget/g1/functions/mass_storage.0/lun.0/
touch /config/usb_gadget/g1/functions/mass_storage.0/lun.0/file
echo $1 > /config/usb_gadget/g1/functions/mass_storage.0/lun.0/file
ln -s /config/usb_gadget/g1/functions/mass_storage.0 /config/usb_gadget/g1/configs/b.1/f99
getprop sys.usb.controller > /config/usb_gadget/g1/UDC
```

## nginx rewrite for okhttp

Use this snippet if you decided to self-host a repository with a website and you wanna access repo.json only by hostname via DriveDroid app since DriveDroid uses okhttp as an HTTP client. Place it in server section of your config.

```nginx
location = / {
  if ($http_user_agent ~* 'okhttp') {
    rewrite ^/(.*)$ /repo.json break;
  }
}
```