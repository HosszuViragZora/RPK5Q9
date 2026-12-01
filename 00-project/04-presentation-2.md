# Procedúrális Pályagenerációs Módszerek Összehasonlítása - Technikai
 Szerző: Hosszú Virág Zora
<!--@gap 4-->
Neptun: RPK5Q9
<!--@gap 4-->
Témavezető: Novák Péter
<!--@gap 4-->
Projektazonosító:2026-NP-02

---
## Meg nem válaszolt kérdések
<!--@gap 4-->

* Ecxel vs Komolyabb adatbázis? (komoly)
* Kell e igazán lekorlátozni a generálás számát? (nem)
* Kell Unity? (nem)

---
## Összetevők Sorrendben
<!--@gap 4-->
* Agy
* Adatbázis
* UI

---
## Agy
<!--@gap 4-->
* Mit csinál?
* * Iterál
* * Adatot tölt
* * Jelez a felhasználó felé

---
## Szempontok
<!--@gap 4-->
1.	Iteráció futtatási sebessége
2.	Komolyabb adatbázishoz való csatlakozási képesség/kezelés
3.	UI felülethez való hozzáférhetőség
4.	Elérhetőség (ingyenes)

---
## Vizsgáljuk a Standartokat
<!--@gap 4-->
|                | C++                 | C#                 | Phyton             |
| :------------- | :-----------------: | :----------------: | :----------------: |
| Miért ezek?    | Leggyorsabb         | Gyors, átláthatóbb | Könnyű CSV kezelés |
| Mi a probléma? | Meredek tanulási ív | Lassabb            | Lassú (80-100x)    |

---
## Van hozzá komolyabb adatbázis?

|                 | Microsoft Kliens Szerver                                 | PstgreSQL                                                     | SQ-Lite                          |
| :-------------- | :------------------------------------------------------: | :-----------------------------------------------------------: | :------------------------------: |
| Miért standart? | Kiváló párhuzamosság, nagyvállalati szint                | Kiváló párhuzamosság                                          | Legbiztosabb, nulla konfiguráció |
| Hátrány         | csak 10 Giga ingyenes, nagy erőforrás igény, sok memória | Külön telepítés, portbeállítás, szerver kommunikáció lassitja | Csak egy író használhatja        |

---
## Miért SQ-Lite? 
<!--@gap 4-->
Beágyazott, szervermentes, nincs konfigurációs igény. Azonnal mentéssel dolgozik. 

---
## Össze tudjuk kötni?
<!--@gap 4-->
Igen.
<!--@gap 4-->
| WPF                     | WF                          |
| :---------------------: | :-------------------------: |
| Vizuális tervező        | Tiszta vizuális tervező     |
| XAML kód                | tab - control               |
| Grafikonok              | Régies grafikon megjelnítés |
| SQ-lite kapcsolat natív | SQ-lite kapcsolat natív     |

---
## Hogyan döntsünk? Van valami plusz?
<!--@gap 4-->
 ScottPlot Könyvtár
---
## Kezdeti felhasználói út

        --->  Generáló
    Menü 
        ---> Statisztikák

---
## Megvalósítási terv 2. félévre

Prorotípus kötelező elemekkel

---

Köszönöm a figyelmet!

---