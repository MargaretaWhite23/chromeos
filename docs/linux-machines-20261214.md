# Linux machines on the local network

The 14 December 2026 inventory recorded four Linux machines on `192.168.1.0/24`. All four mDNS names resolved to the addresses below during that session.

| mDNS name | IPv4 address | Operating system | System hostname |
| --- | --- | --- | --- |
| `linux.local` | `192.168.1.198` | Alpine Linux 3.22 | `localhost` |
| `linux-2.local` | `192.168.1.107` | Alpine Linux 3.22 (LXC host) | `localhost` |
| `ubuntu1.local` | `192.168.1.158` | Ubuntu 24.04 LTS | `ubuntu1` |
| `ubuntu2.local` | `192.168.1.211` | Ubuntu 24.04.1 LTS | `ubuntu2` |

Both Alpine machines had `localhost` in `/etc/hostname`. Avahi assigned `linux-2.local` to the LXC host because the other Alpine machine was already using `linux.local`.
