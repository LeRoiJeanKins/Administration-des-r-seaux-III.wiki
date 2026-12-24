# Lab 3 ‐ Active Directory

**Group 9 Mustafa Hasanov, Arnaud Peeters**  
**Status:** *In Progress (Draft)*

---

## Overview

This lab focuses on deploying and configuring a complete **Active Directory** infrastructure on Windows Server 2025 within our Proxmox cluster (**`cluster09`** – `hyps0901` / `hyps0902`, **VLAN 90** – `10.9.0.0/24`). The goal is to set up a Domain Controller (DC) with integrated DNS, DHCP, and File Services, then join a client workstation to the domain and implement centralized management through Group Policy Objects (GPOs).

---

## Prerequisites and Storage Configuration

### Storage Issue and Resolution
> **[TODO]** Documenter l'état du stockage (`local`, `ZFS`, `LVM-SAN`) sur `hyps0901` avant de télécharger les ISOs (Windows Server 2025 et VirtIO) et toute éventuelle adaptation effectuée.
<img width="1915" height="902" alt="image" src="https://github.com/user-attachments/assets/003c7d5c-1aea-4d69-9e39-803a2ad82fed" />

### Creating Directory Storage (if needed)
We need two ISOs for this lab:
- **Windows Server 2025**
- **VirtIO drivers for Windows (`virtio-win.iso`)**: `https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/stable-virtio/virtio-win.iso`

*(Placeholder: `![ISO Storage Configuration](screenshots/lab3_iso_storage.png)`)*

### Virtual Machine Creation
- **Node:** `hyps0901`
- **VM Name:** `<DC1_NAME>` (e.g., `DC-GRP09`)
- **Storage:** `LVM-SAN` (50 GiB, VirtIO SCSI / VirtIO Block)
- **Network:** Bridge `vmnets` (or `vmNet` on `hyps0902`), **VLAN Tag: `90`**
- **BIOS:** SeaBIOS *(⚠️ Note: Avoid OVMF/UEFI if boot issues occur)*

*(Placeholder: `![VM Creation Summary](screenshots/lab3_vm_creation.png)`)*

---

## Windows Server Installation

### Installing Windows Server 2025
1. Start the VM and boot from the Windows Server 2025 ISO.
2. Select the Desktop Experience edition.

*(Placeholder: `![Windows Server Installation](screenshots/lab3_win_install.png)`)*

### Drivers
During installation, if the installer cannot detect the virtual disk (VirtIO), load the storage driver (`vioscsi` / `viostor`) from the attached `virtio-win.iso`.

> **[TODO]** Préciser le chemin exact du pilote chargé et la durée de l'installation.

*(Placeholder: `![Load VirtIO Disk Drivers](screenshots/lab3_virtio_disk.png)`)*

### Post-Installation VirtIO Drivers
After installing Windows, install the remaining VirtIO drivers (especially the network driver `NetKVM` and QEMU Guest Agent) from `virtio-win.iso`, and verify that **VLAN Tag 90** is properly set on the VM network interface in Proxmox.

*(Placeholder: `![VirtIO Network Driver Installed](screenshots/lab3_virtio_post.png)`)*

---

## Domain Controller Configuration

### Basic Server Configuration

#### Renaming the Server
```powershell
# Rename server and restart
Rename-Computer -NewName "<DC1_NAME>" -Restart
```

#### Network Configuration
Configure a static IP on **VLAN 90** (`10.9.0.0/24`):
```powershell
$InterfaceName = "Ethernet"

Remove-NetIPAddress -InterfaceAlias $InterfaceName -Confirm:$false -ErrorAction SilentlyContinue
Remove-NetRoute -InterfaceAlias $InterfaceName -Confirm:$false -ErrorAction SilentlyContinue

# Set static IP (adapt IP and Gateway to Group 9 addressing plan)
New-NetIPAddress -InterfaceAlias $InterfaceName -IPAddress 10.9.0.10 -PrefixLength 24 -DefaultGateway 10.9.0.254

# Configure DNS to point to itself
Set-DnsClientServerAddress -InterfaceAlias $InterfaceName -ServerAddresses "127.0.0.1"

# Verify
Get-NetIPAddress -InterfaceAlias $InterfaceName
Get-DnsClientServerAddress -InterfaceAlias $InterfaceName
```

#### Time Zone Configuration
```powershell
Set-TimeZone -Id "Romance Standard Time"
Get-TimeZone
```

#### Firewall (Lab Environment)
```powershell
Set-NetFirewallProfile -Profile Domain,Public,Private -Enabled False
Get-NetFirewallProfile | Select-Object Name, Enabled
```

### Installing Server Roles
```powershell
# Install Active Directory Domain Services
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Install DNS Server
Install-WindowsFeature -Name DNS -IncludeManagementTools

# Install DHCP Server
Install-WindowsFeature -Name DHCP -IncludeManagementTools

# Install File Server
Install-WindowsFeature -Name FS-FileServer -IncludeManagementTools
```

