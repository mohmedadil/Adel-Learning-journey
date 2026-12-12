# CloudMart – Azure Virtual Desktop (AVD) Lab

> **Purpose:** Presentation-ready implementation record of the CloudMart Azure Virtual Desktop lab.  
> **Deployment method:** Azure Portal for resource creation and configuration; Azure CLI (Bash) for inspection, validation, and VM power management.  
> **Region:** East US (`eastus`)  
> **Resource Group:** `Adel-res`

---

## 1. Project objective

Deploy a pooled Azure Virtual Desktop environment with two Windows multi-session session hosts, publish a desktop through an AVD Workspace, assign user access, and successfully connect to a desktop session.

## 2. Final architecture and resource inventory

| Component | Value |
|---|---|
| Subscription resource group | `Adel-res` |
| Azure region | East US (`eastus`) |
| Virtual Network | `CloudMart-AVD-VNet` |
| VNet address space | `10.20.0.0/16` |
| Subnet | `AVD-Subnet` |
| Subnet address range | `10.20.1.0/24` |
| Host Pool | `CloudMart-SH` |
| Host Pool type | Pooled |
| Load balancing | Breadth-first |
| Maximum sessions | 2 |
| Session hosts | 2 |
| VM size selected after SKU issue | `Standard_D2s_v5` |
| VM disk | Standard SSD |
| VM public IP / inbound ports | No public IP; no inbound ports opened |
| Workspace | `CloudMart-Workspace` |
| Identity configuration | Microsoft Entra ID Join |
| Outbound connectivity | NAT Gateway associated with `AVD-Subnet` |

### VM inventory note

A CLI inventory showed four VMs in `Adel-res`:

- `avd-vm-0`
- `avd-vm-1`
- `cloudmart-0`
- `cloudmart-1`

The AVD portal showed two healthy session hosts in `CloudMart-SH`. Do not assume all four VMs are AVD session hosts. Use the names shown under **CloudMart-SH → Session hosts** to identify the two AVD machines before starting or deallocating them.

---

## 3. Deployment steps

### Step 1 – Create the resource group

In Azure Portal:

1. Open **Resource groups**.
2. Select **Create**.
3. Select the subscription.
4. Enter resource group name `Adel-res`.
5. Select region **East US**.
6. Select **Review + create**, then **Create**.

### Step 2 – Create the Virtual Network and subnet

In Azure Portal:

1. Open **Virtual networks** → **Create**.
2. Select resource group `Adel-res`.
3. Set the VNet name to `CloudMart-AVD-VNet`.
4. Select region **East US**.
5. Set the address space to `10.20.0.0/16`.
6. Create subnet `AVD-Subnet` with address range `10.20.1.0/24`.
7. Review and create the VNet.

![Virtual network validation passed](screenshot/images/bandicam_2026-12-12_16-45-27-172.jpg)

### Step 3 – Configure outbound internet connectivity using NAT Gateway

The session-host subnet initially had no NAT Gateway and `defaultOutboundAccess` was `false`. The AVD VM extension later failed to download its configuration package, so explicit outbound connectivity was configured.

In Azure Portal:

1. Create a **Standard, Static** Public IP address named `CloudMart-AVD-NAT-PIP`.
2. Create a NAT Gateway named `CloudMart-AVD-NAT`.
3. Use the same region as the VNet (East US).
4. Associate the Public IP with the NAT Gateway.
5. Open the NAT Gateway's **Subnet association** settings.
6. Associate it with `CloudMart-AVD-VNet` → `AVD-Subnet`.

**Important:** A NAT Gateway provides outbound connectivity. It does not provide unsolicited inbound access to the VMs and is not a reason to expose RDP publicly.

### Step 4 – Create the AVD Host Pool and session-host VMs

In Azure Portal:

1. Search for **Azure Virtual Desktop**.
2. Open **Host pools** → **Create**.
3. Select resource group `Adel-res` and region **East US**.
4. Set host pool name to `CloudMart-SH`.
5. Choose **Pooled** host pool type.
6. Choose **Breadth-first** load balancing.
7. Set maximum session limit to `2`.
8. Configure the session-host deployment for **2** Windows multi-session VMs.
9. Select VNet `CloudMart-AVD-VNet` and subnet `AVD-Subnet`.
10. Configure the session hosts for **Microsoft Entra ID Join**.
11. Keep the VMs without public IP addresses and do not open inbound ports.
12. Use Standard SSD for the OS disk.
13. Complete validation and create the host pool and session hosts.

**VM size deployment issue:** The initial size `Standard_D2as_v5` was unavailable in East US. The deployment returned `SkuNotAvailable`. The selected size was changed to `Standard_D2s_v5`, and deployment continued.

![First attempt: host pool review with Standard_D2as_v5](screenshot/images/bandicam_2026-12-12_16-54-27-926.jpg)

![Final session hosts: both available](screenshot/images/bandicam_2026-12-12_20-22-33-515.jpg)

![Host pool overview: two machines can connect](screenshot/images/bandicam_2026-12-12_18-35-11-578.jpg)

### Step 5 – Create the Workspace

In Azure Portal:

