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