### Promoting to Domain Controller
```powershell
Install-ADDSForest `
  -DomainName "<DOMAIN_NAME>" `
  -DomainNetbiosName "<NETBIOS_NAME>" `
  -InstallDns `
  -SafeModeAdministratorPassword (ConvertTo-SecureString "<DSRM_PASSWORD>" -AsPlainText -Force) `
  -Force
```

**Parameters used:**
- **DomainName:** `<DOMAIN_NAME>` *(e.g., `grp9.lab`)*
- **DomainNetbiosName:** `<NETBIOS_NAME>` *(e.g., `GRP9`)*
- **InstallDns:** Automatic DNS installation and configuration
- **SafeModeAdministratorPassword:** DSRM password

### Post-Promotion Login
After reboot, log in with:
- **Username:** `<NETBIOS_NAME>\Administrator`
- **Password:** `*****`

### Verifying Active Directory Installation
```powershell
# Complete AD diagnostic
dcdiag

# DNS-specific test
dcdiag /test:DNS

# Check FSMO roles
netdom query fsmo

# Verify domain
Get-ADDomain | Select-Object Name, Forest, DomainMode, NetBIOSName

# Verify domain controller
Get-ADDomainController | Select-Object Name, IPv4Address, IsGlobalCatalog
```

> **[TODO]** Coller les résultats ou captures d'écran de `dcdiag` et `netdom query fsmo`.

*(Placeholder: `![AD Verification](screenshots/lab3_ad_verify.png)`)*

---

## DHCP Configuration

### Configuring DHCP Server
> **[TODO]** Adapter la plage DHCP pour éviter tout conflit avec le serveur DHCP pfSense existant sur le VLAN 90 (ou documenter la désactivation du DHCP pfSense).

```powershell
# Authorize DHCP server in Active Directory
Add-DhcpServerInDC -DnsName "<DC1_NAME>.<DOMAIN_NAME>" -IPAddress 10.9.0.10

# Create DHCP scope
Add-DhcpServerv4Scope `
  -Name "Lab-Clients" `
  -StartRange 10.9.0.101 `
  -EndRange 10.9.0.111 `
  -SubnetMask 255.255.255.0 `
  -State Active

# Configure DHCP options (Gateway, DNS, Domain)
Set-DhcpServerv4OptionValue -ScopeId 10.9.0.0 `
  -Router 10.9.0.254 `
  -DnsServer 10.9.0.10 `
  -DnsDomain "<DOMAIN_NAME>"

# Verify configuration
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 10.9.0.0
```

**DHCP Summary:**
- **Scope:** `10.9.0.101` – `10.9.0.111` *(à adapter)*
- **Gateway (Router):** `10.9.0.254`
- **DNS Server:** `10.9.0.10`
- **DNS Domain:** `<DOMAIN_NAME>`

---

## Active Directory Structure

### Creating Organizational Units (OUs)
```powershell
New-ADOrganizationalUnit -Name "Users" -Path "DC=<DOMAIN_PREFIX>,DC=lab"
New-ADOrganizationalUnit -Name "Groups" -Path "DC=<DOMAIN_PREFIX>,DC=lab"
New-ADOrganizationalUnit -Name "Computers" -Path "DC=<DOMAIN_PREFIX>,DC=lab"

# Verify
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

### Creating Users
```powershell
New-ADUser -Name "<USER_FULLNAME>" `
  -GivenName "<FIRSTNAME>" `
  -Surname "<LASTNAME>" `
  -SamAccountName "<USERNAME>" `
  -UserPrincipalName "<USERNAME>@<DOMAIN_NAME>" `
  -Path "OU=Users,DC=<DOMAIN_PREFIX>,DC=lab" `
  -AccountPassword (ConvertTo-SecureString "<PASSWORD>" -AsPlainText -Force) `
  -Enabled $true `
  -PasswordNeverExpires $true

# Verify
Get-ADUser -Identity "<USERNAME>" | Select-Object Name, SamAccountName, UserPrincipalName, Enabled
```

### Creating Groups
```powershell
# Create Students group (Global Security Group)
New-ADGroup -Name "Students" `
  -GroupScope Global `
  -GroupCategory Security `
  -Path "OU=Groups,DC=<DOMAIN_PREFIX>,DC=lab"

# Add user to group
Add-ADGroupMember -Identity "Students" -Members "<USERNAME>"

# Verify
Get-ADGroupMember -Identity "Students"
Get-ADUser -Identity "<USERNAME>" -Properties MemberOf | Select-Object Name, MemberOf
```

*(Placeholder: `![AD Structure OUs Users Groups](screenshots/lab3_ad_structure.png)`)*

---

## Client Configuration and Domain Join

### Client Network Configuration
- Verify in Proxmox that the client VM (`<CLIENT_NAME>`) is attached to the VM bridge (`vmnets` / `vmNet`) with **VLAN Tag: `90`**.

### Renaming the Client
```powershell
Rename-Computer -NewName "<CLIENT_NAME>"
```

### DNS Configuration
```powershell
# Enable DHCP
Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled

