## Add source repos
Edit sources.list to add src repos.
```bash
sudo nano /etc/apt/sources.list
```
Add these lines
```
deb-src http://archive.ubuntu.com/ubuntu bionic main universe multiverse restricted
deb-src http://archive.ubuntu.com/ubuntu/ bionic-updates main universe multiverse restricted
deb-src http://archive.ubuntu.com/ubuntu/ bionic-security main universe multiverse restricted
```
Update your apt cache!
```bash
sudo apt update
```

## Needed packages
We'll install the build-environment with the first line, and the packages needed to build glibc with the second.
```bash
sudo apt-get install build-essential fakeroot devscripts
sudo apt-get build-dep glibc
```

## Install your kernel's headers (if you haven't yet)
```bash
cd /usr/rep/src/reptilian-kernel
sudo make headers_install
sudo cp -r /usr/rep/out/kernel/usr/include/* /usr/include/x86_64-linux-gnu/
```

## Source files
Use apt-get to get the source files.
```bash
mkdir -p /usr/rep/src/glibc
cd /usr/rep/src/glibc
apt-get source glibc
```

## Modifications
Move into the source directory.
```bash
cd /usr/rep/src/glibc/glibc-2.27
```

### Hints
1. https://sourceware.org/glibc/wiki/SyscallWrappers
2. sysdeps/unix/sysv/linux/Versions


## Patch (Optional, maybe)
You may need to commit the changes to a patch file. Sometimes the build will whine about changed files.
```bash
dpkg-source --commit
```
After you call this, you name the patch, then give a description.

If you want to make any more edits, make sure to add the file your editing to the patch before making changes.
```bash
quilt add [file]
```

Then, refresh the patch file.
```bash
quilt refresh
```

## Build
Move into the source directory, if not already there
```bash
cd /usr/rep/src/glibc/glibc-2.27
```
Build the package using dpkg-buildpackage.
```bash
DEB_BUILD_OPTIONS=nocheck dpkg-buildpackage -r'fakeroot --faked faked-tcp'
```
### Notes
* the fakeroot stuff is to overcome issues with being inside a chroot without a proper SYSV
* The nocheck option is used to skip tests, as some of them fail because of bugs in the bionic glibc.

*Go grab a coffee or something, this build takes _FOREVER_....*

## Install
Install the packages!
```bash
cd /usr/rep/src/glibc/
sudo dpkg -i libc-bin_2.27-3ubuntu1_amd64.deb libc-dev-bin_2.27-3ubuntu1_amd64.deb libc6_2.27-3ubuntu1_amd64.deb libc6-dev_2.27-3ubuntu1_amd64.deb libc6-dbg_2.27-3ubuntu1_amd64.deb
```

## Revert
Use this command to reinstall the upstream packages and revert your changes.
```bash
sudo apt-get install --reinstall libc-bin libc-dev-bin libc6 libc6-dev libc6-dbg
```