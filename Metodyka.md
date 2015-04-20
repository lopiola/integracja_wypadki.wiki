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

Dane ze źródeł muszą następnie zostać odfiltrowane. Jest to umotywowane zarówno dużą ilością danych jak i procesem preintegracji danych. Dodatkowym ograniczeniem są podjęte przez nas decyzje projektowe zawężające celowo zakres danych.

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

Dokładny opis szczegółowych kryteriów analizy można znaleźć w dokumencie [Kryteria analizy](Kryteria-analizy).

## 4. Integracja
Integracja danych polegać będzie na sprowadzeniu danych do określonego wcześniej wspólnego formatu. W tym celu konieczne będzie sparsowanie danych przy pomocy skryptów w pythonie a następnie przetłumaczenie i zmianę formatu na wspólny. 

W miarę potrzeby i możliwości będziemy również na tym etapie uzupełniać dane z dodatkowych źródeł - np. w razie braku danych o pogodzie dla dużej ilości wypadków, można z innych źródeł pobrać informacje o pogodzie w danym miejscu i czasie.

Tak przetłumaczone i uzupełnione dane zostaną zapisane do relacyjnej bazy danych PostgreSQL, zgodnie z opracowanym schematem bazy danych, który jest dokładnie opisany w dokumencie [Projekt bazy danych](Projekt-bazy-danych).

## 5. Analiza danych

Kolejnym, kluczowym krokiem procesu jest analiza danych. Dane zgromadzone w bazie będziemy analizować na kilka sposobów. 

Pierwszym z nich jest analiza statystyczna. Przy pomocy narzędzi do wizualizacji oraz narzędzi analizy statystycznej języka R czy platformy Weka będziemy analizować statystyczne własności danych takie jak korelacje czy procentowe udziały atrybutów. Głównymi atrybutami branymi pod uwagę w tej analizie będą atrybuty wskazane w dokumencie [Kryteria analizy](Kryteria-analizy). W ramach analizy wizualnej będziemy rozważać wykresy generowane z danych a także nanosić dane na mapy w celu dokonania przestrzennej analizy danych. 

Z bardziej zaawansowanych metod, chcemy spróbować poddać dane klasteryzacji w celu wskazania podobnych wypadków i podjęcia próby wskazania dla nich wspólnych cech. Dodatkową formą analizy danych będzie wyszukiwanie wzorców częstych - pozwoli ono wskazać często współwystępujące okoliczności wypadków i wysnuć wnioski co do ich wpływu na występowanie wypadków.

## 6. Opcjonalne kierunki analizy

Jeżeli po wykonaniu wymienionych już analiz zostanie nam nieco czasu, możemy podjąć się zrealizowania w projekcie opcjonalnych kierunków analizy. Będą one polegać na stworzeniu zbiorczych statystyk z danych przechowywanych w bazie i porównanie ich ze zbiorczymi danymi z regionów, dla których nie mamy dostępu do szczegółowych danych z wypadków. Chodzi tu szczególnie o dane z Polski, dla których nie mamy pewności, że uda nam się otrzymać do nich dostęp.

## 7. Używane technologie
W projekcie będą wykorzystywane następujące narzędzia i technologie:
- python - <https://www.python.org/>
    - skrypty filtrujące / parsujące / konwertujące
    - parser sas7bdat - <http://github.com/openfisca/sas7bdat>
- PostgreSQL -  <http://www.postgresql.org/>
    - relacyjna baza danych do persystencji 
- Narzędzia do analizy danych:
    - MS Excel
    - R - <http://www.r-project.org/>
    - Weka - <http://www.cs.waikato.ac.nz/ml/weka/>
- Narzędzia do wizualizacji danych
    - Polymaps - <http://polymaps.org/>
    - Google Charts - <https://developers.google.com/chart/>
    - OpenLayers - <http://openlayers.org>

## 8. Referencje
1. POBR - <http://www.obserwatoriumbrd.pl/>  
2. FARS - <http://www.nhtsa.gov/FARS>, <ftp://ftp.nhtsa.dot.gov/FARS/>  
3. Dane z Wielkiej Brytanii - <http://data.gov.uk/dataset/road-accidents-safety-data>