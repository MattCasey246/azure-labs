# Build guide

This is the sequence I used on 16 December 2026, in the order that works, with the prerequisites that cost time moved to the front. I built it by hand in the Azure portal. I have not re-run it since teardown, so portal wording may have changed.

## Stage 0: prerequisites and checks

Do these before anything is created. Items 2 to 4 are the ones that cost me time.

1. **Resource providers.** `Microsoft.DesktopVirtualization` was not registered on a near-empty subscription. Register it. Compute, Network and Storage were already registered.
2. **vCPU quota.** Check the quota for the VM family you will use in the region. A new pay-as-you-go subscription had 0 for the DSv5 family in UK South. The Usage + quotas page did not load for me, so the deployment failure was the first sign. Request an increase, or pick a family with no quota warning on the VM create page. I used `Standard_D2as_v6`.
3. **Outbound connectivity.** Decide it before you create the subnet. New virtual networks default to a private subnet with no default outbound access, and the session host needs a route out to download the AVD agent configuration.
4. **Client route and RDP properties.** Entra-joined hosts reached from the web client need `targetisaadjoined:i:1` in the host pool RDP properties. The old Remote Desktop web client is retired. I used Windows App on the web at https://windows.cloud.microsoft/.
5. **Licence for the test user.** I used a cloud-only, non-admin user with Microsoft 365 Business Premium, which covers Windows 11 multi-session and Intune. The tenant had no free seat, so I added one.
6. **First sign-in.** The test user was asked to register MFA at first sign-in. Allow time for it.

