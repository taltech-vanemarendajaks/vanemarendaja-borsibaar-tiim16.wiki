Testplaan

**1. Projekti sissejuhatus ja eesmärgid**

Börsibaar on full-stack veebirakendus, mis pakub laohaldust ja dünaamilist hinnastamist "börsibaari" stiilis üritustele. Börsibaar on reaalajas toimiv POS-süsteem, kus jookide hinnad muutuvad vastavalt nõudlusele.

Testimise eesmärgiks on tagada süsteemi kvaliteedi vastavalt ISO 25010 standarditele: 

* tagada süsteemi ärivaldkonna reeglite korrektsus,
* tagada süsteemi tõrgeteta toimimine reaalajas
* tagada andmete turvalisus


Selleks on määratletud testimise tingimused ja prioriteedid, et tagada rakenduse funktsionaalne sobivus ja töökindlus.

Testimise ulatus hõlmab nii funktsionaalset (hinnastamine, laohaldus, autentimine) kui ka mittefunktsionaalset testimist (jõudlus, turvalisus).

**2. Testimise tasemed ja meetodid**

Kasutame nii **halli, valge kui ka musta kasti testimismeetodeid.** Kuna omame ligipääsu koodile ja struktuurile, võimaldab see meil koostada nii paremaid teste koodi kvaliteedi analüüsiks kui ka testida süsteemi kasutaja vaatepunktist.

**Halli kasti testimine:**

* Kas andmed salvestuvad andmebaasi õiges formaadis, isegi kui kasutajaliides näitab, et kõik on "korras".
* API-otspunktide testimine, et testida erijuhtumeid (edge cases), mida kasutajaliidese kaudu on raske esile kutsuda.

**Valge kasti testimine:**

* Kas kood vastab standarditele, on loetav ja struktuurselt korrektne.
* Kas kood sisaldab lõpmatuid tsükleid või loogikavigu, mida on väljastpoolt raske märgata.
* Milline on koodikaetus ehk kui suure osa koodist meeskond testidega katta suudab.

**Musta kasti testimine** 

* Kliendi nõuded: Kas programm teeb neid asju, mis on ette nähtud?
* Kasutatavus: Kas POS-liidese kasutamine on baari töötajale arusaadav, mugav ja kiiresti omandatav.

**ISO 25010 standardist tulenevad testimisliigid**

* **Turvatestimine:**
  * **Organisatsioonide isolatsioon:** Kontrollige, et organisatsioon A ei saaks mitte mingil juhul näha organisatsiooni B andmeid.
  * **JWT ja autoriseerimine:** Mis juhtub aegunud tokenitega või õigusteta ligipääsu katsel.
* **Töökindlus ja jõudlus:**
  * **"Market Crash" simulatsioon:** Kuidas käitub süsteem, kui korraga toimub sadu tehinguid ja hinnad peavad reaalajas muutuma?
  * **Tõrgetetaluvus:** Kas süsteem taastub, kui andmebaasiühendus hetkeks katkeb?
* **Kasutatavus (Usability):**
  * **POS-liidese kiirus:** Kas baaritöötaja saab müügi vormistada minimaalsete klikkidega?

**3. Testimiskeskkond ja tööriistad**

* **Keskkond:** Dockeril põhinev arenduskeskkond, Spring Boot 3.5.5, Java 21, PostgreSQL

* **Tööriistad:**
  * **Backend:** JUnit 5, Mockito, Liquibase andmebaasi migratsioonideks, Postman.
  * **Frontend:** TypeScript (range tüübikontroll), Tailwind CSS.
  * **Turvalisus:** JWT autentimise ja Google OAuth2 kontroll.

**4. Alustamis- ja lõpetamiskriteeriumid**

* **Alustamiskriteeriumid:** Ligipääs programmi back-end, front-end koodile ning andmebaasile on saadud, testandmed on olemas, lähtekoodiga sobilikud tööriistad on olemas ning meeskond on komplekteeritud.


