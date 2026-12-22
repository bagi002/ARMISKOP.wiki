# Univerziteti i inženjeri

Obrazovanje proizvodi stručni kadar (**inženjere**) koji povećava efikasnost fabrika, podiže **indeks znanja države** i popunjava **funkcije u vladi i diplomatiji**.

> **Važna napomena:** Univerziteti i inženjeri u trenutnoj verziji igre **nemaju direktnu vezu sa razvojem oružja**. Tehnološki napredak naoružanja istražuju isključivo AI odbrambene kompanije preko sopstvenog razvojnog fonda. Vidi [[Vojni-market-i-kompanije|Vojni market i kompanije]].

---

## 1. Univerziteti

- **Cijena gradnje:** baza **`150.000 EUR`**, svaki postojeći univerzitet u istom gradu poskupljuje sljedeći za `+50%` baze (`150.000 × (1 + 0.5 × brojPostojećih)`).
- **XP i nivoi:** isti pragovi kao za fabrike (`100 × L × (L - 1) / 2`, bez gornje granice).
- **Cijena XP poena:** **`400 EUR`** (max `100.000` XP po akciji).
- **Pad XP po potezu:** **`1,5%`** trenutnog XP-a.
- **Okupirani grad:** univerzitet se zatvara — nema održavanja ni diplomaca, ali XP i dalje pada.
- **Održavanje po potezu:** **`2.500 + 1.500 × nivo`** EUR (umanjuje perk `Rektor`; plaća nadležna država iz kase `Obrazovanje`).
- **Diplomci po potezu:** očekivani broj je **`0.2 × nivo^0.8`**. Cijeli dio je siguran, a decimalni predstavlja vjerovatnoću za još jednog diplomca.
- **Usmjerenje (profil i težine):** težine `0–10` za svaku od 4 vještine:
  - Opšti profil (`general`): jednake težine (`5` svima).
  - Usmeren profil: **`9`** za izabranu vještinu, **`3`** za ostale tri (= **50%** šanse da diplomac dobije fokusiranu vještinu).

---

## 2. Inženjeri

- **Radni vijek (penzija):** tačno **`40` poteza** (`10` godina) od diplomiranja. Pri penzionisanju brišu se iz baze i automatski prazne funkcije u vladi ili ambasadi.
- **Početni nivo diplomca:** `1 + floor(nivoUniverziteta × (0.3 + 0.4 × r))`, uvećano za perk `Akademik`.
- **Napredovanje u fabrici:** `ENGINEER_XP_STEP = 40` (prag za nivo `L`: `40 × L × (L - 1) / 2`). Po potezu rada u fabrici dobijaju **`10 + 2 × nivoFabrike`** XP.

### Četiri inženjerske vještine
Zbir nivoa `S` inženjera iste vještine u fabrici daje asimptotski efekat:
$$\text{efekat} = \text{Max} \cdot \left(1 - e^{-S / K}\right)$$

| Vještina (`key`) | Naziv | Šta poboljšava | `Max` | `K` |
| --- | --- | --- | --- | --- |
| `rationalization` | **Racionalizacija** | Manje radnih mjesta potrebno za puni učinak fabrike | **`40%`** | `30` |
| `productivity` | **Produktivnost** | Veći profit fabrike | **`60%`** | `30` |
| `development` | **Razvoj** | Niža cijena XP poena pri ulaganju u fabriku | **`50%`** | `30` |
| `maintenance` | **Održavanje** | Sporiji pad XP-a fabrike po potezu | **`80%`** | `20` |

---

## 3. Indeks znanja i odliv mozgova

- **Indeks znanja države:**
  - Svaki operativni univerzitet: **`10 + 5 × nivo`**
  - Svaki inženjer koji radi u državi: **`1.25 × nivo`**
- **Svjetski prosjek:** prosjek svih država (uključujući one sa indeksom `0`).
- **Dva okidača rizika odliva mozgova:**
  1. Indeks znanja države je ispod **`50%`** svjetskog prosjeka.
  2. BDP po stanovniku je ispod **`75%`** svjetskog prosjeka.
- **Privlačnost znanja:** `0.75 + 0.25 × min(3, indeks / svjetskiProsjek)` (multiplikator od `0.75` do `1.5`).
- **Selidba inženjera u drugu državu:**
  - Dešava se ako je matična država u riziku i inženjer je u njoj bar **`4` poteza**.
  - Cilja drugu državu (van iste konfederacije) sa višim BDP/stan ili indeksom znanja, gdje je ponuda najmanje **`2×`** privlačnija od domaće.
  - Šansa po potezu: **`25%`** (nezaposlen) ili **`10%`** (zaposlen), umanjeno za perk `Čuvar kadrova`.

---

## 4. Tržište rada i repatrijacija

- **Zajedničko tržište:** unutar konfederacije tržište rada je zajedničko (članovi vlade i diplomate su van tržišta rada; okupirane fabrike ne zapošljavaju).
- **Redoslijed biranja:** viši nivo → duži staž → manji ID.
- **Privlačnost fabrike:** `B(f) = 10 × nivo + 0.1 × popunjenost%`, podijeljeno sa `1 + ostaliInženjeri + inženjeriIsteVještine`.
- **Promjena posla:** poslije bar **`4` poteza** u istoj fabrici, ako druga fabrika nudi bar **`1.5×`** bolji rezultat (šansa `min(30%, 20% × (gain - 1))`).
- **Repatrijacija:** pri izlasku republike iz konfederacije, inženjeri se vraćaju u matičnu državu (ostaju nezaposleni do sljedećeg kruga tržišta).

---

## Povezane stranice
- [[Ekonomija-gradovi-i-pet-kasa|Ekonomija, gradovi i pet kasa]]
- [[Vlada-kabinet-i-mandati|Vlada, kabinet i mandati]]
- [[Konfederacija-i-otcjepljenje|Konfederacija i otcjepljenje]]
