# Drew Howard

**Infrastructure Engineer** · [LinkedIn](https://www.linkedin.com/in/drew-howard03-)

I manage **Citrix** environments and **Hyper-V** clusters on Windows Server. I’ve rebuilt a Delivery Controller and StoreFront to restore access to published apps and used crash logs to pinpoint a faulty memory slot on a Hyper-V host.

I use **PowerShell** and **Tanium** to automate recurring checks, including a weekly report on Remote Desktop Services licensing across session hosts.

## [Azure identity labs](https://github.com/abarnes285/azure-identity-labs)

I used Terraform to grant an Azure Function read access to one of two containers. I then requested `test.txt` from both using the same managed identity.

![The same Azure Function successfully reads allowed/test.txt (HTTP 200) and is denied access to restricted/test.txt (HTTP 403).](assets/blob-access.svg)

**What happened when I removed the role?** Azure Storage logged a denial after 76 seconds. Four seconds later, it logged a successful read by the same identity. The authorization record named the role assignment I’d just removed.

I wrote a [PowerShell monitor](https://github.com/abarnes285/azure-identity-labs/blob/main/scripts/Watch-BlobAccess.ps1) to record each attempt and used [KQL](https://github.com/abarnes285/azure-identity-labs/tree/main/queries) to compare the responses with Azure’s authorization decisions.

[User permissions](https://github.com/abarnes285/azure-identity-labs/blob/main/docs/lab-1.md) · [Managed identities](https://github.com/abarnes285/azure-identity-labs/blob/main/docs/lab-2.md) · [Revocation timeline](https://github.com/abarnes285/azure-identity-labs/blob/main/docs/lab-3.md)

## Networking and compute

- **[Hub-and-spoke VPN](https://github.com/abarnes285/AZ-104-LABS/blob/main/Virtual%20Network%20%2B%20VPN%20Gateway/README.md)** — Connected two spokes to a hub and fixed a macOS point-to-site VPN connection by enabling OpenVPN on the Azure gateway.
- **[Virtual machine deployment](https://github.com/abarnes285/AZ-104-LABS/blob/main/VM%20Deployment%20/README.md)** — Deployed two VMs in an availability set, configured alerts for CPU usage above 80%, and scheduled automatic shutdowns.
