# Vojni market i kompanije

Tržište naoružanja pokreće **7 autonomnih odbrambenih AI kompanija** sa sopstvenim budžetima, kapacitetima, tehnološkim nivoom, životnim ciklusom proizvoda, cjenovnom politikom, pregovorima i tenderima.

---

## 1. Sedam stalnih kompanija

| Kod | Naziv | Blok | Primarna / sekundarna kategorija | Profil |
| --- | --- | --- | --- | --- |
| `C01` | **Atlas** | `eastern` | `tanks` / `armored_vehicles` | `tank_leader` |
| `C02` | **Vektor** | `european` | `armored_vehicles` / `small_arms` | `value_leader` |
| `C03` | **Meridian** | `western` | `artillery` / `pvo` | `reliable_partner` |
| `C04` | **Orion** | `eastern` | `artillery` / `small_arms` | `fast_growth` |
| `C05` | **Polaris** | `western` | `aircraft` / `helicopters` | `aircraft_leader` |
| `C06` | **Titan** | `european` | `helicopters` / `aircraft` | `air_value` |
| `C07` | **Zenith** | `eastern` | `pvo` / `artillery` | `air_defense_leader` |

*(Na početku simulacije `C02 Vektor` i `C04 Orion` proizvode puške `small_arms`.)*

---

## 2. Proizvodnja, tehnologija i životni ciklus

- **Standardni moduli:** `small_arms: 1200`, `armored_vehicles: 24`, `artillery: 16`, `tanks: 12`, `pvo: 8`, `helicopters: 6`, `aircraft: 4`.
- **Troškovi:** materijal `45%` + rad `25%` referentne osnovice; održavanje aktivne linije `2%` (neaktivna `0.5%`, konzervirana `0.2%`), skladištenje `0.5%`.
- **Kriva učenja:** `+3%` po udvostručenju proizvodnje (zadržava `70%` pri prelazu na novu verziju).
- **Životni ciklus proizvoda:** `development` → `trial` → `growth` → `maturity` → `decline` → `clearance` → `archived`.
- **Tehnološki projekti** (max `2` paralelno): `upgrade` (`2` pot.), `family` (`4` pot.), `economy/specialized` (`1` pot.), `category` (`4` pot.). Portfolio limit: `8` aktivnih proizvoda.
- **Tehnologija opada** za `0.01`/potez poslije `8` poteza mirovanja.

---

## 3. Cijene, pregovori i klase rizika kupca

- **Granice korekcije cijene:** tržište `±10%`, ugovor `±10%`, ukupno `−15%` do `+15%` (tvrdi pod `−19%`, plafon `+30%`, korak `0.02`/potez). AI kompanija samostalno učenjem ne prelazi **`15%`** marže.
- **Signali cijene:** rasprodaja (`-10%`), uspavana likvidacija (`-12%`), višak zalihe (`-3%` do `-10%`), trajna rasprodatost (`+10%`), konkurencija, trošak i zastarjelost.
- **Pregovori o ugovoru:** do **`3` runde**; kontraponuda mijenja tačno 1 parametar (`quantity`, `advanceShare`, `deliveryByTurn`, `requestedDiscount`, `scheduleKind`). Otkazivanje ugovora: penal kupca `10%` (neplaćanje `20%`).
- **Hitno naoružavanje (`warSupply`):** država u ratu sa `< 1.000` pušaka dobija prioritet proizvodnje do te količine.
- **Klase rizika kupca (UN uvijek garantovano klasa `A`):**

| Klasa | Min. pouzdanost | Max pokriće | Dodatni avans | Max rata | Max rok |
| --- | --- | --- | --- | --- | --- |
| **`A`** | `≥ 0.90` | `≤ 0.50` | standard (`30%`) | `4` | `12` poteza |
| **`B`** | `≥ 0.80` | `≤ 0.80` | `+10 p.p.` | `3` | `8` poteza |
| **`C`** | `≥ 0.65` | `≤ 1.00` | `+20 p.p.` | `2` | `4` poteza |
| **`D`** | `< 0.65` | — | **`100%` avans** | `0` | `2` poteza |

---

## 4. Tenderi

- Bodovanje ponuda: **Cijena `55%`** · **Brzina `20%`** · **Kvalitet `15%`** · **Avans `10%`**, pomnoženo sa pokrićem tražene količine (`min(1, ponuđeno / traženo)`).
- Moguće je zadati minimalne uslove (`minAttack`, `minDefense`, `minHealth`, `minPoints`).
- Kompanija bez linije u kategoriji može poslati **razvojnu ponudu** (`+20%` premije, minimalni avans `30%` troška ulaza).

---

## 5. Tri izvora ograničenja nabavke

1. **Konfederacija:** limiti količine po tipu naoružanja za republiku (postojeće oružje ostaje, novi priliv je blokiran).
2. **Mirovni sporazum:** gornji limit (`arms_limitation`) po kategoriji do isteka roka.
3. **UN embargo i rezolucije:** `market_embargo`, `category_embargo`, `arms_trade_embargo` (blokira i prodaju oružja i pomoć) te `category_quantity_limit` (važi najstrožiji limit).

---

## Povezane stranice
- [[Vojska-hijerarhija-i-naoruzanje|Vojska, hijerarhija i naoružanje]]
- [[Konfederacija-i-otcjepljenje|Konfederacija i otcjepljenje]]
- [[Ujedinjene-nacije|Ujedinjene nacije (UN)]]