* **Lõpetamiskriteeriumid:** Testikattuvus ja koodikatvus on saavutatud.
  * Kriitilised defektid on parandatud.
  * Eelarve või aeg on otsas. Kui palju aega testimisele planeerime?

**5. Riskianalüüs ja kvaliteediomadused (ISO 25010)**

| Atribuut            | Risk                                                             | Testimisstrateegia                                                                |
| :------------------ | :--------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| **Turvalisus**      | Andmete lekkimine organisatsioonide vahel.                       | **Terviklus ja konfidentsiaalsus:** JWT tokenite ja autoriseerimise kontroll.     |
| **Töökindlus**      | Süsteemi kokkukukkumine suure koormuse ajal (nt "market crash"). | **Tõrgetetaluvus:** Koormustestimine ja hinnakorrektsiooni tööde (jobs) kontroll. |
| **Kasutatavus**     | POS liides on baaris töötamiseks liiga keeruline.                | **Käsitsetavus:** Kasutajaliidese mugavuse ja reageerimiskiiruse testimine.       |
| **Funktsionaalsus** | Hinnad arvutatakse valesti või laoseis läheb miinusesse.         | **Õigsus ja täielikkus:** Funktsionaalne testimine vastavalt kliendi nõuetele.    |

**6. Tiimi koosseis ja rollid**

Tiim 16 koosneb viiest liikmest: …

Kuna kõik 5 meeskonnaliiget asuvad Eesti erinevates kohtades, siis töötamine toimub kaugtöö vormis. Õhtused veebikoosolekud – 2-3 korda nädalas. 

Nimi ja roll tiimis?

Artur - Testinseneer

Haldi - Testijuht

Kevin – Testinseneer

Kerdo?/Artur - Funktsionaalsed testijad

Marina - Funktsionaalsed testijad

**1. Testijuht (Test Manager) – 1 liige**

* **Vastutus:** Vastutab testplaani koostamise, ajakava jälgimise ja lõppraporti eest.
* **Ülesanded:**
  * Määratleb testimise prioriteedid ja tingimused.
  * Tasakaalustab testimise ja raporteerimise vahelist aega.
  * Haldab riskianalüüsi ja -maatriksit.
  * Suhtleb arendustiimiga kommunikatsiooniprotokollide alusel.

**2. Testinseneerid (Test Engineers) – 2 liiget**

* **Vastutus:** Tegelevad peamiselt **valge ja halli kasti testimisega**.
* **Ülesanded:**
  * Koostavad testprotseduurid ja skriptid (automaattestid).
  * Kontrollivad koodi struktuuri, loetavust ja standarditele vastavust.
  * Teostavad integratsiooniteste backendis (Spring Boot) ja frontendis (Next.js).
  * Kasutavad testimisvahendeid (nt JUnit, Postman) testide läbiviimiseks.

**3. Funktsionaalsed testijad / Lõppkasutaja testijad – 2 liiget**

* **Vastutus:** Keskenduvad **musta kasti testimisele** ja ISO 25010 kvaliteediomadustele.
* **Ülesanded:**
  * **Kasutatavus (Usability):** Testivad POS-liidese mugavust, õpitavust ja atraktiivsust.
  * **Funktsionaalne sobivus:** Kontrollivad, kas programm teeb täpselt seda, mida klient ootab (õigsus ja täielikkus).
  * **Turvalisus ja konfidentsiaalsus:** Testivad organisatsioonide isolatsiooni ja JWT autentimist.
  * Koostavad inimkeelseid testilugusid ja testimisjuhiseid.

| Roll               | Fookus (ISO 25010\\)        | Peamised tegevused                                |
| :----------------- | :-------------------------- | :------------------------------------------------ |
| **Testijuht**      | Analüüsitavus, stabiilsus   | Planeerimine, monitooring, defektide haldus       |
| **Testinseneer 1** | Hooldatavus, testitavus     | Backend üksustestid, hinnakorrektsiooni loogika   |
| **Testinseneer 2** | Ühilduvus, tõhusus          | Frontend automaattestid, API integratsioon        |
| **Testija 1**      | Kasutatavus, ligipääsetavus | POS flows, manuaalne testimine, UI tagasiside     |
| **Testija 2**      | Turvalisus, töökindlus      | Rollide kontroll, stressitestimine, veateadete UX |

