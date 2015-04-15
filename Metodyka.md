# Metodyka

## Cel dokumentu

Niniejszy dokument opisuje schemat postępowania w projekcie, poczynając od zebrania danych aż do ich analizy.


## Schemat postępowania:

Poniższy schemat przedstawia zarys postępowania w projekcie, wstępnie określa jego fazy, które są dokładniej scharakteryzowane w dalszej części dokumentu.

![Schemat postępowania](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/schemat_integracji.png)

## 1. Pobranie danych

W wyniku przeprowadzonej analizy źródeł danych, której rezultaty zostały przedstawione w dokumencie [Analiza żródeł danych](Analiza-źródeł-danych), wytypowane zostały źródła danych, które zostaną wykorzystane w projekcie. Pierwszą fazą realizacji projektu jest uzyskanie dostępu do danych, oraz pobranie ich ze źródeł. Wybrane dane pochodzą z trzech krajów.
- Polska - dane Polskiego Obserwatorium Ruchu Drogowego
- Wielka Brytania - dane z witryny gov.pl
- Stany Zjednoczone - dane z systemu FARS - Fatality Analysis Reporting System

W przypadku niektórych źródeł dane są dostępne do pobrania bezpośrednio ze strony lub serwera ftp, bez ograniczeń dostępu, jednak w przypadku danych z POBR konieczne jest uzyskanie dodatkowej autoryzacji w celu skorzystania z pełnych danych, więc dla tego źródła danych konieczny jest właśnie ten dodatkowy krok.

## 2. Filtrowanie danych

Dane ze źródeł muszą następnie zostać odfiltrowane. Jest to umotywowane zarówno dużą ilością danych jak i procesem preintegracji danych. Dodatkowym ograniczeniem są podjęte przez nas decyzje projektowe zawężające celowo zakres danych

Filtrowanie danych będzie przebiegać na trzech płaszczyznach:
- stopień powagi wypadku: podjętą przez nas decyzją projektową chcemy się ograniczyć do wypadków śmiertelnych, będziemy więc gromadzić jedynie dane o takich wypadkach, odrzucając wypadki lekkie i poważne, ale bez skutków śmiertelnych
- czas (wybrane roczniki) w celach interacyjnych: chcemy ograniczyć się do roczników, z których dane są dostępnych we wszystkich źródłach w celu lepszych możliwości porównania
- czas (wybrane roczniki) w celach zapewnienia pełności danych: chcemy odrzucić dane z lat, dla których mamy ich zbyt mało - zakres atrybutów był zbyt wąski lub większość informacji jest niedostępna. Może być to szczególnie widoczne w danych starszych.

## 3. Uwspólnienie formatu i semantyki danych

W celu analizy danych zróżnych źródeł konieczne jest ustalenie wspólnego formatu danych. obejmuje on zarówno kwestie wspólnego formatu (np. wspólny format daty), ale również uwspólnienie semantyki - przykładem może byc opis warunków pogodowych: różne bazy przedstawiają te dane w różny sposób, różną gamą możliwych wartości atrybutu, konieczne jest ustalenie wspólnej listy wartości atrybutów, na którą następnie będzie można zmapować atrybuty z poszczególnych źródeł.

Ważnym zadaniem tego etapu jest selekcja atrybutów, które będą dla nas istotne w przeprowadzanych analizach, w szczególności selekcja atrybutów pozwalających wnioskować o przyczynach wypadków - kryteria analizy. Kryteria te możemy podzielić na następujące ogólne kategorie:
- data
- miejsce
- warunki pogodowe
- warunki środowiskowe
- dane o uczestnikach (np. młodzi / pijani kierowcy)
- dane o pojazdach (np. rocznik, systemy bezp.)

Dokładny opis szczegółowych kryteriów analizy można znaleźć w dokumencie [Kryteria analizy](Kryteria-analizy)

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

## 8. Referencje
1. POBR - <http://www.obserwatoriumbrd.pl/>  
2. FARS - <http://www.nhtsa.gov/FARS>  
<ftp://ftp.nhtsa.dot.gov/FARS/>  
3. Dane z Wielkiej Brytanii - <http://data.gov.uk/dataset/road-accidents-safety-data>