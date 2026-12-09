# 16. Σύγκριση εργαλείων και πότε χρησιμοποιούμε τι

> **Σύνοψη:** Δεν υπάρχει «καλύτερο» εργαλείο γενικά. Η επιλογή εξαρτάται από την πλατφόρμα, το επίπεδο προστασίας που απαιτείται (αρχεία, VM, εφαρμογή), τα RPO/RTO και το κόστος.

---

## 16.1 Πίνακας σύγκρισης

| Κριτήριο | Windows Server Backup | Veeam B&R | rsync | restic |
| --- | --- | --- | --- | --- |
| **Κόστος** | Δωρεάν (περιλαμβάνεται) | Εμπορικό (Community: περιορισμένη δωρεάν) | Δωρεάν | Δωρεάν |
| **Πλατφόρμα** | Windows Server | Windows backup server, πολλές πηγές | Linux / Unix | Linux / Windows / macOS |
| **Επίπεδο backup** | Αρχεία, volumes, system state, BMR | VM, agent, αρχεία, εφαρμογές, cloud | Αρχεία | Αρχεία |
| **Κρυπτογράφηση** | Όχι (εξωτερικά BitLocker) | Ναι | Όχι (μόνο in-transit μέσω SSH) | Ναι, πάντα |
| **Deduplication** | Περιορισμένη | Ναι | Όχι | Ναι |
| **Application-aware** | VSS βασικό | Πλήρες (Explorers) | Όχι | Όχι (dump / stdin) |
| **Κεντρική διαχείριση** | Όχι | Ναι | Όχι | Όχι |
| **Immutability** | Όχι | Ναι (Hardened repo, S3 Object Lock) | Όχι | Μέσω backend / append-only |
| **Cloud / off-site** | Περιορισμένο | Ναι | Μέσω SSH | Ναι, πολλά backends |
| **Instant recovery** | Όχι | Ναι | Όχι | Όχι (μόνο mount) |
| **Αυτοματοποίηση** | Schedule, PowerShell | Πλήρης | cron / scripts | cron / scripts |
| **Καμπύλη εκμάθησης** | Χαμηλή | Μεσαία | Χαμηλή–μεσαία | Μεσαία |
| **Ιδανικό για** | Μικρά/εκπαιδευτικά περιβάλλοντα, System State AD | Επιχειρήσεις, εικονικά περιβάλλοντα | Απλά syncs, mirror, scripts | Server/desktop backup με cloud |

## 16.2 Πρακτικές προτάσεις

| Περίπτωση | Προτεινόμενη λύση |
| --- | --- |
| Μικρό γραφείο, ένας Windows file server | WSB + off-site (π.χ. restic ή sync σε cloud) |
| Domain Controller | **System State** με WSB + backup της VM με Veeam |
| Εικονικό περιβάλλον (VMware / Hyper-V) | **Veeam** (+ hardened repository) |
| Linux servers, VPS | **restic** (+ S3 / B2) |
| Απλός συγχρονισμός / μεταφορά δεδομένων | **rsync** |
| Home lab | restic + Veeam Community + 3-2-1 |
| Microsoft 365 | Veeam Backup for Microsoft 365 ή άλλη λύση SaaS backup |

---

[⬅️ Προηγούμενο](./13-restic.md) | [📚 Περιεχόμενα](./README.md) | [Επόμενο ➡️](./15-Labs.md)