Learn: [Windows 11 licensing in Azure](https://learn.microsoft.com/en-us/azure/virtual-machines/windows/windows-desktop-multitenant-hosting-deployment).

## Stage 1: foundation and network

**Do**

1. Create resource group `rg-avd-lab-uks` in UK South with the tags `purpose=lab` and `delete-by=2026-12-16`.
2. Create `vnet-avd-lab` as `10.10.0.0/16` with subnet `snet-avd-hosts` as `10.10.1.0/24`.
3. Settle the outbound route from Stage 0.

**Prove it:** the virtual network appeared in the resource group.

**Watch for:** the subnet had "Enable private subnet" ticked, so the host could not reach the internet. I unticked it. That is a lab shortcut that relies on default outbound access Microsoft is retiring. Production would use a NAT gateway, or a firewall with a user defined route, plus an NSG.

## Stage 2: host pool, app group and workspace

**Do**

1. Create host pool `hp-avd-lab`: pooled, depth-first, max 4 sessions per host, UK South.
2. Set session host configuration to No, which is standard management. The portal's session host configuration path listed Active Directory domain join only, and Entra join needs standard management. The consequence is no dynamic autoscale.
3. Keep the desktop app group `hp-avd-lab-DAG` and create workspace `ws-avd-lab`.
4. Add `targetisaadjoined:i:1;` to the host pool custom RDP properties (Advanced). The entries are semicolon delimited. The existing text ended `use multimon:i:1` with no semicolon, so I added one first. I did this later, at the first sign-in. It belongs here.

**Prove it:** all three deployments showed as created.

Shortcut: public network access is enabled on the host pool. Production would use Private Link with public access off.

Learn: [Deploy Azure Virtual Desktop](https://learn.microsoft.com/en-us/azure/virtual-desktop/deploy-azure-virtual-desktop).

## Stage 3: session host

**Do**

1. Add one host with Session hosts, then Add: `avdlab-0`, `Standard_D2as_v6`, Windows 11 Enterprise multi-session 24H2 with Microsoft 365 Apps, Standard SSD, Trusted Launch.
2. Use `vnet-avd-lab` and `snet-avd-hosts`, NSG Basic, no public inbound ports.
3. Join domain: Microsoft Entra ID. Set Intune enrolment to Yes.
4. Read the review page before Create. Validation checks the template only.

**Prove it:** the Session hosts blade showed `avdlab-0` Running, Available, 0 sessions, drain mode off.

**Watch for**

- The wizard set Intune enrolment back to No on each add-host pass. I changed it to Yes each time.
- The pool wizard demanded an availability zone ("value must not be empty"). I selected Zone 1 there. The host I added has no infrastructure redundancy.
- A failed DSC extension, which installs the agent and registers the host, came from the outbound route in Stage 1. I deleted the failed VM and re-added the host.

Shortcut: one host, one zone, Standard SSD. Production would use two or more hosts across zones and Premium disks.

Learn: [Add session hosts](https://learn.microsoft.com/en-us/azure/virtual-desktop/add-session-hosts-host-pool).

## Stage 4: identity and access

**Do**

1. Create the test user and groups `AVD-Lab-Users` and `AVD-Lab-Hosts`.
2. Assign `Virtual Machine User Login` to `AVD-Lab-Users` at resource group scope.
3. Assign `AVD-Lab-Users` to the app group `hp-avd-lab-DAG`.
4. Add `avdlab-0` to `AVD-Lab-Hosts` as a direct device member.

**Prove it:** the Assignments blade listed the group and the device group showed one member.

## Stage 5: Intune policy

**Do**

1. Create a Settings catalog policy `AVD-Kerberos-Cloud-Ticket`: Kerberos, Cloud Kerberos Ticket Retrieval Enabled, set to Enabled.
2. Assign it to `AVD-Lab-Hosts`.
3. Sync the device.

**Prove it**

- Intune showed `avdlab-0` as Corporate and managed.
- The device configuration report listed the Kerberos policy as Succeeded.
- A read-only registry query through Run command showed the value in the policy engine under `HKLM\SOFTWARE\Microsoft\PolicyManager\current\device\Kerberos`. `Lsa\Kerberos\Parameters` held no value. A green status shows delivery only. The profile mounting in Stage 7 was the behavioural proof.

**Watch for:** the built-in Default Device Compliance Policy showed error 65001, not applicable, because no compliance policy was assigned. The device read compliant only for that reason.

Learn: [Intune with AVD multi-session](https://learn.microsoft.com/en-us/intune/solutions/azure-virtual-desktop-multi-session).

## Stage 6: storage and FSLogix with Entra Kerberos

**Do**

1. Create storage account `stavdlab12`: StorageV2, Standard LRS, TLS 1.2, blob public access off.
2. Create classic SMB share `profiles`: transaction optimized, soft delete 7 days, no backup.
3. Under Identity-based access, enable Microsoft Entra Kerberos. Leave the domain name and GUID empty, which cloud-only identities do not need. Leave default share-level permissions disabled.
4. In Entra, check the storage account's app registration: its Graph permissions (`openid`, `profile`, `User.Read`) were already granted for the tenant, and the manifest carried the tag `kdc_enable_cloud_group_sids`. Whether enablement added the tag or I did is not recorded in detail.
5. Assign `Storage File Data SMB Share Contributor` to `AVD-Lab-Users` on the share.
6. On the share, open Manage access. Give `CREATOR OWNER` (subfolders and files) and `AVD-Lab-Users` (this folder) Modify.
7. On `avdlab-0`, through Run command, set `HKLM\SOFTWARE\FSLogix\Profiles` `Enabled` to `1` and `VHDLocations` to `\\stavdlab12.file.core.windows.net\profiles`, and set `LoadCredKeyFromProfile` to `1` under `HKLM\SOFTWARE\Policies\Microsoft\AzureADAccount`. The script and the value types are not recorded in detail. I read all three back, then restarted the host.

**Prove it:** the read-backs, then the Stage 7 result.

**Watch for:** the portal's Entra Kerberos text says user accounts must be hybrid identities. A cloud-only user worked. I did not need to exclude the storage app from MFA.

Shortcuts: public network access on, shared key access on, no backup. Production would use private endpoints, shared key access off and Azure Backup.

Learn: [FSLogix on Azure Files with Entra ID](https://learn.microsoft.com/en-us/fslogix/how-to-configure-profile-container-entra-id-hybrid).

## Stage 7: test sign-in

**Do**

1. Sign in as the test user at the Windows App web client with the plain UPN.
2. Complete the MFA registration asked for at first sign-in.

**Prove it**

- The Session Desktop resource appeared for the user and a Windows 11 desktop opened.
- The share held a per-user folder named `<SID>_<username>` with `Profile_<username>.vhd` (48 MiB) and a `.metadata` file. It is `.vhd`, the FSLogix default.
- A file created on the desktop survived sign-out and sign-in.

**Watch for**

- Without the `targetisaadjoined` RDP property from Stage 2 the host prompt returned "Sign in Failed". The host security log showed event 4625 with SubStatus `0xC0000064`, user name does not exist, logon type 3. Entra showed no host sign-in. Retrying as `AzureAD\<UPN>` did not help. The property fixed it.
- The RDP save error named `use multimon` as invalid. The cause was the missing semicolon.

Production would use `enablerdsaadauth:i:1` for single sign-on with a Conditional Access design.

## Stage 8: scaling plan

**Do**

1. Assign `Desktop Virtualization Power On Off Contributor` to Azure Virtual Desktop at subscription scope.
2. Create `sp-avd-lab`: pooled, power management autoscaling, GMT Standard Time, no exclusion tag.
3. Add schedule `weekdays_schedule`, Monday to Friday: ramp-up 08:00 (breadth-first, minimum hosts 20%, capacity threshold 60%), peak 09:00 (depth-first), ramp-down 17:00 (depth-first, minimum hosts 10%, threshold 90%, stop hosts when zero sessions, wait 30 minutes, no forced logoff), off-peak 19:00 (depth-first).
4. Assign it to `hp-avd-lab` with autoscale enabled.

**Prove it:** the review page passed validation and the host pool assignment showed autoscale Enabled. I did not watch a schedule power the host on or off.

Standard management gives power on and off only. The saved plan has no off-peak minimum-hosts field.

Learn: [Scaling plan](https://learn.microsoft.com/en-us/azure/virtual-desktop/autoscale-create-assign-scaling-plan).

## Stage 9: teardown

In this order:

1. Remove the subscription-level scaling role for Azure Virtual Desktop.
2. Delete `rg-avd-lab-uks`. Check with `az group exists` and a search for resources named avd or stavd.
3. Delete the Intune policy and the Intune device record.
4. Delete the Entra device record, both groups and the test user.
5. Check the storage app registration has gone with the storage account.
6. Remove the extra licence seat, set Access management for Azure resources back to No, and log out of the Azure CLI.
