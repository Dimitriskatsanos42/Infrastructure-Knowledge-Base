# 17. Hands-on Labs

> ⚠️ **Εργαστείτε σε εικονικές μηχανές. Μη δοκιμάζετε επικίνδυνες εντολές (π.χ. `--delete`) σε παραγωγικά δεδομένα.**

## Επισκόπηση

| Lab | Θέμα | Επίπεδο | Απαιτούμενο περιβάλλον |
| :---: | --- | --- | --- |
| 1 | Backup έναντι συγχρονισμού | Αρχάριο | Οποιοδήποτε σύστημα |
| 2 | Υπολογισμός RPO/RTO | Αρχάριο | Χαρτί / υπολογιστικό φύλλο |
| 3 | Windows Server Backup | Ενδιάμεσο | 1 Windows Server VM + 2ος δίσκος |
| 4 | Active Directory restore | Ενδιάμεσο | 1 DC (lab.local) |
| 5 | rsync snapshots | Ενδιάμεσο | 2 Linux VMs (ή 1 με δύο φακέλους) |
| 6 | restic 3-2-1 | Προχωρημένο | Linux + δεύτερο repository (MinIO / S3 / B2 / SFTP) |
| 7 | Veeam Community Edition | Προχωρημένο | Windows Server VM + hypervisor |
| 8 | Πλήρες DR drill | Προχωρημένο | DC + File Server + Linux web server |

---

## Lab 1: Η αποτυχία του «δεν είχα backup» (Αρχάριο)

**Στόχος:** Κατανόηση της σημασίας του restore.

1. Δημιουργήστε φάκελο με 10 δοκιμαστικά αρχεία.
2. Αντιγράψτε τον σε άλλο δίσκο/φάκελο (backup).
3. Διαγράψτε 2 αρχεία από την πηγή και τροποποιήστε 1.
4. Επαναφέρετε τα από το backup.
5. **Ερώτηση:** Τι θα είχε συμβεί αν είχατε κάνει συγχρονισμό αντί για backup;

## Lab 2: Υπολογισμός RPO/RTO (Αρχάριο)

**Σενάριο:** Εταιρεία έχει e-shop με 200 παραγγελίες/ώρα (μέση παραγγελία €50) και κάνει backup της βάσης κάθε 6 ώρες. Το restore διαρκεί 3 ώρες.

**Ερωτήσεις:**
- Ποιο είναι το RPO και ποιο το RTO;
- Πόσες παραγγελίες/έσοδα κινδυνεύουν να χαθούν στη χειρότερη περίπτωση;
- Τι προτείνετε;

<details>
<summary><b>Λύση</b></summary>

| Μέγεθος | Τιμή |
| --- | --- |
| **RPO** | 6 ώρες |
| **RTO** | 3 ώρες |
| Απώλεια δεδομένων (χειρότερη περίπτωση) | 6 × 200 = **1.200 παραγγελίες ≈ €60.000** |
| Απώλεια εσόδων λόγω διακοπής | 3 × 200 = 600 παραγγελίες ≈ €30.000 (δεν καταγράφονται) |

**Πρόταση:** Συχνά backups των transaction logs ή replication (RPO σε λεπτά) και αντιμετώπιση ως **Tier 1**.
</details>

## Lab 3: Windows Server Backup (Ενδιάμεσο)

**Απαιτήσεις:** 1 VM Windows Server με 2ο δίσκο (20 GB).

1. Εγκατάσταση του *Windows Server Backup*.
2. Δημιουργία φακέλου `C:\Data` με αρχεία.
3. Εκτέλεση backup:

   ```powershell
   wbadmin start backup -backupTarget:E: -include:C: -allCritical -quiet
   ```

4. Διαγραφή 2 αρχείων από το `C:\Data`.
5. Επαναφορά τους σε `D:\Restore`:

   ```powershell
   wbadmin get versions
   wbadmin start recovery -version:<VERSION_ID> -itemType:File -items:C:\Data -recoveryTarget:D:\Restore -recursive
   ```

