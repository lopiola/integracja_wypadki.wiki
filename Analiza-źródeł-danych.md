### Cel dokumentu

Niniejszy dokument ma na celu podsumowanie informacji na temat źródeł danych, które będziemy mogli wykorzystać w projekcie. Charakterystyka dokumentów obejmuje zakres danych, możliwe problemy z ich otrzymaniem i wykorzystaniem a także zawartość danych - informacje o wypadkach, jakie można znaleźć w opisywanych danych. Dokument zawiera również wstępną definicję kryteriów, w ramach których będziemy analizować przyczyny wypadków drogowych, z uwzględnieniem informacji o źródłach.

### Przegląd źródeł danych

Głównymi obszarami zainteresowania przy szukaniu źródeł danych były: Polska, Europa Zachodnia, USA, Kanada

1. Polska
    * Polskie Obserwatorium Bezpieczeństwa Ruchu Drogowego (POBR)
        * http://www.obserwatoriumbrd.pl/pl/
        * System składa się z dwóch części: hurtowni danych i portalu informacyjnego z interaktywną mapą do przeglądania danych z hurtowni.
        * Dostęp jest ograniczony - bez rejestracji możliwy jedynie dostęp do wersji demo interaktywnej mapy oraz części zbiorczych statystyk. 
        * Studenci, dziennikarze, przedstawiciele społeczności lokalnych mogą uzyskać czasowy dostęp do pełnej bazy danych, po uprzednim pisemnym potwierdzeniu, że dane potrzebne będą do przygotowywanych opracowań.
        * Z informacji na stronie wynika, że dane powinny być rzetelne i pełne.
        * Kroki konieczne do otrzymania pełnego dostępu można znaleźć [tutaj].(http://www.obserwatoriumbrd.pl/pl/rejestracja/zasady_udostepniania)
        * Wnioskując po wersji demo mapy interaktywnej, w hurtowni danych dostępne powinny być przynajmniej następujące informacje na temat wypadków:
            * miejsce
            * czas
            * droga (numer, rodzaj)
            * obszar zabudowany/niezabudowany
            * informacje o uczestnikach i ofiarach wypadku
                * wiek
                * płeć
                * pojazd
                * obrażenia
                * “ciężkość” wypadku (śmiertelny, cięzki, lekki)
            * obecność alkoholu u sprawcy
            * nadmierna prędkość
2. Europa Zachodnia
    * CARE
        * http://ec.europa.eu/idabc/en/document/2281/5926.html , http://ec.europa.eu/transport/road_safety/specialist/statistics/index_en.htm
        * Zawiera dane dostarczane przez odpowiednie instytucje ze wszystkich krajów Unii Europejskiej w postaci przetworzonej do wspólnego formatu 
        * Dostęp bezpośrednio do bazy niestety nie jest możliwy, dla wiadomości publicznej dostępne są tylko wybrane zbiorcze statystyki
    * Wielka Brytania 
        * http://data.gov.uk/dataset/road-accidents-safety-data
        * Dane z wypadków na drogach publicznych, zgłoszonych na policję i odnotowanych przy wykorzystaniu  formularza STATS19.
        * Dane dostępne dla lat 1979 - 2013
        * Dane obejmują m.in.:
            * okoliczności wypadku
            * typy pojazdów (marka i model)
            * dane o ofiarach
            * informacje o poziomie alkoholu w wydychanym powietrzu           
    * Belgia-Flandria
        * http://fimi.ua.ac.be/data/
        * Dane zebrane przez National Institute of Statistics (NIS)
        * Obejmują lata 1991 - 2013 i tylko jeden region. Wydaje się, że jest to zbyt mocne ograniczenie.

3. USA i Kanada
    * NHTSA: National Automotive Sampling System (NASS) - Crashworthiness Data System (CDS)
        * http://www.nhtsa.gov/NASS
        * ftp://ftp.nhtsa.dot.gov/NASS/
        * Losowe próbki danych na temat wypadków o różnych skutkach (od małych po śmiertelne). Około 5'000 przekrojowo wybranych wypadków rocznie jest dokładnie badanych i dane są publikowane. Dane są zanonimizowane.
        * Dostępne atrybuty (m. in.):
            * powaga wypadku (obrażenia, ilość rannych)
            * pijani kierowcy
            * data
            * udział narkotyków
            * rodzaj wypadku
            * dane nt. pojazdów, wyposażenie
            * brak danych o pogodzie, miejscu zdarzenia
    * NHTSA: Fatality Analysis Reporting System (FARS)
        * http://www.nhtsa.gov/FARS
        * ftp://ftp.nhtsa.dot.gov/FARS/
        * Wypadki, w wyniku których odnotowano przynajmniej jedną ofiarę śmiertelną (max. w ciągu 30 dni po wypadku). 
        * Od roku 1975 zebrano dane z wypadków w trzech typach dokumentów: Accident, Vehicle, Person.
        * Od roku 2010 dodano wiele nowych dokuemntów: Peperwork, Cevent, Vevent, Vsoe, Distract, Factor, Drimpair, Nmimpair, Maneuver, Nmprior, Nmcrash, Safetyeq, Violatn, Vision, Damage, Vindecode (2013).
        * Dostępne atrybuty (m. in.):
            * szczegółowe dane o biorących udział w wypadku
            * szczegółowe dane o pojazdach
            * miejsce
            * data
            * rodzaj wypadku
            * sposób dojścia do wypadku
            * szczegóły drogi (rodzaj, odl. od skrzyżowania etc)
            * oświetlenie
            * pogoda
            * pijani kierowcy
    * Kanada - nie znaleziono publicznie dostępnych zestawów danych

### Dane z Wielkiej Brytanii

**Ogólne informacje**

Zbiór danych z Wielkiej Brytanii to dane policyjne z wypadków na drogach publicznych, zgłoszonych i odnotowanych przez [formularz STATS19](https://www.gov.uk/government/uploads/system/uploads/attachment_data/file/230590/stats19.pdf), który jest wypełniany przez funkcjonariuszy przy zgłoszeniu zdarzenia. Dane są dostępne pod adresem http://data.gov.uk/dataset/road-accidents-safety-data. Geograficznie dane obejmują Anglię, Walię i Szkocję zaś czasowo obejmują okres 1979 - 2013r. 

**Format danych**

Dane są dostępne w dwóch paczkach, osobno dane dla lat 1979 - 2004 i 2005 - 2013, w postaci plików csv. Każda paczka danych zawiera trzy pliki csv zawierające komplet danych opisujących wypadek:
- _Accident_ - dane ogólne na temat okoliczności wypadku
- _Casualty_ - dane na temat ofiar wypadku i ich obrażeń, połączone logicznie z plikiem accident poprzez atrybut ACC_Index, który jednoznacznie identyfikuje wypadek. Dla jednego wypadku możemy mieć kilka wpisów w pliku casualty, jeżeli była więcej niż jedna osoba poszkodowana.
- _Vehicle_ - dane na temat pojazdów, które brały udział w kolizji i ich obrażeń, połączone logicznie z plikiem accident poprzez atrybut ACC_Index. Dla jednego wypadku możemy mieć kilka wpisów w pliku vehicle.
Pierwsza linijka każdego z plików zawiera nazwy atrybutów.

Nazwy atrybutów oraz ich wartości są przeniesione bezpośrednio z [formularza STATS19](https://www.gov.uk/government/uploads/system/uploads/attachment_data/file/230590/stats19.pdf). Pozwala to na interpretację kodów wartości zawartych w plikach i na ich translację na wartości zrozumiałe dla człowieka. Dodatkową pomoc w interpretacji wartości może stanowić [dokument STATS20](https://www.gov.uk/government/uploads/system/uploads/attachment_data/file/230596/stats20-2011.pdf), który zawiera dokładne informacje co do tego, jak wypełniać formularz STATS19. Przedstawiony powyżej podział na trzy pliki odzwierciedla podział formularza na analogiczne trzy części. 

Z dodatkowych informacji istotnych dla realizacji projektu należy zaznaczyć, że dane dotyczące części atrybutów mogą być niedostępne (lub nie dotyczyć danego wypadku), wartość takiego atrybutu jest wtedy równa -1. Zgodnie z decyzją projektową ograniczenia się do wypadków śmiertelnych jest istotna również możliwość przefiltrowania danych i wybrania wyłącznie wypadków śmiertelnych. Jest to możliwe dzięki polu Casualty_Severity (ciężkość wypadku) w pliku dotyczącym ofiar wypadku, które może przyjmować jedną z trzech wartości: fatal, serious i slight (śmiertelny, poważny, lekki).

**Ilość danych**

Paczka danych z lat 1979 - 2004 zawiera następującą ilość danych:
* 6224198 wypadków
* 8264687 ofiar
* 10981968 pojazdów
Paczka danych z lat 2005 - 2013 zawiera następującą ilość danych: 
* 1494275 wypadków
* 2022243 ofiar
* 2735898 pojazdów

Pozostaje do ustalenia jaki procent tych danych stanowią dane o wypadkach śmiertelnych

### Kryteria analizy