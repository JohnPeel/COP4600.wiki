## Reboot from shell

### Install needed tools
```bash
sudo apt update
sudo apt install android-tools-adb
```

### Aliases
Add the following lines to the end of ```~/.bashrc

```bash
nohup adb start-server >/dev/null 2>&1 &
alias reboot='adb reboot'
```

Then source the .bashrc file with ```source ~/.bashrc```