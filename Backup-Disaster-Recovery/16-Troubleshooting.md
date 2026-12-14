# 18. Troubleshooting

> **Σύνοψη:** Μεθοδική διάγνωση αποτυχιών backup: πρώτα ο γενικός έλεγχος, μετά τα προβλήματα ανά εργαλείο και τέλος τα συχνά λάθη που οδηγούν σε αποτυχία κατά το restore.

---

## 18.1 Γενικός έλεγχος (όταν «δεν δουλεύει το backup»)

| Βήμα | Έλεγχος |
| :---: | --- |
| 1 | Τρέχει το job; Υπάρχει schedule; |
| 2 | Υπάρχει διαθέσιμος χώρος στον προορισμό **και** στην πηγή (για snapshots); |
| 3 | Είναι έγκυρα τα δικαιώματα/credentials; (Έληξε ο κωδικός του service account;) |
| 4 | Δικτυακή πρόσβαση (firewall, DNS, share) |
| 5 | Υγεία δίσκων (SMART), κατάσταση RAID |
| 6 | Logs (Event Viewer, Veeam logs, `journalctl`, έξοδος restic) |
| 7 | Ώρα συστήματος και NTP (λάθος ώρα προκαλεί προβλήματα) |
| 8 | Πρόσφατες αλλαγές (updates, νέο antivirus, αλλαγή δικτύου) |

## 18.2 Προβλήματα ανά εργαλείο

### Windows Server Backup

| Πρόβλημα | Λύση |
| --- | --- |
| *The backup failed to complete. Not enough free space* | Αύξηση χώρου ή μείωση versions (`wbadmin delete backup -keepVersions:N`) |
| *Shadow copy creation failed* | `vssadmin list writers`, επανεκκίνηση VSS service, έλεγχος χώρου στο C: |
| *VSS writer in failed state* | Επανεκκίνηση της υπηρεσίας του writer (π.χ. SQL Writer) |
| Ο δίσκος backup δεν φαίνεται | Είναι αφιερωμένος στο WSB. Χρησιμοποιήστε `wbadmin` ή Disk Management. |
| Δεν υπάρχουν παλιά σημεία σε share | Το network share κρατά μόνο το τελευταίο backup. Χρησιμοποιήστε δίσκο. |

### Veeam

| Ενέργεια | Λεπτομέρειες |
| --- | --- |
| Έλεγχος logs | `C:\ProgramData\Veeam\Backup\` |
| Προβλήματα VSS | `vssadmin list writers` στο guest |
| Ακεραιότητα | Εκτέλεση **Health Check** στο job |
| Δικτυακά | Έλεγχος θυρών (π.χ. 443, 902, 6160, 6162, 2500–3300 για data movers) |

> Οι θύρες διαφέρουν ανάλογα με την έκδοση και το περιβάλλον. Επιβεβαιώστε στο Veeam Help Center.

### rsync

| Σφάλμα | Αιτία / Ενέργεια |
| --- | --- |
| `rsync error: some files/attrs were not transferred (code 23)` | Δικαιώματα ή αρχεία που άλλαξαν. Ελέγξτε το log. |
| `code 24` | Αρχεία εξαφανίστηκαν κατά τη μεταφορά (συνήθως αθώο) |
| `Permission denied` | Χρήση `sudo` ή `--rsync-path="sudo rsync"` |
| `Connection refused / timed out` | Πρόβλημα SSH ή firewall |
| Αργή μεταφορά | Έλεγχος `-z`, `--bwlimit`, δίσκων, πλήθους μικρών αρχείων |

### restic

| Σφάλμα | Λύση |
| --- | --- |
| `Fatal: unable to open config file` | Λάθος repository / path / credentials |
| `wrong password or no key found` | Λάθος κωδικός |
| `repository is already locked` | Άλλο restic τρέχει ή διακόπηκε. Ελέγξτε και εκτελέστε `restic unlock`. |
| `Pack ... does not match` / checksum errors | Corruption στο backend. `restic check --read-data`, `restic repair index`, `restic repair snapshots` |
| Αργό prune | Χρήση `--max-unused` και `--max-repack-size` |

---

## 18.3 Συχνά λάθη (anti-patterns)

| Λάθος | Συνέπεια |
| --- | --- |
| Δεν γίνεται test restore | Ανακαλύπτετε ότι το backup είναι άχρηστο όταν το χρειάζεστε |
| Backup στον ίδιο δίσκο/server | Η βλάβη διαγράφει και τα δύο |
| Backup server στο domain με domain admin | Παραβίαση AD σημαίνει απώλεια backups |
| Χωρίς off-site/immutable αντίγραφο | Το ransomware καταστρέφει τα πάντα |
| Χωρίς monitoring | Αποτυχημένα jobs επί εβδομάδες χωρίς να το γνωρίζετε |
| Χάθηκε ο κωδικός κρυπτογράφησης | Τα backups δεν είναι αναγνώσιμα από κανέναν |
| Δεν τεκμηριώνεται το DR | Την ώρα της κρίσης κανείς δεν ξέρει τι να κάνει |
| Αγνόηση SaaS (M365) | Διαγραφή mailbox/SharePoint χωρίς δυνατότητα ανάκτησης |
| DR plan αποθηκευμένο μόνο στο εταιρικό δίκτυο | Όταν πέσει το δίκτυο, δεν είναι προσβάσιμο |
| Ίδιο retention για όλα | Σπατάλη χώρου ή ανεπαρκής προστασία |

---

[⬅️ Προηγούμενο](./15-Labs.md) | [📚 Περιεχόμενα](./README.md) | [Επόμενο ➡️](./17-Quiz-kai-Synentefxi.md)
