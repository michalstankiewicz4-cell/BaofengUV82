# Historia wersji Laboratorium UV-82

## 1.7.1

- Uproszczono instrukcje i komunikaty dotyczące plików `.img`.
- Dodano łącze do kodu źródłowego.

## 1.7.0

- Poprawiono sprawdzanie potwierdzeń przy zapisie przez USB. Wcześniej odrzucenie ostatniego bloku mogło pozostać niezauważone.
- Projekt zostaje zachowany po ponownym odczycie radia, także po przerwanym zapisie. Komunikat wskazuje kanały zmienione również w radiu.
- Dodano przycisk „Odrzuć projekt” i ostrzeżenie przed zamknięciem strony podczas komunikacji z radiem, nagrywania lub z niepobranym projektem.
- Projekt z danych demonstracyjnych nie blokuje już otwarcia własnego pliku w edytorze.
- Dodano polskie komunikaty o zajętym porcie i limit czasu dla portu, który nie przyjmuje danych.
- Nazwa kopii zawiera lokalną datę i godzinę.
- Zmiany wpisane w formularzu nie giną przy zmianie kanału. Trafiają do projektu, a błędna wartość zatrzymuje na edytowanym kanale.
- Dodano README, opis protokołu i listę poprawionych błędów. Zaktualizowano akcje w workflow GitHub Pages.

## 1.6.1

- Dodano kopię konfiguracji dla zweryfikowanej odpowiedzi UV-82 z wartością `???????` w polu wersji firmware. Zapis przez USB wymaga rozpoznanej wersji firmware.

## 1.6.0

- Dodano dźwięk klawiatury symulatora sterowany ustawieniem 8 BEEP (ON/OFF) z menu radia.

## 1.5.0

- Dodano podgląd i zapis koloru LCD w menu 29 WT-LED, 30 RX-LED i 31 TX-LED symulatora.

## 1.4.0

- Odwzorowano układ klawiatury i podwójne PTT modelu UV-82, dodano dwuwierszowy ekran segmentowy oraz symulację MR, VFO, FM i ustawień menu.
- W Warsztacie radiowym umieszczono nagrywanie po lewej i symulator po prawej.
- Zaktualizowano miniaturę udostępniania i jej podpis „Edytor kanałów”.

## 1.3.0

- Dodano edytor kanałów z odczytem, edycją, eksportem i zapisem zmian w przeglądarce. Import istniejących obrazów `.img` jest opcjonalny.
- Dodano podpowiedzi przy polach i przyciskach oraz rozwijaną pomoc [?] w trzech zakładkach.

## 1.2.0

- Dodano trzy zakładki, odczyt i zapis kanałów przez Web Serial oraz eksport kopii `.img`.
- Dodano identyfikację firmware, symulator panelu i lokalne nagrywanie odsłuchu.

## 1.1.0

- Dodano widoczny numer wersji, mapę witryny i metadane dla wyszukiwarek.
- Dodano miniaturę udostępniania dla Open Graph i X oraz instrukcję uzyskania pliku `.img`.

## 1.0.0

- Pierwsze wydanie porównywarki obrazów `.img` z mapą 128 kanałów, danymi demonstracyjnymi i podglądem bajtów.
