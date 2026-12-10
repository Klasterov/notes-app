# Laboratorul 4 – Securizează serverul Linux

**Varianta:** 13

**Durată:** 90 de minute

**Utilizator Linux:** `victor`

**Mediu de exersare:** Killercoda, Ubuntu 24.04.5 LTS

**Adresa IP publică:** Nu este disponibilă; nu a fost creat un Droplet.

**Status:** Exerciții parțiale. Killercoda este un sandbox temporar, nu un server public dedicat.

## 1. Valorile variantei 13

| Parametru | Valoare |
|---|---|
| Utilizator obișnuit | `victor` |
| Hostname | `notes-victor` |
| Fail2ban `maxretry` | 3 |
| Fail2ban `findtime` | 30m |
| Fail2ban `bantime` | 2h |
| Regulă SSH suplimentară | `MaxAuthTries 2` |

## 2. Rezultate observate în Killercoda

| Verificare | Rezultat |
|---|---|
| Sistem | Ubuntu 24.04.5 LTS; `systemd` funcționează |
| Utilizator | `victor` există și este în grupul `sudo` |
| Docker | `docker run --rm hello-world` reușește ca `root` și ca `victor` |
| Fail2ban | Serviciul și jail-ul `sshd` sunt active |
| Valori Fail2ban | Sandbox-ul folosește valorile implicite: `maxretry=5`, `findtime=600` secunde, `bantime=600` secunde; valorile variantei 13 nu au fost aplicate |
| UFW | Regulile implicite și cele pentru SSH, HTTP și HTTPS au fost pregătite; statusul rămâne `inactive` pentru a păstra accesul la sandbox |
| Actualizări automate | Fișierul `20auto-upgrades` are ambele valori `"1"` |
| SSH hardening | Neaplicat: terminalul Killercoda folosește conexiunea SSH a sandbox-ului |
| IP public și scanare Nmap | Nedisponibile în Killercoda |

Aceste rezultate documentează exersarea în sandbox și **nu echivalează cu finalizarea laboratorului pe un server public**. Nu activa UFW și nu reporni SSH în Killercoda.

## 3. Configurația variantei 13 pentru un server dedicat

### SSH

Fișierul `/etc/ssh/sshd_config.d/01-hardening.conf` trebuie să conțină:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
MaxAuthTries 2
```

### Fail2ban

Fișierul `/etc/fail2ban/jail.local` trebuie să conțină:

```ini
[sshd]
enabled  = true
backend  = systemd
maxretry = 3
findtime = 30m
bantime  = 2h
```

Aceasta blochează o adresă timp de 2 ore după 3 încercări eșuate în decurs de 30 de minute.

Pe un server dedicat, verifică SSH și firewall-ul numai după ce ai confirmat accesul prin cheia utilizatorului:

```bash
sudo sshd -t
sudo systemctl restart ssh
sudo sshd -T | grep -E "permitrootlogin|passwordauthentication|maxauthtries"
sudo ufw status verbose
sudo fail2ban-client status sshd
```

Pentru predarea completă sunt necesare un server cu IP public, capturile verificărilor și aprobarea profesorului dacă se folosește o alternativă la DigitalOcean.

## 4. Răspunsuri la întrebările de control

**1. De ce este o cheie SSH mai sigură decât o parola?**

Cheia privată nu este transmisă către server; se folosește doar pentru generarea unui răspuns criptografic la provocarea serverului. Astfel, cheia publicată pe server nu permite autentificarea fără cheia privată corespunzătoare. Ed25519 folosește criptografie modernă cu chei mai scurte. Protecția unei chei poate fi întărită suplimentar cu o parolă locală pentru fișierul privat, iar cheia privată nu este partajată.

**2. De ce nu lucrăm direct ca `root`?**

Contul `root` are drepturi nelimitate. O comandă greșită poate distruge sistemul sau o aplicație compromisă ar primi acces complet. Utilizatorul `victor` lucrează cu privilegii normale și poate folosi `sudo` doar pentru comenzi administrative explicit autorizate.

**3. Ce face Fail2ban și de ce este util pe un server public?**

Fail2ban citește jurnalele serviciilor, detectează eșecurile repetate de autentificare și modifică temporar regulile firewall pentru a bloca IP-ul atacatorului. Este util pe un server public pentru că reduce traficul și încercările automate de acces prin reducerea costului atacului și aplicarea unei perioade de penalizare.

**4. De ce trebuie publicate porturile Docker doar pe `127.0.0.1`?**

Docker poate adăuga reguli proprii, ocolind anumite politici din `ufw`. Publicarea unui port pe toate interfețele expune containerul direct în rețea. Maparea `127.0.0.1:8080:80` permite accesul numai de pe server, iar traficul public poate fi introdus controlat printr-un reverse proxy care aplică firewall-ul, TLS și regulile HTTPS.

## 5. Predare

- Adresa publică IP a serverului.
- Capturi de ecran cu rezultatele pașilor din secțiunea de verificare.
- Rezultatul `sudo fail2ban-client status sshd`.
- Răspunsurile la cele patru întrebări de control.
