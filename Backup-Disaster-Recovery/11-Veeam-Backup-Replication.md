# 13. Veeam Backup & Replication

> **Σύνοψη:** Το Veeam Backup & Replication (VBR) είναι από τα πιο διαδεδομένα enterprise εργαλεία backup. Η ενότητα καλύπτει αρχιτεκτονική, εγκατάσταση, jobs, restore, επαλήθευση, replication, immutability, καλές πρακτικές και συνήθη προβλήματα.

---

## 13.1 Τι είναι

Το **Veeam Backup & Replication (VBR)** υποστηρίζει **VMware vSphere, Microsoft Hyper-V, Nutanix AHV, Proxmox** (ανάλογα με την έκδοση), φυσικούς servers (Veeam Agent για Windows/Linux), file shares και cloud workloads.

> **Σημείωση:** Οι ακριβείς δυνατότητες εξαρτώνται από την έκδοση και την άδεια (Community / Foundation / Advanced / Universal). Υπάρχει **Community Edition** για περιορισμένο αριθμό workloads, κατάλληλη για εκμάθηση και lab. Ελέγχετε πάντα την τρέχουσα τεκμηρίωση και τους όρους στο [veeam.com](https://www.veeam.com).

---

## 13.2 Αρχιτεκτονική και βασικές συνιστώσες

```mermaid
flowchart LR
    subgraph Production
        H["Hypervisor / vCenter / Hyper-V"]
        VMs[("VMs")]
    end
    BS["Backup Server<br/>VBR Console + Database"]
    PX["Backup Proxy"]
    RP[("Backup Repository")]
    CP[("Copy Repository / Cloud / Tape")]
    H --- VMs
    BS --> PX
    PX -->|"Διαβάζει δεδομένα VM"| H
    PX -->|"Γράφει"| RP
    RP -->|"Backup Copy"| CP
```

| Συνιστώσα | Ρόλος |
| --- | --- |
| **Backup Server** | Ο «εγκέφαλος»: διαχείριση jobs, schedules, configuration και βάσης δεδομένων (PostgreSQL ή SQL Server, ανάλογα με την έκδοση) |
| **Veeam Console** | Γραφική διεπαφή διαχείρισης (και Web UI σε νεότερες εκδόσεις) |
| **Backup Proxy** | Μετακινεί δεδομένα από την πηγή στο repository (επεξεργασία, συμπίεση, dedup, κρυπτογράφηση) |
| **Backup Repository** | Ο χώρος αποθήκευσης των backups (Windows/Linux server, NAS, SMB share, dedup appliance, object storage) |
| **Scale-Out Backup Repository (SOBR)** | Ομαδοποίηση repositories σε tiers: Performance → Capacity → Archive |
| **Mount Server** | Χρησιμοποιείται για file-level και application-item restore |
| **Guest Interaction Proxy / Gateway Server** | Ειδικοί ρόλοι για guest OS και cloud/NAS |
| **Hardened Repository** | Linux repository με **immutability** (δεν διαγράφεται από επιτιθέμενους ή διαχειριστές) |

---

## 13.3 Προαπαιτούμενα και σχεδιασμός εγκατάστασης

| Τομέας | Απαίτηση / Σύσταση |
| --- | --- |
| **Backup Server** | Windows Server (σύμφωνα με τα system requirements της έκδοσης). CPU/RAM ανάλογα με τα jobs (π.χ. 4 vCPU / 8–16 GB RAM για lab). |
| **Βάση δεδομένων** | Η έκδοση συνοδεύεται από ενσωματωμένη βάση (PostgreSQL σε v12+ για νέες εγκαταστάσεις). Για μεγάλα περιβάλλοντα, εξωτερικός SQL Server ή PostgreSQL. |
| **Repository** | Ξεχωριστός δίσκος/volume (τοπικά, NAS, Linux Hardened). Προτείνεται **ReFS** (Windows) ή **XFS με reflink** (Linux) για **fast clone**: ταχύτερα synthetic fulls και εξοικονόμηση χώρου. |
| **Δίκτυο** | Επαρκές εύρος ζώνης. Ιδανικά ξεχωριστό VLAN για το backup. |
| **Λογαριασμοί** | Ξεχωριστοί service accounts με ελάχιστα δικαιώματα. |
| **Ασφάλεια** | Ο backup server προτείνεται **εκτός παραγωγικού domain** ή σε ειδικό management domain, ενημερωμένος και με MFA. |

---

## 13.4 Εγκατάσταση (περίληψη βημάτων)

1. Λήψη του ISO από το Veeam (απαιτείται δωρεάν λογαριασμός).
2. Mount του ISO στον Windows Server και εκτέλεση του **Setup**.
3. **Install Veeam Backup & Replication**, αποδοχή όρων και επιλογή άδειας (`.lic`) ή Community.
4. Επιλογή φακέλου εγκατάστασης και service account.
5. Εγκατάσταση prerequisites και βάσης δεδομένων.
6. Άνοιγμα της **Veeam Backup & Replication Console**.

---

## 13.5 Αρχική ρύθμιση

| Βήμα | Ενέργεια | Πλοήγηση |
| :---: | --- | --- |
| 1 | **Προσθήκη διακομιστή πηγής** (vCenter, ESXi, Hyper-V host, Windows/Linux server) | *Backup Infrastructure → Managed Servers → Add Server* |
| 2 | **Δημιουργία Repository** (Directly attached / Network attached / Object storage / Hardened Repository) | *Backup Infrastructure → Backup Repositories → Add Repository* |
| 3 | **Προσθήκη Proxy** (προαιρετικό σε μικρά περιβάλλοντα, ο backup server λειτουργεί και ως proxy) | *Backup Infrastructure → Backup Proxies* |
| 4 | **Διαπιστευτήρια** για πρόσβαση στις VMs | *Credentials and Passwords* |
| 5 | **Ειδοποιήσεις email** | *Main Menu → General Options → E-mail Settings* |
| 6 | **Κρυπτογράφηση**: διαχείριση κλειδιών και backup του configuration | *Password Manager* |

---

## 13.6 Τύποι εργασιών (Jobs)

| Job | Σκοπός |
| --- | --- |
| **Backup Job (VM)** | Backup VMs (VMware, Hyper-V κ.ά.) |
| **Agent Backup Job** | Backup φυσικών servers/workstations (Veeam Agent for Windows/Linux) |
| **File Backup / NAS Backup** | Backup SMB/NFS shares και object storage |
| **Backup Copy Job** | Αντιγραφή backups σε δεύτερο repository / cloud (το «2» και το «1» του 3-2-1) |
| **Replication Job** | Συγχρονισμός VM σε άλλο host/site, για γρήγορο failover |
| **CDP (Continuous Data Protection)** | Συνεχής προστασία VMware VMs (RPO δευτερολέπτων) |
| **SureBackup Job** | Αυτόματη δοκιμή restore σε απομονωμένο lab (virtual lab) |
| **Tape Job** | Backup σε ταινίες |
| **Configuration Backup** | Backup της ίδιας της διαμόρφωσης του Veeam |

---

## 13.7 Δημιουργία Backup Job (VM): βήμα βήμα

1. *Home → Backup Job → Virtual Machine → VMware vSphere / Hyper-V*.
2. **Name:** π.χ. `Prod-VMs-Daily`.
3. **Virtual Machines:** επιλογή VMs, φακέλων ή tags. Προτιμώνται **tags/folders** για αυτόματη ένταξη νέων VMs.
4. **Storage:** επιλογή repository, **Retention policy** (π.χ. 14 restore points), **GFS retention** (weekly/monthly/yearly) και κουμπί **Advanced**.
5. **Advanced Settings:**

   | Ρύθμιση | Σύσταση |
   | --- | --- |
   | *Backup mode* | Forward incremental (προτείνεται) ή Reverse incremental |
   | *Active full / Synthetic full* | π.χ. εβδομαδιαίο synthetic full |
   | *Compression & Deduplication* | Optimal / High |
   | *Encryption* | ✅ Ενεργοποίηση με password |
   | *Maintenance* | Health check (αυτόματος έλεγχος ακεραιότητας), defragment/compact |

6. **Guest Processing:**
   - ✅ **Application-aware processing** (VSS για SQL, Exchange, AD)
   - ✅ **Guest file system indexing** (για γρήγορη αναζήτηση αρχείων)
   - Διαπιστευτήρια guest
   - Truncate logs (SQL/Exchange), αν απαιτείται
7. **Schedule:** π.χ. καθημερινά στις 22:00, με retry σε αποτυχία.
8. **Finish** → *Run the job when I click Finish* → έλεγχος ότι το αποτέλεσμα είναι **Success**.

---

## 13.8 Τύποι επαναφοράς (Restore)

| Τύπος | Πότε χρησιμοποιείται | Περιγραφή |
| --- | --- | --- |
| **Instant Recovery** | Πέφτει VM και χρειάζεται άμεση λειτουργία | Η VM **εκκινεί απευθείας από το backup** (σε δευτερόλεπτα/λεπτά) και στη συνέχεια μεταφέρεται στην παραγωγή (*Storage vMotion* / *Quick Migration*) |
| **Full VM Restore** | Ολική επαναφορά VM | Επαναφορά στην αρχική ή σε νέα θέση |
| **Guest Files Restore** | Επαναφορά αρχείων | Αναζήτηση και επαναφορά αρχείου από VM χωρίς πλήρες restore της VM |
| **Application Items Restore** | Επαναφορά items εφαρμογής | **Veeam Explorers**: Active Directory (αντικείμενα), Exchange (mailboxes/emails), SQL (βάσεις/πίνακες), SharePoint, Oracle, PostgreSQL |
| **Disk Restore (VMDK/VHDX)** | Επαναφορά μεμονωμένου δίσκου | Δημιουργία δίσκου και attach |
| **Restore to Azure/AWS** | Μετάβαση σε cloud | DR ή migration |
| **Bare Metal Restore (Agent)** | Φυσικός server | Εκκίνηση από **Veeam Recovery Media (ISO/USB)** |
| **Secure Restore** | Έλεγχος για malware | Σάρωση με antivirus **πριν** την επαναφορά |
| **Export / Publish Disks** | Ανάκτηση δεδομένων χωρίς πλήρες restore | Προσάρτηση δίσκου από backup |

### Παράδειγμα: επαναφορά διαγραμμένου αρχείου

1. *Home → Backups → Disk → (το job) →* επιλογή VM → **Restore guest files (Windows)**.
2. Επιλογή restore point (π.χ. χθες).
3. Ανοίγει το **File Explorer**. Πλοήγηση στο αρχείο, δεξί κλικ → **Restore → Overwrite** ή **Copy to…**.

---

## 13.9 SureBackup: αυτόματη επαλήθευση

Το SureBackup ξεκινά VMs από backup σε **απομονωμένο virtual lab** και ελέγχει:

- ότι η VM εκκινεί (heartbeat),
- ότι ανταποκρίνεται σε ping,
- ότι οι εφαρμογές/υπηρεσίες τρέχουν (scripts, port checks),
- προαιρετικά, **antivirus scan** και **YARA rules**.

Υλοποιεί το «**0 errors**» της στρατηγικής 3-2-1-1-0.

---

## 13.10 Replication και Failover

| Έννοια | Περιγραφή |
| --- | --- |
| **Replica** | Αντίγραφο VM σε ετοιμότητα στο DR site |
| **Failover** | Ενεργοποίηση της replica (RTO σε λεπτά) |
| **Planned failover** | Προγραμματισμένη μετάβαση χωρίς απώλεια δεδομένων |
| **Permanent failover** | Η replica γίνεται η νέα παραγωγή |
| **Failback** | Επιστροφή στην αρχική VM |
| **Failover Plan** | Προκαθορισμένη σειρά εκκίνησης πολλών VMs |

---

## 13.11 Hardened Linux Repository (immutability)

- Linux server (π.χ. Ubuntu/RHEL) με **XFS** και immutable flag στα αρχεία backup.
- Το Veeam γράφει μέσω **single-use credentials**, που δεν αποθηκεύονται.
- Ακόμα και αν ο backup server παραβιαστεί, το αντίγραφο **δεν μπορεί να διαγραφεί** μέχρι να λήξει η περίοδος immutability (π.χ. 14 ημέρες).
- Είναι ο πιο διαδεδομένος τρόπος υλοποίησης του «**1 immutable**» αντιγράφου.

---

## 13.12 Veeam Best Practices (σύνοψη)

| Θέμα | Πρακτική |
| --- | --- |
| **Στρατηγική** | 3-2-1-1-0 με Backup Copy Job σε immutable repository |
| **Repository** | ReFS/XFS με fast clone, ξεχωριστό από τον backup server |
| **Ασφάλεια server** | Εκτός domain ή σε management domain, MFA, patching, περιορισμένη πρόσβαση |
| **Κρυπτογράφηση** | Ενεργή σε jobs και copy jobs. Backup του encryption password |
| **Configuration Backup** | Ενεργό και αποθηκευμένο **εκτός** του backup server |
| **Application-aware** | Πάντα για DC, SQL, Exchange |
| **Έλεγχοι** | Health check, SureBackup, μηνιαίο restore test |
| **Παρακολούθηση** | Veeam ONE ή email alerts, Veeam Service Provider Console |
| **Tags** | Χρήση tags για δυναμική ένταξη VMs σε jobs |
| **Χώρος** | Alert όταν το repository ξεπεράσει το 80% |
| **Ενημερώσεις** | Εφαρμογή cumulative patches/hotfixes |
| **Εξαιρέσεις** | Εξαίρεση swap/pagefile και temp δίσκων όπου ταιριάζει |

---

## 13.13 Συνήθη προβλήματα

| Σύμπτωμα | Πιθανή αιτία | Λύση |
| --- | --- | --- |
| *Failed to create snapshot* | Αποτυχία VM snapshot, VMware Tools, lock αρχείου | Έλεγχος VMware Tools, διαγραφή παλιών snapshots, consolidation |
| *VSS failed* / *Application-aware processing failed* | Σφάλμα VSS writers στο guest | `vssadmin list writers`, επανεκκίνηση υπηρεσιών VSS/SQL, έλεγχος χώρου |
| *Cannot connect to guest* | Firewall, credentials | Άνοιγμα RPC/SMB, έλεγχος λογαριασμού |
| *Repository out of space* | Retention / μέγεθος | Αύξηση χώρου, ρύθμιση retention, dedup |
| *Backup chain broken / corrupted* | Διακοπή, πρόβλημα δίσκου | Health check, active full |
| *CBT reset* | Αλλαγή ή ενημέρωση | Φυσιολογικό. Το επόμενο run θα είναι πιο αργό |

---

[⬅️ Προηγούμενο](./10-Windows-Server-Backup.md) | [📚 Περιεχόμενα](./README.md)
