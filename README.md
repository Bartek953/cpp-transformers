# Podział pracy – Transformatory ciągów
 
## Osoba A – transformatory i budowanie (Szymon)
 
- Moduł z klasą bazową transformatora (zapas energii, maksymalny zapas, ładowanie, sprawdzanie i pobieranie kosztu, symbol rodzaju).
- Moduł z czterema rodzajami transformatorów:
  - zamieniający (S),
  - odwracający (R),
  - zerujący (Z),
  - rotujący (T).
- `Makefile`: cel domyślny `seq_transformers`, prekompilacja nagłówków i modułów, zależności między plikami, kompilacja przyrostowa, `.PHONY`, `clean`, `test`.
- Testy jednostkowe transformatorów.
 
## Osoba B – ciągi, polecenia i program główny (Bartek)
 
- Moduł ciągu (tworzenie `1..N`, przechowywanie przypisanych transformatorów, dodawanie, usuwanie ostatniego, ładowanie wszystkich, wykonywanie cykli, wypisywanie ciągu i transformatorów).
- Moduł zarządzający zbiorem ciągów (`CREATE`, `DELETE`, wyszukiwanie po numerze).
- Moduł parsera poleceń: czytanie linii, sprawdzanie poprawności formatu i parametrów, numeracja linii, komunikaty `ERROR <L>`.
- Plik `.cpp` z funkcją `main`.
- Testy całego programu (pliki wejściowe i oczekiwane wyjścia).
 
## Wspólnie
 
- Na początku: uzgodnienie interfejsu klasy bazowej transformatora (A go udostępnia, B z niego korzysta).
- Na końcu: integracja, wspólne uruchomienie testów na maszynie *students*, przegląd kodu drugiej osoby.
 
