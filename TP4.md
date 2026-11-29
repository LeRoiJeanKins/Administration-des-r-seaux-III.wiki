# Lab 4 ‐ Active Directory ‐ FSMO

**Group 9: Mustafa Hasanov, Arnaud Peeters**  
**Status:** *In Progress (Draft)*

---

## Overview

In this lab, we focus on understanding the practical operation and impact of **FSMO (Flexible Single Master Operations)** roles within an Active Directory infrastructure. Our environment is virtualized on our Proxmox cluster **`cluster09`** (`hyps0901` and `hyps0902`, VLAN 90 – `10.9.0.0/24`) using Windows Server.

Our main goals for this session are to:
- Deploy two Domain Controllers (`<DC1_NAME>` and `<DC2_NAME>`) on the `<DOMAIN_NAME>` domain.
- Verify how the 5 FSMO roles are initially distributed.
- Simulate a failure of the primary DC to observe the real impact of losing each FSMO role.
- Document and perform a clean failover (transfer) procedure for at least two FSMO roles.

---

## Initial Setup & FSMO Roles

We configured our two Domain Controllers for the **`<DOMAIN_NAME>`** domain on VLAN 90:
- **Primary DC:** `<DC1_NAME>` (`10.9.0.X`) – hosted on `hyps0901`
- **Secondary DC:** `<DC2_NAME>` (`10.9.0.Y`) – hosted on `hyps0902`
- **Second Domain in Forest (for Scenario 5):** `<CHILD_OR_SECOND_DOMAIN>` *(if applicable)*

To establish a baseline before our failure simulations, we checked the current role holders using `netdom query fsmo`:

```text
[TODO: Coller ici le résultat de la commande `netdom query fsmo` sur DC1]
```

*(Placeholder : `![Initial FSMO Roles](screenshots/fsmo_initial.png)`)*

Before proceeding, we also verified Active Directory replication health between both controllers using `repadmin /replsummary`:

```text
[TODO: Coller ici le résultat de la commande `repadmin /replsummary`]
```

---

## Scenario 1: Schema Master

### Context
The **Schema Master** (forest-level role) is the gatekeeper of the Active Directory structure. Since there is only one Schema Master per forest, the schema becomes read-only when this controller is unavailable.

### Procedure Performed
1. Verify that `<DC1_NAME>` holds the Schema Master role.
2. Shut down `<DC1_NAME>` in Proxmox (`hyps0901`) to simulate a failure.
3. Log into `<DC2_NAME>` using a Domain/Enterprise Admin account (`Administrator@<DOMAIN_NAME>`).
4. Open **ADSI Edit**, connect to the **Schema** naming context, and attempt to create a new attribute.

### Observations
> **[TODO]** Décrire le comportement observé et copier le message d'erreur exact reçu dans ADSI Edit.

*(Placeholder : `![Schema Master Error](screenshots/scenario1_schema.png)`)*

### Analysis
> **[TODO]** Expliquer pourquoi la modification du schéma est bloquée et quel est l'impact sur les opérations quotidiennes des utilisateurs.

---

## Scenario 2: Domain Naming Master

### Scenario Description
The **Domain Naming Master** (forest-level role) is responsible for maintaining the uniqueness of domain names across the forest when adding or removing domains.

### Procedure Performed
1. **Baseline:** Verify the role holder while `<DC1_NAME>` is online.
2. **Simulation:** Shut down `<DC1_NAME>` via Proxmox to simulate a failure of the Domain Naming Master.
3. **Test:** From `<DC2_NAME>`, open **Active Directory Domains and Trusts** and attempt to add a new domain to the forest.

### Observations
> **[TODO]** Noter le message d'erreur obtenu lors de la tentative de création du domaine et indiquer si les opérations dans le domaine existant continuent de fonctionner.

*(Placeholder : `![Domain Naming Master Error](screenshots/scenario2_naming.png)`)*

### Analysis
> **[TODO]** Expliquer pourquoi la création échoue et évaluer la criticité de cette panne en production.

