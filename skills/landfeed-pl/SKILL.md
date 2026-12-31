---
name: landfeed-pl
description: >-
  Use when researching Polish land parcels (działki), triaging incoming parcel offers, checking
  spatial planning (MPZP, Plan Ogólny, OUZ, WZ), environmental/flood risks, power grid/GPZ hosting
  capacity (OZE, PV, BESS, wind), land prices (RCN notarial deeds), or screening candidate plots
  across Poland via the LandFeed Poland Remote MCP server (https://api.landfeed.pl/mcp).
---

# LandFeed Polska — Dane o działkach i gruntach (MCP)

LandFeed obejmuje **38,85 mln działek w całej Polsce** (16 województw, 380 powiatów), **96 warstw z rejestrów publicznych**, **87 filtrów przesiewowych**, **9 profili inwestycyjnych** oraz **5,11 mln transakcji RCN**.

## Stały plan Free (`0 zł/mies.`, bez karty)
- **Ogólnopolski Basic (`parcel_basics`):** **50 nowych działek/dzień · 300/mies.** za **0 tokenów** (do 50 działek w jednym wywołaniu; deduplikacja miesięczna UTC po kanonicznym ID; powierzchnia, wymiary, spadek, pasmo odległości do drogi, budynki, wskaźnik MPZP `true | null`, powódź Q100, ochrona przyrody, osuwiska).
- **25 tokenów/mies.** po weryfikacji e-maila lub Google (bez przechodzenia na kolejny miesiąc) na pełne karty działek, przesiew lub szacunek.
- **1 bezpłatna Karta działki PDF ze znakiem wodnym** (`0 tokenów`, raz na konto, cała Polska, bez wierszy RCN).
- **Stała strefa testowa Piaseczno (`1418`):** `60 wywołań/dobę · 6/min` (`0 tokenów`) do testów integracji.

## Kolejność pracy (Free-First)
1. **Listy ofert zacznij od `parcel_basics` (0 tokenów):** wywołaj dla całej listy (do 50 pozycji naraz), odrzuć działki z zalewem Q100, osuwiskiem lub bez dostępu do drogi.
2. **Metadane i saldo (0 tokenów):** `account_status` oraz `layer_catalogue(kind="layers" | "filters" | "presets" | "sources" | "prices")`.
3. **Policz przed pobraniem listy (`screen_parcels`):** najpierw `count_only=true` (`1 token`, lub `3` z `include_facets=true`), dopiero potem wiersze `detail="core"` (`1 token / 5 wierszy`, min. 2).
4. **Otwieraj tylko faworytów (`parcel` / `check`, `1 token`):** ponowne otwarcie tej samej działki w ciągu 24 h jest bezpłatne.
5. **Potwierdź koszt płatnych operacji:** przed niezleconym `valuation` (`20 tokenów`) lub eksportem (`10–40 tokenów`) podaj łączny koszt.

## Zasady rzetelności danych
- **Brak danych != brak ryzyka / brak planu:** `mpzp_covered: null` albo `not_covered` zawsze komunikuj jako brak danych w rejestrze.
- **Prywatność:** LandFeed nie udostępnia danych właścicieli, PESEL ani numerów KW.
