---
project_outline: "[[00-project/01-project-outline]]"
---


<!-- 5xl -->
# Játékos-visszajelzések adattárháza

Szerző: Gombos Ádám  
Neptun:  RQP5JZ   
Témavezető:  Lénárt Anett  
Projektazonosító:  2026-LA-03

---

## Specifikáció összefoglalása

| Probléma | Célfelhasználók | Hatókör |
| --- | --- | --- |
| Eltérő adatforrások kezelése, Adatminőség, Inkrementális ETL betöltés, Szövegelemzés | Adatgyűjtő (API lekérés, staging réteg, adatbetöltés), Adatelemző (Elemző SQL-ek, teljesítménymérés) | Steam és Youtube API, ETL pipeline, Adatbázis séma, 10+ elemző lekérdezés |

---

## Kezdeti technikai javaslat: Adatbázis 1/2

| Kérdés | Választott | Alternatíva |
| --- | --- | --- |
| Adattárház | MSSQL: Egyszerűbb kezelés, könnyebb reprodukálhatóság, gyorsabb beállítás | Oracle DB: Nagyvállalati szinten erősebb, összetettebb particionálás, hatékonyabb tömörítés. |
| Séma | Csillag: Gyorsabb, kevesebb illesztésű és átláthatóbb lekérdezések | Hópihe: Szigorúbb normalizálás, kevesebb adatismétlés. |

---

## Kezdeti technikai javaslat: Adatbázis 2/2

| Kérdés | Választott | Alternatíva |
| --- | --- | --- |
| Ténytáblák | Közös: Közös lekérdezések gyorsabbak, könnyebb egységesítés | Külön: Források szerinti különbségek kezelése |
| Adatbetöltés | ETL: Adatokat staging rétegben tisztítja, deduplikálja és egységesíti | ELT: A nyers adatok utólagosan transzformálhatók |

---

## Kezdeti technikai javaslat: Alkalmazás
| Kérdés | Választott | Alternatíva |
| --- | --- | --- |
| Alkalmazásnyelv | Python: Egyszerűbb kód, közvetlenebb API és AI integráció | C#: Típusbiztonság, folyamatos futásnál jobb teljesítmény |
| Jelentéselemzés | Jev AI: Pontosabb jelentéselemzés | VADER-Sentiment-Analysis: Gyorsabb, egyszerűbb |
| API | YT/Steam saját API: Magasabb stabilitás | Külső API használata: Nincs napi kvóta |

---

## A 2. félév megvalósítási terve

| Hetek | Célok |
| :--- | :--- |
| 1-3. | API kapcsolat, Staging réteg és Adattárház létrehozása |
| 4-7. | Python alkalmazás, AI integráció, T-SQL tisztítások és inkrementális betöltés |
| 8-10. | Nagymennyiségű adatbetöltés, inkrementális tesztek |
| 11-14. | 10+ Elemző SQL lekérdezés megírása, ezekből 5+ teljesítménymérése és optimalizálása |

---

## Nyitott kockázatok és következő lépések
Kockázatok:
- Az ETL folyamat terhelése az eszközre
- API sebességkorlátok és kvóták elérése
- Hibás jelentéselemzés

Lépések:
- Jelentéselemzések tesztelése
- API-kvóták és minták tesztelése
- Adatbázis struktúra felépítése