1. Open **Azure Virtual Desktop** → **Workspaces**.
2. Select **Create**.
3. Choose resource group `Adel-res` and region **East US**.
4. Set workspace name to `CloudMart-Workspace`.
5. Create the Workspace.

### Step 6 – Associate the Desktop Application Group with the Workspace

1. Open `CloudMart-Workspace`.
2. Select **Application groups**.
3. Select **Add**.
4. Choose the Desktop Application Group belonging to host pool `CloudMart-SH`.
5. Save the association.

![Desktop application group linked to the workspace](screenshot/images/bandicam_2026-12-12_19-40-11-478.jpg)

### Step 7 – Add users to the Desktop Application Group

1. Open the Desktop Application Group associated with `CloudMart-SH`.
2. Open **Assignments**.
3. Select **Add**.
4. Select the required Microsoft Entra ID user accounts.
5. Save the assignments.

![CloudMart users in Microsoft Entra ID](screenshot/images/bandicam_2026-12-12_20-20-05-539.jpg)

![Users assigned to the application group](screenshot/images/bandicam_2026-12-12_19-40-14-352.jpg)

The account performing the assignment needs sufficient Azure RBAC permissions to create role assignments. If the portal reports an authorization error, an administrator with the appropriate role-assignment permission must perform the assignment.

### Step 8 – Assign VM sign-in permission

The user needs both AVD application access and permission to sign in to the session-host VMs.

For **each of the two AVD session-host VMs**:

1. Open the VM in Azure Portal.
2. Select **Access control (IAM)**.
3. Select **Add** → **Add role assignment**.
4. Search for and select `Virtual Machine User Login`.
5. Select **Next**.
6. Select **User, group, or service principal**.
7. Select the test user (the account used in this lab was `cloudmart5@gbgacademy.cloud`).
8. Select **Review + assign**.

![Adding the Virtual Machine User Login role on avd-vm-0](screenshot/images/bandicam_2026-12-12_20-18-49-032.jpg)

The two roles have different purposes:

- `Desktop Virtualization User`: allows the user to access the assigned AVD desktop/application group.
- `Virtual Machine User Login`: allows the user to sign in to the session-host VM.

### Step 9 – Configure Custom RDP Properties for Entra ID joined session hosts

The first connection attempt reached the Windows sign-in screen but failed even though the password was believed to be correct.

In Azure Portal:

1. Open host pool `CloudMart-SH`.
2. Open **RDP Properties**.
3. Locate **Custom RDP Properties**.
4. Preserve the existing properties.
5. Append this property:

```text
targetisaadjoined:i:1
```

The existing properties included:

```text
drivestoredirect:s:;
usbdevicestoredirect:s:;
redirectclipboard:i:0;
redirectprinters:i:0;
audiomode:i:0;
videoplaybackmode:i:1;
devicestoredirect:s:*;
redirectcomports:i:1;
redirectsmartcards:i:1;
enablecredsspsupport:i:1;
redirectwebauthn:i:1;
use multimon:i:1
```

The new property was appended to the existing Custom RDP Properties; the existing settings were not intentionally removed.

6. Save the RDP Properties.

![Custom RDP properties saved](screenshot/images/bandicam_2026-12-12_20-17-43-145.jpg)
7. Sign out of the web client / Windows App and reconnect.

**Result:** The desktop session opened successfully after this setting was added.

![SessionDesktop in Windows App](screenshot/images/bandicam_2026-12-12_19-48-36-774.jpg)

![Signed in to the desktop as cloudmart1](screenshot/images/bandicam_2026-12-12_20-17-13-914.jpg)

---

## 4. Azure CLI commands used during the lab

The following commands are the CLI commands preserved in the lab conversation. Resource creation/configuration above was performed through the Azure Portal; commands are not invented for steps where the exact CLI command was not recorded.

### 4.1 List VMs and their power states

```bash
az vm list \
  --resource-group Adel-res \
  --show-details \
  --query "[].{Name:name,State:powerState,Location:location}" \
  -o table
```

The VM inventory included `avd-vm-0`, `avd-vm-1`, `cloudmart-0`, and `cloudmart-1`, all shown as running at the time of that check.

### 4.2 List the AVD host pools

The `desktopvirtualization` CLI extension was required. Azure CLI prompted to install it when the command was first used.

```bash
az desktopvirtualization hostpool list \
  -g Adel-res \
  --query "[].{Name:name,State:provisioningState,Type:hostPoolType}" \
  -o table
```

Observed host pool:

```text
Name          Type
------------  -----
CloudMart-SH  Pooled
```

### 4.3 Attempt to list session hosts using the CLI

This command was attempted but was not recognized by the installed CLI version:

```bash
az desktopvirtualization sessionhost list \
  --resource-group Adel-res \
  --host-pool-name CloudMart-SH \
  --query "[].{Name:name,Status:status,UpdateState:allowNewSession}" \
  -o table
```

Error received:

```text
'sessionhost' is misspelled or not recognized by the system.
```

The session-host health was therefore checked in the Azure Portal under **CloudMart-SH → Session hosts**. The portal showed two healthy/connectable hosts.

