# 14. rsync (Linux)

> **Σύνοψη:** Το rsync είναι εργαλείο **συγχρονισμού** που μεταφέρει μόνο τις διαφορές. Με τις σωστές τεχνικές (`--link-dest`, versioning, κρυπτογραφημένος προορισμός) μπορεί να αποτελέσει τη βάση αξιόπιστου backup. Από μόνο του όμως δεν είναι σύστημα backup.

---

## 14.1 Τι είναι

Το **rsync** είναι κλασικό εργαλείο συγχρονισμού αρχείων. Αντιγράφει **μόνο τις διαφορές** (delta-transfer), τοπικά ή μέσω SSH. Είναι απλό, αξιόπιστο και αποτελεί τη βάση πολλών custom backup scripts.

> ⚠️ **Το rsync είναι εργαλείο συγχρονισμού, όχι πλήρες σύστημα backup.** Από μόνο του δεν παρέχει versioning, retention ή κρυπτογράφηση. Αν συγχρονίσετε με `--delete` και διαγραφεί κατά λάθος κάτι στην πηγή, θα διαγραφεί και από τον προορισμό. Γι' αυτό χρησιμοποιείται με τεχνικές snapshots (`--link-dest`).

## 14.2 Βασική σύνταξη

```bash
rsync [επιλογές] ΠΗΓΗ ΠΡΟΟΡΙΣΜΟΣ
```

## 14.3 Η κάθετος στο τέλος (trailing slash)

Η πιο συχνή αιτία λαθών στο rsync.

| Εντολή | Αποτέλεσμα |
| --- | --- |
| `rsync -av /data/ /backup/` | Αντιγράφει το **περιεχόμενο** του `/data` μέσα στο `/backup` |
| `rsync -av /data /backup/` | Δημιουργεί το `/backup/data` και βάζει τα αρχεία μέσα σε αυτό |

## 14.4 Βασικές επιλογές

| Επιλογή | Σημασία |
| --- | --- |
| `-a` | **Archive mode**: αναδρομικά, διατηρεί δικαιώματα, ιδιοκτήτες, χρόνους, symlinks (ισοδυναμεί με `-rlptgoD`) |
| `-v` | Verbose (αναλυτική έξοδος) |
| `-h` | Ανθρώπινα αναγνώσιμα μεγέθη |
| `-z` | Συμπίεση κατά τη μεταφορά (χρήσιμη σε αργά δίκτυα) |
| `-P` | `--partial --progress` (συνέχιση διακοπτόμενων μεταφορών και πρόοδος) |
| `-n` / `--dry-run` | **Προσομοίωση** χωρίς αλλαγές. Δοκιμάζετε πάντα πρώτα. |
| `--delete` | Διαγράφει από τον προορισμό ό,τι δεν υπάρχει πια στην πηγή (**προσοχή**) |
| `--exclude='*.tmp'` | Εξαίρεση προτύπων |
| `--exclude-from=FILE` | Εξαιρέσεις από αρχείο |
| `--include` | Συμπερίληψη (σε συνδυασμό με exclude) |
| `-A` | Διατήρηση ACLs |
| `-X` | Διατήρηση extended attributes |
| `-H` | Διατήρηση hard links |
| `--numeric-ids` | Χρήση αριθμητικών UID/GID (σωστό για restore σε άλλο σύστημα) |
| `--bwlimit=KB/s` | Περιορισμός εύρους ζώνης |
| `--link-dest=DIR` | Hard-link των αμετάβλητων αρχείων σε προηγούμενο backup (snapshots που εξοικονομούν χώρο) |
| `--backup --backup-dir=DIR` | Κρατά τα παλιά/διαγραμμένα αρχεία σε ξεχωριστό φάκελο |
| `-c` / `--checksum` | Σύγκριση με checksum (πιο αργό, πιο ακριβές) |
| `--stats` | Στατιστικά στο τέλος |
| `--log-file=FILE` | Καταγραφή σε αρχείο |
| `-e "ssh -p 2222 -i key"` | Καθορισμός shell/SSH επιλογών |
| `--rsync-path="sudo rsync"` | Εκτέλεση του rsync ως sudo στον απομακρυσμένο server |

## 14.5 Παραδείγματα

