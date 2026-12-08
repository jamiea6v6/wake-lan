# wake-lan

A tiny Wake-on-LAN command-line tool with a friendly interactive menu.

## Features

- Interactive menu of saved targets
- Send a magic packet to any target
- Add a new target
- Remove an existing target
- Simple, line-based config file

## Requirements

- `bash` 4+ (uses associative arrays)
- `wakeonlan`

Install `wakeonlan`:

```sh
# Debian/Ubuntu
sudo apt install wakeonlan
# or
pip install wakeonlan
```

## Install

```sh
git clone https://github.com/jamiea6v6/wake-lan.git
cd wake-lan
chmod +x wol
cp wol.conf.example wol.conf   # then edit with your machines
```

Optionally put it on your PATH:

```sh
ln -s "$PWD/wol" ~/.local/bin/wake-lan
```

## Usage

```sh
./wol
```

Then pick a target number, or:

- `a` — add a target
- `r` — remove a target
- `q` — quit

The first run creates `wol.conf` from `wol.conf.example` if it is missing.

## Configuration

`wol.conf` uses one line per target:

```
Name|MAC|Notes
```

Example:

```
server1|00:11:22:33:44:55|example server 1
server2|66:77:88:99:aa:bb|example server 2
```

- Lines starting with `#` are ignored.
- A MAC of `TBD` is treated as "not configured" and will not send.
- Set `WOL_CONF=/path/to/file` to use a config elsewhere.

## Notes

Wake-on-LAN requires the target machine to be configured:

- WOL enabled in the BIOS/UEFI
- NIC WOL enabled, e.g. `sudo ethtool -s eth0 wol g`
- Standby power maintained (disable ErP/EuP/Deep Sleep if the link LED goes dark)
- Magic packets are typically sent to UDP port 7 or 9 on the local network