### 4.4 Inspect host-pool details

```bash
az desktopvirtualization hostpool show \
  --resource-group Adel-res \
  --name CloudMart-SH \
  -o json
```

A query for `provisioningState` and `sessionHostManagementType` returned null values in the attempted projection, so those nulls were not treated as proof that the host pool was unhealthy. The Azure Portal was used for the health check.

### 4.5 Deallocate VMs to reduce compute cost

Only deallocate the two VMs confirmed to be the AVD session hosts. The four-VM list in the resource group also contained non-AVD names.

For a specific VM:

```bash
az vm deallocate \
  --resource-group Adel-res \
  --name <VM_NAME>
```

A loop was also used to deallocate the four VMs that were present in the resource group at that time:

```bash
for vm in avd-vm-0 avd-vm-1 cloudmart-0 cloudmart-1
do
  echo "Deallocating $vm..."
  az vm deallocate \
    --resource-group Adel-res \
    --name "$vm"
done
```

**Use that loop only if all four VMs are intended to be stopped.** For this AVD lab, identify the two session-host VM names in the host pool first.

### 4.6 Verify VM power states after deallocation

```bash
az vm list \
  --resource-group Adel-res \
  --show-details \
  --query "[].{Name:name,State:powerState}" \
  -o table
```

Expected state for a deallocated VM:

```text
VM deallocated
```

### 4.7 Optional: inspect VM SKU availability

The initial deployment failed because `Standard_D2as_v5` was unavailable in East US. The following command can be used to inspect available sizes in the region:

```bash
az vm list-skus \
  --location eastus \
  --resource-type virtualMachines \
  --query "[?name=='Standard_D2s_v5' || name=='Standard_D2as_v5'].{Name:name,Restrictions:restrictions}" \
  -o table
```

---

## 5. Problems encountered and fixes

| Problem | Cause / observation | Resolution |
|---|---|---|
| `SkuNotAvailable` for `Standard_D2as_v5` | Selected VM SKU was unavailable in East US | Changed VM size to `Standard_D2s_v5` |
| `Microsoft.PowerShell.DSC` extension failed | Could not download the AVD configuration ZIP from the WVD storage endpoint; subnet had no NAT Gateway and `defaultOutboundAccess` was false | Created Standard Static Public IP and NAT Gateway, then associated NAT Gateway with `AVD-Subnet` |
| Application Group user assignment failed | Signed-in account did not have permission to create the role assignment | Used an account with appropriate role-assignment permissions / administrator assistance |
| Windows sign-in failed | User reached Windows sign-in but could not complete sign-in | Assigned `Virtual Machine User Login` on both session-host VMs and added `targetisaadjoined:i:1` to the host pool Custom RDP Properties |
| CLI session-host list command not recognized | The installed CLI version did not recognize `az desktopvirtualization sessionhost list` | Checked host health through the Azure Portal |

### AVD extension error detail

The extension reported `VMExtensionProvisioningError` for `Microsoft.PowerShell.DSC` and failed to download:

```text
https://wvdportalstorageblob.blob.core.windows.net/galleryartifacts/Configuration_1.0.03607.1693.zip
```

The network investigation found:

- `defaultOutboundAccess: false`
- No NAT Gateway associated with the subnet at that point
- No NSG and no route table associated with the subnet at that point

The NAT Gateway was then configured to provide outbound connectivity.

---

## 6. Final validation checklist

- [x] Resource group and VNet created.
- [x] AVD subnet created.
- [x] NAT Gateway and Public IP configured for outbound connectivity.
- [x] Pooled host pool `CloudMart-SH` created.
- [x] Two session hosts registered.
- [x] Workspace `CloudMart-Workspace` created.
- [x] Desktop Application Group associated with the Workspace.
- [x] User accounts assigned to the Application Group.
- [x] `Virtual Machine User Login` assigned on both session-host VMs to the test user.
- [x] `targetisaadjoined:i:1` added to Custom RDP Properties.
- [x] Successful connection to the AVD desktop session.

![Two users signed in at the same time](screenshot/images/bandicam_2026-12-12_20-17-29-207.jpg)

![Active sessions on two different session hosts](screenshot/images/bandicam_2026-12-12_20-21-19-995.jpg)

![Host pool overview after validation](screenshot/images/bandicam_2026-12-12_19-40-01-941.jpg)

## 7. Cost management and shutdown

When the lab is not being used:

1. Sign out of the AVD desktop session.
2. Deallocate the session-host VMs.
3. Verify their power states using the CLI command in section 4.6.

**Cost reminder:** VM deallocation stops compute charges for the VM, but managed disks continue to incur charges. NAT Gateway and its Public IP may also continue to incur charges while provisioned. Review Cost Management before leaving the lab idle.

Do not delete the VNet, host pool, workspace, session-host VMs, or disks if you intend to resume the lab later.

---

## 8. Final outcome

The CloudMart AVD environment was deployed in East US with a pooled host pool and two session hosts. The Desktop Application Group was associated with the workspace, user access and VM sign-in permissions were configured, and the Microsoft Entra ID joined desktop session was successfully opened through the web client.
