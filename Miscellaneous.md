## No hosting devices

Try [this Magisk module](https://github.com/overzero-git/DriveDroid-fix-Magisk-module)

## nginx rewrite for okhttp

Use this snippet if you decided to self-host a repository with a website and you wanna access repo.json only by hostname via DriveDroid app since DriveDroid uses okhttp as an HTTP client. Place it in server section of your config.

```nginx
location = / {
  if ($http_user_agent ~* 'okhttp') {
    rewrite ^/(.*)$ /repo.json break;
  }
}
```