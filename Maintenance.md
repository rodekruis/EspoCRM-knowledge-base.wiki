# EspoCRM maintenance
Maintaining an EspoCRM instance means performing regular, planned activities that keep the application secure, stable, and performing well over time. This includes keeping the software up to date, applying security fixes to the underlying hosting machine (e.g. Azure VM), and verifying that critical functions continue to work as expected.

Maintenance is part of an ongoing ownership of the system — not a one-time setup task.

# Why maintenance?
- Security: Unpatched software is the most common entry point for attackers. Regular updates close known vulnerabilities.
- Stability: New releases fix bugs and improve reliability, reducing the risk of unexpected errors or data loss.
- Compliance: Keeping systems current supports data governance obligations and reduces audit risk.
- Performance: Updates often include optimisations that improve response times and reduce resource usage on the VM.
- Supportability: Running outdated versions makes it harder to get help from the EspoCRM community or vendor.

# Maintenance frequency
Not all tasks require the same cadence:
- Weekly tasks look into security – OS security patches
- (if applicable) Monthly tasks focus on monitoring – Backup checks.
- Quarterly tasks address application upgrades – EspoCRM core and the Advanced Pack.
- Annual tasks provide a broader/major upgrades – EspoCRM core and the Advanced Pack.

Schedule:
| Task | Frequency | Method |
| ---- | --------- | ------ |
| EspoCRM core version upgrade | Appx. bi-weekly (patch) <br> Appx. quarterly (minor version) <br> Appx. yearly (major version)| Manual |
| Advanced Pack upgrade  | [] | Manual |
| VM OS security patches | Weekly | Automated/Manual |
| Backup verification (if applicable) | Monthly | Manual |

# Prerequisite
- Access to ssh of VM that host EspoCRM instance (for EspoCRM core upgrade)
- Access to EspoCRM as `admin` (for Advance pack upgrade)
- Access to resources that host EspoCRM instance (e.g. access to Azure for security patch and backup)

# Upgrading EspoCRM instance
EspoCRM releases updates regularly, covering both new features and patch versions. Ideally an EspoCRM instance should be upgraded as soon as a new release is published even if it is a patch. At least, an instance can be upgraded when new minor version is release. 

Avoid skipping minor or major upgrades. This can cause incompatibilities between components in the EspoCRM system, which can lead to moderate to severe failures such as workflows, etc.

Follow instruction : https://docs.espocrm.com/administration/upgrading/.

# Upgrading EspoCRM advanced pack
The Advanced Pack is a separately licensed extension that adds reporting, workflows, and other capabilities. It must be upgraded independently of the core application.

Follow instruction : [Advance pack](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#advanced-pack) in this wiki.

# Security fixes in VM
An VM running EspoCRM includes an operating system (typically Ubuntu or Debian Linux) that must be patched independently of the EspoCRM application itself. If using Azure VM, security patches can be configured once to automatically install.

Follow instruction : [Automated security updates](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#automated-security-updates) in this wiki
