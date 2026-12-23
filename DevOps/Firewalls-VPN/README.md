# 🔥 Firewalls & VPN

Σημειώσεις, οδηγοί και labs για firewalls (pfSense, Linux) και VPN (WireGuard, OpenVPN, IPsec).

## 📚 Περιεχόμενα

| # | Αρχείο | Θέμα |
|---|--------|------|
| 1 | [Βασικές έννοιες](01-firewall-fundamentals.md) | Τύποι firewall, stateful inspection, NAT, zones |
| 2 | [pfSense](02-pfsense-configuration.md) | Interfaces, aliases, κανόνες, NAT, hardening |
| 3 | [Linux Firewall](03-linux-firewall.md) | UFW και nftables |
| 4 | [WireGuard](04-wireguard-remote-access.md) | Remote access VPN |
| 5 | [OpenVPN](05-openvpn-remote-access.md) | Remote access VPN με πιστοποιητικά |
| 6 | [Site-to-Site IPsec](06-site-to-site-ipsec.md) | Διασύνδεση δύο γραφείων |
| 7 | [Troubleshooting](07-troubleshooting.md) | Μεθοδολογία και συνηθισμένα προβλήματα |
| 8 | [Labs](08-labs.md) | Πρακτικές ασκήσεις |

**Έτοιμα αρχεία:** [`configs/`](configs/) · **Πρότυπα:** [`templates/`](templates/)

## 🗺️ Τοπολογία αναφοράς

```
                        Internet
                            |
                     WAN 203.0.113.10
                       [ pfSense ]
        ___________________|____________________
       |                   |                    |
  LAN 10.10.10.0/24   DMZ 10.10.20.0/24   VPN 10.10.50.0/24
   (χρήστες)           (web server)        (WireGuard)
```

| Δίκτυο | Subnet | Gateway |
|--------|--------|---------|
| LAN | 10.10.10.0/24 | 10.10.10.1 |
| DMZ | 10.10.20.0/24 | 10.10.20.1 |
| WireGuard | 10.10.50.0/24 | 10.10.50.1 |
| OpenVPN | 10.10.60.0/24 | 10.10.60.1 |
| Υποκατάστημα | 10.20.10.0/24 | 10.20.10.1 |

> ⚠️ Οι public IP (`203.0.113.x`, `198.51.100.x`) είναι διευθύνσεις τεκμηρίωσης (RFC 5737). Αντικατάστησέ τις με τις δικές σου στο lab και **μην ανεβάζεις ποτέ private keys ή πραγματικά configs**.
