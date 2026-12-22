# Modovi igre i ciklus poteza

ARMISKOP podržava četiri režima rada, pri čemu su dva aktivna za nove partije, a dva pauzirana (postojeće sačuvane partije ostaju igrive).

## 1. Pregled modova igre

| Mod (`key`) | Naziv u UI | Igrači | Sjedišta | AI bez igrača | Magla rata | Profil menija | Status za nove partije |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `single_player` | **Samostalna igra** | 1 | Da (max 1 država) | Da | Da | `play` | **Aktivan (Beta)** |
| `multiplayer` | **Mrežna igra** | 2–8 | Da | Da | Da | `play` | **Aktivan (Beta)** |
| `gm` | **GM** | 1 (0 sjedišta) | Ne (`gmTools: all`) | Ne | Ne | `full` | Pauziran („Uskoro“) |
| `gm_multiplayer` | **GM multiplayer** | 2–8 | Da (svaka država ima igrača) | Ne | Ne | `full` | Pauziran („Uskoro“) |

- **Legacy aliasi:** stari `single` automatski se mapira na `gm`, a stara `multiplayer` partija je migrirana na `gm_multiplayer`.
- **Dodjela država i konfederacija:** u SP/MP isti igrač ne može istovremeno voditi i konfederaciju (KF) i neku njenu republiku. Ako igrač vodi KF, republikama upravlja AI (igrač može jednom preuzeti AI republiku, pri čemu KF prelazi pod AI kontrolu).
- **Profil menija:** `play` koristi pet stalnih ulaza gornje trake (`Središte`, `Mapa`, `Država`, `Vojska`, `Svijet`); `full` (GM) otvara puni skup registara uključujući `Fabrike` i `Kompanije`.

---

## 2. Multiplayer sjedišta, čekaonica i predlozi

- **Sjedišta bez naloga:** svaki pregledač dobija nasumični `clientId`, šalje heartbeat svakih **4 s**, a sjedište ističe poslije **30 s** neaktivnosti (`free` / `mine` / `busy`).
- **Čekaonica:** aktivira se kada partija koristi sjedišta i ima više od 1 igrača (`players.length > 1`). Partija kreće tek kada su sva sjedišta zauzeta od strane različitih klijenata.
- **Spremnost za potez:** obračun se pokreće kada svi aktivni igrači kliknu **„Spreman za potez“** (posmatrači bez države automatski se računaju kao spremni). Parametar `expectedTurnNumber` štiti od duplog obračuna.
- **Zajednički predlozi za saglasnost:**
  - `budget_transfer` (transfer budžeta),
  - `war_participants` (ulazak/izmjena učesnika u ratu),
  - `peace_agreement` (potpisivanje mirovnog sporazuma).
  - Izvršavaju se tek kada pristanu svi obavezni igrači i obavezne AI države (AI odgovara u obračunu poteza).

---

## 3. Kalendar i vrijeme u igri

- **Početna godina:** cijeli broj između `1` i `2500` (zavisi od scenarija).
- **Početno stanje partije:** `turn_number = 0`, `current_month = 1`, `current_year = startYear`.
- **Trajanje poteza:** **3 mjeseca** po potezu (**4 poteza = 1 godina**).

---

## 4. Redoslijed obračuna poteza

Kada se pokrene sljedeći potez, server zaključava simulaciju i izvršava obradu u dva velika dijela:

### A. Osnovna transakcija baze (deterministički obračun)
1. Istek starih odluka na čekanju (`expirePendingDecisions`), odgovori na zahtjeve za prava republika, snimci statistike i industrije.
2. **Bitke** (`resolveSimulationBattleTurn`) — rješavanje aktivnih rundi (u GM modu traži ručno odobrenje modalom; u SP/MP primjenjuju se podrazumijevani predlozi).
3. **Kretanje jedinica** (`applyMovementTurn`) — **12 koraka** po potezu, zona kontrole, pad gradova, bitke susreta i gašenje džepova.
4. **Predaja federalne teritorije** (`applyFederalHandover`), obrada teritorijalnih poraza i ažuriranje UN statusa vlada u egzilu.
5. **Diplomatija** (`applyDiplomacyTurn`) — istek sporazuma, ultimatuma, poziva u rat, blijeđenje i promjene odnosa.
6. **Sinkronizacija kasa i minimuma** (`syncSimulationPots` → `correctSimulationBudgetShares`).
7. **Budžeti i obaveze** — sinhronizacija gradova → bruto prihod → prihod od teritorije → doprinosi KF → rate kredita → ratne reparacije → danak → UN taksa → otplata MMF kredita → UN ekonomska pomoć.
8. **Ekonomija i ministri razvoja** — ministri industrije, infrastrukture i obrazovanja ulažu poslije priliva, a prije pada XP-a i održavanja univerziteta.
9. **Obrazovanje** — diplomci, zapošljavanje, promjene posla i migracije inženjera.
10. **Spremnost vojski, plate, održavanje i baze** — naplata plata, održavanja naoružanja i vazduhoplovnih baza + degradacija (starenje oružja, pad infrastrukture/XP-a).
11. **Pomjeranje kalendara** (`+3` mjeseca, `turn_number + 1`) i krug nabavke AI kompanija.

### B. AI faze poslije commit-a
Svaka faza je izolovana kako greška jedne ne bi zaustavila cijeli potez (ako se potez prekine, `catchUpAiTurnPhases` dovršava ostatak pri sljedećem potezu):
1. Tenderi i odluke uprava AI kompanija.
2. Popravka i dopuna AI vlada (`repairAiGovernance`).
3. Povlačenje trećih država iz ratova za nezavisnost, provjera savezničkih jedinica i sinhronizacija ratova članica KF.
4. **Unutrašnja politika:** nasljednik premijera (`interior.successor`).
5. **Premijer (`before`):** imenovanja, strateški profil, podešavanje ministara, godišnji budžet.
6. **Ministar finansija** i budžet vlada u egzilu.
7. **Ministar odbrane** → **AI Generali**.
8. **Premijer (`after`):** odluke o ratu i miru.
9. **Ministar spoljnih i unutrašnjih poslova** (okupirani gradovi, ustanci).
10. Odgovori AI država na predloge igrača, pomoć u ratovima za nezavisnost, posredovanje i prijem ustanika u KF, mirovni pregovori, ujedinjenja.
11. Generisanje novinskog izdanja **Hronike**.

---

## Povezane stranice
- [[Ekonomija-gradovi-i-pet-kasa|Ekonomija, gradovi i pet kasa]]
- [[Vlada-kabinet-i-mandati|Vlada, kabinet i mandati]]
- [[Kretanje-magla-rata-i-bitke|Kretanje, magla rata i bitke]]
- [[Hronika-statistika-kontrole-i-precice|Hronika, statistika i prečice]]
