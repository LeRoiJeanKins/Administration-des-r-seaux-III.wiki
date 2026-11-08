# TP2 : Clustering and SAN

AUTHORS :  PEETERS Arnaud , HASANOV Mustafa
DATE : 08/11/2026

---

## Initial Setup

### Creating the Second Hypervisor
We began by installing a second Proxmox hypervisor **`hyps0902`** following the same installation procedure as the first hypervisor :
- **Management IP (`vmbr0`):** `172.31.80.109/24` (adding 100 to the last octet of `hyps0901`'s IP `172.31.80.9/24`)
- **Gateway / DNS:** `172.31.80.254`
- **FQDN:** `hyps0902.lab.ephec-ti.be`

### Creating the Second Virtual Machine
Following the same process from the first lab, we created a second Debian VM (**`Debian-VM2`**, VMID `101`) on our first hypervisor **`hyps0901`** alongside our first VM (**`Debian-VM`**, VMID `100`).

### Initial Mistakes and Resolutions
1. **Cluster Join Prerequisite (Clean Node):**
   - Proxmox does not allow a hypervisor with existing virtual machines to join a cluster (`this host already contains virtual guests`). Keeping all VMs on `hyps0901` and leaving `hyps0902` completely empty allowed us to join `hyps0902` to the cluster cleanly.
2. **Static IP vs. DHCP Configuration:**
   - Initially, `VM2` had a static IP (`192.168.10.11/24`) configured in `/etc/network/interfaces` instead of using DHCP on our VLAN. We stopped and removed `VM 101`, then recreated it cleanly on `hyps0901` with its disk on the shared **`LVM-SAN`** storage (`VirtIO Block`, 8 GiB) and its network interface (`net0`) attached to the VLAN-aware bridge with **`VLAN Tag 90`**.
3. **Graphical Installer Freeze:**
   - When starting the Debian installation on `VM2`, the graphical installer froze on the console language selection prompt. We forced a stop of the VM and reinstalled using the standard text-mode installer, which completed without issues.

### VM Deployment
With the cluster created and shared storage configured, we had two Debian VMs deployed on `hyps0901` (`VM 100` and `VM 101`) ready for testing network connectivity and migration between `hyps0901` and `hyps0902`.

---

## Network Configuration

### Bridge Setup
Both hypervisors were configured with dedicated network bridges:

- **Management Bridge (`vmbr0`):** Connected to `stuMgm`
  - `hyps0901`: `172.31.80.9/24` (Gateway: `172.31.80.254`)
  - `hyps0902`: `172.31.80.109/24` (Gateway: `172.31.80.254`)
- **SAN Bridge (`san` / `vmbr1` - MTU 9000):** Connected to `stuSan` for high-speed storage communication
  - `hyps0901`: `10.250.0.9/24`
  - `hyps0902`: `10.250.0.109/24`
- **Migration Bridge (`mig` / `vmbr2`):** Connected to `stuMig`, dedicated network for VM live migration
  - `hyps0901`: `10.250.1.9/24`
  - `hyps0902`: `10.250.1.109/24`
- **VM Network Bridge (`vmnets` on `hyps0901` / `vmNet` on `hyps0902`):** Connected to `stuVmNet`, VLAN-aware bridge (`VLAN aware: Yes`) for virtual machine traffic (no IP assigned on the hypervisors)
<img width="1608" height="583" alt="image" src="https://github.com/user-attachments/assets/4ff40210-2855-4b42-9cc6-d70d6500cffb" />
<img width="1565" height="508" alt="image" src="https://github.com/user-attachments/assets/3a1ab2d6-264f-4e26-bfd6-96a7948d05f0" />

---

## Cluster Configuration

We created the cluster **`cluster09`** on the first hypervisor (`hyps0901`) via **Datacenter > Cluster > Create Cluster**, using the migration bridge (`10.250.1.9`) as the cluster network interface.

<img width="1867" height="677" alt="image" src="https://github.com/user-attachments/assets/99876ef7-248b-4cb6-b559-b6550c18a6aa" />

### Joining the Second Node
After obtaining the cluster join information from `hyps0901` (**Datacenter > Cluster > Join Information**), we successfully joined **`hyps0902`** (`10.250.1.109`) to **`cluster09`**. Both nodes were then visible and operational within the Proxmox cluster interface.

<img width="1759" height="632" alt="image" src="https://github.com/user-attachments/assets/9ebac7c3-682a-4ead-ad08-369e3762fd73" />
<img width="1307" height="437" alt="image" src="https://github.com/user-attachments/assets/1015f660-2991-481c-ab1b-eb2e6d1d233f" />
<img width="781" height="442" alt="image" src="https://github.com/user-attachments/assets/2b395c2c-1b18-4f94-a3c8-707165f29153" />

### Migration Settings
Under **Datacenter > Options > Migration Settings**, we configured the cluster migration settings to use the dedicated migration network (`10.250.1.0/24`, `secure`), ensuring that VM migration traffic does not interfere with management or storage operations.
<img width="1602" height="626" alt="image" src="https://github.com/user-attachments/assets/52dfe5c8-97a7-480e-ad7b-600b4be952b0" />


---

## Storage Configuration

### iSCSI Connection
We added the iSCSI storage target to the cluster (**Datacenter > Storage > Add > iSCSI**) with the following configuration:
- **ID:** `SAN-Groupe9`
- **Portal:** `10.250.0.201`
- **Target:** Group 9 iSCSI target
- **Nodes:** All (No restrictions)
<img width="1107" height="385" alt="image" src="https://github.com/user-attachments/assets/6836afc6-5a0d-4f82-819c-9c2cb26b5b3c" />

### LVM Storage
We created an LVM storage layer on top of the iSCSI target (**Datacenter > Storage > Add > LVM**):
- **ID:** `LVM-SAN`
- **Base Storage:** `SAN-Groupe9`
- **Base Volume:** Group 9 LUN
- **Volume Group:** `LVM-SAN`
- **Shared:** Enabled (`Yes`)
- **Nodes:** All (No restrictions)
<img width="1594" height="592" alt="image" src="https://github.com/user-attachments/assets/b5074370-875b-4c03-85d7-468d600fa584" />

---

## Validation and Testing

### Network Connectivity Test
Both VMs received their IP addresses dynamically via the pfSense DHCP server configured on **VLAN 90** (`10.9.0.0/24`, DHCP pool starting at `10.9.0.50`):
- **`Debian-VM` (VM 100 on `hyps0901`):** `10.9.0.50/24`
- **`Debian-VM2` (VM 101 on `hyps0901`):** `10.9.0.51/24`

We verified network connectivity from `VM2` (`10.9.0.51`) to `VM1` (`10.9.0.50`) with the `ip a` and `ping` commands:

```text
user@VM2:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: ens18: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether bc:24:11:40:a6:95 brd ff:ff:ff:ff:ff:ff
    altname enp0s18
    altname enxbc241140a695
    inet 10.9.0.51/24 brd 10.9.0.255 scope global dynamic noprefixroute ens18
       valid_lft 7116sec preferred_lft 7116sec
```

### VM Migration (`hyps0901` ---> `hyps0902`)
We performed a migration of **`Debian-VM2` (VM 101)** from `hyps0901` to `hyps0902`. During this step, we resolved two issues:

1. **Local CD/DVD Drive Error (`Cannot migrate VM with local CD/DVD`):**
   - Because the Debian installation ISO (`local:iso/debian-13.7.0-amd64-netinst.iso`) was attached on `ide2`, Proxmox blocked the migration. Removing it while the VM was running only queued a pending change (highlighted in orange).
   - **Fix:** We shut down `VM 101`, removed `CD/DVD Drive (ide2)` in the **Hardware** tab, and launched the migration.
2. **Bridge Name Mismatch (`TASK ERROR: bridge 'vmnets' does not exist`):**
   - Once migrated to `hyps0902`, `VM 101` refused to start because the bridge was named `vmnets` on `hyps0901` and `vmNet` on `hyps0902`.
   - **Fix:** In `VM 101` > **Hardware**, we updated the `Network Device (net0)` to use the bridge **`vmNet`** (with `VLAN Tag: 90`) and started the VM.

### Migration Results
**Proxmox Task Log (`VM 101 - Migrate`):**
```text
2026-10-12 16:08:09 use dedicated network address for sending migration traffic (10.250.1.109)
2026-10-12 16:08:09 starting migration of VM 101 to node 'hyps0902' (10.250.1.109)
2026-10-12 16:08:10 migration finished successfully (duration 00:00:02)
TASK OK
```

Because `VM 101`'s disk (`LVM-SAN:vm-101-disk-0`) is located on the shared iSCSI/LVM storage, the migration over the dedicated migration network (`10.250.1.109`) completed in **2 seconds**.

**Post-Migration Ping Test (`VM 101` on `hyps0902` -> `VM 100` on `hyps0901`):**
```text
user@VM2:~$ ping 10.9.0.50
PING 10.9.0.50 (10.9.0.50) 56(84) bytes of data.
64 bytes from 10.9.0.50: icmp_seq=1 ttl=64 time=1.17 ms
64 bytes from 10.9.0.50: icmp_seq=2 ttl=64 time=0.929 ms
64 bytes from 10.9.0.50: icmp_seq=3 ttl=64 time=0.952 ms
64 bytes from 10.9.0.50: icmp_seq=4 ttl=64 time=1.02 ms
^C
--- 10.9.0.50 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3006ms
rtt min/avg/max/mdev = 0.929/1.018/1.169/0.093 ms
```

- **Total packets sent:** 4
- **Packets lost:** 0
- **Packet loss rate:** 0%
- **Migration status:** Successful (`TASK OK` in `00:00:02`)

### Post-Migration Verification
After the migration completed:
- **`Debian-VM2` (VM 101)** was confirmed to be running on **`hyps0902`** (`10.9.0.51/24`).
- **`Debian-VM` (VM 100)** remained running on **`hyps0901`** (`10.9.0.50/24`).
- Network connectivity over **VLAN 90** (`stuVmNet`) was verified immediately with **0% packet loss**.

The clustering and SAN configuration has been successfully completed.
<img width="1855" height="761" alt="image" src="https://github.com/user-attachments/assets/1f9621a2-494b-4878-96bd-cba2300dd11e" />

---

## Tips, Troubleshooting & FAQ

### How to add a SAN to the Network?
To enable high availability and shared storage, we must configure a storage stack using iSCSI and LVM.

1. In the Proxmox GUI, go to **Datacenter > Storage > Add > iSCSI**:
   - **iSCSI** is a protocol that connects servers to storage resources over a TCP/IP network, providing low-level block access to remote disks.
   - It allows multiple hypervisors to treat a networked Logical Unit Number (LUN) as if it were a locally attached physical drive.
   - This shared access is the foundation of our cluster, enabling virtual machines to move between physical hosts without moving their data.
2. Add a new LVM volume via **Datacenter > Storage > Add > LVM**:
   - **LVM** manages storage partitions and creates virtual disks for our machines.
   - By layering LVM (`LVM-SAN`) on top of our iSCSI connection (`SAN-Groupe9`) and marking it as **"Shared"**, both Proxmox nodes gain the ability to manage the same storage volume simultaneously.
   - Use the iSCSI disk as the **Base Storage**.
   - Check the **"Shared"** box to allow both nodes (`hyps0901` and `hyps0902`) to access the disks simultaneously.

The SAN is now fully functional and visible: our infrastructure successfully integrates both the iSCSI raw block storage and the LVM layer acting as the management system on top.

### How to migrate a VM?
Before initiating any migration, you must ensure that:
- All local resources, such as mounted ISOs (`CD/DVD Drive (ide2)`) or local hardware passthrough, are detached from the VM (if the VM is running, removing the CD/DVD drive may require shutting down the VM first so the change is applied immediately rather than remaining pending in yellow).
- The target node has the exact same Linux Bridge name configured (e.g., `vmNet` on both nodes), otherwise starting the VM on the target node will fail with `TASK ERROR: bridge '<name>' does not exist`.

**Migration Modes:**
- **Live Migration (VM is ON):** This mode allows for maximum flexibility. You can migrate a VM between nodes while the machine is running.
- **Offline Migration (VM is OFF):** Moves the VM while powered down. When the disk is on shared `LVM-SAN` storage, offline migration is nearly instantaneous (2 seconds).
<img width="987" height="551" alt="image" src="https://github.com/user-attachments/assets/7a5dc41b-58a1-49f0-9026-b155b02ba15d" />

**Storage Impact on Migration Duration:**
- If the VM's disk is stored locally (e.g., `ZFS:vm-100-disk-0`), Proxmox warns `Migration with local disk might take long` because it must transfer the entire disk content (8.00 GiB) over the network. This results in a brief connection loss (~3 seconds or ~3% packet loss).
- If the VM's disk is already located on the SAN (`LVM-SAN:vm-101-disk-0`), the process is much faster. Since both hypervisors can see the disk, Proxmox only needs to transfer the VM state/RAM and CPU registers over the dedicated migration network (`10.250.1.0/24`). This results in near-zero downtime.

### How to create/join a cluster?
1. First, you need 2 hypervisors (`hyps0901` and `hyps0902`). The one that will join the cluster (`hyps0902`) **cannot have VMs on it**.
2. On the first hypervisor (`hyps0901`), go to **Datacenter > Cluster > Create Cluster**, name it `cluster09`, and choose the migration bridge (`10.250.1.9`). Then go to **Join Information** and copy the key.
3. On the second hypervisor (`hyps0902`), go to **Datacenter > Cluster > Join Cluster**, paste the key, enter the `root` password of the first node (`hyps0901`), and select the migration interface (`10.250.1.109`).