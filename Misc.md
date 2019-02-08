## Reboot from shell

### Install needed tools
```bash
sudo apt update
sudo apt install android-tools-adb
```

### Aliases
Add ```alias reboot='adb reboot'``` to the end of ```~/.bashrc```

Then source the .bashrc file with ```source ~/.bashrc```