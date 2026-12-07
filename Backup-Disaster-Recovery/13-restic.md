# 15. restic (Linux / Windows / macOS)

> **Σύνοψη:** Το restic είναι σύγχρονο, ανοιχτού κώδικα εργαλείο backup με πάντα ενεργή κρυπτογράφηση, deduplication, snapshots και υποστήριξη πολλών cloud backends. Καλύπτει όσα λείπουν από το rsync.

---

## 15.1 Τι είναι

| Δυνατότητα | restic |
| --- | --- |
| **Κρυπτογράφηση** | Πάντα, AES-256 (δεν απενεργοποιείται) |
| **Deduplication** | Σε επίπεδο chunks (content-defined) |
| **Snapshots / versioning** | Ναι |
| **Συμπίεση** | Ναι (repository format v2) |
| **Επαλήθευση** | Ναι (`restic check`) |
| **Backends** | Local, SFTP, REST server, S3 (AWS / MinIO / Wasabi), Backblaze B2, Azure Blob, Google Cloud Storage, και μέσω **rclone** δεκάδες ακόμα |
| **Πλατφόρμες** | Linux, Windows, macOS, BSD |
| **Διανομή** | Ένα μόνο εκτελέσιμο αρχείο |

## 15.2 Βασικές έννοιες

| Έννοια | Σημασία |
| --- | --- |
| **Repository** | Η «αποθήκη» όπου αποθηκεύονται κρυπτογραφημένα και dedup τα δεδομένα |
| **Snapshot** | Ένα σημείο στον χρόνο, ένα συγκεκριμένο backup |
| **Password** | Κωδικός που προστατεύει το repository. **Χωρίς αυτόν δεν υπάρχει ανάκτηση.** |
| **Pack / Blob** | Εσωτερικές δομές αποθήκευσης δεδομένων |
| **Forget** | Διαγραφή **snapshots** (όχι απαραίτητα των δεδομένων τους) βάσει policy |
| **Prune** | Διαγραφή δεδομένων που δεν χρειάζονται πια (μετά το forget) |

---

## 15.3 Εγκατάσταση

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install restic

# RHEL / Fedora
sudo dnf install restic

# Αυτο-ενημέρωση στην τελευταία έκδοση
sudo restic self-update

# macOS
brew install restic

# Windows (winget)
winget install restic.restic
```

Έλεγχος:

```bash
restic version
```

## 15.4 Δημιουργία repository

```bash
# Τοπικό
restic init --repo /mnt/backup/restic-repo

# SFTP
restic -r sftp:backup@10.0.0.50:/srv/restic-repo init

# Amazon S3
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
restic -r s3:s3.amazonaws.com/my-backup-bucket init

# Backblaze B2
export B2_ACCOUNT_ID="..."
export B2_ACCOUNT_KEY="..."
restic -r b2:my-bucket:restic init

# Μέσω rclone (π.χ. OneDrive, Google Drive)
restic -r rclone:myremote:restic init
```

Θα ζητηθεί **κωδικός** (δύο φορές).

> ⚠️ **Φυλάξτε τον κωδικό σε ασφαλές μέρος** (password manager και εκτυπωμένο αντίγραφο). Χωρίς αυτόν, τα δεδομένα δεν ανακτώνται ποτέ.

## 15.5 Μεταβλητές περιβάλλοντος (για αυτοματοποίηση)

```bash
export RESTIC_REPOSITORY="/mnt/backup/restic-repo"
export RESTIC_PASSWORD_FILE="/root/.restic-password"   # αρχείο με τον κωδικό, chmod 600
```

Δημιουργία του αρχείου κωδικού χωρίς να καταγραφεί ο κωδικός στο ιστορικό εντολών (`history`):

```bash
sudo sh -c 'umask 077; read -rsp "Κωδικός repository: " p; printf "%s" "$p" > /root/.restic-password; echo'
```

Στη συνέχεια αρκεί `restic backup ...` χωρίς την επιλογή `-r`.

---

## 15.6 Backup

```bash
# Βασικό backup
restic backup /home /etc /srv/data

# Με εξαιρέσεις
restic backup /home --exclude="*.tmp" --exclude="/home/*/.cache" --exclude-caches

# Εξαιρέσεις από αρχείο
restic backup /home --exclude-file=/etc/restic/excludes.txt

# Με tags και host
restic backup /srv/data --tag daily --tag fileserver --host fs01

# Dry-run (τι θα συμβεί)
restic backup /srv/data --dry-run -v

# Backup από stdin (π.χ. dump βάσης)
mysqldump --single-transaction mydb | restic backup --stdin --stdin-filename mydb.sql

