# Ekonomija, gradovi i pet kasa

Državna ekonomija u ARMISKOP-u povezuje gradove, stanovništvo, infrastrukturu, fabrike, teritoriju, dugove i **pet namjenskih državnih kasa**.

---

## 1. Gradovi i stanovništvo

- **Početni raspored** (ako scenario ne definiše ručno): `3` stanovnika po km², do `12` generisanih gradova po državi (scenariji mogu imenovati do `40` gradova). Početna infrastruktura: glavni grad `60`, ostali `max(30, 48 - 3 × (i - 1))` (ugrađene mape kao *Balkanika* i *Balkan 1997* najčešće zadaju ravnih `50`).
- **Smrtnost:** **`0,6%`** stanovništva po potezu (`round(pop × 0.006)`).
- **Ukupni rođeni u svijetu:** `umrli + max(1, round(svjetskoStanovništvo × 0.001))`.
- **Raspodjela rođenih po gradovima** (težina grada, metoda najvećeg ostatka):
  $$\text{težina} = \left(\frac{\text{infra}}{100}\right)^2 \cdot \left(1 - 0.75 \cdot \frac{\text{nezaposlenost\%}}{100}\right) \cdot \sqrt{\max(100, \text{pop})}$$
  Viša infrastruktura i niža nezaposlenost direktno privlače veći natalitet.

---

## 2. Nezaposlenost, porezi i prihod grada

- **Porez po stanovniku po potezu:**
  - Nezaposleni: **`1 EUR`**
  - Zaposleni: **`2 EUR`**
- **Radna mjesta i profit fabrika:**
  - Potražnja radnika: `round(kapacitet(nivo) × (1 - racionalizacija))`.
  - Ako potražnja premaši broj stanovnika grada, radnici se skaliraju proporcionalno (`residents / demand`).
  - Profit fabrike: `min(kapacitet, radnici / (1 - racionalizacija)) × 1.5 EUR × (1 + produktivnost)`.
- **Kazna okupacije:** u okupiranom gradu gdje udio nacionalnosti okupatora nije strogo **`> 50%`**, porez i profit fabrika se umanjuju za **`70%`** (ostaje samo `30%`).
- **Porez dijaspore:** od preostalog poreza grada, **`20%`** (srazmjerno učešću manjine) ide vladi u egzilu nadležnoj za tu državu.
- **Prihod od teritorije:** **`2 EUR`** po priznatom km² koji država drži (vlade u egzilu i konfederacije nemaju ovaj prihod).
- **Bruto prihod poteza:**
  - Obična država: `teritorija + porez gradova + profit fabrika + porez dijaspore`.
  - Konfederacija: zbir doprinosa članica (`brutoPrihodČlanice × procenatDoprinosa / 100`).
- **BDP po stanovniku:** `brutoPrihodPoteza / stanovništvo` (za KF uključuje stanovnike svih članica).

---

## 3. Infrastruktura

- Nema gornje granice nivoa.
- **Pad po potezu:** **`2%`** trenutnog nivoa.
- **Cijena ulaganja** za `count` poena od nivoa `L`:
  $$0.1 \cdot \max(\text{pop}, 1000) \cdot \left(\text{count} + \frac{\text{count}\cdot L + \text{count}\cdot(\text{count}-1)/2}{100}\right)$$
- Maksimum po jednoj akciji: **`1.000`** poena.

---

## 4. Fabrike

- **Izgradnja nove fabrike:** baza **`60.000 EUR`**, svaka postojeća fabrika u istom gradu poskupljuje sljedeću za `+50%` baze (`60.000 × (1 + 0.5 × brojPostojećih)`).
- **XP i nivoi** (bez gornje granice): prag za nivo `L` je `100 × L × (L - 1) / 2` (prelazak `L → L+1` traži `100 × L` XP).
- **Cijena XP poena:** **`300 EUR`** (umanjuju inženjeri vještine `Razvoj` i perk `Tehnolog`). Max po akciji: `100.000` XP.
- **Pad XP po potezu:** **`1,5%`** (umanjuju inženjeri vještine `Održavanje` i perk `Čuvar pogona`).
- **Kapacitet radnih mjesta:** `1.500 + 7.5 × prag(L)`.

| Nivo fabrike | Potreban XP | Kapacitet radnih mjesta | Bazni profit (100% popunjeno) |
| --- | --- | --- | --- |
| L1 | `0` | `1.500` | `2.250 EUR` |
| L2 | `100` | `2.250` | `3.375 EUR` |
| L3 | `300` | `3.750` | `5.625 EUR` |
| L4 | `600` | `6.000` | `9.000 EUR` |
| L5 | `1.000` | `9.000` | `13.500 EUR` |

---

## 5. Pet državnih kasa

Svaki priliv države raspoređuje se u pet odvojenih kasa. Procenti su cijeli brojevi `0–100`, a zbir mora biti tačno **`100%`**.

| Ključ | Naziv | Podrazumijevani udio | Rashodi koji se plaćaju iz ove kase |
| --- | --- | --- | --- |
| `military` | **Vojska** | **`35%`** | Nabavka, kupovina i modernizacija oružja, održavanje vojski, plate vojnika, gradnja i održavanje vazduhoplovnih baza |
| `education` | **Obrazovanje** | **`15%`** | Ulaganja u univerzitete i održavanje univerziteta |
| `industry` | **Industrija** | **`20%`** | Izgradnja fabrika i ulaganje u njihov XP |
| `infrastructure` | **Infrastruktura** | **`15%`** | Ulaganja u infrastrukturu gradova |
| `foreign` | **Spoljne obaveze, UN i krediti** | **`15%`** | UN takse, kazne, doprinosi, transferi, ambasade, podrška sunarodnicima, doprinos KF, ratne reparacije, danak, otplate MMF i državnih kredita |

### Pravilo obaveznih minimuma
Prije priliva i odliva u potezu, sistem računa da li neka kasa ima manjak za obavezne troškove (`missing = max(0, obaveze - max(0, stanje))`). Ako ima, njen procenat se automatski podiže da pokrije manjak (skalirano na 100% ako zbir pređe 100), a razlika se skida kasama sa viškom. Doprinos konfederaciji naplaćuje se u cijelosti iz `foreign` i može je odvesti u minus.

- **Pod-budžeti vojski:** kasa `military` dodatno se dijeli na pojedinačne vojske (`0–100%`, zbir `≤ 100%`). Neraspoređeni dio služi npr. za gradnju vazduhoplovnih baza i ugovore bez dodijeljene vojske.

---

## 6. Krediti i dugovi

- **Međudržavni transferi:** nepovratni grant (`grant`) ili kredit (`credit`) sa kamatom `0–1000%` i `1–240` rata (1 rata po potezu).
- **AI ponude kredita:** pauza `4` poteza po primaocu; nakon odbijanja ili isteka zajmodavac čeka `12` poteza.
- **MMF kredit (preko UN):** dostupan samo aktivnim članicama UN; odobrava se UN rezolucijom (ako UN trezor nema dovoljno novca, kredit dobija status `unfunded`). AI premijer/finansije podrazumijevano traži MMF sa kamatom `5%` na `12` rata.

---

## Povezane stranice
- [[Univerziteti-i-inzenjeri|Univerziteti i inženjeri]]
- [[Nacionalnosti-migracije-i-egzil|Nacionalnosti, migracije i egzil]]
- [[Vlada-kabinet-i-mandati|Vlada, kabinet i mandati]]
- [[Konfederacija-i-otcjepljenje|Konfederacija i otcjepljenje]]
- [[Ujedinjene-nacije|Ujedinjene nacije (UN)]]
