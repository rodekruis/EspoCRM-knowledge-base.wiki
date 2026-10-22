# EspoCRM maintenance
Maintaining an EspoCRM instance involves regular, planned activities to keep the system **secure, stable, and performant** over time. This includes keeping EspoCRM itself up to date, applying security updates to the underlying hosting environment (e.g. an Azure VM), and periodically verifying that critical functionality continues to work as expected.

Maintenance is part of ongoing system ownership. It is not a one‑time setup task.

# Why maintenance?
Regular maintenance is essential for several reasons:
- Security: Unpatched software is one of the most common entry points for attackers. Regular updates close known vulnerabilities.
- Stability: New releases fix bugs and improve reliability, reducing the risk of unexpected errors or data loss.
- Compliance: Keeping systems current supports data governance obligations and reduces audit risk.
- Performance: Updates often include optimisations that improve response times and reduce resource usage on the VM.
- Supportability: Running outdated versions makes it harder to get help from the EspoCRM community or vendor.

# Recommended maintenance frequency

The table below outlines recommended maintenance activities and their ideal minimum frequencies.

| Task | Frequency (ideal to minimum) | Method |
| ---- | --------- | ------ |
| Backup | Daily* to weekly | Automated if possible, manual otherwise |
| Server OS security updates | Weekly* to monthly | Automated if possible, manual otherwise |
| Container image updates (nginx, MariaDB, certbot) | Weekly* | Automated, see [Container image updates](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#container-image-updates) |
| Backup verification (if applicable) | Monthly* to quarterly | Manual |
| EspoCRM core upgrades | Quarterly* to yearly | Manual |
| EspoCRM Advanced Pack upgrades | Quarterly* to yearly | Manual |
| End-of-life check of the MariaDB release line | Yearly* | Manual, see [Container image updates](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#once-a-year) |

\* **510-hosted EspoCRM instances** follow these frequencies by default.

# Prerequisites
Depending on the maintenance task, the following access may be required:
- **SSH access** to the VM hosting the EspoCRM instance (for EspoCRM core upgrades and server maintenance)
- **EspoCRM administrator access** (for Advanced Pack upgrades and post‑upgrade checks)
- **Administrator access to the hosting provider** (e.g. Azure) for backups and server‑level security updates

# Upgrade EspoCRM core
EspoCRM publishes regular releases, including both feature releases and patch versions.

- Ideally, an EspoCRM instance should be upgraded **as soon as a new release is published**, including patch releases.
- At a minimum, the instance **must** be upgraded when a new major version is released.

Avoid skipping minor or major versions. Skipping upgrades can introduce incompatibilities between EspoCRM components and extensions, potentially causing partial or severe failures (e.g. broken workflows, reporting issues, or data inconsistencies).

Always follow [the official EspoCRM upgrade instructions](https://docs.espocrm.com/administration/upgrading/).

Instructions (command lines) in the documentation are to be done inside EspoCRM backend. In case the instance is hosted inside a docker in a VM, run the command lines with `docker exec <espocrm-image-name>', for example `docker exec espocrm php command.php upgrade -y'.

# Upgrade EspoCRM Advanced Pack
The EspoCRM Advanced Pack is a separately licensed extension that adds functionality such as advanced reporting, workflows, and business logic. It must be upgraded independently of the EspoCRM core application.

Advanced Pack upgrades require EspoCRM administrator access.

Follow the instructions documented [here](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#advanced-pack).

# Server security updates
An EspoCRM instance runs on a virtual machine with its own operating system (typically Ubuntu or Debian). This operating system must be patched independently of the EspoCRM application.

* Azure‑hosted instances can enable automated OS security updates, see [here](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#automated-security-updates).
* Other hosting providers may offer similar functionality. Consult the provider’s documentation to understand whether automated security updates are available and how to enable them.

**The Docker containers are not covered by these updates.** nginx, MariaDB and EspoCRM each run in a container with its own operating system and packages, which only change when a newer image is pulled. Set up the weekly [container image updates](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#container-image-updates) for nginx, MariaDB and certbot. The EspoCRM image itself is refreshed by each EspoCRM core upgrade.

# Renew SSL Certificates
SSL certificates need to be renewed, see here for reference:
- [Renew SSL Certificate](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#renew-ssl-certificate)
- [Renew SSL Database Certificate](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#renew-ssl-database-certificate)

# Other security updates
The [Security](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security) page of this Wiki is updated whenever new knowledge about security measures arise (eg. based on pentest results). Check this page for changes and apply the new security measures to your system.

# Backups
Regular backups are critical to ensure data can be restored in case of failure, data corruption, or security incidents.

- Azure-hosted instances can use Azure’s built‑in backup functionality (e.g. Azure VM backups), which can be configured to run automatically, see [here](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Security#set-up-backup-schedule-for-vm).
- Instances hosted with other providers should rely on the backup mechanisms offered by that provider. Consult the provider’s documentation to understand what backup options are available, how frequently backups run, and how restores are performed.

Regardless of the provider, **backup verification**, i.e. ensuring that backups exist and can be restored, is the responsibility of the system owner.

# User management
Regular checks on active users and their role(s) is very important. Make sure that once a user does not need access to the system anymore, or their responsibility changes, this is reflected well in the system.

A possibility is to set up [automatic deactivation of users who have not logged in for a while](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#deactivate-users-who-havent-logged-in).

Besides that, plan regular checks to see if the user list is still up to date.

# Password management
Updates on passwords are advised. Both for real users and other users. 

If an external database is used, it is recommended to update the database password at least once a year.
Make sure that the connection is not lost, so update the password in the config internal file as well.