# Diplomatija i mirovni sporazumi

Diplomatija upravlja **odnosima**, **javnom reputacijom**, **sporazumima**, **ultimatumima**, **ambasadama** i **ujedinjenjem država**, dok mirovni sistem omogućava pregovore u rundama i **12 vrsta mirovnih klauzula**.

---

## 1. Odnosi i javna reputacija

- **Skala odnosa:** **`-100` do `+100`** (susjedi kreću od **`-10`**). Svakog poteza odnos blijedi **`5%`** ka nuli (ispod `0.5` vraća se na `0`).
- **5 nivoa:** `≥ 50` **Prijateljski** · `≥ 15` **Dobri** · `-15..14` **Neutralni** · `-50..-16` **Hladni** · `< -50` **Neprijateljski**.

| Događaj | Promjena odnosa |
| --- | --- |
| Otplaćen kredit / bankrot kredita | **`+5`** / **`-20`** |
| Isto glasanje u UN / UN sankcija | **`+2`** / **`-15`** |
| Objava rata / potpisan mir | **`-60`** / **`+20`** |
| Ultimatum odbijen (povod za rat `12` pot.) / prihvaćen | **`-25`** / **`-10`** |
| Okupiran grad po potezu | **`-2`** |
| Odbijen poziv saveznika u rat | **`-40`** |
| Kršenje pakta/saveza (sa SVIM državama!) | **`-5`** |
| Nepovratni grant | **`+5` do `+15`** (pun na `20%` budžeta) |
| Sporni gradovi ustaničkih država | **`-2`** po gradu (max `-4`/potez) |

- **Javna reputacija (`0–100`, start `70`):** kršenje sporazuma **`-25`**, odbijen poziv saveznika **`-15`**, ispunjen ugovor **`+2`**. Niska reputacija povećava rizik kupca na vojnom marketu.

---

## 2. Sporazumi, ultimatumi i ambasade

| Sporazum | Trajanje | Efekat po potezu / posebnost |
| --- | --- | --- |
| **Pakt o nenapadanju** (`non_aggression`) | `8–40` poteza | **`+1`** odnos/potez; blokira objavu rata i bitke |
| **Pravo prolaza** (`passage`) | `4–40` poteza | **`+1`** odnos/potez (`mutual`, `to_sender`, `to_receiver`) |
| **Savez** (`alliance`) | bez roka | **`+2`** odnos/potez; obostrano pravo prolaza; najava raskida **`2` poteza** |
| **Trgovinski sporazum** (`trade`) | `8–40` poteza | **`+1`** odnos/potez; **`5%` popusta** na nabavku i trgovinu |

- **Rokovi ponuda:** diplomatska ponuda traje **`2` poteza**; poziv saveznika u rat traje **`1` potez**.
- **Ultimatumi:** rok **`1–2` poteza** (max `400` znakova). Zahtjevi: `cells` (`1–40` graničnih ćelija), `city` (ne može glavni grad), `money` (iznos iz budžeta), `leave_alliance`.
- **Ambasade i diplomate:** nivo **`1–5`**, cijena nivoa `L` je **`15.000 × L EUR`** (`15k / 30k / 45k / 60k / 75k`). Kapacitet diplomata = nivo ambasade; efekat diplomate je `1.5` do `3.0` (`50%` u prvom potezu uhodavanja).

---

## 3. Mirovni pregovori i čarobnjak mira

- **Pregovori u rundama:** do **`6` rundi** (`open`, `accepted`, `rejected`, `withdrawn`, `failed`, `stale`). Odgovaraju svi ostali potpisnici i države koje izlaze iz rata (uklj. AI). AI kontra-ponuda često nudi **prekid vatre na `12` mjeseci**.
- **Čarobnjak mira (5 koraka):** `Osnovno` → `Strane` → `Teritorija` → `Odredbe` → `Pregled`.
- **Teritorijalni principi:** `exchange` (razmjena), `uti_possidetis` (zadrži okupirano), `status_quo_ante` (vrati sve), `manual` (ručno).
- **Četka na mapi mira:** veličine `0` (`1` ćelija), `1` (`7`), `2` (`19`), `3` (`37` ćelija); maksimum prenosa **`2.000` ćelija** bez enklava.

### Katalog od 12 mirovnih klauzula
| Grupa | Klauzule | Limiti |
| --- | --- | --- |
| **Teritorija** | `territory_transfer`, `territory_restoration` (max 1), `state_restoration` (obnova države), `demilitarized_zone` (DMZ) | `1–2.000` ćelija; `3–240` mj. |
| **Finansije** | `reparation` (rate), `lump_sum_payment` (odmah), `income_tribute` (danak iz prihoda) | `1–120` rata; danak `1–50%` |
| **Vojska** | `disarmament` (jednokratno oduzimanje %), `arms_limitation` (limit kupovine) | `1–100%`; limit do `1.000.000` |
| **Bezbjednost** | `non_aggression` (pakt) | `3–240` mj. |
| **Politika** | `confederation_withdrawal` (istupanje iz KF), `confederation_territory_assign` (raspodjela federalne teritorije) | — |

### Specijalni mirovni režimi
- **Rat za nezavisnost:** pregovaraju **samo** KF i otcijepljena republika; ishodi su `reintegration` ili `independence`.
- **Rješenje ustanka:** AI KF nudi posredovanje (`uti_possidetis`) svakih **`4` poteza**. Ako je ustanak legitiman (drži grad, postoji `≥ 12` mj., ne gubi rat) i rat traje **`≥ 36` mj.**, KF nudi mir + prijem ustanika u KF.

---

## Povezane stranice
- [[Ujedinjene-nacije|Ujedinjene nacije (UN)]]
- [[Konfederacija-i-otcjepljenje|Konfederacija i otcjepljenje]]
- [[Nacionalnosti-migracije-i-egzil|Nacionalnosti, migracije i egzil]]
- [[Kretanje-magla-rata-i-bitke|Kretanje, magla rata i bitke]]
