# LandFeed Polska — Zdalny serwer MCP i Agent Skill

> **Unified European Flagship (PL + DE + future EU):** Looking for multi-country MCP + Agent Skills in one install? See [`Landfeed/landfeed-mcp`](https://github.com/Landfeed/landfeed-mcp).

<p align="left">
  <img src="assets/icon.png" alt="LandFeed Polska" width="56" height="56" />
</p>

**Sprawdzaj działki w całej Polsce prosto w ChatGPT, Claude, Claude Code, Cursor, Codex i Gemini CLI.**

Oficjalny zdalny serwer MCP (Streamable HTTP + OAuth 2.1 PKCE) obejmujący **38,85 mln działek**, **96 warstw z rejestrów publicznych**, **5,11 mln transakcji RCN**, MPZP/POG, zagrożenia powodziowe i moce GPZ — ze **stałym planem Free (0 zł/mies., bez karty)**.

[![Dodaj do Claude](https://img.shields.io/badge/Claude-Dodaj%20LandFeed%20Polska-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=LandFeed%20Poland&connectorUrl=https%3A%2F%2Fapi.landfeed.pl%2Fmcp)
[![Dodaj do Cursor](https://img.shields.io/badge/Cursor-Dodaj%20LandFeed%20Polska-10B981?style=for-the-badge)](https://cursor.com/en-US/install-mcp?name=landfeed&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcGkubGFuZGZlZWQucGwvbWNwIn0=)

- **Adres serwera MCP:** `https://api.landfeed.pl/mcp`
- **Official MCP Registry:** `pl.landfeed/landfeed`
- **Server Card:** `https://api.landfeed.pl/.well-known/mcp/server-card.json`
- **Stały plan Free (`0 zł/mies.`):** **50 nowych działek/dzień · 300/mies.** w trybie Basic (`parcel_basics`, 0 tokenów, do 50 działek naraz) + **25 tokenów/mies.** + **1 bezpłatna Karta PDF ze znakiem wodnym** + strefa testowa Piaseczno (`1418`).
- **Dokumentacja:** [docs.landfeed.pl/guides/pl/mcp-setup/](https://docs.landfeed.pl/guides/pl/mcp-setup) · [Cennik](https://landfeed.pl/cennik/)

---

## Połącz w 30 sekund

### ChatGPT i Claude (OAuth 2.1 — bez ręcznego kopiowania klucza API)
1. Otwórz ustawienia **Łączników / Custom MCP Server** w ChatGPT lub Claude (albo kliknij **Dodaj do Claude** powyżej).
2. Wklej adres **`https://api.landfeed.pl/mcp`** i wybierz logowanie **OAuth**.
3. Zaloguj się przez Google lub link e-mail (albo załóż bezpłatne konto Free jednym kliknięciem — bez karty).

### Claude Code
```bash
claude mcp add --transport http landfeed https://api.landfeed.pl/mcp
```
Lub zainstaluj serwer MCP razem z Agent Skill:
```bash
claude plugin marketplace add Landfeed/landfeed-pl-mcp
claude plugin install landfeed-pl@landfeed-pl
```

### Agent Skills CLI (`npx skills`)
```bash
npx skills add Landfeed/landfeed-pl-mcp
```

### Cursor / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "landfeed": { "type": "http", "url": "https://api.landfeed.pl/mcp" }
  }
}
```

---

## Gotowy prompt do porannego przesiewu ofert (`0 tokenów`)

Wklej do ChatGPT lub Claude razem z ofertami działek z maila:

```text
Przesiej poniższe oferty działek narzędziem parcel_basics z LandFeed (0 tokenów, do 50 działek naraz):
[wklej listę adresów, numerów działek TERYT lub współrzędnych]

1. Wywołaj parcel_basics dla całej listy naraz i wypisz tabelę: działka, powierzchnia, wymiary/szerokość, spadek, pasmo odległości do drogi, budynki, wskaźnik MPZP, zalew Q100, obszary chronione, osuwiska.
2. Odrzuć działki z zalewem Q100, osuwiskiem lub bez dostępu do drogi i wskaż 2 najlepsze kandydatki.
3. Zanim otworzysz pełne karty działek (parcel: 1 token/działka) lub szacunek ceny (valuation: 20 tokenów), podaj łączny koszt i poczekaj na moje potwierdzenie.
```

---

## English Summary

**LandFeed Poland** (`https://api.landfeed.pl/mcp`, Registry ID `pl.landfeed/landfeed`) is an official Streamable HTTP + OAuth 2.1 PKCE remote MCP server covering **38.85M Polish parcels**, 96 public registry layers, 5.11M RCN notarial deeds, zoning (MPZP/POG), flood/environmental risks, and GPZ grid capacity (17 tools). Permanent Free tier includes 50/day & 300/month nationwide `parcel_basics` (0 tokens), 25 verified tokens/month, and 1 complimentary watermarked PDF.

## Linki
- Strona: [landfeed.pl](https://landfeed.pl) · Cennik: [landfeed.pl/cennik/](https://landfeed.pl/cennik/) · Konsola: [app.landfeed.pl](https://app.landfeed.pl) · Dokumentacja: [docs.landfeed.pl](https://docs.landfeed.pl)

## Licencja
MIT — zobacz [`LICENSE`](./LICENSE).
