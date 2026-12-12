# Lab configuration references

These files record settings from the lab. Use the [setup guide](../Documentation/Setup-guide.md) for context, and review interface names, addresses, and service roles before applying anything to another system.

| File | What it shows |
| --- | --- |
| [Samba configuration](smb.conf) | Domain controller settings and the interface binding used during troubleshooting. |
| [Netplan configuration](00-installer-config.yaml) | Static addressing, the UTM gateway, and DNS on the Ubuntu Server VM. |
| [ISC DHCP configuration](dhcpd.conf) | A DHCP scope from a separate exercise. The service started, but client lease delivery was not verified. |

The Samba and DHCP files are reference snippets with Markdown code fences. Copy only the configuration lines if adapting them for a lab.
