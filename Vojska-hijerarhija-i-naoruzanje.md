# Vojska, hijerarhija i naoružanje

Vojni sistem ARMISKOP-a spaja hijerarhijsko stablo formacija, **formacijsku tablicu po tipu jedinice**, pravilo **„vojnik = čovjek sa puškom“**, starenje i modernizaciju naoružanja, NATO APP-6 oznake i nezavisne budžete vojski.

---

## 1. Vidovi vojske i hijerarhija

- **Tri vida (`ARMY_BRANCHES`):** `Kopnena vojska` (**KoV**), `Ratno vazduhoplovstvo i PVO` (**RV i PVO**) i `Ratna mornarica` (**RM**). General obavezno drži **KoV** i **RV i PVO** u svakoj vojsci.
- **Maksimalna dubina hijerarhije:** **`4` nivoa** (5. nivo daje `409 army_depth_exceeded`). Grupa **`Rezerva`** i vidovski holdinzi ne troše nivoe i ne prikazuju se na mapi.
- **Nazivi po nivou (automatsko imenovanje):**
  - Kopneni: `bataljon` (`II`) → `brigada` (`X`) → `divizija` (`XX`) → `armija` (`XXX`)
  - Vazduhoplovni: `eskadrila` → `puk` → `divizija` → `korpus`
  - PVO: `${broj}. ${imenica} PVO` (ostali: `${broj}. ${pridjev} ${imenica}`). Ručni naziv ostaje sačuvan.
- **Tip holdinga:** dobija tip jedinice sa **`> 50%`** ljudstva, inače **`Mješovita`** (`mixed`).

---

## 2. Tipovi jedinica i formacijska tablica

Granice ljudstva po jedinici: **`50` do `1.500`** ljudi. Vrijednosti u tabeli su **maksimum komada na 100 ljudi** (`floor(ljudiIliNaoružani × tabela[kat] / 100)`):

| Tip jedinice | Skr. | Podraz. ljudi | Puške | Oklopna | Tenkovi | Artiljerija | PVO | Helikopteri | Avioni |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Pješadijska** (`infantry`) | PJ | `600` | `100` | `2` | `0` | `1` | `0.5` | `0` | `0` |
| **Motorizovana** (`motorized`) | MOT | `600` | `100` | `5` | `0` | `1` | `0.5` | `0` | `0` |
| **Mehanizovana** (`mechanized`) | MEH | `550` | `100` | `8` | `2` | `1` | `1` | `0` | `0` |
| **Oklopna** (`armored`) | OK | `450` | `100` | `3` | `10` | `0.5` | `0.5` | `0` | `0` |
| **Artiljerijska** (`artillery`) | ART | `400` | `100` | `2` | `0` | `6` | `1` | `0` | `0` |
| **PVO** (`air_defense`) | PVO | `300` | `100` | `1` | `0` | `0` | `5` | `0` | `0` |
| **Vazduhoplovna** (`aviation`) | VAZ | `300` | `100` | `0` | `0` | `0` | `1` | `0` | `5` |
| **Helikopterska** (`helicopter`) | HEL | `300` | `100` | `0` | `0` | `0` | `1` | `5` | `0` |
| **Specijalna** (`special`) | SPEC | `200` | `100` | `3` | `0` | `0.5` | `1` | `1` | `0` |

- **Poginula posada po izgubljenom komadu:** puška `1`, oklopno `2`, artiljerija `2`, PVO `2`, helikopter `2`, tenk `3`, avion `1`.

---

## 3. Ljudstvo, zone spremnosti, elitnost i NATO oznake

- **„Vojnik = čovjek sa puškom“:** `naoružaniVojnici = min(ljudi, puške)`. Ostale kategorije ograničene su brojem **naoružanih** vojnika. Kada broj vojnika padne, višak tehnike automatski odlazi u **Rezervu**.
- **Regrutacija** uzima stanovnike iz neokupiranih gradova srazmjerno veličini; demobilizacija ih vraća u nezaposlene.
- **Zone spremnosti (8 stanja) i tranzicije:**
  - `active` (Aktivno), `reserve` (Rezerva), `formation` (Rezervni sastav)
  - Prelazi: `to_reserve` (**`1` potez**), `to_active` (**`2` poteza**), `to_formation` (**`2` poteza**), `formation_entering`/`leaving` (**`2` poteza**).
