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