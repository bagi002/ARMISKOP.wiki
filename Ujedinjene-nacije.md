# Ujedinjene nacije (UN)

Ujedinjene nacije (UN) u ARMISKOP-u predstavljaju supranacionalni entitet (`is_un_entity = 1`, numeracija rezolucija od **`1000`**) sa sopstvenim trezorom, vojskom (`UN Force`), taksama, MMF kreditima, sankcijama, embargom, ratnim mandatima i mirovnim misijama.

---

## 1. Članstvo, egzil i glasanje

- **Automatski prijem:** ako UN ima **`≤ 2`** aktivne članice, zahtjev za prijem odobrava se odmah bez glasanja.
- **Prestanak članstva:** dobrovoljni izlazak (`withdrawal`) ili izbacivanje (`expulsion` na osnovu usvojene `policy` rezolucije).
- **Vlade u egzilu i ustanici:** blokirani su za članstvo i glasanje dok ne postignu **mir** **i** ne steknu **priznatu teritoriju** (`officials[i] === holders[i]`). Gubitak teritorije automatski povlači izbacivanje iz UN.
- **Prag glasanja:** **`floor(brojČlanica / 2) + 1`** (prosta apsolutna većina aktivnih članica; glasovi `'yes'`, `'no'`, `'none'`). Predlagač automatski glasa `'yes'`.
- **Nema veta:** UN **nema veto mehanizam** (veto postoji samo unutar konfederacije).

---

## 2. Životni ciklus rezolucija

- **Vrste:** `new` (nova rezolucija), `amendment` (izmjena), `repeal` (ukidanje — bez odredbi; max `5` rezolucija koje mijenja/ukida).
- **Statusi:** `pending`, `adopted`, `rejected` (+ flag `is_revoked`).
- Rezolucija je aktivna (`isEnforced`) dok je usvojena, nije povučena i ima važeće pravilo, mjeru, mandat za aktivan rat ili mirovnu misiju.

---

## 3. Sedam trajnih pravila i sankcija

Vrste: **`restriction`** (odmah), **`limit`** (obaveza članice), **`sanction`** (aktivira se kad članica prekrši bilo koji `limit` te iste rezolucije).

| Tip (`type`) | Vrsta | Opis |
| --- | --- | --- |
| `market_embargo` | `restriction` / `sanction` | Zabrana kupovine na vojnom marketu |
| `category_embargo` | `restriction` / `sanction` | Zabrana kupovine konkretne kategorije naoružanja |
| `un_tax` | `restriction` / `sanction` | Procenat (`0–100%`) na bruto prihod poteza (sabiraju se redovne i sankcijske takse) |
| `budget_fine` | `sanction` | Jednokratna novčana kazna (naplaćuje se do raspoloživog budžeta) |
| `army_points_limit` | `limit` | Maksimalan broj vojnih poena |
| `territory_limit` | `limit` | Maksimalna teritorija |
| `category_quantity_limit` | `limit` | Maksimalna količina oružja po kategoriji |

---

## 4. Mjere, embargo, trezor i MMF krediti

- **5 tipova mjera** (max `8` po rezoluciji, `20` država):
  1. `war_entry` — obaveza ulaska u rat (strana `A` / `B`; zabranjeno u ustancima)
  2. `economic_aid` — rate pomoći iz UN trezora (`1–40` rata)
  3. `war_neutrality` — zabrana ulaska u rat (`un_war_entry_banned`)
  4. `arms_trade_embargo` — blokira prodaju oružja (3. strani ili državi) i vojnu pomoć u ratu za nezavisnost
  5. `financial_sanctions` — zabrana transfera budžeta
- **UN trezor i UN vojska (`UN Force`):** puni se taksama, kaznama, dobrovoljnim uplatama i otplatama MMF kredita. AI general UN vojske troši `15%` na kupovinu (uz rezervu za `20` poteza), `10%` regrutacija i `10%` modernizacija.
- **MMF krediti:** samo za aktivne članice UN; odobravaju se rezolucijom. Ako trezor nema dovoljno glavnice, kredit postaje `unfunded`.

---

## 5. Ratni mandati i mirovne misije

- **3 režima ratnog mandata:**
  1. **`defend_only`** (Samo odbrana — tampon zona; jedini dozvoljen u ustancima!)
  2. **`restore_territory`** (Samo povrat zvanične teritorije; traži tešku povredu protivnika)
  3. **`full_support`** (Puna podrška i napad; traži tešku povredu protivnika)
- **Zabrana:** UN **nikada** ne staje na stranu matične države u ratu za nezavisnost.
- **Mirovne misije:** trajanje **`1–60` poteza** (default **`12`**). Članice šalju bataljon (`unit`) u UN vojsku na zadati rok; po isteku ili ukidanju rezolucije kontingent se automatski vraća (ili dobija status `lost` ako je matična vojska nestala).

---

## 6. AI ponašanje u UN

- AI ministar spoljnih poslova glasa na osnovu pravila: kršenje pravila UN (`no`), sopstvena rezolucija (`yes`), ukidanje nelegalnog mandata (`yes`), udar na nas/saveznika (`no`), pomoć nama (`yes`), pomoć neprijatelju (`no`), globalna taksa `≤ 1%` (`yes`), odnos sa predlagačem (default prag `+20` za / `-20` protiv).
- Redoslijed predloga (max `1` pending po državi): `repeal` → `warMandate` → `sanctions` → `embargo` → `peacekeeping` → `neutralWarMandate` → `imfBundle` → `unTax` (`0.5–2%`).

---

## Povezane stranice
- [[Diplomatija-i-mirovni-sporazumi|Diplomatija i mirovni sporazumi]]
- [[Ekonomija-gradovi-i-pet-kasa|Ekonomija, gradovi i pet kasa]]
- [[Vojni-market-i-kompanije|Vojni market i kompanije]]
