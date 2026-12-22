# Hronika, statistika, kontrole i prečice

Pregled alata za praćenje svijeta, novinskih izvještaja, grafikona, tutorijala i kompletnog upravljanja tastaturom.

---

## 1. Hronika (novinsko izdanje poslije svakog poteza)

- Poslije svakog obračuna generiše se izdanje sa do **`8` glavnih vijesti** (max `3` iz iste rubrike), **`16` kratkih vijesti**, udarnim člankom (`lead`), uvodnikom, izvještajima sa fronta (`frontline`) i **5 svjetskih pokazatelja** (stanovništvo, nezaposlenost, aktivni ratovi, vojni poeni, UN trezor).
- **UI kartice:** `Ratovi`, `Ekonomija`, `Industrija`, `Politika i UN`, `Rekordi` i `Moje` (`mine`).
- **Tajnost egzila:** kada se vlada u egzilu naoružava, Hronika piše neutralne vijesti o „naoružanim grupama“ bez otkrivanja imena države.
- **Rangiranja:** `budget`, `territory`, `armyPoints`, `population`, `income`, `gdpPerCapita`, `knowledge`. Pragovi stanovništva: `100k` do `100M`.

---

## 2. Statistika (16 pokazatelja)

- **Kartice:** `Države` (default), `Kategorije oružja` (po poenima ili broju komada) i `Vojske`.
- **Periodi:** `6 poteza`, `12 poteza`, `Svi potezi` (default).

| Grupa | Pokazatelji |
| --- | --- |
| **Država i društvo** | `territory` (km²), `population`, `knowledgeIndex`, `universityCount`, `infrastructureAvg` |
| **Ekonomija** | `budget` (EUR), `income`, `gdpPerCapita`, `expenses`, `balance`, `unemploymentPercent`, `factoryCount` |
| **Vojska** | `armyPoints`, `soldiers`, `militaryGdpShare` (% BDP-a, 12 mj.), `militarySpendingYear` (EUR, 12 mj.) |

*(Tuđe vlade u egzilu su skrivene u Tabeli država i Statistici u modovima sa maglom rata.)*

---

## 3. Tutorijal i vizuelne teme

- **Vođeni tutorijal:** spotlight obilazak pri prvom ulasku u partiju (prilagođen `play` ili `full` profilu; posmatrači bez države preskaču državne i vojne korake). Može se ponovo pokrenuti iz **Meni pauze → Tutorijal**.
- **Stil i palete:** igra koristi jedan stil (**Komandni sto**), uz izbor palete boja: **Standardna** (tamno-maslinasta sa narandžastom akcijom) ili **Roza** (tamna ruža). Animacije poštuju sistemsko `prefers-reduced-motion`.
- **Podrška (in-game tiketi):** `Esc → Podrška` otvara formu koja direktno kreira GitHub Issue sa tipom i prioritetom.

---

## 4. Sve prečice tastature

Režim jednokarakternih prečica bira se u **Podešavanjima** (`single` [bez modifikatora, default] · `shift` [uz `Shift`] · `off` [isključeno]). Nikad se ne aktiviraju dok kucaš u polju ili unutar otvorenog dijaloga.

### Globalna navigacija (`1–9` i `M`)
| Taster | Odredište |
| --- | --- |
| **`1`** | Središte |
| **`2`** ili **`M`** | Mapa |
| **`3`** | Države / Moja država |
| **`4`** | Vojske / Moje vojske |
| **`5`** | Ratovi i bitke |
| **`6`** | Odnosi i sporazumi (Diplomatija) |
| **`7`** | UN |
| **`8`** | Hronika |
| **`9`** | Statistika |
| **`Enter`** / **`Space`** | Završi potez u Samostalnoj igri (van kontrola i dijaloga) |

### Sekcije „Moje države“ (rade uvijek)
- **`Alt + 1..9`** — direktan skok na sekciju države (`Pregled`, `Ekonomija`, `Vlada`, `Narod`, `Gradovi`, `Fabrike`, `MO`, `Odnosi`…)
- **`[`** / **`]`** — prethodna / sljedeća sekcija (kružno)

### Hijerarhija tastera `Esc`
1. **Na mapi:** `Pretraga` → `Kontekstni meni` → `Izbor cilja naređenja` → `Gradnja baze` → `Izabrane jedinice` → `Panel detalja države/grada` → dalje ka ljusci.
2. **U ljusci igre:** zatvara najviši dijalog/fioku → inače otvara **Meni pauze**.
3. **Glavni meni / Biblioteka:** `↑` / `↓` (ili `W` / `S`) izbor · `Enter` potvrda · `Del` brisanje partije/mape (uz potvrdu) · `Esc` nazad.
4. **Statistika:** strelice mijenjaju potez · `Home` / `End` početak/kraj · `Esc` briše izbor.

---

## Povezane stranice
- [[Home|Početna]]
- [[Modovi-igre-i-ciklus-poteza|Modovi igre i ciklus poteza]]
- [[Mape-scenariji-i-editor|Mape, scenariji i editor]]
