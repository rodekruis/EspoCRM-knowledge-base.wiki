# EspoCRM maintenance
Maintaining an EspoCRM instance means performing regular, planned activities that keep the application secure, stable, and performing well over time. This includes keeping the software up to date, applying security fixes to the underlying hosting machine (Azure VM), and verifying that critical functions continue to work as expected.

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
| Task | Frequency |
| ---- | --------- |
| EspoCRM core version upgrade | Appx. bi-weekly (patch) <br> Appx. quarterly (minor version) <br> Appx. yearly (major version)|
| Advanced Pack upgrade  | [] |
| VM OS security patches | Weekly |
| Backup verification (if applicable) | Monthly |

# Upgrading EspoCRM instance


# Upgrading EspoCRM advanced pack


# Security fixes in VM
VM can 
Follow instruction in [Automated security updates](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#automated-security-updates)
