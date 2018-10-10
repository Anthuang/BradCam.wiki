First, get the IP of the pi. Type the following command in the terminal and look for wlan0:
```
ifconfig
```

Then, run the following commands in the terminal, which should open a browser with the camera feed:
```
cd /path/to/repo
python3 run.py
chromium-browser --app=http://<IP>:8000
```