# Linux Active Directory Lab

I built a Samba Active Directory domain on Ubuntu Server and joined an Ubuntu Desktop client. The project shows how I worked through the dependencies behind a domain join: network routing, DNS service discovery, Kerberos authentication, and client enrollment.

**Result:** The client resolved the domain controller and enrolled as a Kerberos member of `LAB.LOCAL` using realmd and SSSD. [See the domain-join output](Screenshots/9-client-on-domain.png).

## What I built

| Component | Role |
| --- | --- |
| Ubuntu Server (`ubuntu01`) | Samba domain controller with internal DNS, Kerberos, and LDAP |
| Ubuntu Desktop | Domain client joined through realmd and configured with SSSD |
| UTM shared network | Virtual network for the two VMs; the controller uses a static IP |
| ISC DHCP | Separate exercise: configured a scope and started the service; client lease delivery from ISC DHCP was not verified |

[Setup guide](Documentation/Setup-guide.md) · [Network diagram](Documentation/Network-Diagram.md) · [Troubleshooting log](Documentation/Troubleshooting.md)

## What went well

- Provisioned the domain on Linux and created a test directory user. [Domain and user verification](Screenshots/8-domain%20user.png)
- Checked the client’s DNS answer before attempting the join. [Client lookup output](Screenshots/10-client-dns-test.png)
- Used `realm list` after enrollment to confirm the client was a Kerberos member and that SSSD was configured. [Membership verification](Screenshots/11-domain-joined.png)

## What broke and how I fixed it

| What went wrong | How I diagnosed and fixed it |
| --- | --- |
| Netplan rejected my YAML, and my initial gateway setting did not match the UTM network. | Corrected the YAML indentation and checked `ip route` before switching to the gateway on the virtual network. |
| Samba could not start DNS because I had left BIND running on port 53. | Checked the port owner with `ss`, stopped and disabled BIND, and restarted Samba with its internal DNS backend. When IPv4 queries still failed, I explicitly bound Samba to the lab interface and confirmed it was listening on the controller's IPv4 address. |
| The client could not discover the domain, and my first Kerberos request used a lowercase realm. | Set the client's lab interface to use the domain controller for DNS, verified the upstream resolver with `resolvectl status`, and retried Kerberos with `LAB.LOCAL`. I then joined the domain and confirmed membership with `realm list`. |

## What I would improve

I'd check routing, then listener ownership and DNS records, then Kerberos, before attempting a domain join. For a follow-up, I'd make the client's DNS settings persistent, verify which DHCP server actually supplies the client lease, and test an interactive sign-in with a standard domain user. The evidence here shows domain enrollment and a Kerberos ticket request, not a recorded desktop sign-in.

[Lessons learned](Documentation/Lessons-Learned.md) · [Configuration examples](Configs/README.md) · [All screenshots](Screenshots/)
