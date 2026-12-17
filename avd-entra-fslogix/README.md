# AVD on Entra ID with FSLogix: a hands-on lab

A pooled Azure Virtual Desktop host pool with a Windows 11 multi-session host, joined to Microsoft Entra ID and enrolled in Intune, with FSLogix profile containers on Azure Files using Microsoft Entra Kerberos for a cloud-only user.

Built by hand in the Azure portal on 16 December 2026 in my own tenant, and torn down the same evening. This is a lab, not a client build.

The step-by-step sequence, with how each stage was proved, is in [BUILD.md](BUILD.md).

![Windows App showing the session desktop in the lab workspace](docs/screenshots/01-windows-app-session-desktop.png)

## What was built

| Area | Detail |
|---|---|
| Network | One VNet (10.10.0.0/16) with one subnet (10.10.1.0/24). No public IP on the host, no public inbound ports. |
| Control plane | Host pool `hp-avd-lab`: pooled, depth-first, 4 sessions per host. Desktop app group and workspace. |
| Session host | Standard_D2as_v6, Windows 11 Enterprise multi-session 24H2 with Microsoft 365 Apps, Trusted Launch, Entra ID join, Intune enrolment. |
| Profiles | StorageV2 account, classic SMB share, Entra Kerberos enabled, share role for the user group, folder ACL set through Manage access. FSLogix `Enabled` and `VHDLocations` on the host. |
| Identity | One cloud-only test user in a security group. The group holds Virtual Machine User Login (resource group), Desktop Virtualization User (app group) and Storage File Data SMB Share Contributor (share). |
| Intune | One Settings catalog policy, Cloud Kerberos Ticket Retrieval Enabled, assigned to a device group containing the host. |
| Scaling | Power management scaling plan with a weekday schedule, assigned to the pool. |

## Proof

| Claim | Evidence |
|---|---|
| Host registered | Session hosts blade showed Running and Available |
| Host enrolled in Intune | Device record: corporate, managed by Intune, with a check-in time |
| Policy applied | Device configuration report: the Kerberos policy Succeeded |
| User gets a desktop | Windows App resource list and a Windows 11 desktop session |
| Profile on Azure Files | Per-user folder containing a `.vhd` after first logon |
| Profile persists | A file created on the desktop was still there after sign-out and sign-in |

The add-host review page, as deployed:

![Add session host review page, validation passed, Entra ID join and Intune enrolment set](docs/screenshots/03-add-host-review-validation-passed.png)

The Intune policy reporting on the host, and the host in its device group:

![Intune device configuration report showing the Kerberos policy succeeded](docs/screenshots/05-intune-kerberos-policy-succeeded.png)

![Entra device group with the session host as a member](docs/screenshots/04-device-group-member.png)

The desktop session, and the scaling plan review:

![Windows 11 desktop session on the host](docs/screenshots/02-windows-11-session.jpg)

![Scaling plan review page, validation passed](docs/screenshots/06-scaling-plan-review-validation-passed.png)

### What I did not prove

- That the Intune setting changes behaviour on its own. The registry showed the value held only in the policy engine. The real proof was the profile mounting.
- Compliance. Intune showed the host as compliant only because no compliance policy existed. What I can claim is enrolled and managed.
- The scaling plan in action. It was created and assigned. I did not watch it power the host on or off.

## Five things worth knowing before your first build

1. **Check vCPU quota first.** A new pay-as-you-go subscription had 0 vCPUs for the DSv5 family in UK South, and the deployment failed preflight in 3 seconds. I moved to Standard_D2as_v6.
2. **A new subnet is private by default.** With no outbound route, the AVD agent extension cannot download its configuration. This lab unticked "private subnet" as a shortcut. Production uses a NAT gateway.
3. **Web client sign-in to an Entra-joined host needs one RDP property.** Without `targetisaadjoined:i:1` the host rejects the user name (0xC0000064 in the host log).
4. **The add-host wizard sets Intune enrolment back to No** each time you add a host. Read the review page before you press Create.
5. **A green policy status is not a working setting.** The Intune report said Succeeded before the setting had been shown to do anything. Test the outcome, not the report.

The first three belong in a checklist you run before the build starts: quota, outbound route, client and RDP properties.

## Lab shortcuts, and what production would change

This lab left public network access on for the host pool and the storage account, left shared key access on, and ran one host in one zone with no backup.

A production design would add:

- Private endpoints, with public access off, for the storage account and the host pool
- A NAT gateway or firewall with defined egress
- Two or more hosts across availability zones
- Premium file storage for profiles, with Azure Backup on the share
- Single sign-on (`enablerdsaadauth:i:1`) with a Conditional Access design
- Shared key access off
- Real compliance policies and Intune app deployment
- Monitoring: diagnostics and AVD Insights
- Image management, and the hosts created from infrastructure as code through a pipeline

## Not done in the portal wizard

Some steps sit outside the host pool wizard and are easy to miss:

- **Entra app registration** for the storage account: admin consent, and the `kdc_enable_cloud_group_sids` tag in the manifest.
- **Folder ACL** on the share root (CREATOR OWNER and the user group) through Manage access.
- **Host settings:** FSLogix `Enabled` and `VHDLocations`, and `LoadCredKeyFromProfile = 1`, delivered by a Run Command script.

## Teardown

Done the same evening, each object listed by name before it was removed:

1. The subscription-level role for the Azure Virtual Desktop service (scaling plan power on and off).
2. The resource group, checked afterwards with `az group exists`.
3. The Intune configuration policy and the Intune device record.
4. The Entra device record, both groups and the test user.
5. The licence seat bought for the test user.

## Terraform

To follow. The settings were captured before teardown and are being written up as Terraform. It will be added here once it has been applied and checked against a fresh build.
