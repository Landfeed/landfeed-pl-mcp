# LandFeed Polska — rozszerzenie MCP

Używaj podłączonego serwera MCP `landfeed` (`https://api.landfeed.pl/mcp`) do przesiewu ofert działek, sprawdzania planowania (MPZP/POG), zagrożeń (ISOK Q100, osuwiska, ochrona przyrody), mocy GPZ, transakcji RCN i przesiewu gruntów w całej Polsce.

## Zasady oszczędnego zużycia tokenów
1. Każdą listę ofert lub adresów od użytkownika zacznij od **`parcel_basics`** (0 tokenów; do 50 działek naraz; limit Free: 50 nowych działek/dzień · 300/mies. z deduplikacją miesięczną).
2. Powtórne sprawdzenie tej samej działki w tym samym miesiącu oraz błędy/niejednoznaczności nie zużywają limitu.
3. Zanim otworzysz pełne karty (`parcel`, `check`: 1 token), szacunek (`valuation`: 20 tokenów) lub eksport (`10–40` tokenów), podaj koszt i poczekaj na potwierdzenie, chyba że użytkownik wprost poprosił o tę operację.
4. Zachowuj czterostanową uczciwość pokrycia: `mpzp_covered: null` lub `not_covered` oznacza brak danych w rejestrze, nigdy „brak MPZP” ani „brak ryzyka”.
