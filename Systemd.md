On this page, you will learn how to set up a simple systemd service to automatically start your bot when your machine starts and how to setup logging

**NOTE:** This tutorial is only for Linux

## What is systemd

If you've used Linux before you might have also interacted with systemd in one form or another

For example, you might have seen this screen when booting up

![](https://i.stack.imgur.com/2pMMx.jpg)

All of these are systemd services

You might have also used `service` or `systemctl`

e.g.

`sudo service apache2 status`

`sudo systemctl status apache2.service`

## Creating a service

#### Service File

All the installed services are located inside of `/etc/systemd/system`

You can use the editor of your choice to create a file called something like `yourBot.service`

e.g. `sudo nano /etc/systemd/system/yourBot.service`

Here you can just paste in the following text:

```
[Unit]
Description=Your Bot
After=network.target

[Service]
Type=simple
User=<user>
ExecStart=<file>

[Install]
WantedBy=multi-user.target
```

You will need to replace <user> with a user and <file> with the path to the `pixiBot` file

#### Starting the bot

If you now use `sudo service pixiBot start` you should see your bot coming online

You can also see the status of your bot with `sudo service pixiBot status`

#### Start on boot-up

Your bot will now also automatically start when your machine boots up

You can prevent this by using

`sudo systemctl disable yourBot.service`

## Using journalctl

You can also configure the bot to log in a special format

To do this all you need to do is put this in your Bot's `appsettings.json`

```json
{
  ...
  "Logging": {
    "Console": {
      "FormatterName": "Systemd"
    }
  }
  ...
}
```