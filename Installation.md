### GitHub Integration
First [enable GitHub integration](http://docs.smartthings.com/en/latest/tools-and-ide/github-integration.html?highlight=github#setup) in the SmartThings IDE.

### SmartApp Installation
Add the MAC Address Monitor to My SmartApps by [following these directions](http://docs.smartthings.com/en/latest/tools-and-ide/github-integration.html?highlight=github#add-files-from-repository-to-the-ide).

`Owner: nicholaswilde`

`Name: mac-address-monitor`

`Branch: master`

### Raspberry Pi Installation
 - Download `mac-address-script.sh`.
```
$ cd ~
$ wget https://raw.githubusercontent.com/nicholaswilde/mac-address-monitor/master/smartapps/nicholaswilde/mac-address-monitor.src/mac-address-script.sh
```
 - Add you SmartApp AppID and secret key
```
$ nano mac-address-script.sh

```
 - Make the script executable.
```
$ chmod +x mac-address-script.sh
```