```bash
# 1. Τοπικό backup, δοκιμή (dry-run)
rsync -avhn /home/user/Documents/ /mnt/backup/Documents/

# 2. Πραγματική εκτέλεση με progress
rsync -avhP /home/user/Documents/ /mnt/backup/Documents/

# 3. Mirror (ακριβές αντίγραφο) - ΠΡΟΣΟΧΗ με --delete
rsync -avh --delete /srv/data/ /mnt/backup/data/

# 4. Μέσω SSH σε απομακρυσμένο server
rsync -avzP -e "ssh -p 22 -i ~/.ssh/backup_key" /srv/data/ backup@10.0.0.50:/backups/data/

# 5. Εξαιρέσεις
rsync -avh --exclude='*.tmp' --exclude='cache/' --exclude='.git/' /srv/app/ /mnt/backup/app/

# 6. Εξαιρέσεις από αρχείο
rsync -avh --exclude-from=/etc/rsync-excludes.txt /srv/ /mnt/backup/srv/

# 7. Pull: ο backup server τραβά τα δεδομένα από τον απομακρυσμένο (ασφαλέστερο μοντέλο)
rsync -avz -e ssh backup@web01:/var/www/ /mnt/backup/web01/www/

# 8. Backup ολόκληρου συστήματος (root) με σωστές εξαιρέσεις
sudo rsync -aAXHv --numeric-ids \
  --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found"} \
  / /mnt/backup/rootfs/

# 9. Περιορισμός bandwidth στα 5 MB/s
rsync -avh --bwlimit=5000 /srv/data/ backup@10.0.0.50:/backups/data/
```

> **Σημείωση:** Στο παράδειγμα 7 (pull) τα διαπιστευτήρια για πρόσβαση στην παραγωγή βρίσκονται στον backup server. Αν αυτός παραβιαστεί, μπορεί να διαβάσει τις πηγές, αλλά οι παραγωγικοί servers δεν μπορούν να διαγράψουν τα backups. Για τον λόγο αυτό το pull είναι το προτιμότερο μοντέλο.

---

## 14.6 Snapshots με `--link-dest`

Κάθε snapshot φαίνεται ως **πλήρες αντίγραφο**, αλλά τα αμετάβλητα αρχεία είναι **hard links** στο προηγούμενο. Έτσι καταλαμβάνουν χώρο μόνο οι αλλαγές.

```text
/backup/
├── 2026-10-28/   (full)
├── 2026-10-29/   (μόνο αλλαγές, τα υπόλοιπα hard links)
├── 2026-10-30/
└── latest -> 2026-10-30
```

### Script `/usr/local/bin/rsync-snapshot.sh`

```bash
#!/usr/bin/env bash
# rsync snapshot backup με link-dest και retention
set -euo pipefail

SRC="/srv/data/"
DEST_BASE="/mnt/backup/snapshots"
EXCLUDES="/etc/rsync-excludes.txt"
KEEP_DAYS=14
LOG="/var/log/rsync-snapshot.log"

TODAY="$(date +%F)"
DEST="${DEST_BASE}/${TODAY}"
LATEST="${DEST_BASE}/latest"

mkdir -p "$DEST_BASE"

# Αποφυγή παράλληλης εκτέλεσης
exec 9>/var/lock/rsync-snapshot.lock
flock -n 9 || { echo "Already running" >> "$LOG"; exit 1; }

echo "=== $(date '+%F %T') START ===" >> "$LOG"

LINK_OPT=()
if [[ -d "$LATEST" ]]; then
  LINK_OPT=(--link-dest="$LATEST")
fi

# Το ${LINK_OPT[@]+...} αποφεύγει σφάλμα "unbound variable" σε παλαιότερα bash
rsync -aAXH --numeric-ids --delete --stats \
  --exclude-from="$EXCLUDES" \
  ${LINK_OPT[@]+"${LINK_OPT[@]}"} \
  "$SRC" "${DEST}.partial/" >> "$LOG" 2>&1

# Μετονομασία μόνο αν ολοκληρώθηκε επιτυχώς
mv "${DEST}.partial" "$DEST"
ln -sfn "$DEST" "$LATEST"

# Retention: διαγραφή snapshots παλαιότερων από KEEP_DAYS
find "$DEST_BASE" -maxdepth 1 -type d -name '20??-??-??' -mtime +"$KEEP_DAYS" -exec rm -rf {} +

echo "=== $(date '+%F %T') END OK ===" >> "$LOG"
```

```bash
sudo chmod 700 /usr/local/bin/rsync-snapshot.sh
```

> **Προϋποθέσεις:** Το αρχείο `/etc/rsync-excludes.txt` πρέπει να υπάρχει (έστω και κενό). Ο προορισμός πρέπει να είναι σύστημα αρχείων που υποστηρίζει hard links (ext4, XFS, ZFS, όχι FAT/exFAT).

