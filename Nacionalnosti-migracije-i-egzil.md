# Nacionalnosti, migracije i egzil

Svaki grad prati tačan demografski sastav po nacionalnostima, a on direktno utiče na **okupacione kazne**, **porez dijaspore**, **diplomatske sporove**, **ujedinjenje država** i **ustanke**.

---

## 1. Demografski obračun i udio rođenih

Svakog poteza u gradu se dešavaju sljedeći koraci:
1. **Smrtnost** (srazmjerno nacionalnom sastavu).
2. **Svi kanali migracija** (odlasci se računaju prije dolazaka).
3. **Rođeni** prema gradskoj šemi udjela rođenih (zbir procenata = `100%`).
4. **Asimilacija:** ako država ima perk `Integrator`, u neokupiranim gradovima dio manjina prelazi u titularnu nacionalnost.

- **Dizanje udjela rođenih** za `delta` procentnih poena (ostale nacije se proporcionalno smanjuju):
  $$\text{cijena} = 0.2 \cdot \max(\text{pop}, 1000) \cdot \Delta \cdot \left(1 + \frac{\text{trenutno} + \Delta/2}{100}\right)$$
  Max **`100`** poena po akciji. U tuđoj državi cijena je **`3×`** veća (plaća se iz kase `Spoljne obaveze`).

---

## 2. Pet kanala migracija

| Kanal | Okidač | Stopa po potezu | Odredište |
| --- | --- | --- | --- |
| **Unutar države** | Neokupiran grad sa nezaposlenošću **`+5 p.p.`** iznad prosjeka države | **`2%`** nezaposlenih | Domaći gradovi ispod prosjeka nezaposlenosti |
| **Egzodus iz okupacije** | Okupiran grad (isključeno za gradove u aktivnom ustanku) | **`2%`** stanovništva (modifikuje `Red i mir`) | Neokupirani gradovi matične države |
| **Svjetska selidba** | Grad iznad svjetskog prosjeka nezaposlenosti `A` | Do **`0.5% × (u - A) / (100 - A)`** | Svi gradovi ispod `A` |
| **Ratna selidba** | Država u ratu | **`1%`** (gubitnik) / **`0.5%`** (pobjednik/neriješeno) | Neokupirani gradovi tuđih država u miru ili pobjednika |
| **Selidba u ustanku** | Aktivan rat iz ustanka | **`3%`** naroda ustanika / **`3%`** ostalih naroda | Između ciljne države i gradova ustanika |

---

## 3. Podrška sunarodnicima i ujedinjenje

- **Podrška sunarodnicima (`kin support`):**
  - Povećanje udjela rođenih u tuđoj državi (**`3×`** skuplje).
  - Osnivanje **vlade u egzilu** (min početni fond **`10.000 EUR`**, bira se država domaćin/jurisdikcija i kontrola `ai` ili `player`).
  - **Sponzorisani ustanak:** traži da narod čini **`> 35%`** grada (`Red i mir` diže prag do `47%`). Cijena: **`max(20.000 EUR, ceil(stanovništvoUstaničkihGradova × 0.5))`**.
- **Ujedinjenje država:**
  - Uslovi: obje su regularne države (ne UN, ne KF, ne članica KF), **ista titularna nacionalnost**, nisu u međusobnom ratu, pripajana nije ni u kakvom ratu, domaćin ima teritoriju > 0 i **odnos ≥ `+60`**.
  - Rok ponude: **`2` poteza**. AI prihvata ako domaćin nije slabiji (ili uz cilj `unify_with` pri `80%` snage).

---

## 4. Država u egzilu (gerila, ustanak i obnova)

Svaka regularna država bez ijedne ćelije teritorije na mapi (ne KF, ne UN) jeste **vlada u egzilu**.

- **Jurisdikcija:** jedna ciljna država iz koje vlada u egzilu prima **`20%` poreza dijaspore** (srazmjerno udjelu svoje nacije) i na čijoj teritoriji može pokrenuti ustanak.
- **Vidljivost i Hronika:** u SP/MP (`fogOfWar`) tuđe vlade u egzilu su skrivene u Tabeli država i Statistici. Hronika piše neutralne vijesti o „naoružanim grupama“ bez imenovanja vlade u egzilu dok se naoružava.
- **Budžet:** višak iz `education`, `industry` i `foreign` (preko rezerve za `4` poteza obaveza) preusmjerava se **`75%`** u `military` i **`25%`** u `infrastructure`. Tokom aktivnog rata iz ustanka **`100%`** viška iz sve 4 ostale kase ide u `military`.
- **Gerilsko ratovanje:**
  - Blokirano svih 6 teških kategorija — kupuje samo **puške (`small_arms`)**.
  - Prva jedinica nastaje već od **`100` pušaka**.
  - Bataljoni egzila i ustanika u ratu su **upola manji** (`0.5×`). Gerilska pravila traju dok rat traje i dok ima **`< 6` jedinica**.
  - **Magla rata za gerilu:** vidi se samo na istom ili susjednom heksagonu (`domet = 1`) od neprijateljske jedinice ili u bici (osnivač/sponzor svoju gerilu vidi uvijek).
  - **Okršaj bez objave rata:** država jurisdikcije može napasti uočenu gerilu na istoj ćeliji — gerila ima faktor zasjede **`1.5×`**, skala gubitaka je `0.4`, kazna odnosa `-10`.
- **Ustanak i širenje teritorije:**
  - Prag nacionalnosti u gradu: **`> 35%`** (do `47%` uz perk `Red i mir`).
  - Radijus zauzetih heksagona oko grada: `≤ 20.000` stan. → **`1`** prsten, `≤ 60.000` → **`2`**, preko `60.000` → **`3`**.
- **Scenarijska ograničenja za AI u Balkanici (`balkan-1950`):** *(igrač nema ova ograničenja)*
  - `NR Srbija → [NR Hrvatska, NR BiH]` i `NR Hrvatska → [NR BiH]`: finansiranje poslije izlaska iz FNRJ; jedinice kad domaćin proglasi nezavisnost; ustanak kad nema jedinica JNA na toj teritoriji.
  - `NR Albanija → [NR Srbija, FNR Jugoslavija]`: finansiranje kad počne raspad; jedinice **`3` godine** poslije formiranja SRJ; ustanak **`5` godina** poslije formiranja SRJ.
- **Obnova države:** mirovna klauzula `state_restoration` može obnoviti državu bez teritorije prenosom povezane cjeline ćelija davaoca.

---

## Povezane stranice
- [[Ekonomija-gradovi-i-pet-kasa|Ekonomija, gradovi i pet kasa]]
- [[Konfederacija-i-otcjepljenje|Konfederacija i otcjepljenje]]
- [[Diplomatija-i-mirovni-sporazumi|Diplomatija i mirovni sporazumi]]
- [[Kretanje-magla-rata-i-bitke|Kretanje, magla rata i bitke]]