---

## Scenario 3: RID Master

### Scenario Description
The **RID Master** (domain-level role) allocates blocks of Relative IDs (RIDs) to each Domain Controller so that every newly created security principal (user, group, computer) receives a unique SID (`Domain SID + RID`).

### Procedure Performed
1. Confirm that `<DC1_NAME>` holds the RID Master role (`netdom query fsmo`).
2. Shut down `<DC1_NAME>` via Proxmox, leaving `<DC2_NAME>` as the only operational DC.
3. On `<DC2_NAME>`, open **Active Directory Users and Computers** (`dsa.msc`) and attempt to create **10 new user accounts**.

### Observations
> **[TODO]** Indiquer si la création des 10 utilisateurs a réussi ou échoué, et expliquer le rôle du pool local de RIDs déjà alloué à `<DC2_NAME>`.

*(Placeholder : `![RID Master Test](screenshots/scenario3_rid.png)`)*

### Analysis
> **[TODO]** Expliquer dans quel cas précis la création de nouveaux comptes finirait par échouer lors d'une panne prolongée du RID Master.

---

## Scenario 4: PDC Emulator

### Scenario Description
The **PDC Emulator** (domain-level role) handles immediate password changes, account lockouts, backward compatibility, and serves as the authoritative time source (NTP) for the domain.

### Procedure Performed
1. Confirm that `<DC1_NAME>` holds the PDC Emulator role.
2. **Baseline (Online):** Change a test user's password and verify immediate propagation.
3. **Simulation:** Shut down `<DC1_NAME>` via Proxmox.
4. **Offline Test:** Attempt to change the user's password again and test login/propagation across machines.
5. Check time synchronization behavior on domain members.

### Observations
> **[TODO]** Décrire la différence observée lors du changement de mot de passe et de la connexion avant et après l'arrêt de `<DC1_NAME>`.

*(Placeholder : `![PDC Emulator Test](screenshots/scenario4_pdc.png)`)*

### Analysis
> **[TODO]** Analyser les risques d'une panne prolongée du PDC Emulator (propagation des mots de passe, verrouillage de comptes, dérive horaire / Kerberos).

---

## Scenario 5: Infrastructure Master

### Scenario Description
The **Infrastructure Master** (domain-level role) updates cross-domain object references (phantom objects such as GUID, SID, and DN) when objects from one domain are referenced in another domain within the forest.

### Procedure Performed
1. Confirm that `<DC1_NAME>` holds the Infrastructure Master role.
2. Shut down `<DC1_NAME>` via Proxmox.
3. Move an object (e.g., a user) between two domains in the forest (or test group memberships / ACLs depending on our final forest topology).
4. Inspect object references using **ADSI Edit**.

