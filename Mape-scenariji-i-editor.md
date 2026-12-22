# Mape, scenariji i editor

ARMISKOP koristi heksagonalnu mapu (**`100 km²` po ćeliji**, razmak ~`10.7 km`) sa više slojeva prikaza, maglom rata, **7 ugrađenih mapa/scenarija** i kompletnim **editorom mapa u 7 koraka**.

---

## 1. Slojevi mape

- **3 glavna moda prikaza:**
  - `states` (**Države**) — političke granice i okupacija (šrafura)
  - `confederations` (**Konfederacije**) — ujedinjen prikaz članica pod KF
  - `nationalities` (**Nacionalnosti**) — etnički sastav po oblastima
- **Dodatni prekidači slojeva:** gradovi, granice opština, detalji/dekor (rijeke, jezera, šume, putevi) i vojne jedinice (NATO oznake + zone odgovornosti + vazduhoplovne baze).

---

## 2. Ugrađeni scenariji (`backend/src/presets/maps/`)

Trenutno je samo **`balkan-1950` (Balkanika)** otključan za pokretanje novih partija; ostalih 6 imaju oznaku **„Uskoro“** (`comingSoon: true`) u katalogu. *(Legacy aliasi `balkan-1960` / `balkan 1960` / `balkan 1950` vode na `balkan-1950`.)*

| ID | Naziv | Start god. | Mreža | Države (KF) | Status | Posebnosti |
| --- | --- | --- | --- | --- | --- | --- |
| `balkan-1950` | **Balkanika** | **`1945`** | `149×168` | 6 (**FNR Jugoslavija**: 6 NR, Bugarska, Grčka, Albanija, Rumunija, Mađarska) | **Aktivna** | UN: 2 (FNRJ, Grčka); 20 nacija; 12 ciljeva; raspored imena/boja i politike KF po godinama (`central` 1945–62 → `selective` 1963–73 → `broad` 1974–89 → `central` 1990+) |
| `balkan-1997` | **Balkan 1997** | `1997` | `149×168` | 11 (**BiH**: RS + FBiH, SLO, HR, SRB, CG, MK, BG, GR, AL, RO, HU) | Uskoro | UN: 9; 25 odnosa; 19 nacija; početne vojske: RS (1) i FBiH (1) |
| `skandinavija` | **Skandinavija 2000** | `2000` | `166×196` | 3 (Švedska, Norveška, Finska) | Uskoro | Infra `50`; 5 nacija |
| `srebrno-more` | **Srebrno more: Carstvo i kraljevine** | `1960` | `120×96` | 7 (**Zlatno Carstvo**: 4 članice + 6 država) | Uskoro | Fantazijska mapa; 12 odnosa, 3 sporazuma, 11 početnih vojski |
| `srednja-evropa` | **Srednja Evropa 2000** | `2000` | `142×119` | 7 (DE, PL, CZ, SK, AT, HU, CH) | Uskoro | Infra `50`; 16 nacija |
| `westeros` | **Westeros** | `298` | — | 6 (Sjever, Zapad, Riječne, Reach, Olujne, Dorne) | Uskoro | 6 nacija; gradovi |
| `zapadna-evropa` | **Zapadna Evropa 2000** | `2000` | `176×217` | 7 (FR, ES, PT, BE, NL, LU, CH) | Uskoro | Infra `50`; 17 nacija |

---

## 3. Editor mapa (7 koraka u 3 grupe)

Editor omogućava pravljenje potpuno novih mapa i scenarija iz početka:

1. **Slojevi mape:**
   - **Države** (`states`) — kreiranje država, konfederacija i boja
   - **Raspored** (`layout`) — prevlačenje država, bojenje granica, ručno crtanje kopna/mora
   - **Gradovi** (`cities`) — pozicioniranje gradova, stanovništvo, glavni gradovi
   - **Dekor** (`decor`) — automatski generator rijeka, jezera, šuma, puteva i pruga (`riverDensity`, `lakeShare`, `forestShare`, `roadExtraLinks`, `railwayPopulation`) + do `120` ručnih rijeka/jezera
2. **Scenario:**
   - **Nacionalnosti** (`nationalities`) — katalog nacija, titularne nacije, sastav i udio rođenih
   - **Scenario** (`scenario`) — početne vojske, imena, doprinosi članica KF, početni odnosi i sporazumi
3. **Provjera:**
   - **Pregled** (`preview`) — konačna vizuelna kontrola i čuvanje

- **Prečice editora:** `Ctrl+S` (čuvanje), `Esc` (zatvara dijalog → skida fokus sa polja → izlaz uz upozorenje za nesačuvane izmjene), strelice/`Home`/`End` za korake. Početna godina: `1–2500`.

---

## Povezane stranice
- [[Modovi-igre-i-ciklus-poteza|Modovi igre i ciklus poteza]]
- [[Kretanje-magla-rata-i-bitke|Kretanje, magla rata i bitke]]
- [[Nacionalnosti-migracije-i-egzil|Nacionalnosti, migracije i egzil]]