---

## 14.7 Αυτοματοποίηση

### cron

```bash
sudo crontab -e
```

```cron
# Κάθε μέρα στις 02:30
30 2 * * * /usr/local/bin/rsync-snapshot.sh
```

### systemd timer (προτεινόμενο, καλύτερη καταγραφή)

`/etc/systemd/system/rsync-snapshot.service`

```ini
[Unit]
Description=rsync snapshot backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/rsync-snapshot.sh
```

`/etc/systemd/system/rsync-snapshot.timer`

```ini
[Unit]
Description=Daily rsync snapshot backup

[Timer]
OnCalendar=*-*-* 02:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rsync-snapshot.timer
systemctl list-timers | grep rsync
```

---

## 14.8 Ασφαλής αυτοματοποίηση μέσω SSH

**1. Δημιουργία κλειδιού αποκλειστικά για το backup:**

```bash
ssh-keygen -t ed25519 -f ~/.ssh/backup_key -C "backup-job"
ssh-copy-id -i ~/.ssh/backup_key.pub backup@backup-server
```

> Για πλήρη αυτοματοποίηση το κλειδί συνήθως δημιουργείται **χωρίς passphrase**. Γι' αυτό είναι απαραίτητος ο περιορισμός του (βήμα 2), ώστε η κλοπή του να μην δίνει γενική πρόσβαση.

**2. Περιορισμός του κλειδιού στον απομακρυσμένο server** (`~/.ssh/authorized_keys`), με χρήση του wrapper `rrsync` που συνοδεύει το rsync:

```text
command="rrsync -ro /srv/data",restrict,from="10.0.0.10" ssh-ed25519 AAAA... backup-job
```

| Στοιχείο | Ρόλος |
| --- | --- |
| `rrsync -ro /srv/data` | Επιτρέπει rsync **μόνο ανάγνωση** και **μόνο** στο `/srv/data` |
| `restrict` | Απενεργοποιεί pty, agent forwarding, port forwarding, X11 |
| `from="10.0.0.10"` | Το κλειδί γίνεται δεκτό μόνο από τη συγκεκριμένη IP |

> Η θέση του `rrsync` (π.χ. `/usr/bin/rrsync`) και οι ακριβείς επιλογές εξαρτώνται από τη διανομή και την έκδοση του rsync. Ελέγξτε με `man rrsync`.

---

## 14.9 Restore με rsync

Το restore είναι απλώς αντίστροφος συγχρονισμός:

```bash
# Επαναφορά ενός αρχείου από snapshot
cp -a /mnt/backup/snapshots/2026-10-29/docs/report.odt /srv/data/docs/

# Επαναφορά ολόκληρου φακέλου (πρώτα dry-run)
rsync -avhn /mnt/backup/snapshots/2026-10-29/ /srv/data/
rsync -avh  /mnt/backup/snapshots/2026-10-29/ /srv/data/
```

## 14.10 Περιορισμοί του rsync

| Περιορισμός | Λύση |
| --- | --- |
| Όχι κρυπτογράφηση at-rest | Κρυπτογραφημένος δίσκος (LUKS) ή χρήση restic/borg |
| Όχι deduplication σε επίπεδο block | restic / borg |
| Όχι ενσωματωμένη επαλήθευση ακεραιότητας | `--checksum`, `sha256sum`, scripts |
| Όχι ενσωματωμένα alerts | Scripts + mail/monitoring |
| Με `--delete` μπορεί να σβήσει και τον προορισμό | Χρήση `--link-dest` / `--backup-dir`, versioning |
| Δεν «καταλαβαίνει» βάσεις δεδομένων | Πρώτα `mysqldump` / `pg_dump` ή snapshot (LVM/ZFS) και μετά rsync |

## 14.11 Backup βάσεων δεδομένων πριν το rsync

```bash
# MySQL / MariaDB
mysqldump --single-transaction --routines --triggers --all-databases | gzip > /srv/dumps/mysql-$(date +%F).sql.gz

# PostgreSQL
sudo -u postgres pg_dumpall | gzip > /srv/dumps/pg-$(date +%F).sql.gz
```

Στη συνέχεια το rsync ή το restic αντιγράφει τον φάκελο `/srv/dumps`.

---

[⬅️ Προηγούμενο](./11-Veeam-Backup-Replication.md) | [📚 Περιεχόμενα](./README.md) | [Επόμενο ➡️](./13-restic.md)
