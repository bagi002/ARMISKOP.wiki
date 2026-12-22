# Vlada, kabinet i mandati

Svaka regularna država ima **vladu** sastavljenu od **Premijera** i **7 resornih ministarstava**. Na funkcije se imenuju inženjeri, koji donose perkove i mogu automatizovati upravljanje kroz **Mandate v2**.

---

## 1. Funkcije i svih 19 perkova

| Ministarstvo | Perk (`key`) | Naziv | Maksimalni efekat na punoj snazi |
| --- | --- | --- | --- |
| **Odbrana** (`defense`) | `logistician` | Logističar | Održavanje vojske **`-15%`** |
| **Odbrana** | `procurement_negotiator` | Pregovarač nabavke | Cijena nabavke **`-6%`** |
| **Odbrana** | `mobilizer` | Mobilizator | Mobilizacija **`-1` potez** (min `1`) |
| **Prosvjeta** (`education`) | `academic` | Akademik | Početni nivo diplomaca **`+15%`** |
| **Prosvjeta** | `rector` | Rektor | Održavanje univerziteta **`-20%`** |
| **Prosvjeta** | `talent_keeper` | Čuvar kadrova | Emigracija inženjera **`-30%`** |
| **Industrija** (`industry`) | `industrialist` | Industrijalac | Profit fabrika **`+8%`** |
| **Industrija** | `technologist` | Tehnolog | Cijena XP fabrike **`-10%`** |
| **Industrija** | `plant_keeper` | Čuvar pogona | Pad XP fabrike **`-15%`** |
| **Infrastruktura** (`infrastructure`) | `builder` | Graditelj | Cijena infrastrukture **`-12%`** |
| **Infrastruktura** | `urbanist` | Urbanista | Privlačnost gradova **`+10%`** |
| **Spoljni poslovi** (`foreign`) | `diplomat` | Diplomata | UN taksa **`-10%`** |
| **Spoljni poslovi** | `trade_envoy` | Trgovinski izaslanik | Prihod od prodaje oružja **`+8%`** |
| **Spoljni poslovi** | `peacemaker` | Mirotvorac | Mirovna plaćanja **`-10%`** |
| **Finansije** (`finance`) | `tax_collector` | Poreznik | Porez gradova **`+5%`** |
| **Finansije** | `credit_analyst` | Kreditni analitičar | Kamate na kredite **`-15%`** |
| **Unutrašnji poslovi** (`interior`) | `integrator` | Integrator | Asimilacija **`+1%`/potez** |
| **Unutrašnji poslovi** | `law_and_order` | Red i mir | Prag ustanka **`+12%`**, egzodus **`-50%`** |
| **Unutrašnji poslovi** | `demographer` | Demograf | Iseljavanje stanovništva **`-20%`** |

### Pravila napredovanja, uhodavanja i penzije
- **Nivo perka:** `1` do **`10`** (`PERK_XP_STEP = 20`, prag `20 × L × (L - 1) / 2`).
- **XP po potezu:** odgovarajuće ministarstvo **`+10`**, premijer **`+8`**, drugo ministarstvo **`+4`**, fabrika **`+1`**, diplomata = kao `foreign`.
- **Snaga perka (`0–100%`):** `1 - e^(-nivo / 4)` (L1 ≈ `22%`, L3 ≈ `53%`, L5 ≈ `71%`, L10 ≈ `92%`).
- **Uhodavanje:** prvog poteza po imenovanju funkcija radi na **`50%`**.
- **Premijer:** koordinacija pojačava sve ministre sa `1 + 0.25 × snaga × uhodavanje` (do **`+25%`**); lični perk premijera radi na **`50%`**.
- **Pogrešan resor:** ako ministar nema perk svog ministarstva, dobija **prvi (osnovni) perk** tog resora na **`1/3`** snage.
- **Penzija:** kao i ostali inženjeri — **`40` poteza** od diplomiranja (upozorenje na `≤ 3` preostala poteza; pri penziji stiže depeša `minister_retired`).

---

## 2. Mandati v2 (automatizacija i smjernice)

