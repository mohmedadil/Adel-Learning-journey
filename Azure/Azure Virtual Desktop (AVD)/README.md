# CloudMart — Azure Virtual Desktop + FSLogix

> Pooled Azure Virtual Desktop with Microsoft Entra ID–joined Windows multi-session hosts and FSLogix Profile Containers on Azure Files. Region: East US. Resource group: Adel-res.

## Results

| Capability | Status |
|---|---|
| Pooled host pool CloudMart-SH | Deployed |
| Session hosts cloudmart-0 and cloudmart-1 | Deployed |
| Entra ID join and AVD sign-in | Successful |
| Azure Files Entra Kerberos authentication | Successful on the working storage account |
| SMB read/write | Verified |
| FSLogix Profile Containers | Configured |
| VHDX profiles for cloudmart1 and cloudmart2 | Created |
| Cross-host roaming | Final validation pending |
| NTFS ACL hardening | Follow-up required |

## Architecture

| Component | Value |
|---|---|
| Resource group / region | Adel-res / East US |
| VNet | CloudMart-AVD-VNet (10.20.0.0/16) |
| Subnet | AVD-Subnet (10.20.1.0/24) |
| NAT Gateway / Public IP | CloudMart-AVD-NAT / CloudMart-AVD-NAT-PIP |
| Host pool | CloudMart-SH (Pooled, Breadth-first, max 2 sessions) |
| Session hosts | cloudmart-0, cloudmart-1 |
| VM size / OS disk | Standard_D2s_v5 / Standard SSD |
| Workspace | CloudMart-Workspace |
| Identity | Microsoft Entra ID Join |
| Azure Files share | fslogix-adel |
| Profile format | FSLogix VHDX |
| Authentication | Microsoft Entra Kerberos |

The resource group also contained avd-vm-0 and avd-vm-1. They are not the two session hosts documented here. Confirm host-pool membership before powering VMs on or off. Session hosts have no public IPs and no inbound ports; NAT Gateway is used for outbound connectivity only.

## AVD deployment

1. Created Adel-res in East US.
2. Created CloudMart-AVD-VNet with 10.20.0.0/16 and AVD-Subnet with 10.20.1.0/24.
3. Created a Standard Static Public IP and NAT Gateway, then associated the NAT Gateway with AVD-Subnet. This was required after the AVD DSC extension could not download its configuration package while outbound access was unavailable.
4. Created pooled host pool CloudMart-SH with Breadth-first load balancing, maximum session limit 2, and two Windows multi-session VMs joined to Microsoft Entra ID.
5. Created CloudMart-Workspace and associated the host pool's Desktop Application Group.
6. Assigned users to the Desktop Application Group.
7. Assigned Virtual Machine User Login on both session-host VMs.
8. Appended targetisaadjoined:i:1 to the host pool's existing Custom RDP Properties. Existing settings were preserved. AVD desktop sign-in then succeeded.

### Deployment issue: VM SKU

Standard_D2as_v5 was unavailable in East US (SkuNotAvailable). The deployment was retried with Standard_D2s_v5.

![Initial host-pool deployment attempt with unavailable SKU](screenshot/images/bandicam%202026-12-12%2016-54-27-926.jpg)

![Both final session hosts available](screenshot/images/bandicam%202026-12-12%2020-22-33-515.jpg)

![Host-pool overview](screenshot/images/bandicam%202026-12-12%2018-35-11-578.jpg)

![Desktop Application Group linked to workspace](screenshot/images/bandicam%202026-12-12%2019-40-11-478.jpg)

![Users assigned to the application group](screenshot/images/bandicam%202026-12-12%2019-40-14-352.jpg)

![Virtual Machine User Login role assignment](screenshot/images/bandicam%202026-12-12%2020-18-49-032.jpg)

![Custom RDP properties](screenshot/images/bandicam%202026-12-12%2020-17-43-145.jpg)

![AVD desktop session](screenshot/images/bandicam%202026-12-12%2019-48-36-774.jpg)

## FSLogix and Azure Files

### Windows and FSLogix prerequisites

The tested session-host OS reported Windows 11 24H2, build 26100, UBR 10251 (26100.10251). The product-name field may display Windows 10 Enterprise multi-session even though build 26100 belongs to the Windows 11 24H2 build family.

FSLogix Agent was verified on cloudmart-0: version 3.26.826.17182; service frxsvc was Running. Verify the agent and service independently on both hosts.

### First storage account: authentication blocker

