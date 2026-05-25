# ENux Utils - enux

enux as mentioned earlier is a unified package manager that wraps pmm. 

How it wraps pmm is by using bash's case statement.

A case statement allows you to compare a variable against several different patterns and execute code for the first match. The esac keyword acts as the final delimiter for this entire block.

In our case the enux package manager looks like this:

```bash
#!/usr/bin/env bash
# ENux Package Manager
PMM="/bedrock/bin/pmm"

case "$1" in
  "" )
    echo "ENux Package Manager"
    echo "Use the --about flag for more information"
    ;;

  --about )
    echo
    echo "ENux Package Manager"
    echo "Simple Commands:"
    echo "install - Installs your desired package"
    echo "remove - Removes your desired package"
    echo "update - Updates the system"
    echo "upgrade - Upgrades the system"
    echo
    echo "                             ENux Package Manager has super-crow powers"
    if [[ "$(id -u)" == 0 ]]; then
      echo "                             And the power is unlocked now" # Thank you cajald for this idea
    fi 
    
    exit 0
    ;;

  # Commands that DO NOT require sudo
  search|show|list )
    "$PMM" "$@"
    ;;

  # Commands that DO require sudo
  install|remove|purge|update|upgrade|full-upgrade|autoremove )
    sudo "$PMM" "$@"
    ;;

  * )
    sudo "$PMM" "$@"
    ;;
esac
```

When the user runs ```enux```, since there is no statements after it'll output:

```bash
ENux Package Manager
Use the --about flag for more information
```

When the user runs ```enux --about```, since there is an ```--about``` statement after ```enux``` it'll print out:

```bash
ENux Package Manager
Simple Commands:
install - Installs your desired package
remove - Removes your desired package
update - Updates the system
upgrade - Upgrades the system

                             ENux Package Manager has super-crow powers
```

But what if the user wants to use the package manager to install stuff? Well, they can run ```enux [options]``` which'll wrap pmm this time.

Without bash's ```case``` statement, wrapping pmm wouldn't be that easy. 

**NOTE: The reason I wrapped pmm simply is because had another wrapper like this so I edited it and this is the final product. Will work on improving the wrapper**


# ENux Utils - enuxbootstrap

enuxbootstrap as mentioned earlier bootstraps a minimal ENux environment with its own kernel + Bedrock hijack script.

How it works that it uses **debootstrap** under the hood to create a minimal Debian bootstrap base, then it adds the latest ENux kernel + headers, and grabs my Bedrock Linux hijack'er script.

enuxbootstrap looks like this:

```bash
#!/bin/bash
# Usage: sudo enuxbootstrap /path/to/target

set -e
IFS=$'\n\t'

TARGET="$1"

if [ -z "$TARGET" ]; then
    echo "Usage: $0 /path/to/target"
    exit 1
fi

if [ ! -d "$TARGET" ]; then
    echo "Creating target directory $TARGET …"
    sudo mkdir -p "$TARGET"
fi

echo "Starting ENuxbootstrap on $TARGET …"

# Debootstrap
sudo apt install debootstrap -y
sudo debootstrap stable "$TARGET" http://deb.debian.org/debian

# Mount virtual filesystems
echo "Mounting virtual filesystems …"
sudo mount --bind /proc "$TARGET/proc"
sudo mount --bind /sys "$TARGET/sys"
sudo mount --bind /dev "$TARGET/dev"
sudo cp /etc/resolv.conf "$TARGET/etc/resolv.conf"

# Download debs safely
sudo wget -O "$TARGET/linux-headers-7.1.0-rc4-enux_amd64.deb" \
    https://github.com/ENux-Distro/ENux-Kernels/releases/download/7.1-rc4/linux-headers-7.1.0-rc4-enux_amd64.deb

sudo wget -O "$TARGET/linux-image-7.1.0-rc4-enux_amd64.deb" \
    https://github.com/ENux-Distro/ENux-Kernels/releases/download/7.1-rc4/linux-image-7.1.0-rc4-enux_amd64.deb

# Install kernel inside chroot
sudo chroot "$TARGET" /bin/bash -c "\
    apt update; \
    apt install -y /linux-headers-7.1.0-rc4-enux_amd64.deb /linux-image-7.1.0-rc4-enux_amd64.deb || apt install -f -y \
"

# Download enux-chroot helper
sudo wget -O "$TARGET/usr/bin/enux-chroot" \
    https://raw.githubusercontent.com/ENux-Distro/mirrors/main/enux-chroot
sudo chmod +x "$TARGET/usr/bin/enux-chroot"

# Clean up DEBs inside target
sudo rm -f "$TARGET"/linux-*.deb

# Unmount virtual filesystems safely
sudo umount -l "$TARGET/proc" || true
sudo umount -l "$TARGET/sys" || true
sudo umount -l "$TARGET/dev" || true

echo "ENuxbootstrap is done!"
```

Here's how enuxbootstrap does everything in steps:

**- Step 0: Pre-check: If it sees no arguments, it prints out**
```bash
Usage: $0 /path/to/target # $0 means how what you ran
```

**- Step 0.5: Pre-Check: Install debootstrap using apt via**
```bash
sudo apt install debootstrap -y
```

**- Step 1: Debootstrap: After installing debootstrap, it's going to run debootstrap on your selected target**
```bash
sudo debootstrap stable "$TARGET" http://deb.debian.org/debian
```

