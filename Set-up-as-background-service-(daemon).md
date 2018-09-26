1. create service file

```
sudo touch /etc/systemd/system/virtualdevicehost.service
```

2. Fill file with the following content, change paths if necessary
```
[Unit]
Description=My service
After=network.target

[Service]
ExecStart=/home/pi/vdh-venv/bin/python3 -u /home/pi/VDHost/VDHApp.py MyFirstConfigurationStrategy -background
WorkingDirectory=/home/pi/VDHost
StandardOutput=inherit
StandardError=inherit
Restart=always
User=root

[Install]
WantedBy=multi-user.target
```

3. reload services
```
sudo systemctl daemon-reload
```

4. start service
```
sudo systemctl start virtualdevicehost.service
```