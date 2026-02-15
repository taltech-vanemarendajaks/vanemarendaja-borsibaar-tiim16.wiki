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

### In Scope (Testimise alla kuulub)

- Backend REST API (CRUD operatsioonid, valideerimine, error handling)
- Autentimine ja autoriseerimine (JWT, OAuth2)
- Joogihindade muutumise äriloogika
- PostgreSQL andmebaas ja Liquibase migratsioonid
- Frontend ja backend integratsioon
- Põhilised kasutajastsenaariumid:
  - sisselogimine
  - jookide vaatamine
  - ostu sooritamine
- Docker-põhine arenduskeskkond

### Out of Scope (Välja jäetud)

- Jõudlustestimine (performance testing)
- Penetration testing ja turvaaudit
- Production deployment ja pilveinfrastruktuuri testimine
- Mobiilibrauserite detailne ühilduvustestimine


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

Testimine toimub lokaalses arenduskeskkonnas Docker Compose abil.

Keskkonna kirjeldus:

Backend:
- Java 21
- Spring Boot 3.5.5
- Spring Security (OAuth2, JWT)

Frontend:
- Next.js
- TypeScript
- Tailwind CSS
- Shadcn UI

Database:
- PostgreSQL
- Liquibase migratsioonid

Infrastructure:
- Docker
- Docker Compose

Testing tools:
- JUnit 5
- Mockito
- Spring Boot Test
- Testcontainers
- Jest
- Testing Library
- Postman

Testandmed:
- Testimiseks kasutatakse lokaalseid testandmeid.
- Andmebaasi olek taastatakse vajadusel migratsioonide abil.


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

| Risk | Mõju | Tõenäosus | Prioriteet |
|------|------|--------|--------|
| Ebapiisav testkatvus | Kõrge | Keskmine | Kõrge |
| Integratsioonivead frontend ja backend vahel | Kõrge | Keskmine | Kõrge |
| Muudatused nõuetes arenduse käigus | Keskmine | Keskmine | Keskmine |
| Docker keskkonna konfiguratsioonivead | Keskmine | Madal | Madal |
| Piiratud aeg testimiseks | Keskmine | Kõrge | Kõrge |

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
- Testjuhtumite kirjeldused
- Unit-testid
- Integratsioonitestid
- Postmani testkollektsioonid
- Testimise kokkuvõte (Test Summary Report)
- Defektide loetelu

### Test Metrics

Jälgitavad mõõdikud:

- Läbitud testide arv
- Ebaõnnestunud testide arv
- Defektide arv
- Kriitiliste vigade arv
- Testkatvus backendis (unit test coverage)