- **Elitnost (4 nivoa):** `1 Redovna` · `2 Veteranska` · `3 Elitna` · `4 Gardijska`. Novo naoružanje bez ručne raspodjele puni se **od Gardijske ka Redovnoj**. Akcije: *„Uzmi jače iz manje elitnih“* i *„Presortiraj vojsku po elitnosti“*.
- **NATO APP-6 oznake na mapi:** okvir `60×40` u boji države, simbol vida/tipa, ešalon (`II`, `X`, `XX`, `XXX`). Stanja: rezerva (providno `0.5` + katanac), bitka (crvene ukrštene sablje), povlačenje (strelica unazad), `AI` oznaka. Traka popunjenosti: zelena (`≥ 75%`), narandžasta (`≥ 40%`), crvena (`< 40%`).

---

## 4. Plate, održavanje i budžeti vojski

- **Plate po potezu:** aktivni vojnik **`2 EUR`**, rezervni sastav **`0.4 EUR`** (`20%`).
- **Održavanje naoružanja:** **`2,5%`** tekuće cijene komada po potezu za aktivno stanje (`0,5%` u rezervi, `~0,83%` u rezervnom sastavu).
- **Dodatno habanje po mjesecu:** rezerva **`+50%`**, rezervni sastav **`+10%`**.
- **Budžeti vojski:** svaka vojska dobija `0–100%` kase `Vojska` (zbir `≤ 100%`). Kupovina, modernizacija i avansi blokirani su ako budžet vojske ne pokriva iznos + obaveze sljedećeg obračuna.

---

## 5. Kategorije naoružanja, starenje, modernizacija i poeni

| Kategorija | Naziv | ATK opseg | DEF opseg | HELTH opseg | Faktor cijene |
| --- | --- | --- | --- | --- | --- |
| `small_arms` | Puške | `0.3–1.5` | `0.2–1.0` | `0.5–2.0` | `0.6` |
| `armored_vehicles` | Oklopna vozila | `10–40` | `12–50` | `16–62` | `1.0` |
| `artillery` | Artiljerija | `25–95` | `7–30` | `25–80` | `1.0` |
| `tanks` | Tenkovi | `35–110` | `45–120` | `62–180` | `1.0` |
| `pvo` | PVO | `20–85` | `35–115` | `34–84` | `1.5` |
| `helicopters` | Helikopteri | `40–125` | `20–72` | `50–150` | `1.5` |
| `aircraft` | Avioni | `65–210` | `30–98` | `126–261` | `1.5` |

- **Formula osnovne cijene:** `(ATK × 120 + DEF × 90 + HELTH × 45) × faktorKategorije`.
- **Starenje (`weapon-aging-v2`):**
  - U vojsci (pod `0.25`): `0–10 god` → **`1,5%/god`**, `10–20 god` → **`3%/god`**, `20+ god` → **`5%/god`**.
  - Na marketu (pod `0.40`): `0–10 god` → **`1%/god`**, `10–20 god` → **`2%/god`**, `20+ god` → **`4%/god`**.
- **Modernizacija (max nivo `3`):** množi bazne statistike sa **`1.2×`**, vraća do **`48` mjeseci** habanja (`refitMonths`), cijena je razlika nove i stare cijene.
- **„Modernizuj iz Rezerve“:** nije plaćena nadogradnja, već besplatna zamjena komad-za-komad najslabijih komada iz jedinice najjačim iz Rezerve.
- **Prodaja oružja:** trećoj strani fiksnih **`80%`** tržišne cijene; drugoj državi **`80–110%`** (`-5%` uz trgovinski sporazum).
- **Poeni jedinice i države:**
  - Poeni komada = **`(ATK × 1 + DEF × 0.8 + HELTH × 0.3) / 3`**
  - Težine u poenima države: aktivno **`1.0`**, rezervni sastav **`0.6`**, Rezerva **`0`**.

---

## Povezane stranice
- [[Vojni-market-i-kompanije|Vojni market i kompanije]]
- [[Kretanje-magla-rata-i-bitke|Kretanje, magla rata i bitke]]
- [[Ekonomija-gradovi-i-pet-kasa|Ekonomija, gradovi i pet kasa]]