### Observations
> **[TODO]** Documenter les références observées dans ADSI Edit (ex. SIDs non résolus, mise à jour des références ou absence d'impact si domaine unique).

*(Placeholder : `![Infrastructure Master Test](screenshots/scenario5_infra.png)`)*

### Analysis
> **[TODO]** Expliquer pourquoi les références ne se mettent pas à jour correctement sans Infrastructure Master dans une forêt multi-domaines.

---

## FSMO Role Failover

### Objective
Perform a planned, graceful **transfer** (as opposed to an emergency *seize*) of at least two FSMO roles from `<DC1_NAME>` to `<DC2_NAME>`.

- **Roles selected for transfer:** `[TODO: ex. PDC Emulator & RID Master]`
- **Roles remaining on `<DC1_NAME>`:** `[TODO: ex. Schema Master, Domain Naming Master, Infrastructure Master]`

### Transfer Procedure (IT Professional Guide)

#### Method 1: Graphical Interface (GUI – Domain-level roles)
1. Log into the **target DC** (`<DC2_NAME>`) with a Domain Admin account.
2. Open **Active Directory Users and Computers** (`dsa.msc`).
3. Right-click the domain root (`<DOMAIN_NAME>`) and click **Operations Masters...**.
4. Select the tab corresponding to the role to transfer (**RID**, **PDC**, or **Infrastructure**).
5. Verify that the **Operations master** field shows `<DC1_NAME>` and the target field shows `<DC2_NAME>`.
6. Click **Change...** and confirm the transfer prompt.
7. Repeat for the second role.

*(Note: For forest-level roles, use **Active Directory Domains and Trusts** for the Domain Naming Master, and the **Active Directory Schema** MMC snap-in after running `regsvr32 schmmgmt.dll` for the Schema Master.)*

#### Method 2: PowerShell (Quick CLI Alternative)
```powershell
# Example: Transfer PDC Emulator (0) and RID Master (1) to DC2
Move-ADDirectoryServerOperationMasterRole -Identity "<DC2_NAME>" -OperationMasterRole PDCEmulator,RIDMaster
```

### Verification After Failover
Run `netdom query fsmo` to confirm the new role distribution:

```text
[TODO: Coller ici le résultat de `netdom query fsmo` après le transfert]
```

*(Placeholder : `![FSMO Transfer Verification](screenshots/fsmo_after_transfer.png)`)*

**Post-Transfer Sanity Checks:**
- [ ] Create a test user on `<DC2_NAME>`
- [ ] Change a user password and verify authentication
- [ ] Run `repadmin /replsummary` to confirm healthy replication

### Notes and Best Practices
- **Transfer vs. Seize:** Always use **Transfer** when both DCs are online. Only **Seize** (`ntdsutil`) if the original role holder is permanently dead and will never reconnect to the network.
- **Role Placement:** Keep the **PDC Emulator** and **RID Master** on a reliable, high-availability DC.

---

## Issues Encountered & Solutions

### Issue 1 – `[TODO: Titre du problème rencontré]`
- **The Challenge:** `[TODO]`
- **The Fix:** `[TODO]`

### Issue 2 – `[TODO: Titre du problème rencontré]`
- **The Challenge:** `[TODO]`
- **The Fix:** `[TODO]`

---

## Lessons Learned
- `[TODO: Ajouter les points clés retenus après la réalisation des tests]`

---

## Questions & Final Analysis

### 1. What are the impacts of each FSMO role crashing?
- **Schema Master:** *[TODO: Résumer l'impact – gel des modifications du schéma AD, pas d'impact sur les connexions quotidiennes]*
- **Domain Naming Master:** *[TODO: Résumer l'impact – impossible d'ajouter/supprimer un domaine dans la forêt]*
- **RID Master:** *[TODO: Résumer l'impact – impact différé jusqu'à épuisement du pool local de RIDs]*
- **PDC Emulator:** *[TODO: Résumer l'impact – critique : propagation des mots de passe, verrouillages de comptes, synchronisation NTP/Kerberos]*
- **Infrastructure Master:** *[TODO: Résumer l'impact – références inter-domaines non mises à jour dans une forêt multi-domaines]*

### 2. What strategies could you put in place to minimize these impacts in an organization?
1. **Redundancy:** Deploy at least two Domain Controllers across separate physical hosts (`hyps0901` & `hyps0902`).
2. **Strategic Role Placement:** Distribute roles appropriately (e.g., PDC Emulator + RID Master on a high-reliability DC).
3. **Transfer First, Seize Last:** Follow a strict documented failover procedure.
4. **Proactive Monitoring:** Monitor replication (`repadmin`), RID pool levels, and NTP time drift.
5. **Backups & Disaster Recovery Drills:** Maintain regular System State backups and test role transfers periodically.

---

## Tips, Troubleshooting & FAQ

### How to register the Active Directory Schema Snap-in?
By default, the Schema console is hidden in MMC. Open an elevated Command Prompt and run:
```cmd
regsvr32 schmmgmt.dll
```
Then open `mmc.exe` > **File** > **Add/Remove Snap-in...** > **Active Directory Schema**.

### How to check FSMO role holders quickly?
```cmd
netdom query fsmo
```