# Περιορισμός ταχύτητας upload (KiB/s)
restic backup /srv/data --limit-upload 5000
```

> Το restic χρησιμοποιεί αυτόματα το προηγούμενο snapshot ως βάση σύγκρισης και διαβάζει εκ νέου μόνο ό,τι άλλαξε. Δεν απαιτείται ειδική επιλογή.

Παράδειγμα αρχείου `/etc/restic/excludes.txt`:

```text
/home/*/.cache
/var/tmp
*.tmp
*.swp
node_modules
.Trash*
```

## 15.7 Προβολή και αναζήτηση

```bash
restic snapshots                       # Λίστα snapshots
restic snapshots --tag daily           # Φίλτρο ανά tag
restic snapshots --host fs01 --latest 3
restic ls latest                       # Αρχεία του τελευταίου snapshot
restic ls latest /srv/data/docs
restic find "report*.xlsx"             # Εύρεση αρχείου σε όλα τα snapshots
restic diff <snapID1> <snapID2>        # Διαφορές μεταξύ δύο snapshots
restic stats                           # Στατιστικά χώρου
restic stats --mode raw-data
```

## 15.8 Restore

```bash
# Επαναφορά του τελευταίου snapshot σε φάκελο
restic restore latest --target /tmp/restore

# Επαναφορά συγκεκριμένου snapshot
restic restore a1b2c3d4 --target /tmp/restore

# Επαναφορά μόνο συγκεκριμένου αρχείου/φακέλου
restic restore latest --target /tmp/restore --include /srv/data/docs

# Επαναφορά του τελευταίου snapshot για συγκεκριμένο host/path
restic restore latest --host fs01 --path /srv/data --target /tmp/restore

# Επαναφορά με επαλήθευση
restic restore latest --target /tmp/restore --verify

# Προσάρτηση των snapshots ως φάκελος (FUSE) για περιήγηση
mkdir /mnt/restic
restic mount /mnt/restic
# Περιήγηση: /mnt/restic/snapshots/latest/...
# Αποσύνδεση: Ctrl+C ή fusermount -u /mnt/restic

# Εξαγωγή ενός αρχείου στο stdout
restic dump latest /srv/data/config.ini > config.ini
```

---

## 15.9 Retention: `forget` και `prune`

```bash
# Εφαρμογή GFS πολιτικής και καθαρισμός
restic forget \
  --keep-hourly 24 \
  --keep-daily 7 \
  --keep-weekly 4 \
  --keep-monthly 12 \
  --keep-yearly 3 \
  --prune

# Προσομοίωση (τι θα διαγραφεί)
restic forget --keep-daily 7 --keep-weekly 4 --dry-run

# Retention ανά host/tag
restic forget --group-by host,tags --keep-daily 7 --keep-monthly 6 --prune
```

> Το `forget` διαγράφει τα snapshots. Το `prune` ελευθερώνει τον χώρο των δεδομένων που δεν χρησιμοποιούνται πια. Το `--prune` στο `forget` εκτελεί και τα δύο.

## 15.10 Έλεγχος ακεραιότητας

```bash
restic check                              # Έλεγχος δομής repository
restic check --read-data                  # Πλήρης ανάγνωση όλων των δεδομένων (αργό)
restic check --read-data-subset=10%       # Δειγματοληπτικός έλεγχος 10%
restic check --read-data-subset=1/10      # Το 1ο από 10 μέρη (εναλλάσσεται σε κάθε εκτέλεση)
```

> **Καλή πρακτική:** Εβδομαδιαίο `check` και μηνιαίο δειγματοληπτικό `--read-data-subset`.

## 15.11 Άλλες χρήσιμες εντολές

| Εντολή | Χρήση |
| --- | --- |
| `restic unlock` | Αν έμεινε lock από διακοπή (βεβαιωθείτε ότι δεν τρέχει άλλο restic) |
| `restic cache --cleanup` | Καθαρισμός cache |
| `restic key list` | Λίστα κωδικών/κλειδιών του repository |
| `restic key add` | Προσθήκη δεύτερου κωδικού (π.χ. για άλλον διαχειριστή) |
| `restic key remove <id>` | Αφαίρεση κωδικού |
| `restic key passwd` | Αλλαγή κωδικού |
| `restic copy --from-repo /old/repo` | Αντιγραφή snapshots σε άλλο repository (το 2ο αντίγραφο του 3-2-1) |
| `restic rewrite --exclude ...` | Επανεγγραφή snapshots (αφαίρεση αρχείων από παλιά snapshots) |
| `restic tag --add important <snapID>` | Προσθήκη tags |
| `restic migrate` | Αναβάθμιση format του repository |

---

## 15.12 Πλήρες script backup (Linux)

`/usr/local/bin/restic-backup.sh`

```bash
#!/usr/bin/env bash
# restic backup + retention + check, με ειδοποίηση σε σφάλμα
set -euo pipefail

export RESTIC_REPOSITORY="sftp:backup@10.0.0.50:/srv/restic-repo"
export RESTIC_PASSWORD_FILE="/root/.restic-password"

HOST_TAG="$(hostname -s)"
LOG="/var/log/restic-backup.log"
MAILTO="admin@lab.local"

notify_fail() {
  echo "restic backup FAILED on ${HOST_TAG} at $(date)" | mail -s "BACKUP FAILED: ${HOST_TAG}" "$MAILTO" || true
}
trap notify_fail ERR

{
  echo "=== $(date '+%F %T') START ==="

  # 1. Dump βάσης (αν υπάρχει)
  mkdir -p /srv/dumps
  if command -v mysqldump >/dev/null 2>&1; then
    mysqldump --single-transaction --all-databases | gzip > /srv/dumps/mysql-latest.sql.gz
  fi

  # 2. Backup
  restic backup /etc /home /srv /var/www \
    --exclude-file=/etc/restic/excludes.txt \
    --tag daily --host "$HOST_TAG" --verbose

  # 3. Retention
  restic forget --group-by host,tags \
    --keep-daily 7 --keep-weekly 4 --keep-monthly 12 --keep-yearly 3 --prune

  # 4. Έλεγχος (δειγματοληπτικός)
  restic check --read-data-subset=5%

  echo "=== $(date '+%F %T') END OK ==="
} >> "$LOG" 2>&1
```

```bash
sudo chmod 700 /usr/local/bin/restic-backup.sh
```

> Η εντολή `mail` απαιτεί εγκατεστημένο MTA/mailutils. Εναλλακτικά χρησιμοποιήστε webhook (Teams/Slack) ή το σύστημα monitoring του οργανισμού.

### systemd timer

`/etc/systemd/system/restic-backup.service`

```ini
[Unit]
Description=restic backup
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/restic-backup.sh
Nice=10
IOSchedulingClass=idle
```

`/etc/systemd/system/restic-backup.timer`

```ini
[Unit]
Description=Daily restic backup

[Timer]
OnCalendar=*-*-* 01:30:00
RandomizedDelaySec=10min
Persistent=true

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now restic-backup.timer
systemctl list-timers | grep restic
journalctl -u restic-backup.service -n 50
```

---

## 15.13 restic σε Windows (PowerShell)

```powershell
# Μεταβλητές περιβάλλοντος για τη συνεδρία
$env:RESTIC_REPOSITORY = "D:\restic-repo"
$env:RESTIC_PASSWORD_FILE = "C:\ProgramData\restic\password.txt"

restic init
restic backup C:\Users C:\Data --exclude "*.tmp" --exclude "C:\Users\*\AppData\Local\Temp"
restic snapshots
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
restic check
```

Προγραμματισμός με **Task Scheduler**:

```powershell
$action  = New-ScheduledTaskAction -Execute "powershell.exe" -Argument "-NoProfile -File C:\Scripts\restic-backup.ps1"
$trigger = New-ScheduledTaskTrigger -Daily -At 01:30
Register-ScheduledTask -TaskName "restic-backup" -Action $action -Trigger $trigger -User "SYSTEM" -RunLevel Highest
```

Για αρχεία που χρησιμοποιούνται εκείνη τη στιγμή, το restic σε Windows μπορεί να χρησιμοποιήσει VSS:

```powershell
restic backup C:\Data --use-fs-snapshot
```

---

## 15.14 Η στρατηγική 3-2-1 με restic

```bash
# 1) Τοπικό repository (γρήγορο restore)
restic -r /mnt/backup/restic-local backup /srv/data

# 2) Αντιγραφή (copy) των snapshots σε cloud repository (off-site)
restic -r s3:s3.amazonaws.com/my-offsite-bucket copy \
  --from-repo /mnt/backup/restic-local \
  --from-password-file /root/.restic-password
```

> **Προτεινόμενο:** Κατά τη δημιουργία του δεύτερου repository χρησιμοποιήστε `restic init --copy-chunker-params --from-repo /mnt/backup/restic-local ...`, ώστε το deduplication να λειτουργεί αποδοτικά μεταξύ των δύο repositories.

Για προστασία από ransomware ενεργοποιήστε **Object Lock / immutability** στο bucket και χρησιμοποιήστε ξεχωριστά credentials που **δεν έχουν δικαίωμα διαγραφής** (π.χ. append-only με `rest-server --append-only`).

> **Προσοχή:** Με ενεργό Object Lock, οι εντολές `forget`/`prune` δεν μπορούν να διαγράψουν δεδομένα πριν λήξει η περίοδος κλειδώματος. Το retention πρέπει να σχεδιαστεί με βάση αυτήν την περίοδο.

## 15.15 Ασφάλεια στο restic

- Χρήση `rest-server` με `--append-only`, ώστε ο client να μη μπορεί να διαγράψει παλιά snapshots. Το prune εκτελείται από ξεχωριστό, ασφαλές μηχάνημα.
- Ξεχωριστά credentials για backup και για prune.
- Ο κωδικός του repository δεν αποθηκεύεται μόνο στον δίσκο που προστατεύεται. Πρέπει να υπάρχει και άλλο αντίγραφο.
- Ο backup user δεν είναι διαχειριστής όπου δεν χρειάζεται.

---

[⬅️ Προηγούμενο](./12-rsync.md) | [📚 Περιεχόμενα](./README.md) | [Επόμενο ➡️](./14-Sygkrisi-Ergaleion.md)
