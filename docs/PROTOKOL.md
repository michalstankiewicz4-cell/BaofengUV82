# Format obrazu i protokół UV-82

Opis obejmuje części używane przez Laboratorium.

## Obraz `.img`

Obraz zaczyna się od 8 bajtów identyfikatora radia, dlatego adres w pliku jest o 8 większy niż adres w głównej pamięci radia.

| Adres w pliku | Zawartość |
| --- | --- |
| `0x0000` | Identyfikator radia, 8 bajtów |
| `0x0008` | 128 rekordów kanałów po 16 bajtów |
| `0x1008` | 128 nazw co 16 bajtów, po 7 znaków |
| `0x1808` | Blok dodatkowy, w radiu od `0x1EC0` |
| `0x1828` | Tekst startowy, 2 × 7 znaków |
| `0x1838` | Wersja firmware, 14 bajtów |
| `0x1948` | Koniec danych. Dalej mogą być metadane z nazwą modelu. |

### Rekord kanału

| Bajty | Znaczenie |
| --- | --- |
| 0–3 | RX w BCD, od najmłodszej pary cyfr, w jednostkach 10 Hz. `0xFF` w pierwszym bajcie oznacza pusty kanał. |
| 4–7 | TX w tym samym formacie. Same `0xFF` lub same `0x00` wyłączają nadawanie. |
| 8–9 | Ton RX, little-endian |
| 10–11 | Ton TX, little-endian |
| 14 | Bity 0–1: moc (0 wysoka, 1 niska) |
| 15 | `0x40` szeroki FM, `0x08` blokada zajętego kanału, `0x04` skanowanie |

Wartość tonu: `0` oznacza brak, `1–105` DCS normalny, `106–210` DCS odwrócony, a od `600` częstotliwość CTCSS pomnożoną przez 10.

## Połączenie

Port działa z prędkością 9600 bodów.

1. Komputer wysyła bajt po bajcie `50 BB FF 20 13 01 05`. Radio odpowiada `06`.
2. Komputer wysyła `02`. Radio zwraca identyfikator o długości 8 lub 12 bajtów, zakończony `DD`.
3. Komputer wysyła `06`. Radio odpowiada `06`.

**Odczyt:** `53 adres(2) długość`. Radio zwraca `58 adres(2) długość dane`. Komputer wysyła `06`, a radio odpowiada `06`.

**Zapis:** `58 adres(2) długość dane`. Radio odpowiada `06`.

Potwierdzenie `06` po ostatnim odczycie trzeba odebrać przed pierwszym zapisem. W przeciwnym razie wszystkie potwierdzenia zapisu przesuną się o jedno.

Blok `0x1E80` jest czytany jako pierwszy, bo część radiotelefonów zwraca błędne dane, gdy odczyt zaczyna się od bloku dodatkowego. Część gubi też bajt `0x1FCF` przy odczycie po 64 bajty. Wtedy ostatni fragment jest czytany po 16 bajtów.
