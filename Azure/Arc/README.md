# Azure Arc Hybrid Infrastructure Lab

### Nested Hyper-V, Windows & Linux Server Onboarding, and SSH Access Through Azure Arc

> **Environment:** Lab (Azure-hosted nested virtualization). This is a learning project, not a production deployment.
>
> **Status:** Completed. Both servers are connected to Azure Arc, the Hybrid Connectivity endpoint and SSH service were configured, and an interactive SSH session to the Ubuntu server through Azure Arc (`az ssh arc`) was verified (see [Validation & Final Results](#7-validation--final-results)).

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture Overview](#2-architecture-overview)
3. [Implementation Steps](#3-implementation-steps)
   - [Phase 1: Hyper-V Host and Nested VMs](#phase-1--hyper-v-host-and-nested-vms)
   - [Phase 2: Guest Networking (Internal Switch + NAT)](#phase-2--guest-networking-internal-switch--nat)
   - [Phase 3: Azure Arc Onboarding](#phase-3--azure-arc-onboarding)
   - [Phase 4: Azure Arc SSH Configuration](#phase-4--azure-arc-ssh-configuration)
4. [Troubleshooting & Challenges](#4-troubleshooting--challenges)
5. [Security Considerations](#5-security-considerations)
6. [Why Azure Arc?](#6-why-azure-arc)
7. [Validation & Final Results](#7-validation--final-results)
8. [Key Technical Skills Demonstrated](#8-key-technical-skills-demonstrated)
9. [Optional Next Steps](#9-optional-next-steps)
10. [Conclusion](#10-conclusion)
11. [References](#references)

---

## 1. Project Overview

This lab builds a small hybrid environment with Microsoft Azure and Azure Arc. A Windows Server VM running in Azure acts as a Hyper-V host. Two nested guest VMs (Windows Server and Ubuntu Linux) run on it and are onboarded **independently** to Azure Arc, as if they were servers outside Azure.

After onboarding, Azure Arc Hybrid Connectivity was configured on the Ubuntu server so that it can be reached over SSH **through Azure Arc**, without exposing SSH to the public internet.

### Objectives

- Build a nested virtualization environment with Hyper-V.
- Configure internal networking with NAT for the guest machines.
- Onboard a Windows Server and an Ubuntu server to Azure Arc as separate resources.
- Configure the Hybrid Connectivity endpoint and SSH service for the Ubuntu Arc resource.
- Diagnose and resolve onboarding and REST/CLI configuration issues.

### Scenario

Servers running outside Azure (on-premises, edge, other clouds) are hard to manage and reach remotely without opening inbound ports. Azure Arc projects those servers into Azure so they can be managed centrally, and Arc SSH gives a remote-access path that does not require a public SSH endpoint. The nested Hyper-V setup here stands in for an on-premises environment.

### Technologies Used

| Area | Technologies |
|---|---|
| Cloud | Microsoft Azure, Azure Arc-enabled servers, Azure Hybrid Connectivity |
| Virtualization | Hyper-V (nested), Internal Virtual Switch, NAT |
| Operating Systems | Windows Server 2025 Datacenter (host), Windows Server 2022 Standard Evaluation (guest), Ubuntu 26.04 LTS (guest) |
| Tooling | Azure CLI 2.94.0, Azure CLI `ssh` extension 2.0.9, PowerShell, WinGet, Azure Resource Manager REST API |
| Agent | Azure Connected Machine Agent `1.70.03595.1654` (Ubuntu) |

---

## 2. Architecture Overview

### Environment Details

| Component | Value |
|---|---|
| Azure resource group | `team-1-arc` |
| Azure region (host VM) | Austria East |
| Host VM size | Standard B2as_v2 (x64) |
| Arc resource location (Ubuntu) | Australia East, as shown in the portal. [Information Required: confirm; differs from the host VM region] |
| Hyper-V host (Azure VM) | `team-1-hyper-v`, Windows Server 2025 Datacenter |
| Windows guest | Hyper-V VM name `Win 11`, OS Windows Server 2022 Standard Evaluation, hostname `WIN-27OAKMC7OQF` |
| Ubuntu guest | Ubuntu 26.04 LTS, hostname `ma-Virtual-Machine`, user `ma` |
| Guest network | `192.168.100.0/24` |
| Gateway (Hyper-V host) | `192.168.100.1` |
| Windows guest IP | `192.168.100.10` |
| Ubuntu guest IP | `192.168.100.11` |

### Diagram

```text
                  Microsoft Azure
                         |
              Resource Group: team-1-arc
                         |
            Azure VM: team-1-hyper-v
            (Windows Server 2025, Hyper-V)
                         |
              Internal vSwitch + NAT
                192.168.100.0/24
                         |
          +--------------+--------------+
          |                             |
   Windows Server 2022            Ubuntu 26.04 LTS
   192.168.100.10                 192.168.100.11
          |                             |
          +--------------+--------------+
                         |
              Outbound internet (NAT)
                         |
                    Azure Arc
                         |
          +--------------+--------------+
          |                             |
  Windows Arc resource          Ubuntu Arc resource
                                        |
                              Hybrid Connectivity
                              (default endpoint, SSH)
```

### Component Roles

| Component | Role |
|---|---|
| Azure Windows VM | Hosts the Hyper-V role and the nested guests |
| Internal vSwitch + NAT | Gives the guests a private subnet and outbound internet access |
| Azure Connected Machine Agent | Registers each guest in Azure Arc and keeps it connected |
| Hybrid Connectivity endpoint (`default`) | Azure-side resource that enables Arc connectivity for the Ubuntu server |
| SSH service configuration (port 22) | Declares SSH as a service reachable through that endpoint |
| Azure CLI + `ssh` extension (Windows client) | Used to configure the endpoint and to initiate the SSH session |

**Communication flow:** the guests reach Azure outbound through the NAT network. The Connected Machine Agent maintains the Arc connection, and `az ssh arc` is intended to reach the Ubuntu server over that Arc connection rather than over a public IP.

---

## 3. Implementation Steps

> Screenshots are stored in the [`ScreenShot/`](./ScreenShot/) subfolder.

### Phase 1 – Hyper-V Host and Nested VMs

#### 1.1 Prepare the Azure VM

A Windows Server 2025 Datacenter Azure VM (`team-1-hyper-v`) was used as the Hyper-V host. Nested virtualization requires a compatible VM configuration; the initial configuration did not expose the required capabilities and was changed to a compatible one (see [Troubleshooting 4.1](#41-hyper-v-nested-virtualization-not-available-on-the-initial-vm-configuration)).

**VM size (from the creation review page):** Standard B2as_v2, x64, availability zone 1.

![Azure VM review page for team-1-hyper-v](./ScreenShot/01-azure-vm-review.png)

*Figure 1: Create-VM review page for `team-1-hyper-v`: Windows Server 2025 Datacenter, Standard B2as_v2, Austria East, RDP (3389) open. The portal warns that open RDP is only recommended for testing.*

#### 1.2 Install the Hyper-V role

Connected to the Azure VM over RDP and ran in an elevated PowerShell session:

```powershell
Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
```

After the restart, the role was verified:

```powershell
Get-WindowsFeature Hyper-V
```

**Why:** Hyper-V is the virtualization layer that hosts the nested Windows and Linux guests.

#### 1.3 Create the nested guest VMs

Two guests were created in Hyper-V:

| Guest | Detail |
|---|---|
| Windows | Hyper-V VM name `Win 11` (1500 MB assigned memory), OS Windows Server 2022 Standard Evaluation |
| Linux | Hyper-V VM name `Linux` (2500 MB assigned memory), Ubuntu 26.04 LTS, hostname `ma-Virtual-Machine` |

![Hyper-V Manager with both guests running, and Azure Arc machines list](./ScreenShot/03-hyperv-manager-and-arc-machines.png)

*Figure 2: Hyper-V Manager (over RDP to `TEAM-1-HYPER-V`) shows `Linux` and `Win 11` both Running. Behind it, Azure Arc → Machines (resource group `team-1-arc`) lists `ma-Virtual-Machine` and `WIN-27OAKMC7OQF`.*

---

### Phase 2 – Guest Networking (Internal Switch + NAT)

An **Internal Virtual Switch** with **NAT** was configured so both guests have outbound internet access, which the Azure Connected Machine Agent needs.

| Setting | Value |
|---|---|
| Subnet | `192.168.100.0/24` |
| Default gateway (host) | `192.168.100.1` |
| Windows guest | `192.168.100.10` |
| Ubuntu guest | `192.168.100.11` |

> The exact commands used to create the switch and NAT were not provided. [Information Required]

**Verification:** outbound connectivity was confirmed on both guests before onboarding.

```bash
# Ubuntu
ping -c 4 8.8.8.8
ping -c 4 google.com
```

```powershell
# Windows
ping 8.8.8.8
```

---

### Phase 3 – Azure Arc Onboarding

#### 3.1 Resource provider check

In **Azure Portal → Subscriptions → Resource providers**, `Microsoft.HybridConnectivity` was confirmed as **Registered**. This provider is required for the SSH-over-Arc configuration in Phase 4.

```text
Microsoft.HybridConnectivity = Registered
```

> Whether it was registered manually or was already registered: [Information Required]

#### 3.2 Onboard the Windows Server guest

**Target:** Windows Server 2022 Standard Evaluation (`WIN-27OAKMC7OQF`).

1. Opened an elevated 64-bit PowerShell session on the guest and verified the OS and hostname:

   ```powershell
   Get-CimInstance Win32_OperatingSystem | Select-Object Caption, Version
   hostname
   ```

2. In Azure Portal: **Azure Arc → Machines → Onboard/Create → Onboard existing machines**. Selected the subscription, resource group `team-1-arc`, a region [Information Required: region selected], operating system **Windows**, and a connectivity method, then downloaded the generated onboarding script.
   > Connectivity method selected: [Information Required]
3. Copied the script to the guest and ran it from an elevated PowerShell session. The script installs the Azure Connected Machine Agent and connects the server to Azure Arc, with Azure authentication completed during the run.
4. Verified the agent service:

   ```powershell
   Get-Service himds
   ```

5. Verified in **Azure Arc → Machines** that the Windows server shows **Connected**.

![Windows guest connected in Azure Arc](./ScreenShot/10-windows-arc-connected.png)

*Figure 3: `WIN-27OAKMC7OQF` shows **Connected** under Arc agent status in resource group `team-1-arc`. The RDP session to `team-1-hyper-v` shows the `Win 11` guest desktop with the downloaded onboarding script.*

**Result:** Windows Server onboarded as an Azure Arc-enabled server.

#### 3.3 Onboard the Ubuntu Linux guest

**Target:** Ubuntu 26.04 LTS (`ma-Virtual-Machine`).

1. Verified the system and connectivity:

   ```bash
   hostname
   cat /etc/os-release
   ping -c 4 google.com
   ```

2. Installed download utilities:

   ```bash
   sudo apt update
   sudo apt install curl wget -y
   ```

3. Downloaded and ran the Azure Connected Machine Agent installation script:

   ```bash
   wget https://aka.ms/azcmagent -O ~/Install_linux_azcmagent.sh
   bash ~/Install_linux_azcmagent.sh
   ```

4. The installation was initially rejected because the guest detected Azure VM metadata; this was worked around for the lab (see [Troubleshooting 4.2](#42-ubuntu-guest-detected-azure-vm-metadata-agent-install-rejected)).
5. Completed the Arc connection using the Azure Portal-generated Linux onboarding script.
6. Verified the agent and connection status:

   ```bash
   azcmagent version
   sudo azcmagent show
   ```

   Installed agent version: `1.70.03595.1654`.

7. Verified in **Azure Arc → Machines** that `ma-Virtual-Machine` shows **Connected**.

> Evidence: both Arc resources are listed in Figure 2; the Ubuntu resource's **Connected** status, agent version `1.70.03595.1654`, and OS (Ubuntu 26.04.1 LTS) are visible in Figure 4.

**Result:** Ubuntu onboarded as a separate Azure Arc-enabled server in the same resource group.

---

### Phase 4 – Azure Arc SSH Configuration

Target Arc resource: `ma-Virtual-Machine`. Linux account: `ma`.

#### 4.1 Verify SSH on Ubuntu

Azure Arc provides the connectivity path, but the target still needs a running SSH daemon.

```bash
sudo systemctl status ssh
sudo ss -tlnp | grep ':22'
```

> Whether `openssh-server` was already installed or had to be installed (`sudo apt install openssh-server -y`, `sudo systemctl enable --now ssh`): [Information Required]

#### 4.2 Install Azure CLI on the Windows client

Azure CLI is used to create the connectivity resources and to start the SSH session.

```powershell
winget install --exact --id Microsoft.AzureCLI
```

Installed version: `2.94.0`. The current PowerShell session could not find `az` on PATH, so the full path to `az.cmd` was used for all later commands (see [Troubleshooting 4.4](#44-azure-cli-not-recognized-after-installation)):

```powershell
& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" version
```

#### 4.3 Authenticate and select the subscription

```powershell
& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" login
& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" account set --subscription "<SUBSCRIPTION_ID>"
```

#### 4.4 Create the default Hybrid Connectivity endpoint

The `default` endpoint enables Arc connectivity for the target server. The request body is written to a file first, because inline JSON caused errors in PowerShell (see [Troubleshooting 4.5 and 4.6](#45-unsupportedmediatype-on-az-rest)).

```powershell
Set-Content -Path "$env:TEMP\endpoint.json" `
  -Value '{"properties":{"type":"default"}}' `
  -Encoding ascii

& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" rest `
  --method put `
  --uri "https://management.azure.com/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/team-1-arc/providers/Microsoft.HybridCompute/machines/ma-Virtual-Machine/providers/Microsoft.HybridConnectivity/endpoints/default?api-version=2023-03-15" `
  --headers "Content-Type=application/json" `
  --body "@$env:TEMP\endpoint.json"
```

**Verified result:**

```json
{
  "name": "default",
  "properties": {
    "provisioningState": "Succeeded",
    "type": "default"
  }
}
```

#### 4.5 Configure the SSH service on the endpoint

```powershell
Set-Content -Path "$env:TEMP\ssh-config.json" `
  -Value '{"properties":{"serviceName":"SSH","port":22}}' `
  -Encoding ascii

& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" rest `
  --method put `
  --uri "https://management.azure.com/subscriptions/<SUBSCRIPTION_ID>/resourceGroups/team-1-arc/providers/Microsoft.HybridCompute/machines/ma-Virtual-Machine/providers/Microsoft.HybridConnectivity/endpoints/default/serviceconfigurations/SSH?api-version=2023-03-15" `
  --headers "Content-Type=application/json" `
  --body "@$env:TEMP\ssh-config.json"
```

**Why:** registers SSH (port 22) as a service available through the Arc connectivity endpoint.

**Status:** request submitted. Response output: [Information Required]

#### 4.6 Install the Azure CLI SSH extension

```powershell
& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" extension add --name ssh --upgrade
& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" extension show --name ssh --query version -o tsv
```

**Verified version:** `2.0.9`

#### 4.7 Initiate the SSH session

```powershell
& "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" ssh arc `
  --resource-group team-1-arc `
  --name ma-Virtual-Machine `
  --local-user ma
```

**Result: successful.** The session in Figure 4 shows:

- The `az ssh arc` command running from PowerShell with `--resource-group team-1-arc --name ma-Virtual-Machine --local-user ma`.
- The Azure CLI installing the SSH Connectivity Proxy on first use, and a notice that `az ssh arc` commands on extension versions below 2.0.4 no longer work (the installed extension is 2.0.9).
- The first-connection host key prompt (`ED25519`), answered `yes`, followed by a password prompt for user `ma`.
- The Ubuntu 26.04.1 LTS welcome banner, the prompt `ma@ma-Virtual-Machine:~$`, and `whoami` returning `ma`.

![Successful az ssh arc session to ma-Virtual-Machine](./ScreenShot/19-arc-ssh-session.png)

*Figure 4: Successful interactive SSH login to the Ubuntu server through Azure Arc. In the portal behind the terminal, `ma-Virtual-Machine` shows status **Connected**, agent version `1.70.03595.1654`, and resource group `team-1-arc`.*

---

## 4. Troubleshooting & Challenges

Format: **Problem → Cause → Solution → Verification.** Items marked [Information Required] could not be completed from the notes provided.

### 4.1 Hyper-V nested virtualization not available on the initial VM configuration

- **Problem:** The initial Azure VM configuration did not expose the virtualization capabilities Hyper-V needs.
- **Cause:** The VM configuration was not compatible with nested virtualization.
- **Solution:** Reviewed the VM configuration and switched to a compatible one. The host VM's review page shows Standard B2as_v2 (Figure 1). [Information Required: original size, and confirm B2as_v2 is the compatible one]
- **Verification:** Hyper-V was installed and both guests ran. [Information Required: exact check performed]

### 4.2 Ubuntu guest detected Azure VM metadata; agent install rejected

- **Problem:** The Azure Connected Machine Agent installation script treated the Ubuntu guest as an Azure VM and rejected standard onboarding.
- **Cause:** The nested guest could reach the Azure Instance Metadata Service (IMDS) of the Hyper-V host's Azure VM, so the metadata returned described the host.
- **Investigation:**

  ```bash
  curl -sS --max-time 3 \
    -H Metadata:true \
    "http://169.254.169.254/metadata/instance?api-version=2021-02-01"
  ```

  The response exposed metadata belonging to the Azure Hyper-V host.
- **Solution:** A lab-specific test-mode workaround was applied on the Ubuntu guest so the agent would not treat it as a directly hosted Azure VM, and onboarding was then completed. [Information Required: exact workaround/commands used]
- **Verification:** Agent connected and the machine appeared as **Connected** in Azure Arc (`sudo azcmagent show`, Azure Portal).
- **Note:** This workaround is specific to this nested lab. It is not a production onboarding procedure; real non-Azure servers should use the standard Arc onboarding workflow.

### 4.3 Agent already installed / machine already connected

- **Problem:** Re-running the installer returned:

  ```text
  azcmagent is already the newest version
  ```

  and onboarding returned:

  ```text
  Machine is already connected
  AZCM0067: Machine Already Connected
  ```

- **Cause:** The agent was already installed and the Ubuntu machine was already registered in Azure Arc.
- **Solution:** Did not repeat registration. Verified the existing installation and connection instead.
- **Verification:** `azcmagent version`, `sudo azcmagent show`, and the **Connected** status in Azure Arc → Machines.

### 4.4 Azure CLI not recognized after installation

- **Problem:** Azure CLI was not available at first on the Windows client; after installing it with WinGet, PowerShell returned:

  ```text
  az : The term 'az' is not recognized
  ```

- **Cause:** Azure CLI was installed, but the executable was not available through PATH in the current session.
- **Solution:** Used the full path to `az.cmd` for all Azure CLI commands.
- **Verification:**

  ```powershell
  Test-Path "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd"   # True
  & "C:\Program Files\Microsoft SDKs\Azure\CLI2\wbin\az.cmd" version
  ```

### 4.5 `UnsupportedMediaType` on `az rest`

- **Problem:** The REST request failed with `UnsupportedMediaType`.
- **Cause:** The request did not include a JSON content type.
- **Solution:** Added `--headers "Content-Type=application/json"`.
- **Verification:** The next request returned `provisioningState: Succeeded`.

### 4.6 `InvalidRequestContent` on `az rest`

- **Problem:** The REST request failed with `InvalidRequestContent`.
- **Cause:** PowerShell passed the inline JSON body in an unexpected format (quoting).
- **Solution:** Wrote the JSON to a temporary file and passed it with `--body "@$env:TEMP\endpoint.json"`.
- **Verification:** The endpoint request returned `"provisioningState": "Succeeded"`.

### 4.7 Command syntax error after switching to `az.cmd`

- **Problem:** A command failed because `az` was typed twice after invoking `az.cmd`.
- **Cause:** Duplicated `az` in the command line. [Information Required: exact error message]
- **Solution:** Corrected the command to `az.cmd rest ...`.
- **Verification:** The corrected command ran successfully.

### 4.8 Guest internet connectivity

- **Problem:** Guests initially had connectivity issues.
- **Cause:** Guest network configuration needed adjustment.
- **Solution:** Configured an Internal Virtual Switch with NAT.
- **Verification:** Outbound connectivity confirmed with `ping` on both guests.

### Lesson: JSON bodies in PowerShell

For `az rest` in Windows PowerShell, put the JSON body in a file and pass `--body "@file"`. It avoids quoting problems and is easier to reuse and review.

---

## 5. Security Considerations

- Do not open SSH port 22 to the public internet to make Arc SSH work.
- Lab observation: the host VM was created with RDP (3389) open to the internet (Figure 1), and the SSH login used password authentication (Figure 4). Both are acceptable for a short-lived lab only; in real environments restrict RDP (NSG rules or just-in-time access) and prefer SSH keys.
- Keep the SSH daemon enabled and properly secured; Arc provides the path, not the service.
- Use dedicated Linux accounts and least-privilege Azure RBAC on the target server.
- Do not commit subscription IDs, tenant IDs, credentials, or onboarding scripts containing secrets to GitHub (this README uses placeholders).
- Keep the Connected Machine Agent and Azure CLI extensions up to date.
- Do not copy the nested-lab metadata workaround (4.2) into production.

---

## 6. Why Azure Arc?

| Capability | What it offers |
|---|---|
| Centralized management | Windows and Linux servers outside Azure managed from the Azure portal |
| Secure remote access | Arc SSH avoids a public IP or an exposed port 22 |
| Update management | Azure Update Manager for patch assessment |
| Monitoring | Azure Monitor integration for logs and metrics |
| Security | Microsoft Defender for Cloud visibility |
| Governance | Azure Policy for compliance across hybrid servers |

Only secure remote-access configuration was exercised in this lab; the other capabilities are listed for context and were not implemented (see [Optional Next Steps](#9-optional-next-steps)).

---

## 7. Validation & Final Results

| Component | Status | Evidence |
|---|---|---|
| Azure Windows VM / Hyper-V host | Completed | Figure 1 |
| Nested Windows and Ubuntu guests | Running | Figure 2 |
| Internal switch + NAT, guest internet | Verified (per notes) | None |
| `Microsoft.HybridConnectivity` provider | Registered (per notes) | None |
| Windows Arc onboarding | **Connected** | Figure 3 |
| Ubuntu Arc onboarding | **Connected** | Figure 4 |
| Azure CLI 2.94.0 and SSH extension 2.0.9 | Installed (per notes) | None |
| Default connectivity endpoint | `provisioningState: Succeeded` (per notes) | None |
| SSH service configuration (port 22) | Submitted | None |
| **Interactive `az ssh arc` session** | **Verified** | Figure 4 |

**Final result:** an SSH session to `ma-Virtual-Machine` was opened from a Windows PowerShell client with `az ssh arc`, authenticated as local user `ma`, and `whoami` returned `ma`.

---

## 8. Key Technical Skills Demonstrated

- Azure infrastructure: Windows Server VM as a nested-virtualization host.
- Hyper-V administration and nested virtualization.
- Network configuration: Internal Virtual Switch, NAT, guest IP planning.
- Azure Arc-enabled servers: onboarding Windows and Linux with the Connected Machine Agent.
- Azure Hybrid Connectivity configuration through the Azure Resource Manager REST API.
- Azure CLI and extension management; PowerShell scripting and JSON handling.
- Windows Server and Ubuntu Linux administration (services, SSH, agent verification).
- Troubleshooting: PATH issues, REST request errors, agent state conflicts, nested metadata detection.
- Technical documentation.

---

## 9. Optional Next Steps

These were **not** performed in this lab:

- Switch the Arc SSH login to key-based authentication and restrict RDP on the host VM.
- Configure Azure Update Manager for the Ubuntu server.
- Deploy Azure Monitor Agent with a Data Collection Rule and a Log Analytics workspace.
- Explore Microsoft Defender for Cloud and Azure Policy on the Arc-enabled servers.
- Compare Arc SSH with VPN-based SSH access.

---

## 10. Conclusion

This lab built a nested Hyper-V environment inside an Azure VM, onboarded a Windows Server and an Ubuntu server to Azure Arc as independent resources, and configured the Hybrid Connectivity endpoint and SSH service for the Ubuntu server. Along the way it required diagnosing nested-virtualization metadata detection, CLI PATH problems, and PowerShell/REST quoting errors.

It was performed in a lab environment and gives hands-on experience in hybrid infrastructure administration, server onboarding, and troubleshooting relevant to Cloud Engineering and System Administration roles. The end-to-end result was confirmed with a successful `az ssh arc` login to the Ubuntu server.

**Technologies:** Microsoft Azure · Azure Arc · Azure Hybrid Connectivity · Hyper-V · Azure CLI · PowerShell · Ubuntu Linux · Windows Server · SSH

---

## References

- Microsoft Learn: [Connect machines to Azure Arc](https://learn.microsoft.com/azure/azure-arc/servers/learn/quick-enable-hybrid-vm)
- Microsoft Learn: [Azure Arc SSH Access](https://learn.microsoft.com/azure/azure-arc/servers/ssh-arc-overview)
- Microsoft Learn: [Azure Connected Machine Agent Deployment Options](https://learn.microsoft.com/azure/azure-arc/servers/deployment-options)
- Microsoft Learn: [Troubleshoot Azure Arc Agent](https://learn.microsoft.com/azure/azure-arc/servers/troubleshoot-agent-onboard)
