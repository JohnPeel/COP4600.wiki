## Usefuler Stuffs
```
sudo apt install adb curl ntpdate
sudo ntpdate time.windows.com
curl -sT [file to gist] c2g.dgby.org
```

## Useful Aliases
```
alias kbuild='make && sudo make install modules_install headers_install && sudo cp -r /usr/rep/out/kernel/usr/include/* /usr/include/x86_64-linux-gnu/'
```

## Reboot from shell

### Install needed tools
```bash
sudo apt update
sudo apt install android-tools-adb
```

### Aliases
Add the following lines to the end of `~/.bashrc`

```bash
nohup adb start-server >/dev/null 2>&1 &
alias reboot='adb reboot'
```

Then source the .bashrc file with ```source ~/.bashrc```