The first account used a 100 GiB share named fslogix-profiles. Entra Kerberos was enabled and SMB share roles were assigned. TCP port 445 was reachable from cloudmart-0, but File Explorer displayed: “The system cannot contact a domain controller to service the authentication request.”

The app registration showed Microsoft Graph delegated permissions openid, profile, and User.Read without the required admin-consent state. The operator could not grant tenant-wide consent. This first storage account was not used for the successful profile test.

### Working storage account

The lab switched to an existing storage account in the same subscription that already had Entra Kerberos configured. Before use, the following were verified:

- Identity source: Microsoft Entra Kerberos enabled.
- Admin consent: granted.
- App manifest: kdc_enable_cloud_group_sids present.
- Operator permission: Owner inherited from subscription.
- Networking: enabled from all networks.

Identity-based access settings were not changed. Default share-level permission remained disabled.

**Documentation item:** The supplied notes identify the working storage account as <storage-account> but do not include its actual resource name. Replace this placeholder in the commands below with the real name before reuse. Do not use cloudmartfslogix177465; that was the first, blocked account.

### Share permissions and SMB validation

Created Azure Files share fslogix-adel and assigned Storage File Data SMB Share Contributor to cloudmart1. cloudmart2 was also able to create a profile.

In a normal, non-elevated PowerShell session signed in as the cloud-only user, these tests succeeded:

~~~powershell
klist get cifs/<storage-account>.file.core.windows.net
Get-ChildItem '\<storage-account>.file.core.windows.net\fslogix-adel' -ErrorAction Stop
New-Item -ItemType Directory -Path '\<storage-account>.file.core.windows.net\fslogix-adel\test'
~~~

The CIFS service ticket was retrieved and Azure Files read/write access succeeded.

![FSLogix and Azure Files evidence](screenshot/images/bandicam%202026-12-14%2011-57-40-167.jpg)

![FSLogix implementation evidence](screenshot/images/bandicam%202026-12-14%2013-00-55-273.jpg)

![FSLogix implementation evidence](screenshot/images/bandicam%202026-12-14%2013-01-32-238.jpg)

### Configure FSLogix on both session hosts

The following configuration was applied through Azure Portal → Virtual Machines → session host → Run command → RunPowerShellScript on each host. Replace <storage-account> with the working account name.

**Warning:** DeleteLocalProfileWhenVHDShouldApply can delete an existing local profile when the FSLogix profile should apply. Back up required local data first.

~~~powershell
$k = 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters'
$p = 'HKLM:\SOFTWARE\FSLogix\Profiles'
$a = 'HKLM:\Software\Policies\Microsoft\AzureADAccount'
foreach ($x in $k, $p, $a) {
    if (-not (Test-Path $x)) { New-Item $x -Force | Out-Null }
}
Set-ItemProperty $k CloudKerberosTicketRetrievalEnabled 1 -Type DWord
Set-ItemProperty $a LoadCredKeyFromProfile 1 -Type DWord
Set-ItemProperty $p Enabled 1 -Type DWord
Set-ItemProperty $p VHDLocations @('\\<storage-account>.file.core.windows.net\fslogix-adel') -Type MultiString
Set-ItemProperty $p VolumeType 'VHDX' -Type String
Set-ItemProperty $p SizeInMBs 30000 -Type DWord
Set-ItemProperty $p IsDynamic 1 -Type DWord
Set-ItemProperty $p DeleteLocalProfileWhenVHDShouldApply 1 -Type DWord
Set-ItemProperty $p FlipFlopProfileDirectoryName 1 -Type DWord
~~~

Restarted each session host after applying the configuration.

![FSLogix host configuration](screenshot/images/bandicam%202026-12-14%2014-45-00-260.jpg)

![FSLogix host configuration](screenshot/images/bandicam%202026-12-14%2014-48-11-609.jpg)

### VHDX creation and persistence

The Azure Files share showed:

| User | VHDX file | Session host |
|---|---|---|
| cloudmart2 | Profile_cloudmart2.VHDX | cloudmart-0 |
| cloudmart1 | Profile_cloudmart1.VHDX | cloudmart-1 |

![Profile VHDX files](screenshot/images/bandicam%202026-12-14%2014-48-59-299.jpg)

![FSLogix profile validation](screenshot/images/bandicam%202026-12-14%2014-56-04-294.jpg)

A desktop test file was created for cloudmart1 and read successfully after sign-out/sign-in on cloudmart-1.

