# ENux Package Managers

As mentioned earlier, ENux has 2 package managers, one is called enux and the other one is called epm. This page is going to explain epm and then compare enux package manager to epm. If you want to check what the enux package manager is go to [1 - ENux Utils - enux](https://github.com/ENux-Distro/ENux/wiki/1-%E2%80%90-ENux-Utils#enux-utils---enux)

**What is epm**

epm is a minimal package manager written in C that uses its own minimal .epm package format.

The .epm package format is technically a tar archive that the .epm package manager extracts. The .epm package needs to have 2 important things:

**Control**

Control, which needs to be executable, is the heart of the package manager. After extracting the .epm file, the package manager runs the Control file.

The control file must consists of where the package is going to be copied to, what happens after both install, warnings and etc.

**The program itself**

The program itself, is going to be inside of a directory like /usr/bin, which the epm package manager will log the program's place onto /var/epm/installed/[package]

**epm options**

| option  | usage           |
|-------|-------------------|
| install   | Downloads & installs the package   |
| purge  | Removes the package          |
| sync    | Pings the avaible mirros at /etc/epm/mirror.list|
| clean  | Removes logs and cache |


# epm vs enux, which one should you use

You should use the enux package manager if:

- You want a unified package manager
- Don't want to manually install a package from a strata's package manager, and then get dependency issues and many more
- Want an easy to use pmm frontend

You should use the epm package manager if:

- You want to have an extra package manager in your setup
- Want to download ENux related stuff