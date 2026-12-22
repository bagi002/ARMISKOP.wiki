# ARMISKOP Wiki

Dobrodošao u zvaničnu dokumentaciju mehanika i mogućnosti igre **ARMISKOP** — potezne vojno-političke i ekonomske strategije sa detaljnom simulacijom država, konfederacija, vlada, industrije, obrazovanja, vojnih formacija, odbrambene industrije, diplomatije i Ujedinjenih nacija.

> **Izvor podataka:** Sva pravila, tabele, procenti, pragovi i formule u ovom Wikiju preuzeti su direktno iz koda repozitorijuma (`shared/`, `backend/src/`, `frontend/src/`, grana `dev`, verzija `2.17.0`).

---

## Brzi vodič za početak

1. **Izaberi mod igre** — aktivni modovi su **Samostalna igra** (`single_player`) i **Mrežna igra** (`multiplayer`, 2–8 igrača). Modovi `GM` i `GM multiplayer` su pauzirani za nove partije (sačuvane partije rade normalno). Detalji: [[Modovi-igre-i-ciklus-poteza|Modovi igre i ciklus poteza]].
2. **Izaberi scenario** — trenutno je igriv scenario **Balkanika** (`balkan-1950`, start 1945), dok je još 6 ugrađenih mapa u pripremi („Uskoro“). Detalji: [[Mape-scenariji-i-editor|Mape, scenariji i editor]].
3. **Prati potez iz Središta** — jedan potez traje **3 mjeseca** (4 poteza = 1 godina). Prije završetka poteza provjeri **Depeše**, **kase u minusu** (naročito `Vojska` i `Spoljne obaveze`), otvorene **diplomatske ponude** i **UN rezolucije**.
4. **Upravljaj državom kroz 5 stalnih ulaza:** `Središte`, `Mapa`, `Država`, `Vojska` i `Svijet` (ili prečicama `1–9` i `M`). Vidi [[Hronika-statistika-kontrole-i-precice|Hronika, statistika i prečice]].

---

## Sadržaj Wikija

### Osnova igre i svijet
| Stranica | Šta obuhvata |
| --- | --- |
| [Modovi igre i ciklus poteza](Modovi-igre-i-ciklus-poteza) | SP, MP, GM, GM MP, kalendar (`3 mj/potez`), tačan redoslijed obračuna i AI faza, čekaonica i sjedišta bez naloga |
| [Mape, scenariji i editor](Mape-scenariji-i-editor) | Slojevi mape, 7 ugrađenih scenarija, editor mapa u 7 koraka i parametri dekora |
| [Hronika, statistika i prečice](Hronika-statistika-kontrole-i-precice) | Novinska izdanja Hronike, 16 pokazatelja Statistike, tutorijal, sve tastaturne prečice i `Esc` hijerarhija |

### Država, ekonomija i politika
| Stranica | Šta obuhvata |
| --- | --- |
| [Ekonomija, gradovi i pet kasa](Ekonomija-gradovi-i-pet-kasa) | Gradovi, stanovništvo, porez, infrastruktura, fabrike, BDP, krediti (međudržavni i MMF) i 5 državnih kasa |
| [Univerziteti i inženjeri](Univerziteti-i-inzenjeri) | Gradnja i održavanje univerziteta, diplomci, 4 vještine inženjera, indeks znanja, odliv mozgova i tržište rada |
| [Nacionalnosti, migracije i egzil](Nacionalnosti-migracije-i-egzil) | Udio rođenih, 5 kanala migracija, podrška sunarodnicima, vlade u egzilu, gerila, ustanak i obnova države |
| [Vlada, kabinet i mandati](Vlada-kabinet-i-mandati) | Premijer + 7 ministarstava, svih 19 perkova, Mandati v2, direktive, odluke na čekanju i AI autonomija |
| [Konfederacija i otcjepljenje](Konfederacija-i-otcjepljenje) | Politika ustupaka, poslanici i veto, limiti oružja članice, doprinosi/preporuke, građanski rat, secesija i raspad |

### Vojska, industrija i ratovanje
| Stranica | Šta obuhvata |
| --- | --- |
| [Vojska, hijerarhija i naoružanje](Vojska-hijerarhija-i-naoruzanje) | Vidovi (`KoV`, `RV i PVO`, `RM`), formacijska tablica, „vojnik = čovjek sa puškom“, elitnost, NATO oznake, `weapon-aging-v2`, modernizacija i poeni |
| [Vojni market i kompanije](Vojni-market-i-kompanije) | 7 odbrambenih AI kompanija, proizvodnja, cijene, ugovori i pregovori, klase rizika `A–D`, tenderi i ograničenja nabavke |
| [Kretanje, magla rata i bitke](Kretanje-magla-rata-i-bitke) | Naređenja, brzine, zona kontrole, džepovi, vazduhoplovne baze, magla rata, bitke susreta, `battle-v6`, sreća, front i AI General |

### Diplomatija i međunarodni poredak
| Stranica | Šta obuhvata |
| --- | --- |
| [Diplomatija i mirovni sporazumi](Diplomatija-i-mirovni-sporazumi) | Skala odnosa (`-100..+100`), reputacija, sporazumi, ultimatumi, ambasade, ujedinjenje, pregovori i 12 mirovnih klauzula |
| [Ujedinjene nacije (UN)](Ujedinjene-nacije) | Članstvo, glasanje bez veta, rezolucije, 7 trajnih pravila/sankcija, 5 mjera, MMF, UN taksa, ratni mandati i mirovne misije |