**Still to verify:** deliberately direct the same user to cloudmart-0 and confirm the same file is available there. Profile creation and persistence on the tested host are demonstrated; the final cross-host roaming test is not complete.

![Profile persistence test](screenshot/images/bandicam%202026-12-14%2014-56-36-183.jpg)

![Additional FSLogix validation](screenshot/images/bandicam%202026-12-14%2015-46-23-931.jpg)

## Problems encountered

| Issue | Resolution / status |
|---|---|
| Standard_D2as_v5 unavailable in East US | Changed to Standard_D2s_v5 |
| AVD DSC extension download failed with outbound access disabled | Added NAT Gateway and Public IP |
| Application Group assignment authorization error | Used an account with role-assignment permission |
| Entra ID sign-in failure | Assigned Virtual Machine User Login and added targetisaadjoined:i:1 |
| First Azure Files account showed domain-controller error | Switched to a preconfigured account with Entra Kerberos and admin consent |
| CLI did not recognize sessionhost list command | Used Azure Portal → CloudMart-SH → Session hosts |
| Regional vCPU quota blocked another VM | A quota increase to at least 66 vCPUs was identified for that attempted deployment |

On the first storage account, dsregcmd showed AzureAdJoined = YES, DomainJoined = NO, and AzureAdPrt = YES. CloudKerberosTicketRetrievalEnabled was set to 1 and CloudTgt = YES appeared after reboot, but CIFS ticket retrieval for that first account still failed. The final working setup used a different, preconfigured storage account.

## Validation checklist

### AVD

- [x] Resource group, VNet, and subnet created.
- [x] NAT Gateway and Public IP configured.
- [x] Pooled host pool and two session hosts deployed.
- [x] Workspace and Desktop Application Group configured.
- [x] User assignments and VM sign-in permissions configured.
- [x] Entra ID RDP property configured.
- [x] Successful desktop sign-in.
- [x] Two simultaneous user sessions demonstrated.

![Two users signed in simultaneously](screenshot/images/bandicam%202026-12-12%2020-17-29-207.jpg)

![Active sessions on separate session hosts](screenshot/images/bandicam%202026-12-12%2020-21-19-995.jpg)

![Host-pool overview after validation](screenshot/images/bandicam%202026-12-12%2019-40-01-941.jpg)

### Azure Files and FSLogix

- [x] Working storage account identity source checked.
- [x] Entra Kerberos and admin consent verified on the working account.
- [x] Cloud-only group SID support setting observed in the app manifest.
- [x] CIFS service ticket retrieved.
- [x] Azure Files read/write access tested.
- [x] FSLogix configured on both session hosts.
- [x] Profile VHDX created for cloudmart1 and cloudmart2.
- [x] Desktop test file persisted through sign-out/sign-in on the tested host.
- [ ] Force a user onto the other session host and verify the same profile data.
- [ ] Harden and validate NTFS ACLs.

## Security and operational follow-ups

1. **Harden NTFS ACLs.** The SMB share role does not replace NTFS permissions. The supplied notes say NTFS permissions remain at their defaults. Apply least-privilege permissions suitable for cloud-only identities and validate access with both test users.
2. **Complete cross-host roaming validation.** Put the current host in drain mode, sign out, reconnect to the other host, and confirm the same desktop test file is available.
3. **Verify both hosts.** Check FSLogix Agent version and frxsvc state on each session host.
4. **Protect local profile data.** Back up required local data before enabling DeleteLocalProfileWhenVHDShouldApply.
5. **Record the working storage-account name.** Replace <storage-account> in reproduction commands with the actual name.
6. **Review storage networking.** The working account was observed as enabled from all networks. Reassess this setting if adapting the lab for production.

## Cost management

When idle, sign out of all AVD sessions, deallocate only the confirmed session-host VMs, verify power state, and review Cost Management. Deallocation stops VM compute charges, but managed disks, Azure Files, NAT Gateway, and the Public IP may continue to incur charges.

Do not delete the resource group, VNet, host pool, workspace, session-host VMs, or disks if the environment is intended to be resumed.

## Final outcome

The CloudMart lab demonstrates a pooled AVD environment with two Entra ID–joined Windows multi-session hosts, a published desktop workspace, and concurrent user sessions. Cloud-only users successfully authenticated to the working Azure Files share with Microsoft Entra Kerberos. FSLogix Profile Containers were configured and VHDX profiles were created for two users.

Profile creation and persistence on the tested host are demonstrated. Cross-host roaming and NTFS ACL hardening remain follow-up work before treating the design as production-ready.
