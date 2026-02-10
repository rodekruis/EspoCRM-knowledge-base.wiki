work-in-progress

# General recommendations

* [Setting up backup schedule for VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#setting-up-backup-schedule-for-vm)
* [Automated security updates to the VM](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Administration#automated-security-updates)

# Setting up backup schedule for VM

## Preparation
- Create a VM in Azure

## Setup back up configuration
- Navigate to the VM in Azure Portal
- In the left menu navigate to "Backup"

![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/fd6f0ef1-770d-4099-af95-1f2dae882861)
- First select a Recovery Services Vault. Note that you do not always have to create a new vault. Look in the dropdown list if
  there is a vault in which you could store the backups. If not, select "Create new"
- If "Create new" give your vault a sensible name and select the Resource Group the VM is also stored in
- Choice a Policy sub type
     - Trusted Azure VM's cannot be backed up using the Standard Policy sub type
-  Decide how often you want to make a backup. If this does not correspond to the described Policy Details (below on page) then create a new policy.
     - Give your new policy a sensible name
     - Define the interval at which backups should be created
     - "Retain instant recovery snapshot(s) for" can be left to 7 days
     - "Retention of daily backup point For" can be left to 30 days
     - The rest can be left blank
-  Review the Policy Details
-  If everything looks okay then finalize with "Enable backup"
-  This will immediately deploy the new resources and start making an initial backup


# Automated security updates

How to configure automated Linux security updates in a VM hosting EspoCRM.

- From the [Azure Portal](https://portal.azure.com/), select your VM > `Operations` > `Updates` > `Update settings`.
- Under `Patch orchestration` select `Customer Managed Schedules` then `Save`.
- From the Maintenance Configuration [`weekly-security-updates`](https://portal.azure.com/#@rodekruis.onmicrosoft.com/resource/subscriptions/b2d243bd-7fab-4a8a-8261-a725ee0e3b47/resourceGroups/510Global/providers/Microsoft.Maintenance/maintenanceConfigurations/weekly-security-updates/overview), select `Settings` > `Resources` > `+ Add` > your VM > `Ok`.
**Critical security updates will be installed each Sunday, at midnight CET (UTC+01:00)**.

If Maintenance Configuration is not already configured, follow these steps first:
1. Go to Azure Marketplace and create a new Maintenance Configuration
2. Give it a sensible name; Maintenance scope: Guest (Azure VM, Arc-enabled VMs/servers); Reboot setting: Reboot if required
3. Add a schedule: for example repeating every sunday night with a maintenance window of 3h55m. 