**- Step 2: ENux Kernels: Once debootstrap to target is done it'll now download and install ENux kernel image and headers**
```bash
sudo wget -O "$TARGET/linux-headers-7.1.0-rc4-enux_amd64.deb" \
    https://github.com/ENux-Distro/ENux-Kernels/releases/download/7.1-rc4/linux-headers-7.1.0-rc4-enux_amd64.deb

sudo wget -O "$TARGET/linux-image-7.1.0-rc4-enux_amd64.deb" \
    https://github.com/ENux-Distro/ENux-Kernels/releases/download/7.1-rc4/linux-image-7.1.0-rc4-enux_amd64.deb

# Install kernel inside chroot
sudo chroot "$TARGET" /bin/bash -c "\
    apt update; \
    apt install -y /linux-headers-7.1.0-rc4-enux_amd64.deb /linux-image-7.1.0-rc4-enux_amd64.deb || apt install -f -y \
"
```

**- Step 2.5: Bedrock Hijack: Download the Bedrock Linux hijacker script**
```bash
sudo wget -O "$TARGET/usr/bin/enux-chroot" \
    https://raw.githubusercontent.com/ENux-Distro/mirrors/main/enux-chroot
sudo chmod +x "$TARGET/usr/bin/enux-chroot
```

**- Step 3: Cleanup: Removing the .deb files and umounting virtual fs's**
```bash
# Clean up DEBs inside target
sudo rm -f "$TARGET"/linux-*.deb

# Unmount virtual filesystems safely
sudo umount -l "$TARGET/proc" || true
sudo umount -l "$TARGET/sys" || true
sudo umount -l "$TARGET/dev" || true
```

**- Step 4: Done**
```bash
echo "ENuxbootstrap is done!"
```

# ENux-Utils - enux-chroot

enux-chroot as mentioned earlier auto mounts virtual filesystems, which makes chrooting way more direct.

How it works is it mount virtual fs's like /proc, /sys, /dev to make everything way more stable. For example, you need to use a tool that expects /proc be mounted, but with direct chrooting without any ```mount --bind```'s will cause the program to panic and error out. 

enux-chroot looks like this:

```bash
#!/bin/bash
# ENux Chroot Utility
set -e

CHROOT_DIR="$1"
shift || true

if [ -z "$CHROOT_DIR" ]; then
    echo "Usage: sudo $0 /path/to/chroot [command]"
    exit 1
fi

if [ ! -d "$CHROOT_DIR" ]; then
    echo "Error: $CHROOT_DIR does not exist."
    exit 1
fi

echo "Mounting virtual filesystems for $CHROOT_DIR …"

# Mount /proc, /sys, /dev, /run, /dev/pts
sudo mount --bind -m /proc "$CHROOT_DIR/proc"
sudo mount --bind -m /sys "$CHROOT_DIR/sys"
sudo mount --bind -m /dev "$CHROOT_DIR/dev"
sudo mount --bind -m /run "$CHROOT_DIR/run"
sudo mount --bind -m /dev/pts "$CHROOT_DIR/dev/pts"

# Trap to clean up mounts when script exits
cleanup() {
    echo "Unmounting virtual filesystems …"
    sudo umount -l "$CHROOT_DIR/proc" || true
    sudo umount -l "$CHROOT_DIR/sys" || true
    sudo umount -l "$CHROOT_DIR/dev/pts" || true
    sudo umount -l "$CHROOT_DIR/dev" || true
    sudo umount -l "$CHROOT_DIR/run" || true
}
trap cleanup EXIT

# Run chroot
if [ $# -eq 0 ]; then
    sudo chroot "$CHROOT_DIR" /bin/bash
else
    sudo chroot "$CHROOT_DIR" "$@"
fi
```

Here's how enux-chroot does everything in steps:
**- Step 0: Pre-check: If it sees no arguments, it prints out**
```bash
if [ -z "$CHROOT_DIR" ]; then
    echo "Usage: sudo $0 /path/to/chroot [command]"
    exit 1
fi
```

**- Step 0.5: Pre-Check: If /path/to/chroot directory doesn't exist, then:
```bash
if [ ! -d "$CHROOT_DIR" ]; then
    echo "Error: $CHROOT_DIR does not exist."
    exit 1
fi
```

**- Step 1: Mount: Mounts all virtual fs's**

```bash
sudo mount --bind -m /proc "$CHROOT_DIR/proc"
sudo mount --bind -m /sys "$CHROOT_DIR/sys"
sudo mount --bind -m /dev "$CHROOT_DIR/dev"
sudo mount --bind -m /run "$CHROOT_DIR/run"
sudo mount --bind -m /dev/pts "$CHROOT_DIR/dev/pts"
```

**- Step 1.5: Cleanup: Create the cleanup script**
```bash
cleanup() {
    echo "Unmounting virtual filesystems …"
    sudo umount -l "$CHROOT_DIR/proc" || true
    sudo umount -l "$CHROOT_DIR/sys" || true
    sudo umount -l "$CHROOT_DIR/dev/pts" || true
    sudo umount -l "$CHROOT_DIR/dev" || true
    sudo umount -l "$CHROOT_DIR/run" || true
}
trap cleanup EXIT # makes sure that it runs after the user exited the chroot environment
```

**- Step 2: Chroot: Chroots into the target directory**
```bash
if [ $# -eq 0 ]; then
    sudo chroot "$CHROOT_DIR" /bin/bash
else
    sudo chroot "$CHROOT_DIR" "$@"
fi
```