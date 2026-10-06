# Assignment 2: Kernel Compile

- Name: leejeongyeon
- Student ID: 20231879
- Environment: Ubuntu 20.04.5 LTS, aarch64, VirtualBox on macOS
- Kernel source: Linux 5.4.214 from kernel.org
- Verified running kernel: `5.4.214-leejeongyeon-20231879`

## Configuration

The configuration used for the build is included as `.config`.

- `CONFIG_LOCALVERSION="-leejeongyeon-20231879"`
- Automatic Git version suffix disabled
- Default system trusted certificate path cleared
- Debug information and BTF disabled

## Build and install

```sh
sudo apt install build-essential libncurses-dev flex bison libssl-dev libelf-dev bc dwarves rsync
make olddefconfig
make LOCALVERSION= -j4
sudo make LOCALVERSION= INSTALL_MOD_STRIP=1 modules_install
sudo make LOCALVERSION= install
sudo cp .config "/boot/config-$(make -s LOCALVERSION= kernelrelease)"
sudo update-grub
sudo poweroff
```

Start the VM again with VirtualBox's Start button, then verify:

```sh
uname -r
# 5.4.214-leejeongyeon-20231879
```

An ordinary reboot produced kernel errors on this VM during the first boot.
Powering the VM off and starting it again allowed a successful login;
`systemctl is-system-running` returned `running`, and the current boot's
error-level kernel log was empty. The original Ubuntu kernel remains available
under GRUB's Advanced options as a recovery option.

`LOCALVERSION=` above keeps the configured release name unchanged when building
from this Git repository.

## Source upload

Build products were removed with `make clean`. The kernel's `.gitignore`
excludes object files, modules, generated files and private signing keys.
The configuration is deliberately included with `git add -f .config`.
The repository contains a fresh root commit for the 2026 assignment.

Repository: https://github.com/yeonnnnni/linux-assignment