Svaki resor ima uključive opcije mandata sa parametrima, a igrač može odlučiti i da li **`Premijer smije mijenjati smjernice`**. Istorija čuva zadnjih **`50`** izmjena (akteri: `gm`, `player`, `premier`, `defense`, `interior`).

### Strateški profili premijera (težine kasa; `foreign` je uvijek `1`)
| Profil | Vojska | Obrazovanje | Industrija | Infrastruktura |
| --- | --- | --- | --- | --- |
| **Uravnotežen** (`balanced`) | `1.0` | `1.0` | `1.0` | `1.0` |
| **Militaristički** (`militaristic`) | `2.0` | `0.6` | `0.9` | `0.6` |
| **Ekonomski** (`economic`) | `0.7` | `0.8` | `1.8` | `1.0` |
| **Razvojni** (`developmental`) | `0.6` | `1.6` | `1.0` | `1.5` |

### Pregled opcija po resorima
- **Premijer (`premier.*`):** `appoint` (popunjavanje i zamjena kad je kandidat bolji bar `25%`), `strategy` (prelazi u `militaristic` u ratu, nazad poslije `8` mirnih poteza), `tuneMinisters`, `budget` (ciklus `4` poteza + automatski rebalans na ključne događaje), `war` (traži potvrdu igrača osim kad je `autoDeclare = true`), `peace` (predaje se/nudi primirje pri porazu od `4` poteza ili `20%` izgubljene teritorije).
- **Odbrana (`defense.*`):** `createArmy` (do `4` vojske), `armyBalance`, `generals`, `airBases` (u ratu, max `1`/potez), `armyBudgets` (ciklus `4` poteza, čuva `5%` neraspoređeno, težina rata `3`, napada `2`).
- **Finansije (`finance.*`):** `forecast` (gledanje `6` poteza unazad), `transfers` (max `25%` donora), `repay`, `borrow` (MMF `5%`, `12` rata), `lend` (kamata `8%`, `12` rata).
- **Unutrašnji poslovi (`interior.*`):** `successor` (izbor nasljednika premijera), `occupied` (prioritet gradova), `uprising` (sponzorisanje ustanaka).
- **Spoljni poslovi (`foreign.*`):** `treaties` (nenapadanje od `20`, trgovina `30`, prolaz `50`, savez `75`, raskid saveza `< 0`), `un` (ulazak, taksa do `1%`, glasanje, mandati, mirovne misije), `peaceTerms`, `consent`, `grants`, `confederation` (pristup `60`, doprinos `10%`, izlaz `< -20`).
- **Industrija / Infrastruktura / Obrazovanje (direktive):** biraš stil (`balanced`, `keeper`, `employer`/`profiteer`/`builder`/`developer`), procenat kase, rezervu, preskakanje okupiranih gradova, prioritetne/isključene gradove i maksimalno ulaganje po objektu. `education.focus` dinamički prilagođava usmjerenja univerziteta (pri nezaposlenosti `≤ 0,5%` gura racionalizaciju na maksimum).

---

## 3. Odluke na čekanju i AI autonomija

- **Odluke na čekanju (Depeše):** važe **`1` potez** (`expires = visibleTurn + 1`). Obuhvataju objave i ulaske u rat, mirovne ponude, osnivanje jedinica/ustanak egzila, kredite, prijem/glasanje u KF, zahtjeve za prava republika i informativne depeše.
- **AI autonomija:** u `single_player` i `multiplayer` državama bez igrača upravlja pun AI kabinet (`repairAiGovernance` automatski obnavlja napuštene AI vlade za KF, države sa vojskom, egzile ili budžetom `> 10.000 EUR`). U `GM` modovima AI radi samo kroz mandate koje podesi GM.

---

## Povezane stranice
- [[Modovi-igre-i-ciklus-poteza|Modovi igre i ciklus poteza]]
- [[Univerziteti-i-inzenjeri|Univerziteti i inženjeri]]
- [[Kretanje-magla-rata-i-bitke|Kretanje, magla rata i bitke]]
- [[Diplomatija-i-mirovni-sporazumi|Diplomatija i mirovni sporazumi]]
