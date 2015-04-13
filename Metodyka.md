# Metodyka

Niniejszy dokument opisuje schemat postępowania w projekcie, poczynając od zebrania danych aż do ich analizy.


**Schemat postępowania:**

![Schemat postępowania](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/schemat_integracji.png)

## 1. Pobranie danych
- Uzyskanie dostępu i pobranie danych z ustalonych źródeł (POBR, STATS19, FARS)

## 2. Filtrowanie danych
- Zawężenie dziedziny do danych na temat wypadków śmiertelnych
- Wybór zestawów danych z roczników, które są dostępne we wszystkich zbiorach
- Odrzucenie danych ze starych roczników jeśli ich zakres atrybutów jest zbyt wąski

## 3. Uwspólnienie formatu i semantyki danych
Wybór atrybutów pozwalających wnioskować o przyczynach wypadków:
- data
- miejsce
- warunki pogodowe
- warunki środowiskowe
- dane o uczestnikach (np. młodzi / pijani kierowcy)
- dane o pojazdach (np. rocznik, systemy bezp.)

## 4. Integracja
- (W miarę potrzeby i możliwości) uzupełnienie danych ze źródeł zewnętrznych
- Zapis do bazy danych

## 5. Analiza danych
- Analiza statystyczna
    - korelacje
    - procentowy udział atrybutów
- Wizualizacja danych
    - naniesienie na mapę
- Klasteryzacja
- Wyszukiwanie wzorców częstych

## 6. Opcjonalne kierunki analizy
- Wygenerowanie zbiorczych statystyk na podstawie zgromadznych danych
- Porównanie ze statystykami dla obszarów, dla których niedostępne są szczegółowe dane

## 7. Używane technologie
- python
    - skrypty filtrujące / parsujące / konwertujące
    - parser sas7bdat - github.com/openfisca/sas7bdat
- PostgreSQL
    - relacyjna baza danych do persystencji
- Narzędzia do analizy danych:
    - MS Excel
    - R