Ajagraafik

| Päev      | Fookus                             | Peamised tegevused                                                                                 |
| :-------- | :--------------------------------- | :------------------------------------------------------------------------------------------------- |
| 1\\. päev | Analüüs ja ettevalmistus           | Testbaasi analüüs, prioriteetide seadmine ja testandmete loomine Dockeris.                         |
| 2\\. päev | Struktuurne ja funktsionaalne test | Valge kasti testid koodis ja esmane funktsionaalne kontroll (kas programm teeb, mis ette nähtud?). |
| 3\\. päev | Integratsioon ja turvalisus        | API-de vaheline suhtlus, organisatsioonide isolatsioon ja JWT kontrollid.                          |
| 4\\. päev | Kasutatavus ja koormus             | POS-vaate testimine eri seadmetes, "Hype Train" ja "Market Crash" simulatsioonid.                  |
| 5\\. päev | Raporteerimine ja lõpetamine       | Tulemuste kokkuvõte, defektide haldus ja testilõpetamise raporti koostamine.                       |

**7. Testivara ja raporteerimine**

1. **Testdisain:** Inimkeeles kirjeldatud testilood ja prioriteedid.
2. **Implementatsioon:** Testprotseduurid ja skriptid kindlas järjekorras.
3. **Jälgimine:** Pidev kontroll, kas testimine edeneb vastavalt plaanile.
4. **Lõpetamise raport:** Kokkuvõte tulemustest ja leidudest, et neid tulevikus uuesti kasutada.

**Standardiseeritud vearaporti näide:**

