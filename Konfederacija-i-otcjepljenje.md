# Konfederacija i otcjepljenje

Konfederacija / Federacija (KF) okuplja više republika pod jednim savezom sa sopstvenim budžetom, vojskom, pravilima, poslaničkim glasanjem, vetom i dinamikom decentralizacije ili raspada.

---

## 1. Politika ustupaka kroz vrijeme

Scenarij (npr. *Balkanika*) može mijenjati stav KF po godinama:

| Režim | Otpor | Maksimalan nivo univerziteta | Teritorijalna odbrana | Samoinicijativni ustupci |
| --- | --- | --- | --- | --- |
| **Centralizam** (`central`) | `+0.05` | `federal` | Ne | Ne |
| **Balans** (`balanced`, default) | `0` | `autonomous` | Da | Ne |
| **Selektivna** (`selective`) | `-0.05` | `guided` | Da | Jakim članicama (doprinos `-4 p.p.` do poda `85%`) |
| **Široka** (`broad`) | `-0.15` | `autonomous` | Da | Svim članicama (doprinos `-5 p.p.` do poda `70%`) |

- Godišnji puls zahtjeva republika dešava se u **januaru** svake godine poslije startne.
- Samoinicijativni ustupci KF dešavaju se u **januaru svake druge godine**.

---

## 2. Snaga članice, poslanici i veto

- **Snaga članice (`0–100`, prosjek `50`)** računa se ponderisano prema ostalim članicama (maks. 2× prosjek):
  - Stanovništvo: **`25%`** · Vojnici: **`20%`** · Prihod po potezu: **`20%`** · Teritorija: **`15%`** · BDP/stan: **`10%`** · Univerziteti: **`10%`**
- **Poslanici (seats):** `max(1, round(snaga / 10))` (`1–10` poslanika po republici).
- **Veto:** svaka članica jednom u **`24` mjeseca** (`8` poteza) može vetom oboriti:
  - prijem nove članice (`join`),
  - odgovor na zahtjev za nezavisnost (`independence`),
  - mirno raspuštanje (`dissolution`, samo ako ima `≥ 3` članice).
- **Prijem nove članice:** zahtijeva **`2/3`** svih poslanika (`ceil(ukupno × 2 / 3)`).

---

## 3. Pravila članica i ograničenja naoružanja

- Svaka republika ima: `unAllowed`, `armyAllowed`, `armyLimit` (`0–100.000` ili bez limita), kontrolu univerziteta (`federal` / `guided` ±3 težine / `autonomous`) i spoljnu autonomiju (`none` / `limited` [trgovina + nenapadanje] / `full` [sve uklj. savez i ultimatum]).
- **Limiti teškog naoružanja** (`0–10.000` po kategoriji; `armyAllowed: false` daje `0`):

| Kategorija | Prag spremnosti KF | Gornja granica udjela | Potreba po 1.000 vojnika |
| --- | --- | --- | --- |
| `armored_vehicles` | `25%` | `15%` | `25` |
| `artillery` | `30%` | `12%` | `8` |
| `pvo` | `35%` | `8%` | `6` |
| `tanks` | `42%` | `6%` | `5` |
| `helicopters` | `50%` | `5%` | `3` |
| `aircraft` | `65%` | `4%` | `2` |

- **Stav članice:** `powerBias` (`-50..+50`, `≥ 1` = pro-KF) i `independenceDesire` (`0–100%`, default `40%`: `≤ 15%` lojalna, `16–69%` otvorena, `≥ 70%` separatistička).

---

## 4. Doprinosi, vojni pod i budžetske preporuke

- Svaka članica uplaćuje `contributionPercent` svog bruto prihoda iz kase `Spoljne obaveze`.
- **Skaliranje potrošnje KF:** kad ponderisani doprinos padne ispod `95%`, KF smanjuje civilne težine i pojačava vojnu kasu.
- **Vojni pod KF:** ako priliv padne u odnosu na prethodni ciklus, procenat za `Vojsku` automatski raste do **`50%`** (uzimajući redom iz infrastrukture/industrije, obrazovanja pa spoljnih obaveza).
- **Budžetske preporuke republikama:** šalju se republikama koje zadržavaju bar **`15%`** sopstvenog prihoda (pojedinačno ili **„Svima isto“**). Važe `2` ciklusa i nemaju kaznu na odnos ako se ne primijene.

---

## 5. Rat, otcjepljenje, raspad i raspuštanje

- **Ulazak članica u rat KF:**
  - *Građanski rat (otcjepljenje):* ulaze samo članice sa `powerBias ≥ 1` **i** `independenceDesire < 60%`.
  - *Vanjski rat:* `≥ 85%` želje → proglašavaju nezavisnost; `60–84%` → ostaju van rata; `< 60%` → ulaze uz KF.
- **Glasanje o nezavisnosti:** preostale članice glasaju poslanicima (podložno vetu). AI procjenjuje ratno zaustavljanje otcjepljenja ako KF ima ≥ **`1.2×`** jaču snagu (osim pri odnosu `≥ +30`).
- **Podjela jedinica pri razdruživanju:** prolaz `4–12` poteza, podjela `10–50%` (+ `10 p.p.` bonusa za republiku).
- **Koalicija otcjepljenja:** potencijalni saveznik od `55%` želje (puni od `70%` ili uz pakt `secession_pact_offer`); talas traje `6` poteza.
- **Mir u ratu za nezavisnost:** pregovaraju **samo** KF i otcijepljena republika; ishodi su `reintegration` (povratak) ili `independence`.
- **Automatski raspad (1 članica):** kad u miru ostane samo jedna članica, raspad se zakazuje za **`5` poteza** i sve prelazi na nju.
- **Mirno raspuštanje (`≥ 2` članice):** većina poslanika (`floor(ukupno / 2) + 1`, veto moguć ako ima `≥ 3` članice). Poslije raspuštanja igrač KF jednom bira republiku koju želi da nastavi da vodi (rok `4` poteza).

---

## Povezane stranice
- [[Ekonomija-gradovi-i-pet-kasa|Ekonomija, gradovi i pet kasa]]
- [[Diplomatija-i-mirovni-sporazumi|Diplomatija i mirovni sporazumi]]
- [[Nacionalnosti-migracije-i-egzil|Nacionalnosti, migracije i egzil]]
- [[Ujedinjene-nacije|Ujedinjene nacije (UN)]]
