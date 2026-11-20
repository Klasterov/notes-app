# Laboratorul 2 – SQL Injection și XSS

**Varianta:** 13

**Context:** ONG – notițe despre beneficiari

**Port:** 8093

**Repository:** https://github.com/Klasterov/notes-app

## 1. Varianta și modificările cerute

Pentru varianta 13:

- căutarea se execută în câmpul `title`;
- lungimea maximă a textului căutat este 80 de caractere;
- DOMPurify păstrează numai tag-urile `b`, `i`, `ol` și `li`;
- restul tag-urilor HTML și a atributelor sunt eliminate.

## 2. Probleme identificate inițial

| Nr. | Problemă | Impact | Remediere |
|---|---|---|---|
| 1 | SQL-ul din login concatena numele de utilizator și parola în textul interogării | Payload-uri precum `' OR 1=1 --` puteau modifica condiția SQL și puteau permite autentificarea neautorizată | Interogarea folosește acum parametrii `$1` și `$2` |
| 2 | Căutarea construiase SQL-ul prin concatenarea lui `search` în șirul de interogare | Utilizatorul putea modifica logica interogării și include valori nedorite | Căutarea folosește acum `$1` pentru utilizator și `$2` pentru text |
| 3 | Lungimea căutării nu era validată | Cereri mari puteau crește costul procesării și puteau produce rezultate sau erori imprevizibile | API-ul returnează `400 Bad Request` peste 80 de caractere |
| 4 | React afișa conținutul notițelor cu `dangerouslySetInnerHTML` fără curățare | Tag-uri HTML, script-uri sau evenimente ar fi putut executa cod în browser | Conținutul este sanitizat cu DOMPurify înainte de afișare |
| 5 | Erorile de căutare expuneau mesajul intern al bazei de date | Detalii despre interogări și infrastructură puteau ajunge utilizatorului | API-ul returnează un mesaj general și clar |

## 3. Modificări realizate

- În `backend/src/auth.controller.ts`, interogarea de autentificare folosește acum parametri pg separați de valorile introduse de utilizator.
- În `backend/src/notes.controller.ts`, căutarea după titlu folosește parametri pg și validația de 80 de caractere.
- Mesajul eronat intern al căutării nu mai este expus utilizatorului.
- S-a instalat `dompurify` în aplicația React.
- În `frontend/src/App.jsx`, conținutul notițelor este sanitizat cu `ALLOWED_TAGS: ['b', 'i', 'ol', 'li']` și fără atribute.

## 4. Verificare

| Verificare executată | Rezultat |
|---|---|
| `docker compose up -d --build` | Imaginile `api` și `web` au fost reconstruite; toate containerele sunt pornite |
| Login cu `alice` / `alice123` | Autentificare reușită, răspuns HTTP `200` |
| Login cu numele `alice' OR 1=1 --` | Refuzat cu HTTP `401` și mesajul „Utilizator sau parolă greșită” |
| Căutare legitimă după titlu | HTTP `200` |
| Căutare cu 81 de caractere | HTTP `400`; mesaj clar privind limita de 80 de caractere |
| `docker compose ps` | `web` publicat local pe `127.0.0.1:8093`; `api` și `db` rămân interne |
| Build-ul frontendului React | Reușit cu DOMPurify |
| Build-ul backendului în imaginea Docker | Reușit |

Detaliile textuale ale verificărilor sunt salvate în [capturi/verificare.txt](capturi/verificare.txt).

## 5. Răspunsuri la întrebările de control

**1. De ce o interogare parametrizată oprește SQL Injection?**

Textul SQL este separat de valorile furnizate de utilizator. Motorul bazei de date vede valorile ca date, nu ca parte din structura comenzii. Astfel, caractere precum apostroful sau secvențele SQL introduse în câmp nu schimbă condițiile interogării.

**2. De ce este periculos `dangerouslySetInnerHTML` în React?**

Proprietatea inserează șirul HTML direct în DOM. Fără curățare, conținutul poate conține `<script>`, pointeri către resurse externe sau handler-e de evenimente. Codul introdus printr-o notiță poate fi executat în sesiunea altui utilizator.

**3. Ce informații nu trebuie afișate utilizatorului într-un mesaj de eroare?**

Nu se afișează SQL-ul executat, nume de coloane sau tabele, stack traces, versiunile serviciilor, credențiale, calea fișierelor serverului sau alte detalii interne. Mesajele clare pot indica acțiunea corectă fără să furnizeze informații unui atacator.

## 6. Predare

Modificările Laboratorului 2 sunt implementate pentru varianta 13. Repository-ul rămâne:

https://github.com/Klasterov/notes-app
