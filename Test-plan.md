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
- Kood kompileerub edukalt
- Docker-keskkond on käivitatud
- Andmebaasi migratsioonid rakenduvad korrektselt

### Exit Criteria
- Kõik planeeritud testid on teostatud
- Kriitilised vead on parandatud
- Integratsioonitestid läbivad edukalt
- Testimise tulemused on dokumenteeritud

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
- Piiratud ajakava testimiseks
- Ebapiisav testkatvus
- Muudatused nõuetes

### Assumptions
- Projekt on õppeotstarbeline
- Testimine toimub arenduskeskkonnas
- Kasutatakse standardseid Spring Boot ja Next.js parimaid praktikaid

---

## 9. Test Deliverables

- Test Plan dokument
- Unit- ja integratsioonitestid
- Postmani testkollektsioonid
- Testimise kokkuvõte ja defektide loetelu
