# Laboratorul 3 – Securizează login-ul și accesul la date

**Varianta:** 13

**Durată:** 90 de minute

**Context:** ONG – notițe despre beneficiari

**Port:** 8093

**Repository:** https://github.com/Klasterov/notes-app

## 1. Valori utilizate pentru varianta 13

| Parametru | Valoare |
|---|---|
| Lungimea minimă a parolei | 12 caractere |
| Expirarea JWT | `5m` |
| Limită login | 5 încercări / 1 minut |
| Regulă suplimentară | parola nu poate începe sau termina cu spațiu |

## 2. Revizuirea problemelor

| Fișier / zonă | Problemă inițială | Risc |
|---|---|---|
| `backend/src/auth.controller.ts` și baza de date | Parolele se comparau și salvau în clar | Copierea bazei de date permitea recuperarea directă a parolelor |
| `backend/src/auth.ts` | JWT-ul era emis fără `expiresIn` | Un token copiat putea fi folosit pentru un timp nedeterminat |
| `backend/src/notes.controller.ts` | `get` și `remove` căutau sau ștergeau după `id` fără `user_id` | Un utilizator putea accesa sau șterge notițele altui utilizator |
| Controller-ul `auth` | Nu exista limitare a încercărilor | Atacatorul putea încerca multe parole prin brute-force |

## 3. Modificări realizate

### 3.1. Hashing bcrypt

S-au instalat `bcryptjs` și `@nestjs/throttler` în backend.

La înregistrare:

- parola trebuie să aibă minimum 12 caractere;
- parola nu poate începe sau termina cu spațiu;
- parola este convertită cu `bcrypt.hash(password, 10)`;
- în baza de date este salvat hash-ul, nu parola în clar.

La autentificare:

- utilizatorul este căutat doar după nume;
- parola este verificată cu `bcrypt.compare`;
- utilizatorul inexistent și parola greșită primesc același răspuns `401`.

Parolele utilizatorilor existenți au fost convertite în PostgreSQL cu `pgcrypto`.

### 3.2. Expirarea JWT

`createToken` emite acum:

```typescript
jwt.sign({ sub: user.id, username: user.username }, JWT_SECRET, { expiresIn: '5m' })
```

Tokenul rezultat conține câmpurile `iat` și `exp`, iar diferența dintre ele este de 300 de secunde.

### 3.3. Autorizarea notițelor

Endpointurile `get` și `remove` folosesc acum:

- `@Req() req`;
- `ParseIntPipe` pentru validarea parametrului numeric `id`;
- condiția `AND user_id = $2`;
- `req.user.sub` ca identificatorul utilizatorului autentificat.

La ștergere, un rezultat cu zero rânduri returnează `404 Not Found`.

### 3.4. Limitarea loginului

`ThrottlerModule` este configurat în aplicație, iar controller-ul de autentificare este protejat cu `ThrottlerGuard`.

Endpointul `login` permite:

- 5 încercări;
- într-un interval de 60000 ms;
- după care răspunde cu `429 Too Many Requests`.

## 4. Verificări efectuate

| Verificare | Rezultat |
|---|---|
| Reconstruire `docker compose up -d --build` | Reușită |
| Login `alice` / `alice123` | Reușit |
| Parola `123` la înregistrare | Respinsă cu `400` și mesaj despre minimum 12 caractere |
| Parola care începe și se termină cu spațiu | Respinsă cu `400` și mesajul „Parola nu poate începe sau termina cu spațiu” |
| Parolele din PostgreSQL | Încep cu `$2a$` sau `$2b$` |
| Tokenul lui Alice | Conține `exp` și expiră după o oră |
| Alice cere nota lui Bob, id 3 | `404 Not Found` |
| 8 login-uri consecutive cu parola greșită | Primele 5 răspund `401`, următoarele 3 răspund `429` |
| `docker compose config --quiet` | Configurare Docker validă |
| `/api/health` prin Nginx | `{"status":"ok"}` |

Detaliile textuale sunt salvate în [capturi/verificare.txt](capturi/verificare.txt).

### pgAdmin

Interfața pgAdmin este disponibilă local la `http://localhost:8094`.

Autentificare implicită în `.env.example`:

- email: `admin@admin.com`
- parolă: valoarea lui `PGADMIN_DEFAULT_PASSWORD`

Pentru a adăuga baza de date în pgAdmin, se folosește o conexiune cu host-ul `db`, portul `5432`, baza `notes`, utilizatorul `notes` și parola definită în `.env` la `DB_PASSWORD`.

## 5. Răspunsuri la întrebările de control

**1. Care este diferența dintre criptare și hashing? De ce folosim hashing pentru parole?**

Criptarea este reversibilă atunci când se dispune de cheia adecvată. Hashing-ul transformă parola într-o valoare derivată fără o operație practică de inversare. Pentru autentificare comparăm noul hash cu cel stocat, fără să păstrăm sau să recuperăm parola inițială. Bcrypt aplică în plus un salt și este deliberat lent.

**2. Care este diferența dintre autentificare și autorizare? Dă un exemplu din aplicație.**

Autentificarea verifică cine este utilizatorul. Autorizarea verifică ce operații i se permit. Loginul lui Alice verifică identitatea sa; condiția `AND user_id = req.user.sub` verifică dacă Alice are dreptul să acceseze o notiță.

**3. De ce este important ca token-ul să expire?**

Un token JWT furat sau copiat poate fi folosit până la expirare pentru a adopta identitatea utilizatorului. O durată limitată reduce perioada în care o copie compromisă este utilă și limitează impactul unei pierderi de secret.

**4. Ce tip de atac oprește limitarea încercărilor de login?**

Limitează atacurile brute-force și încercările automate masive de ghicire a parolei. Nu înlocuiește parolele puternice, bcrypt și protecția altor mecanisme de autentificare.

## 6. Predare

Codul implementat, rezultatele verificărilor și răspunsurile la întrebări sunt incluse în acest laborator.
