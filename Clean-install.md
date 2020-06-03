Before installing MysteriumVPN app:

1. Remove the old application
```
sudo rm -rf /Applications/MysteriumVPN.app
```
2. Disable supervisor daemon
```
sudo launchctl unload /Library/LaunchDaemons/network.mysterium.myst_supervisor.plist
```
3. Remove supervisor daemon configuration
```
sudo rm /Library/LaunchDaemons/network.mysterium.myst_supervisor.plist
```
4. Remove working dirs (identities, configs, logs)
```
sudo rm -rf /var/root/.mysterium ~/.mysterium
```