# Point DNS to our Domain Controller
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses "10.9.0.10"

# Verify
Get-NetIPAddress -InterfaceAlias "Ethernet"
Get-DnsClientServerAddress -InterfaceAlias "Ethernet"
```

### Connectivity Tests
```powershell
# Ping DC by IP
Test-Connection -ComputerName 10.9.0.10 -Count 2

# DNS resolution
nslookup <DOMAIN_NAME>
nslookup <DC1_NAME>.<DOMAIN_NAME>

# Test LDAP port
Test-NetConnection -ComputerName 10.9.0.10 -Port 389
```

### Joining the Domain
```powershell
Add-Computer -DomainName "<DOMAIN_NAME>" -Credential (Get-Credential) -Restart
```

### Testing Domain User Login
After reboot, log in on `<CLIENT_NAME>` using `<USERNAME>@<DOMAIN_NAME>` and verify:
```powershell
whoami
(Get-WmiObject -Class Win32_ComputerSystem).Domain
whoami /groups
```

> **[TODO]** Ajouter une capture d'écran de la connexion réussie et du retour de `whoami /groups`.

*(Placeholder: `![Client Domain Login](screenshots/lab3_client_login.png)`)*

### Moving Computer to Computers OU
On `<DC1_NAME>`, in **Active Directory Users and Computers (ADUC)**:
1. Navigate to `<DOMAIN_NAME>` → `Computers` container.
2. Right-click `<CLIENT_NAME>` → **Move...**.
3. Select `OU=Computers` and click **OK**.

---

## Group Policy Configuration

### Understanding GPOs
Group Policy Objects (GPOs) allow centralized management of users and computers across the domain.

### GPO 1: Password Complexity Policy
1. Open **Group Policy Management** (`gpmc.msc`).
2. Create a new GPO named **`Password Policy`** and link it to `<DOMAIN_NAME>`.
3. Edit: `Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Password Policy`:
   - Minimum password length: `8 characters`
   - Password must meet complexity requirements: `Enabled`
   - Enforce password history: `5 passwords`
   - Maximum password age: `90 days`

### GPO 2: NTP Configuration
1. Create a new GPO named **`NTP Configuration`** and link it to `<DOMAIN_NAME>`.
2. Edit: `Computer Configuration → Policies → Administrative Templates → System → Windows Time Service → Time Providers`:
   - Configure Windows NTP Client: `Enabled`
   - NtpServer: `time.windows.com,0x9`
   - Type: `NTP`

### GPO 3: Allow RDP for Students
1. Create a new GPO named **`Allow RDP for Students`** and link it to `OU=Computers`.
2. Edit: `Computer Configuration → Policies → Windows Settings → Security Settings → Restricted Groups`:
   - Add `<NETBIOS_NAME>\Students` to the **`Remote Desktop Users`** group.

**Testing RDP:**
```powershell
# On client, force GPO update and verify local group membership
gpupdate /force
Get-LocalGroupMember -Group "Remote Desktop Users"

# From another machine, test RDP connection
mstsc /v:<CLIENT_NAME>.<DOMAIN_NAME>
```

### Verifying GPO Application
```powershell
# Check applied GPOs on client
gpresult /r

# Generate detailed HTML report
gpresult /h C:\gpo_report.html
```

*(Placeholder: `![GPO Application Result](screenshots/lab3_gpo_result.png)`)*

---

## Final Configuration Summary

### Group Policy Objects
- **GPO 1: Password Policy** *(Linked to domain)* – Min length: 8, Complexity: Enabled, History: 5, Max age: 90 days.
- **GPO 2: NTP Configuration** *(Linked to domain)* – NTP Server: `time.windows.com`, Type: `NTP`.
- **GPO 3: Allow RDP for Students** *(Linked to `OU=Computers`)* – `<NETBIOS_NAME>\Students` → `Remote Desktop Users`.

---

## Tips, Troubleshooting & FAQ

- **How to manage Windows Server?** `[TODO]`
- **How to add an OU / User / Group?** `[TODO]`
- **How to manage Group Policy?** `[TODO]`
- **How to add a second Domain Controller?** `[TODO]`

---

## Lab Questions

### 1. What does the acronym "FSMO" stand for? Briefly explain the associated concept.
> **[TODO]** Compléter la réponse (Flexible Single Master Operations – rôles uniques empêchant les conflits dans une architecture AD multi-maîtres).

### 2. What is a GPO? What is it for?
> **[TODO]** Compléter la réponse (Group Policy Object – gestion centralisée des configurations sécurité, réseau et environnement des utilisateurs et ordinateurs).

### 3. In User Groups, what is the difference between a Security Group and a Distribution Group? What are the possible scopes and their meanings?
> **[TODO]** Compléter la réponse (Security vs Distribution ; Scopes : Domain Local, Global, Universal).
