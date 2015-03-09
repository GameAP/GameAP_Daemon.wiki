* Copy daemon.exe to C:\servers or other path.
* Open cmd.exe and execute command:
```
sc create "GameAP Daemon" start= auto binpath= C:\servers\daemon.exe
```
* Open TCP port 
```
netsh advfirewall firewall add rule name=GDaemon dir=in action=allow protocol=TCP localport=31707
```