# Kretanje, magla rata i bitke

Ratovanje se odvija direktno na heksagonalnoj mapi (`100 km²` po ćeliji) kroz **12 koraka kretanja po potezu**, zonu kontrole, bitke susreta i sistem rundi **`battle-v6`**.

---

## 1. Naređenja i brzine jedinica

- **8 tipova naređenja:** `move` (Kreni), `attack` (Napadni), `hold` (Drži poziciju), `join_battle` (Pridruži se bici), `retreat` (Povlačenje), `garrison` (Garnizon), `patrol` (Patrola), `rebase` (Premjesti u bazu).
- **Brzine (ćelija po potezu; `12` koraka/potez):**
  - `motorized`: **`12`** · `mechanized` / `armored`: **`10`** · `artillery` / `air_defense` / `special`: **`8`** · `infantry` / mješovite: **`6`**
  - `aviation` i `helicopter` nemaju kopnenu brzinu — premještaju se naređenjem `rebase` za **`1` potez**.
  - Brzina formacije jednaka je brzini najsporije kopnene jedinice. Rezervni sastav kreće se na **`50%`** brzine.

### Teritorijalna pravila na mapi
- **Pristup:** svoje države + `passage` (pravo prolaza) + `guerrillaHosts`; u ratu i neprijatelji/saveznici. Jedinica ostavljena na nedozvoljenoj ćeliji automatski dobija prinudno `retreat` naređenje.
- **Zona kontrole (ZoC):** poslije svakog koraka, prazne neprijateljske ćelije (nisu grad) u prstenu od 1 ćelije oko jedinice prelaze pod okupaciju.
- **Džepovi:** odvojene komponente bez glavnog/najvećeg grada, bez jedinica i bez gradova prelaze neprijatelju sa najdužom granicom.
- **Pad grada:** neprijateljska jedinica u **`10 km`** bez branilaca zauzima grad. Rezervni sastav i avijacija u palom gradu/bazi gube **`50%`** ljudstva i tehnike i bježe ka najbližoj bazi.
- **Zone odgovornosti:** automatska rekurzivna podjela teritorije države među formacijama iznad bataljona.
- **Vazduhoplovne baze:** svaki grad je automatski baza. Izgradnja van grada: **`120.000 EUR`** (iz neraspoređenog dijela vojne kase), održavanje **`3.000 EUR`/potez**, borbeni domet **`150 km`**.
- **Slanje jedinice savezniku:** samo aktivna jedinica kod AI saveznika; pošiljalac zadržava komandu i **ne ulazi u rat**.

---

## 2. Magla rata

Aktivna u **Samostalnoj** i **Mrežnoj igri** (`GM` nema maglu). Domet u koracima heksa po kopnu:

| Izvor | Domet vida |
| --- | --- |
| Vlastita/saveznička teritorija | **`2` heksa** |
| Jedinica | **`3` heksa** |
| Vazduhoplovna baza | **`5` heksova** |
| Aktivna bitka | **`1` heks** |
| **Tuđa gerila** | **`1` heks** (isto ili susjedno polje) |

---

## 3. Objava rata i bitke susreta

- **Objava rata:** odnos **`-60`**, poziv saveznicima (rok `1` potez; odbijanje `-40` odnos, `-15` reputacija), kršenje pakta/saveza **`-25` reputacija**. Razmak između ručnih bitaka: **`3` poteza**.
- **Bitka susreta (`contact`):** kontakt na **`30 km`** (`battleRadiusKm = 30 km`, bonus garnizona **`+20%` DEF** u radijusu grada `10 km`).
  - Napadač puca/gubi bitku na **`≤ 40%`** referentne snage, branilac na **`≤ 25%`**.
  - Prinudno povlačenje: najmanje **`50 km`**; ako je jedinica opkoljena, radi proboj (`breakout`) uz gubitak **`30%`**.

---

## 4. Pravila runde bitke (`battle-v6`)

- **Raspodjela aviona:** ako protivnik ima vazdušne ciljeve, dio napada aviona na vazduh = `airHealth / (airHealth + groundHealth)` (ostatak na kopno). PVO napada vazduh samo kad postoje vazdušni ciljevi.
- **Glatka kriva odbrane:** `probijanje = attack × (attack / (attack + 4 × defense))`.
- **Utvrđenje na sopstvenoj teritoriji:** **`1.15×`** (`+15%`).
- **Helikopteri od kopnene vatre:** koštaju **`2×` HELTH** iz kopnenog fonda.
- **Limit gubitaka po rundi:** **`35%`** ukupnog HELTH-a (ili najlakši cilj da teški ne budu neuništivi). Preostali poeni (`carryOut`) prenose se u sljedeću rundu.
- **Sreća (trouglasta raspodjela):** raspon **`0.85` do `1.15`** (`±15%`) posebno za vazduh i kopno obje strane.
- **Front (klasične bitke):** vazdušna podrška nosi težinu `0.25`; tempo `0.31 km²` po manevarskom poenu; maksimalni pomak `25%` po rundi.
- **Modal odobrenja (GM mod):** prije obračuna nudi pregled gubitaka po steku (`-10% / +10%`) i ručnu korekciju.

---

## 5. AI General

AI General izvršava **8 opcija** u fiksnom redoslijedu:
`retire` → `refill` → `recruit` → `reorganize` → `modernize` → `buy` → `reserveMoves` → `moveFight`.

- **8 tipova ciljeva:** `defend_state` (default, `20%` rezerva), `defend_border`, `attack_state`, `capture_cities`, `help_ally`, `strategic_reserve`, `liberate`, `prepare_attack`.
- **U ratu:** ne pojačava beznadežne bitke (odnos `< 0.5`), povlači se blizu praga sloma (`breakRatio + 0.1`), premješta avijaciju ka najugroženijim sektorima (`SECTOR_RADIUS = 50 km`, `THREAT_RADIUS = 100 km`).
- **U miru:** raspoređuje vojne okruge (`UNITS_PER_DISTRICT = 3`), posebno PVO po cijeloj državi; pojačava granicu prema neprijateljima (`< -60`); drži snagu u nemirnim republikama KF.
- **Trka u naoružanju i balans rodova:**
  - Cilja odnos **KoV : RV i PVO ≥ `3 : 1`**, uz minimum **`1.000`** kopnenih poena prije prvih aviona/PVO.
  - Pri višku novca cilja **`1.1×`** snage najjačeg susjeda (max `3` nove jedinice po potezu).
  - Preporučena mješavina (`FORCE_MIX`): pješadija `26%`, mehanizovana `16%`, avijacija `14%`, artiljerija `12%`, PVO `12%`, oklopna `10%`, helikopteri `10%`.

---

## Povezane stranice
- [[Vojska-hijerarhija-i-naoruzanje|Vojska, hijerarhija i naoružanje]]
- [[Diplomatija-i-mirovni-sporazumi|Diplomatija i mirovni sporazumi]]
- [[Nacionalnosti-migracije-i-egzil|Nacionalnosti, migracije i egzil]]
