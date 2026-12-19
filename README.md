# Laboratorium UV-82

Narzędzie w przeglądarce do programowania kanałów radiotelefonu Baofeng UV-82, robienia kopii jego pamięci i porównywania plików `.img`.

**[Otwórz Laboratorium](https://michalstankiewicz4-cell.github.io/BaofengUV82/)**

![Laboratorium UV-82](laboratorium-uv82-social.jpg)

## Co potrafi

- **Kopie i porównanie:** odczyt konfiguracji przez USB, mapa 128 kanałów i porównanie dwóch obrazów bajt po bajcie.
- **Programowanie kanałów:** edycja nazw, częstotliwości, tonów CTCSS/DCS, mocy i skanowania oraz zapis zmienionych kanałów do radia.
- **Warsztat radiowy:** klikalny symulator panelu UV-82 i nagrywanie odsłuchu z wejścia audio.

Pliki `.img` i nagrania są przetwarzane lokalnie. Strona nie wysyła ich na serwer.

## Wymagania

- Odczyt i zapis przez USB: Chrome lub Edge na komputerze (Web Serial) oraz kabel USB–K1 widoczny jako port COM.
- Edycja i porównywanie plików `.img` oraz symulator nie wymagają radia.

## Programowanie radia

1. Podłącz wyłączone radio kablem, a potem je włącz.
2. W zakładce „Kopie i porównanie” wybierz „Odczytaj UV-82 przez USB” i pobierz kopię `.img`. Zachowaj ją.
3. W zakładce „Programowanie kanałów” zmień kanały i wybierz „Zapisz w projekcie”.
4. Sprawdź listę kanałów do zapisu i wybierz „Zapisz zmienione kanały”.
5. Wyłącz i włącz radio, a następnie odczytaj je ponownie. Komunikat „Brak różnic w kanałach” potwierdza zgodność.

Zapis jest dostępny tylko dla radia z rozpoznaną wersją firmware. Radio, które zwraca `???????`, można odczytać, ale nie można do niego zapisywać przez USB.

Nadawanie wymaga przestrzegania przepisów dotyczących używanego pasma.

## Uruchomienie lokalne

Cała aplikacja to jeden plik `index.html`, bez budowania i zależności:

```
python -m http.server 8000
```

Otwórz `http://localhost:8000`. Web Serial działa na `localhost` i przez HTTPS.

## Publikacja

Wypchnięcie zmian na `main` uruchamia `.github/workflows/static.yml`, który publikuje stronę na GitHub Pages.

## Dokumentacja

- [Historia wersji](CHANGELOG.md)
- [Poprawione błędy i ograniczenia](docs/BLEDY.md)
- [Format obrazu i protokół](docs/PROTOKOL.md)

Projekt nie jest związany z firmą Baofeng.