| Testjuhtum                           | TJ-01: Jookide hindade automaatne tõus suure nõudluse korral.                                                                                                                                                                |
| :----------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Testi läbiviija(d)                   | Testija x                                                                                                                                                                                                                    |
| Testandmed ja \\-seadmed             | **Andmed:** Süsteemis on registreeritud toode "Õlu" baashinnaga 5.00€, miinimumhinnaga 4.00€ ja maksimumhinnaga 10.00€. **Seadmed:** POS-terminali brauser (Chrome/Edge), Dockeris jooksev backend ja andmebaas.             |
| Sammud vea kordamiseks               | Logi sisse POS-süsteemi. Vali toode "Õlu" ja soorita 10 müügitehingut vähem kui 1 minuti jooksul.  Oota järgmist automaatset hinnakorrektsiooni tsüklit (PriceCorrectionJob).  Kontrolli toote hinda avalikul ticker-vaatel. |
| Oodatud tulemus                      | Toote "X" hind on tõusnud (x € peale). Hind ei tohi ületada seadistatud maksimumpiiri ( x €).                                                                                                                                |
| Tegelik tulemus                      | Hind tõusis  x € peale                                                                                                                                                                                                       |
| Vea olemus                           | Eksimus/defekt/**tõrge**                                                                                                                                                                                                     |
| Vea kriitilisus                      | Kõrge                                                                                                                                                                                                                        |
| Vea mõju ülejäänud programmi osadele | Mõjutab reaalajas hinnatabelit, müügitulu arvutusi ja laoseisu aruandlust.                                                                                                                                                   |

**1. Vigade definitsioonid**

* **Eksimus (Error):** Inimlik viga koodi kirjutamisel või analüüsil.
* **Defekt / Rike (Defect/Bug):** Koodis olev viga, mis on põhjustatud eksimusest.
* **Tõrge (Failure):** Olukord, kus tarkvara ei käitu ootuspäraselt (defekt avaldub töö käigus).

**2. Vigade tüübid** 

* **Funktsionaalsed vead:** Seotud ärireeglitega, nt hinna arvutamine on vale.
* **Turvadefektid:** Seotud organisatsioonide isolatsiooniga või JWT autoriseerimisega.
* **Kasutatavuse vead:** POS-liides on aeglane või ebamugav.
* **Struktuursed vead:** Koodi loetavuse või standardite rikkumised, mis tulevad välja valge kasti testimisel.

**3. Vigade kriitilisus ja prioriteetsus**

Vigade olulisust hinnatakse järgmiselt:

* **Blokeeriv (Critical):** Süsteem jookseb kokku, tegevusi (nt müüki) ei saa sooritada.
* **Kõrge (High):** Põhifunktsioon (nt hinnamuutus) ei tööta korrektselt, aga süsteem on püsti.
* **Madal (Low):** Kosmeetilised vead (nt kirjavead).

**4. Vigade elutsükli ja raportimise kord**

Testplaan määratleb kommunikatsiooniprotokollid:

* Kuidas viga raporteeritakse (pealkiri, sammud taastamiseks, oodatud tulemus vs tegelik tulemus).
* Kes vea üle testib (regressioonitestimine).
* Kuidas tagatakse tasakaal testimise ja analüüsi vahel, et raportimine ei võtaks liiga kaua aega.

**Testilood (Testjuhtumid)**

1. **TJ-01: Automaatne hinna tõus suure nõudluse korral**
   2. **Eesmärk**: Kontrollida, kas PriceCorrectionJob tõstab toote hinda, kui lühikese aja jooksul toimub palju müügitehinguid.
   3. **Vea kriitilisus**: Kõrge (High).
2. **TJ-02: Organisatsioonide andmete isolatsioon**
   5. **Eesmärk**: Veenduda, et organisatsiooni A kasutaja ei näe ega saa muuta organisatsiooni B laoseisu või tehinguid (turvatestimine).
   6. **Vea kriitilisus**: Blokeeriv (Critical).
3. **TJ-03: Uue toote lisamine ja kuvamine ticker-lehel**
   8. **Eesmärk**: Kontrollida funktsionaalset täielikkust: toote loomine haldusliideses ja selle kohene ilmumine avalikule hinnatabelile.
   9. **Vea kriitilisus**: Keskmine (Medium).
4. **TJ-04: Maksimum- ja miinimumhinna piirangud**
   11. **Eesmärk**: Testida ärireegleid: hind ei tohi langeda alla min\_price ega tõusta üle max\_price, hoolimata nõudlusest.
   12. **Vea kriitilisus**: Kõrge (High).
5. **TJ-05: POS ostukorvi haldus ja müügi vormistamine**
   14. **Eesmärk**: Kontrollida kasutatavust ja funktsionaalsust: toodete lisamine ostukorvi, koguste muutmine ja edukas müügi salvestamine.
   15. **Vea kriitilisus**: Kõrge (High).
6. **TJ-06: JWT autentimise kehtivus ja aegumine**
   17. **Eesmärk**: Turvatestimine: veenduda, et süsteem suunab sisse logimata või aegunud tokeniga kasutaja tagasi sisselogimislehele.
   18. **Vea kriitilisus**: Kõrge (High).
7. **TJ-07: "Market Crash" (turu krahh) simulatsioon**
   20. **Eesmärk**: Testida mängustamise (gamification) funktsiooni: hindade järsk langus teatud tingimuste täitumisel.
   21. **Vea kriitilisus**: Keskmine (Medium).
8. **TJ-08: Laoseisu sünkroniseerimine pärast müüki**
   23. **Eesmärk**: Kontrollida andmete terviklust: pärast POS tehingut peab laoseis andmebaasis vähenema täpselt müüdud koguse võrra.
   24. **Vea kriitilisus**: Kõrge (High).
9. **TJ-09: Avaliku hinnatabeli reageerivus (Responsive UI)**
   26. **Eesmärk**: Kasutatavuse testimine: kontrollida, kas ticker-vaade on loetav nii mobiilis, tahvlis kui ka suurel ekraanil.
   27. **Vea kriitilisus**: Madal (Low).
10. **TJ-10: Vigaste andmete sisestamise tõkestamine**
	* **Eesmärk**: Negatiivne testimine: kontrollida, kas süsteem blokeerib negatiivse hinna või koguse sisestamise toote halduses.
	* **Vea kriitilisus**: Keskmine (Medium).

**Potensiaalne testjuhtum**

Esmakordne kasutaja (onboarding protsess) logib esimest korda rakendusse sisse.  
Mis tingimustele peab rakendust kasutaja jaoks vastama.  
Seaduslikud tingimused – privaatsus ja andmete haldamine

Eeldused: Kasutaja teab, mida ta täpselt tegema peab ja mis sellega kaasneb.  
Saab end kurssi viia rakenduse kasutamistingimuste ning organisatsiooni privaatsustingimustega. GDPR

Puudub info, kuhu ja miks ta sinna sisse logima peaks ja Terms ja Privacy Policy reaalsuses ei eksisteeri ega ole ligipääsetav. Seega kasutaja ei tea, kuhu ta sisse logib ja mida seal tema andmetega tehakse. Sisselogimiseks peab ta aga kinnitama, et on tingimustega nõus. 

**Analüüs**

Mis sai tehtud, mida ei jõudnud, mis oli olulisem ja vähemolulisem, mis olid tulemused? 

Muu mudru, millest võib kasu olla....

TARKVARA KVALITEEDIATRIBUUDID (ISO 25010)

Functional suitability: Appropriateness, Correctness, Accuracy  
Funktsionaalne sobivus: Täielikkus, Kohasus, Õigsus  
Reliability: Availability, Fault tolerance (robustness), Maturity, Recoverability  
Töökindlus: Käideldavus, Tõrketaluvus (robustus), Küpsus, Taastuvus  
Usability: Learnability, Ease of use, Helpfulness, Attractiveness, Accessibility  
Kasutatavus: Arusaadavus, Õpitavus, Käsitsetavus, Meeldivus, Ligipääsetavus  
Maintainability: Reusability, Analyzibility, Modifiability, Stability, Testability  
Hooldatavus: Taaskasutatavus, Analüüsitavus, Muudetavus, Stabiilsus, Testitavus

Efficiency: Time behavior, Resource utilization  
Tõhusus: Ajaline käitumine, Ressursikasutus  
Compatibility: Co-existance, Interoperability  
Ühilduvus: Koosoluvõime, Koostalitlusvõime  
Security: Confidentiality, Integrity, Non-repudiation, Traceability, Authentity  
Turvalisus: Konfidentsiaalsus, Terviklus, Salgamatus, Jälitatavus, Autentsus  
Transferability: Replaceability, Portability, Adaptability, Installability  
Porditavus: Vahetatavus, Sobitatavus, Installeeritavus

**Funktsionaalne testimine**

Kas programm teeb neid asju, mis on ette nähtud ? Kliendi nõuded – Mida toode teeb?

Täielikkus:

Korrektsus:

Sobivus: 

**Mittefunktsioniaalne testimine**

Jõudlus

Ühilduvus

Koormustestimine

Stressitestimine

Kasutatavuse testimine

Hooldatavuse testimine

Töökindluse testimine

Turvatestimine

Ligipääsetavus

Esmalt funktsionaalne testimine, seejärel mitte-funktsionaalne, millega saab rohkem kasutada automaatiseerimist. 

Valge kasti testimine – kas koodi struktuur vastab standarditele, kas on loetav, kas struktuur on korrektne, lõpmatud tsüklid. 

Süsteemi – ja lõppkasutaja test

Automatiseerimise aeg on meil piiratud. 

Mitu testi peaks tegema, et kõik vajalik üle testida?

Kogemustel põhinevad tehnikad  
vähem formaalsed – paremini planeeritud kui ad hoc – ehk suvakas testimine

Parim on kombineerida mitut tehnikat. 

Eelarvestamine 

Faasid – tegevused – ülesanded 

Tasakaal testimise ja raporteerimise vahel. Kas analüüsida või rohkem testida? Testimine peab võtma rohkem aega. Kui see võtab liiga kaua aega, on valed protsessid. 


 * Testcase1 [[TestCase– Vale hinnastamine suure nõudluse korral]]
