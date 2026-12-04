# Command Line Reference (Windows, macOS & Linux)

**Live:** https://jont2k.github.io/cmd-reference/

An interactive guide to the Windows Command Prompt, the macOS Terminal and the Linux terminal, as one self-contained HTML page. Switch platforms with the tabs at the top; `#windows`, `#macos` and `#linux` link straight to each.

## Features

- **Working console**: type a command (options are fine, e.g. `dir /s`) to see what it does, every syntax form, every switch, real examples and its version history. `help` lists every command, `cls` clears, Tab completes, Up/Down recalls history, and typos get "did you mean" suggestions.
- **Side-by-side layout**: the command list sits in a sidebar beside the terminal; clicking a command shows its full syntax, options, examples (with copy buttons) and history in the terminal. On phones the terminal comes first and the list follows.
- **Browsable list**: 187 commands in 10 groups (files and folders, disks, system, processes and services, networking, users and security, batch scripting, console, repair and boot, and legacy). Over 1,500 switches documented. Filter by keyword or switch, group, built into cmd.exe, needs admin, or hide legacy. Every example has a Copy button.
- **Legacy coverage**: 44 commands removed from current Windows (MS-DOS tools like DELTREE, EDLIN, DEBUG, FDISK, SCANDISK, EMM386 and MEMMAKER; the Windows 2000/XP Recovery Console; NET SEND, BOOTCFG, NTBACKUP), plus older syntax for commands that still exist (MS-DOS CHOICE, the Resource Kit FORFILES, DOS FORMAT switches, COMMAND.COM).
- **Operators and shortcuts**: `&`, `&&`, `||`, `|`, redirection, `2>&1`, `%~dp0`, delayed expansion and more, plus the keyboard shortcuts for a real CMD window.

- **macOS tab**: 157 commands in 10 groups (files, text and search, disks, system and settings, processes, networking, users and security, apps and automation, zsh and scripting, legacy), with 1,238 switches. Covers macOS-only tools like `defaults`, `diskutil`, `pmset`, `launchctl`, `networksetup`, `tmutil`, `mdfind`, `osascript` and `shortcuts`, the BSD versions of the Unix tools, and 14 removed or deprecated commands (`airport`, `srm`, `telnet`, `kextstat`, `repairPermissions`, `ipfw`, NetInfo and others). The console works like Terminal: `man ls`, `ls --help` and `clear` all work.
- **Linux tab**: 137 commands in 10 groups (files, text and search, disks, system and systemd, processes, networking and firewall, users and permissions, packages, bash and scripting, legacy), with 970 switches. Covers the GNU tools, systemd (`systemctl`, `journalctl`, `timedatectl`), iproute2 (`ip`, `ss`), NetworkManager and netplan, LVM, nftables, ufw and firewalld, SELinux and AppArmor, and every major package manager (`apt`, `dnf`, `rpm`, `pacman`, `zypper`, `snap`, `flatpak`, `apk`). The legacy group maps old tools (`ifconfig`, `netstat`, `service`, `iptables`, `yum`, `ntpdate`, `egrep` and more) to their replacements.

## Running

Open `index.html` in a browser. No build step and no dependencies.
