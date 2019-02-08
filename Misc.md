## Reboot from shell

### Install needed tools
```bash
sudo apt update
sudo apt install android-tools-adb
```

### Commands
```bash
adb reboot
```

### Aliases
Add ```alias reboot='adb reboot'``` to the end of ```~/.bashrc```