6. Δημιουργία scheduled backup και έλεγχος του Event Log.
7. **Bonus:** System State backup και δοκιμή BMR σε κενή VM.

## Lab 4: Active Directory restore (Ενδιάμεσο)

1. Στήστε DC (`lab.local`) και δημιουργήστε OU `Sales` με 5 χρήστες.
2. Ενεργοποιήστε το **AD Recycle Bin**.
3. Εκτελέστε System State backup.
4. Διαγράψτε το OU/χρήστη και επαναφέρετέ τον με δύο τρόπους: (α) Recycle Bin, (β) authoritative restore σε DSRM.
5. Συγκρίνετε τους δύο τρόπους (χρόνος, πολυπλοκότητα, απαιτούμενο downtime).

## Lab 5: rsync snapshots (Ενδιάμεσο)

1. Στήστε 2 Linux VMs (ή 1 με δύο φακέλους).
2. Εγκαταστήστε το script `rsync-snapshot.sh` της [ενότητας 14](./12-rsync.md).
3. Εκτελέστε το 3 φορές, με αλλαγές στα αρχεία ανάμεσα στις εκτελέσεις.
4. Ελέγξτε τον χώρο:

   ```bash
   du -sh /mnt/backup/snapshots/*
   du -sh --apparent-size /mnt/backup/snapshots/*
   ```

5. Επαναφέρετε αρχείο από παλιό snapshot.
6. Προγραμματίστε την εκτέλεση με systemd timer.

## Lab 6: restic 3-2-1 (Προχωρημένο)

1. Αρχικοποιήστε τοπικό repository.
2. Backup ενός φακέλου με εξαιρέσεις.
3. Κάντε αλλαγές, δημιουργήστε νέο snapshot και δοκιμάστε `restic diff`.
4. Εκτελέστε `restic mount` και περιηγηθείτε στα snapshots.
5. Δημιουργήστε δεύτερο repository (MinIO / S3 / B2 ή SFTP) και εκτελέστε `restic copy`.
6. Εφαρμόστε `restic forget --keep-daily 3 --keep-weekly 2 --prune`.
7. Εκτελέστε `restic check --read-data-subset=20%`.
8. Προσομοιώστε απώλεια του τοπικού repository και κάντε restore από το off-site.

## Lab 7: Veeam Community Edition (Προχωρημένο)

1. Εγκαταστήστε το Veeam B&R σε Windows Server VM.
2. Προσθέστε Hyper-V/VMware host (ή Veeam Agent σε VM).
3. Δημιουργήστε repository (ξεχωριστός δίσκος, ReFS).
4. Δημιουργήστε backup job με application-aware processing και κρυπτογράφηση.
5. Εκτελέστε **Instant Recovery** μιας VM.
6. Επαναφέρετε ένα αρχείο με **Guest File Restore**.
7. Δημιουργήστε **Backup Copy Job** σε δεύτερο repository.
8. **Bonus:** SureBackup με virtual lab.

## Lab 8: Πλήρες DR drill (Tabletop + τεχνικό) (Προχωρημένο)

1. Σχεδιάστε μικρό περιβάλλον: DC, File Server, Linux web server.
2. Συμπληρώστε πίνακα RPO/RTO και Tier.
3. Υλοποιήστε backups με κατάλληλο εργαλείο ανά σύστημα.
4. **Προσομοιώστε καταστροφή:** διαγράψτε/καταστρέψτε όλες τις VMs.
5. Ακολουθήστε το runbook σας (σειρά: DC → File Server → Web).
6. Μετρήστε **RTA** και **RPA** και συγκρίνετέ τα με τους στόχους.
7. Συμπληρώστε έκθεση «Lessons Learned» (δείτε το [template DR Test](./18-Templates-Checklists-Glossary.md)).

---

[⬅️ Προηγούμενο](./14-Sygkrisi-Ergaleion.md) | [📚 Περιεχόμενα](./README.md) | [Επόμενο ➡️](./16-Troubleshooting.md)
