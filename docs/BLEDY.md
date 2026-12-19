# Poprawione błędy i ograniczenia

## Poprawione w 1.7.0

| Błąd | Skutek | Poprawka |
| --- | --- | --- |
| Potwierdzenia zapisu były przesunięte o jedno. Potwierdzenie pozostałe po odczycie uchodziło za odpowiedź na pierwszy zapisany blok. | Odrzucenie ostatniego bloku było zgłaszane jako udany zapis. | Przed zapisem strona odbiera zaległe potwierdzenie. |
| Ponowny odczyt radia usuwał projekt. | Po przerwanym zapisie trzeba było wpisać zmiany od nowa. | Projekt przechodzi na nowy odczyt. Strona wskazuje kanały zmienione też w radiu. |
| Plik zaimportowany przed odczytem USB znikał po odczycie. | Nie dało się go zapisać do radia bez ponownego importu. | Import zostaje zachowany. |
| Projekt z danych demonstracyjnych blokował edytor. | Otwarty plik `.img` nie trafiał do edycji. | Otwarcie pliku zastępuje projekt demonstracyjny. |
| Zmiana kanału kasowała wartości wpisane w formularzu. | Zmiany ginęły bez ostrzeżenia. | Zmiany trafiają do projektu. Błędna wartość zatrzymuje na edytowanym kanale. |
| Wysyłanie danych nie miało limitu czasu. | Niewłaściwy port mógł zablokować stronę. | Po 3 sekundach pojawia się błąd, a port jest zamykany. |
| Błędy otwarcia portu były po angielsku. | Nie było jasne, że port zajmuje inny program. | Polski komunikat podaje przyczynę i rozwiązanie. |
| Data w nazwie kopii była w UTC. | Po północy plik dostawał wczorajszą datę. | Nazwa zawiera lokalną datę i godzinę. |
| Link w stopce wskazywał nieaktualny wiersz. | Otwierał niezwiązany fragment kodu. | Link prowadzi do całego pliku. |

## Jak to sprawdzono

Odczyt, zapis, odrzucenie bloku, zmianę radia i zawieszony port sprawdzono w Chrome na symulowanym radiu, które odtwarza protokół UV-82. **Zapisu w wersji 1.7.0 nie sprawdzono jeszcze na prawdziwym UV-82.** Przy pierwszym użyciu zachowaj kopię `.img` i zmień jeden kanał.

## Znane ograniczenia

- Zapis przez USB obejmuje tylko kanały i ich nazwy. Ustawienia radia i teksty startowe są tylko do odczytu.
- Radio, które zwraca `???????` zamiast wersji firmware, można odczytać, ale nie można do niego zapisywać.
- Odczyt i zapis przez USB wymagają przeglądarki z Web Serial.
- Symulator odtwarza wybrane pozycje menu i nie steruje radiem.
