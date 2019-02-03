# EX 2

***

## Setup

1. If you haven't yet, clone the reptilian-kernel repository into /usr/rep/src.
```bash
cd /usr/rep/src
git clone https://github.com/uf-cise-os/reptilian-kernel.git
```
2. Install the man-db package using `sudo apt-get install man-db`.

***
## Adding a new boot message

Look into `init/main.c` and add your modifications.

## Building and Installing a new Kernel

1. Move to kernel source directory using `cd`. (e.g. `cd /usr/rep/src/reptilian-kernel`)
2. Run `make` to build the kernel.
3. If there were no errors in the `make` command, install the new kernel using `sudo make install`.
4. Install the new kernel modules using `sudo make modules_install`.
5. Reboot.

## Troubleshooting

* `error: implicit declaration of function 'printf'`

This error occurs because you are trying to use a function that does not exist in the kernel.
Use `printk` instead.



***

## Making a man page

1. Look into `/usr/share/man` for example man pages.
2. Copy and edit another man page.
