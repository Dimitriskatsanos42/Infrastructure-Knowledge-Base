# 14. rsync (Linux)

### 14.1 Τι είναι
Το **rsync** είναι κλασικό εργαλείο συγχρονισμού αρχείων. Αντιγράφει **μόνο τις διαφορές** (delta-transfer), τοπικά ή μέσω SSH. Είναι απλό, αξιόπιστο, και αποτελεί τη βάση πολλών custom backup scripts.

> ⚠️ **Το rsync είναι εργαλείο συγχρονισμού, όχι πλήρες σύστημα backup.** Από μόνο του δεν κάνει versioning/retention/κρυπτογράφηση. Αν συγχρονίσεις με `--delete` και σβήσεις κατά λάθος κάτι στην πηγή, θα διαγραφεί και από τον προορισμό. Γι' αυτό χρησιμοποιείται με τεχνικές snapshots (`--link-dest`).

### 14.2 Βασική σύνταξη

```bash
rsync [επιλογές] ΠΗΓΗ ΠΡΟΟΡΙΣΜΟΣ
```

### 14.3 Το πιο σημαντικό: η κάθετος στο τέλος (trailing slash)

```bash
rsync -av /data/  /backup/    # αντιγράφει το ΠΕΡΙΕΧΟΜΕΝΟ του /data μέσα στο /backup
rsync -av /data   /backup/    # δημιουργεί /backup/data με όλα μέσα
```

### 14.4 Βασικές επιλογές

| Επιλογή | Σημασία |
|---|---|
| `-a` | **Archive mode**: αναδρομικά, διατηρεί δικαιώματα, ιδιοκτήτες, χρόνους, symlinks (ισοδυναμεί με `-rlptgoD`) |
| `-v` | Verbose (αναλυτικά) |
| `-h` | Ανθρώπινα αναγνώσιμα μεγέθη |
| `-z` | Συμπίεση κατά τη μεταφορά (χρήσιμο για αργά δίκτυα) |
| `-P` | `--partial --progress` (συνέχιση διακοπτόμενων μεταφορών και πρόοδος) |
| `-n` / `--dry-run` | **Προσομοίωση** χωρίς αλλαγές (πάντα δοκίμασε πρώτα!) |
| `--delete` | Διαγράφει από τον προορισμό ό,τι δεν υπάρχει πια στην πηγή (**προσοχή!**) |
| `--exclude='*.tmp'` | Εξαίρεση προτύπων |
| `--exclude-from=file` | Εξαιρέσεις από αρχείο |
| `--include` | Συμπερίληψη (σε συνδυασμό με exclude) |
| `-A` | Διατήρηση ACLs |
| `-X` | Διατήρηση extended attributes |
| `-H` | Διατήρηση hard links |
| `--numeric-ids` | Χρήση αριθμητικών UID/GID (σωστό για restore σε άλλο σύστημα) |
| `--bwlimit=KB/s` | Περιορισμός εύρους ζώνης |
| `--link-dest=DIR` | Hard-link αμετάβλητων αρχείων σε προηγούμενο backup (snapshots που εξοικονομούν χώρο) |
| `--backup --backup-dir=DIR` | Κρατά τα παλιά/διαγραμμένα αρχεία σε φάκελο |
| `--checksum` / `-c` | Σύγκριση με checksum (πιο αργό, πιο ακριβές) |
| `--stats` | Στατιστικά στο τέλος |
| `--log-file=FILE` | Καταγραφή σε αρχείο |
| `-e "ssh -p 2222 -i key"` | Καθορισμός shell/SSH επιλογών |
| `--rsync-path="sudo rsync"` | Εκτέλεση rsync ως sudo στον απομακρυσμένο |

### 14.5 Παραδείγματα

```bash
# 1. Τοπικό backup, δοκιμή (dry-run)
rsync -avhn /home/user/Documents/ /mnt/backup/Documents/

# 2. Πραγματικό τρέξιμο με progress
rsync -avhP /home/user/Documents/ /mnt/backup/Documents/

# 3. Mirror (ακριβές αντίγραφο) - ΠΡΟΣΟΧΗ με --delete
rsync -avh --delete /srv/data/ /mnt/backup/data/

# 4. Μέσω SSH σε απομακρυσμένο server
rsync -avzP -e "ssh -p 22 -i ~/.ssh/backup_key" /srv/data/ backup@10.0.0.50:/backups/data/

# 5. Εξαιρέσεις
rsync -avh --exclude='*.tmp' --exclude='cache/' --exclude='.git/' /srv/app/ /mnt/backup/app/

# 6. Εξαιρέσεις από αρχείο
rsync -avh --exclude-from=/etc/rsync-excludes.txt /srv/ /mnt/backup/srv/

# 7. Pull: τράβηγμα από απομακρυσμένο server προς τα εδώ (ασφαλέστερο μοντέλο)
rsync -avz -e ssh backup@web01:/var/www/ /mnt/backup/web01/www/

# 8. Backup ολόκληρου συστήματος (root) με σωστές εξαιρέσεις
sudo rsync -aAXHv --numeric-ids \
  --exclude={"/dev/*","/proc/*","/sys/*","/tmp/*","/run/*","/mnt/*","/media/*","/lost+found"} \
  / /mnt/backup/rootfs/

# 9. Περιορισμός bandwidth 5 MB/s
rsync -avh --bwlimit=5000 /srv/data/ backup@10.0.0.50:/backups/data/
```

