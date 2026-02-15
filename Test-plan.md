# Test Plan — Borsibaar Project

## 1. Testing Objectives

Testimise eesmärk on tagada Borsibaar õppeprojekti kvaliteet, töökindlus ja korrektsus nii backendis kui ka frontendis.

Peamised eesmärgid:
- Kontrollida backend’i äriloogika korrektsust (Spring Boot).
- Testida autentimise ja autoriseerimise mehhanisme (OAuth2, JWT).
- Tagada frontend’i (Next.js) ja backend API korrektne integratsioon.
- Hinnata koodi struktuuri, loetavust ja standarditele vastavust.
- Leida ja ennetada defekte automaattestide abil.

---

## 2. Testing Levels

### Unit Testing
- Üksikute komponentide ja meetodite testimine.
- Backend: teenused, utiliidid, mapperid.
- Frontend: abifunktsioonid, hook’id, lihtsad komponendid.

**Tööriistad:** JUnit 5, Mockito, Jest, Testing Library

### Integration Testing
- Komponentide omavahelise koostöö testimine.
- Backend: Controller–Service–Repository kihid, PostgreSQL, Liquibase.
- Frontend: API päringud ja vastuste töötlemine.

**Tööriistad:** Spring Boot Test, Testcontainers, Postman

### System Testing
- Rakenduse testimine tervikuna kasutaja vaatenurgast.
- Põhistsenaariumid: sisselogimine, kaitstud ressurssidele ligipääs, andmete kuvamine UI-s.

---

## 3. Test Scope

### Testimise alla kuulub:
- Backend REST API
- Autentimine ja autoriseerimine (JWT, OAuth2)
- PostgreSQL andmebaas ja Liquibase migratsioonid
- Frontend ja backend integratsioon
- Docker-põhine arenduskeskkond

### Välja jäetud:
- Jõudlustestimine
- Turvatestimine (penetration testing)
- Production-keskkonna testimine

---

## 4. Test Approach

Testimine toimub **valge ja halli kasti** meetodite abil:
- Koodi struktuuri ja arhitektuuri analüüs
- Automaatsete unit- ja integratsioonitestide kirjutamine
- REST API käsitsi testimine Postmani abil
- Logide ja vigade analüüs

Peamine fookus on **automaattestimisel**, mida toetab käsitsi testimine.

---

## 5. Test Environment

- Backend: Java 21, Spring Boot 3.5.5
- Frontend: Next.js, TypeScript, Tailwind CSS, Shadcn UI
- Database: PostgreSQL, Liquibase
- Infrastructure: Docker, Docker Compose
- Tools: JUnit, Mockito, Jest, Postman, Git

---

## 6. Entry and Exit Criteria

### Entry Criteria
Testimine võib alata, kui on täidetud järgmised tingimused:

- Rakenduse lähtekood on builditav ilma kriitiliste vigadeta.
- Backend ja frontend käivituvad Docker keskkonnas.
- PostgreSQL andmebaas ja Liquibase migratsioonid on edukalt rakendatud.
- Peamised API endpoint’id on implementeeritud ja dokumenteeritud.
- Testkeskkond ja testandmed on ette valmistatud.
- Unit- ja integratsioonitestide raamistikud on seadistatud.

### Exit Criteria
Testimine loetakse lõpetatuks, kui:

- Kõik planeeritud testjuhtumid on käivitatud.
- Kõik kriitilised ja kõrge prioriteediga vead on parandatud või dokumenteeritud.
- Unit- ja integratsioonitestide läbivuse määr on vähemalt 80%.
- Rakenduse põhifunktsionaalsus (autentimine, jookide ost, hinnamuutuse loogika) töötab ootuspäraselt.
- Testimise tulemused ja leitud defektid on dokumenteeritud GitHubis või testiaruandes.

---

## 7. Roles and Responsibilities

### Test Engineer
- Testplaani koostamine
- Testjuhtude ja automaattestide loomine
- Unit- ja integratsioonitestide läbiviimine
- Koodi kvaliteedi ja loetavuse hindamine
- Testimistulemuste dokumenteerimine

---

## 8. Risks and Assumptions

### Risks

Projekti testimisega seotud riskid:

- Piiratud aeg testimise läbiviimiseks õppeprojekti raames.
- Ebapiisav automaattestide katvus backendis või frontendis.
- Integratsioonivead frontend’i ja backend API vahel.
- Muudatused nõuetes arenduse käigus.
- Docker keskkonna või andmebaasi konfiguratsioonivead.
- OAuth2 või JWT autentimise konfiguratsiooniprobleemid.
- Testandmete puudumine või ebarealistlikkus.

Riskide maandamine:

- Automatiseeritud testide kasutamine.
- Regulaarne koodi ülevaatus.
- Testkeskkonna dokumenteerimine.

### Assumptions

Testimise planeerimisel tehakse järgmised eeldused:

- Projekt on õppeotstarbeline ja ei tööta production koormuse all.
- Testimine toimub lokaalses või Docker arenduskeskkonnas.
- Kasutajad kasutavad kaasaegset veebibrauserit.
- Backend ja frontend arendatakse paralleelselt ning API leping on teada.
- Testandmed on piisavad põhistsenaariumide kontrollimiseks.

---

## 9. Test Deliverables

Testimise käigus valmivad järgmised artefaktid:

- Test Plan dokument
- Testjuhtumite kirjeldused (test cases)
- Unit-testid backendis ja frontendis
- Integratsioonitestid (Spring Boot Test, Testcontainers)
- Postmani testkollektsioonid REST API jaoks
- Testimise raport (Test Summary Report), mis sisaldab:
  - testide tulemusi
  - leitud defekte
  - parandatud vigade kirjeldusi
- GitHub repository commit history ja CI testide tulemused