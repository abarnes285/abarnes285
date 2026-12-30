# Drew Howard

**Infrastructure Engineer** · Miami, FL · [LinkedIn](https://www.linkedin.com/in/drew-howard03-)

I manage **Hyper-V clusters** on Windows Server and lead **Citrix** support for about 10 clients. I also troubleshoot network performance, manage Microsoft 365 access and automate recurring maintenance.

## What I’ve worked on in production

- **Data recovery.** I led the recovery of more than **61 TB of engineering data** from NAS snapshots. I staged the transfers with Robocopy, repaired permissions and verified that people could open their files.
- **Virtualization.** I migrated satellite offices from VMware ESXi to Hyper-V, automated VM and virtual switch provisioning with PowerShell, and checked connectivity before retiring the old hosts.
- **Networking.** I traced slow uploads to a firewall rate limit affecting users behind a shared address. After the approved change, I retested the transfer. It went from **2–3 minutes to under a minute**.
- **Identity.** I designed Microsoft Entra Conditional Access policies for Exchange Online, tested them with What If and rolled them out before retiring the old rules.
- **Automation.** I built two Tanium sensors and five packages to maintain IBM Planning Analytics and its Docker front end. When a health check reported the wrong state, I traced it to 32-bit execution and fixed it.

## Runbooks and team support

After rebuilding a Citrix Delivery Controller and StoreFront, I documented the dependencies behind a successful app launch. On a separate issue, I wrote a certificate guide that helped the service desk restore Citrix access on Macs without escalating to engineering.

## Independent projects

- [Networking and VPN troubleshooting](https://github.com/abarnes285/AZ-104-LABS/blob/main/Virtual%20Network%20%2B%20VPN%20Gateway/README.md) · I built a hub-and-spoke network and fixed a macOS VPN connection by enabling OpenVPN on the Azure gateway.
- [Azure identity labs](https://github.com/abarnes285/azure-identity-labs) · I used Terraform to scope access, wrote a [PowerShell monitor](https://github.com/abarnes285/azure-identity-labs/blob/main/scripts/Watch-BlobAccess.ps1) and used KQL to investigate [a successful read after role removal](https://github.com/abarnes285/azure-identity-labs/blob/main/docs/lab-3.md).
- [Virtual machine deployment](https://github.com/abarnes285/AZ-104-LABS/blob/main/VM%20Deployment%20/README.md) · I deployed two VMs in an availability set, configured CPU alerts and scheduled automatic shutdowns.