### 14.6 Snapshots με `--link-dest` (πραγματική εξοικονόμηση χώρου)

Κάθε snapshot φαίνεται ως **πλήρες αντίγραφο**, αλλά τα αμετάβλητα αρχεία είναι **hard links** στο προηγούμενο → καταλαμβάνουν χώρο μόνο οι αλλαγές.

```
/backup/
├── 2026-10-28/   (full)
├── 2026-10-29/   (μόνο αλλαγές, τα υπόλοιπα hard links)
├── 2026-10-30/
└── latest -> 2026-10-30
```

#### Script `/usr/local/bin/rsync-snapshot.sh`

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

rsync -aAXH --numeric-ids --delete --stats \
  --exclude-from="$EXCLUDES" \
  "${LINK_OPT[@]}" \
  "$SRC" "${DEST}.partial/" >> "$LOG" 2>&1

# Μετονομασία μόνο αν ολοκληρώθηκε επιτυχώς
mv "${DEST}.partial" "$DEST"
ln -sfn "$DEST" "$LATEST"

# Retention: διαγραφή snapshots παλαιότερα από KEEP_DAYS
find "$DEST_BASE" -maxdepth 1 -type d -name '20??-??-??' -mtime +"$KEEP_DAYS" -exec rm -rf {} +

echo "=== $(date '+%F %T') END OK ===" >> "$LOG"
```

```bash
sudo chmod +x /usr/local/bin/rsync-snapshot.sh
```

### 14.7 Αυτοματοποίηση με cron

```bash
sudo crontab -e
```
```cron
# Κάθε μέρα στις 02:30
30 2 * * * /usr/local/bin/rsync-snapshot.sh
```

Ή με **systemd timer** (προτεινόμενο, έχει καλύτερη καταγραφή):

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

### 14.8 Ασφαλής αυτοματοποίηση μέσω SSH

1. Δημιουργία κλειδιού **χωρίς** passphrase για το backup (ή με ssh-agent):
```bash
ssh-keygen -t ed25519 -f ~/.ssh/backup_key -C "backup-job"
ssh-copy-id -i ~/.ssh/backup_key.pub backup@backup-server
```
2. **Περιορισμός** του κλειδιού στον απομακρυσμένο server (`~/.ssh/authorized_keys`):
```
command="rsync --server --sender -logDtpre.iLsfxCIvu . /srv/data/",no-pty,no-agent-forwarding,no-port-forwarding,from="10.0.0.10" ssh-ed25519 AAAA... backup-job
```
Έτσι το κλειδί μπορεί να τρέξει **μόνο** συγκεκριμένη εντολή rsync, και μόνο από συγκεκριμένη IP. (Για ευκολία μπορείς να χρησιμοποιήσεις τον wrapper `rrsync`.)

### 14.9 Restore με rsync

Το restore είναι απλά αντίστροφος συγχρονισμός:
```bash
# Επαναφορά ενός αρχείου από snapshot
cp -a /mnt/backup/snapshots/2026-10-29/docs/report.odt /srv/data/docs/

# Επαναφορά ολόκληρου φακέλου (πρώτα dry-run!)
rsync -avhn /mnt/backup/snapshots/2026-10-29/ /srv/data/
rsync -avh  /mnt/backup/snapshots/2026-10-29/ /srv/data/
```

### 14.10 Περιορισμοί του rsync

| Περιορισμός | Λύση |
|---|---|
| Όχι κρυπτογράφηση at-rest | Κρυπτογραφημένος δίσκος (LUKS) ή χρήση restic/borg |
| Όχι deduplication σε επίπεδο block | restic/borg |
| Όχι ενσωματωμένη επαλήθευση ακεραιότητας | `--checksum`, `sha256sum`, scripts |
| Όχι ενσωματωμένα alerts | Scripts + mail/monitoring |
| Με `--delete` μπορεί να σβήσει και τον προορισμό | Χρήση `--link-dest`/`--backup-dir`, versioning |
| Δεν καταλαβαίνει βάσεις δεδομένων | Πρώτα `mysqldump`/`pg_dump` ή snapshot (LVM/ZFS) και μετά rsync |

### 14.11 Backup βάσεων δεδομένων πριν το rsync

```bash
# MySQL / MariaDB
mysqldump --single-transaction --routines --triggers --all-databases | gzip > /srv/dumps/mysql-$(date +%F).sql.gz

# PostgreSQL
sudo -u postgres pg_dumpall | gzip > /srv/dumps/pg-$(date +%F).sql.gz
```
Στη συνέχεια το rsync/restic αντιγράφει τον φάκελο `/srv/dumps`.

---

[⬅️ Προηγούμενο](11-Veeam-Backup-Replication.md) | [📚 Περιεχόμενα](README.md) | [Επόμενο ➡️](13-restic.md)
