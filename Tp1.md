# TP1 : Proxmox installation and configuration

AUTHORS :  PEETERS Arnaud , HASANOV Mustafa
DATE : 11/10/2026


## Acces
Our jump server is the `193.190.65.82:33892`. To log in we're using the username `HE202470` or `HE202508` and the password `Test1234!`

## FireWall installation

### Startup
At first, we went to `https://hyp-01.lab.ephec-ti.be` and started the VM `fws0901`

### Installation 
We launched the pfSense installer and started to configure it.

During installation, we configured the WAN interface:

* Selected the interface matching the stuWan MAC address
* Set static IP: 172.31.90.9/24
* Gateway: 172.31.90.254
* DNS: 172.31.90.254

### Validation
After reboot, we got this config :
<img width="1863" height="830" alt="image" src="https://github.com/user-attachments/assets/eedf62a5-88b8-4057-84e2-94036b2e6a9d" />
(We didn't enable DHCP on any interface during CLI configuration like it was said)

## GUI Configuration

### Startup

We accessed the pfSense web interface at https://172.31.80.202 using the user `admin` and the password `pfsense`.

We renamed the interfaces `LAN -> MGM` and `OPT1 -> VMNet`

<img width="1284" height="377" alt="image" src="https://github.com/user-attachments/assets/dfc19279-69c9-4dda-8c49-f4d6ca7f40df" />


### VLAN

We created a VLAN interface:

* Parent: VMNet (OPT1)
* VLAN : 90
* This became interface OPT2

We configured OPT2:

* Enabled the interface
* IP: 10.9.0.254/24

<img width="1721" height="841" alt="image" src="https://github.com/user-attachments/assets/567803a7-9f37-4ffd-8f6e-5fb4b4a29bf3" />

### Firewall Rules

<img width="1174" height="409" alt="image" src="https://github.com/user-attachments/assets/d3164452-1a50-45db-8128-461d05044a29" />

### DHCP

We enabled DHCP on OPT2:

* Range: 10.9.0.50 to 10.9.0.100

<img width="1458" height="701" alt="image" src="https://github.com/user-attachments/assets/bd04d28f-8e9f-42de-b55f-db547fb465a6" />

### Confirmation

<img width="1103" height="339" alt="image" src="https://github.com/user-attachments/assets/699f5fbd-a0a7-4e4c-abb1-8fbb49c63b3c" />

## Proxmox Installation

### Startup

We started the `hyps0901` VM from `https://hyp-01.lab.ephec-ti.be`and selected the `graphical installation option`.

### Installation Configuration

We selected the 8GB disk for the system installation.

We configured the network settings:

Identified the correct interface by checking MAC address in Hardware tab (stuMgm interface)
* Hostname: hyps0901.lab.ephec-ti.be
* IP: 172.31.80.9/24
* Gateway: 172.31.80.254
* DNS: 172.31.80.254
<img width="910" height="283" alt="image" src="https://github.com/user-attachments/assets/f72a80a1-8cdf-409e-bc27-61b5ce2cd6b7" />

## Proxmox Configuration

### Startup
We accessed Proxmox GUI at `https://172.31.80.9:8006` using `root` as the user and `je suis l'hyperviseur.` as the password.

### Bridge

We created a bridge named `vmnets`:
* No IP address 
* VLAN aware: enabled
* Bridge port: interface connected to stuVmNet (stu01)
* Applied configuration changes
<img width="590" height="270" alt="image" src="https://github.com/user-attachments/assets/e9f4df86-9b4d-4fc2-9384-acceb0cd4fa4" />

### ZFS 
We created a ZFS pool in Mirror using the two available disks.

<img width="782" height="582" alt="image" src="https://github.com/user-attachments/assets/56ce9c84-b3b6-4970-b283-4da8e3d60b8e" />

### ISO

We downloaded the Debian ISO:

https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-13.7.0-amd64-netinst.iso

<img width="786" height="480" alt="image" src="https://github.com/user-attachments/assets/4fbff092-b467-45f7-900d-26e16f7bfbdc" />

## Validation 

<img width="1888" height="657" alt="image" src="https://github.com/user-attachments/assets/cfa93229-4631-4680-817e-87f489713748" />
<img width="1418" height="530" alt="image" src="https://github.com/user-attachments/assets/639716d3-5e82-415a-aca1-ec72016d0546" />
<img width="834" height="636" alt="image" src="https://github.com/user-attachments/assets/e77f86b7-0dd3-484b-a607-01fec012f7df" />
<img width="972" height="575" alt="image" src="https://github.com/user-attachments/assets/65eab59f-05da-4594-9000-aa3f8ad30896" />
<img width="1909" height="979" alt="image" src="https://github.com/user-attachments/assets/ca4999b0-2dac-46c1-a902-5e45e591a4ee" />







