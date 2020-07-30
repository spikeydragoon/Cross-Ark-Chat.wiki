# Prerequisites

For linux you will need to install libunwind8 for cross ark chat to work

For Ubuntu/Debian
```
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install libunwind8
```
For RedHat/CentOS
```
sudo yum update
sudo yum install libunwind libicu nano
```

If you get any System.Net.Http.CurlHandler errors you might need to install libcurl3 using the methods above just replace libunwind8 with libcurl3

You must have rcon enabled in the ark server `gameusersettings.ini` file. If using ASM you can just check enable rcon in the administrator section.

For tribe logs to work you must enable Server rcon output tribe logs and server game log include tribe logs in the server launcher settings by adding these tag. `-ServerRCONOutputTribeLogs` `-servergamelogincludetribelogs`
In ASM you can just check the Server RCON OUTPUT tribe logs option in the Administrator section.

## Installation using Systemd (Ubuntu ect)

1. Download CrossArkChat for linux and transfer it to your linux server via file transfer or however you prefer to move your files to and from your linux server.

2. Set CrossArkChat directory to your home directory and then change permissions to the executable file.
```
chmod u+x /home/<your-username>/CrossArkChatLinux/CrossArkChat
```

3. Create a new systemd service for CrossArkChat
```
sudo nano /lib/systemd/system/CrossArkChat.service 
```

4. Paste the following content and replace User and Group with your own username
```
[Unit]
Description=ARK Cross Chat Service
[Service]
Type=simple
Restart=on-failure
RestartSec=5
StartLimitInterval=60s
StartLimitBurst=3
User=<your-username>
Group=<your-username>
ExecStart=/home/<your-username>/CrossArkChatLinux/CrossArkChat
ExecReload=/bin/kill -s HUP $MAINPID 
ExecStop=/bin/kill -s TERM $MAINPID 
[Install]
WantedBy=multi-user.target
```

5. Press Ctrl + x,y (to save), Enter (to save with the same name)

6. Enable the new CrossArkChat service
```
sudo systemctl enable CrossArkChat.service 
```

7. Reload the Systemd Daemon (Do this every time you modify a server file)
```
sudo systemctl daemon-reload
```
8. Before starting make sure you edit the /home/<your-username>/CrossArkChatLinux/Config/_configuration.json file and set up discord if you’re linking it to the bot.

9. Start the CrossArkChat service. You can use start, stop, restart or status. You don't have to run it manually again since it's enabled to start on boot.
```
sudo systemctl start CrossArkChat.service
```

### Alternative ways to get CrossArkChat to run on boot on different linux distros


**CrossArkChat using /etc/rc.local (Debian etc) or /etc/rc.d/boot.local (RedHat etc)**

1. Open the /etc/rc.local or /etc/rc.d/boot.local
```
sudo nano /etc/rc.local
```

2. Paste the following line at the end of the file and replace with your own username.
```
/home/<your-username>/CrossArkChatLinux/CrossArkChat
```

3. Press Ctrl + x, y (to save), Enter (to save with the same name).

4. Run CrossArkChat Note before starting make sure you edit the `_configuration.json` file and set up discord if your linking it to the bot.
```
cd ~/CrossArkChatLinux ./CrossArkChat &
```

**CrossArkChat using crontab for everyone else**

1. Open crontab
```
crontab -e 
```

2. Paste the following line at the end of the file and replace with your own username.
```
@reboot /home/<your-username>/CrossArkChatLinux/CrossArkChat
```

3. Press Ctrl + x, y (to save), Enter (to save with the same name)

4. Run CrossArkChat. 
```
Note: Before starting make sure you edit the `_configuration.json` file.
Set up the discord bot account if you are using the bot with discord.
```
```
cd ~/CrossArkChatLinux ./CrossArkChat &
```