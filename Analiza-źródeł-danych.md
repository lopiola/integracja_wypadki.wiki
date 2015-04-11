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

**Atrybuty**

***Szczegóły dot. wypadku***
* data i godzina
* dzień tygodnia
* miejsce wypadku (długość i szerokość geograficzna lub współrzędne OSGR)
* powaga wypadku
   * lekki
   * poważny
   * śmiertelny
* szczegóły dróg (pierwszej i drugiej)
   * klasa drogi
   * numer drogi
* liczba ofiar
* liczba pojazdów
* typ drogi
   * rondo
   * droga jednokierunkowa
   * jezdnia podwójna
   * jezdnia pojedyncza
   * droga dojazdowa
   * nieznany
* ograniczenie prędkości na drodze
* szczegóły dot. skrzyżowania (np. dalej niż 20 metrów od skrzyżowania, na rondzie, na wyjeździe z drogi prywatnej)
* sposób kierowania ruchem (dla wypadków na skrzyżowaniu)
* szczegóły dot. przejścia dla pieszych i kontroli nad nim (np. dalej niż 50m od najbliższego przejścia, czy na przejściu kontrola osób autoryzowanych)
* rodzaj przejścia dla pieszych
* pogoda 
   * dobra, bez porywistego wiatru
   * deszcz, bez porywistego wiatru
   * śnieg, bez porywistego wiatru
   * dobra, porywisty wiatr
   * deszcz, porywisty wiatr
   * śnieg, porywisty wiatr
   * mgła
   * inne
   * nieznane
* stan nawierzchni
   * sucha
   * mokra/wilgotna
   * śnieg
   * mróz/lód
   * zalana (powyżej 3cm wody)
* światło
   * światło dzienne
   * ciemność, oświetlenie, zapalone
   * ciemność, oświetlenie, nie zapalone
   * ciemność, brak oświetlenia
   * ciemność, brak danych co do oświetlenia
* warunki nadzwyczajne (np. niedziałające światła, roboty na drodze, uszkodzona nawierzchnia)
* zagrożenia na jezdni (np. obiekty na jezdni, udział w poprzedzającym wypadku, pieszy na jezdni, zwierzę na jezdni)
* Obecność policjanta na miejscu wypadku
* Obszar zabudowany/niezabudowany

Engine_Capacity_(CC),Propulsion_Code,Age_of_Vehicle,Driver_IMD_Decile,

***Szczegóły dot. pojazdu i kierowcy***
* kierownica po lewej stronie
* typ samochodu (podział na 10 kategorii)
* pojemność silnika
* kod napędu (propulsion code)
* pojazdy z naczepami i przegubowe
* wiek kierowcy
* kod pocztowy kierowcy
* ucieczka z miejsca zdarzenia (hit and run)
* test alkoholu w wydychanym powietrzu u kierowcy (?)
   * nie dotyczy
   * pozytywny
   * nie proszony o test
   * nie zgodził się na test
   * nie było kontaktu z kierowcą w momencie wypadku
   * nie podano (powody zdrowotne)
* płeć kierowcy
* umiejscowienie pojazdu w momencie zderzenia (np. na głównej drodze, na pasie dla tramwajów, autobusów lub rowerów)
* umiejscowienie pojazdu na skrzyżowaniu (np. w odległości ponad 20m, wjeżdżający na skrzyżowanie, zjeżdżający, wjeżdżający na rondo, zjeżdżający z głównej drogi lub wjeżdżający na nią, na środku skrzyżowania)
* wykonywany manewr (np. cofanie, zaparkowany, zatrzymany, zatrzymywanie się, skręcanie, zawracanie)
* obiekt uderzony na jezdni (np. poprzedni wypadek, zaparkowany pojazd, most, otwarte drzwi pojazdu, krawężnik)
* miejsce zjazdu z jezdni
* poślizg i dachowanie
   * brak poślizgu, dachowania, jack-knifingu (złożenie się samochodu z naczepą na kształt scyzoryka)
   * poślizg
   * poślizg i dachowanie
   * jack-knifing
   * jack-knifing i dachowanie
   * dachowanie
* pierwszy obiekt uderzony poza jezdnią (np. znak drogowy, latarnia, drzewo)
* pierwsze miejsce uderzenia
   * przód
   * tył
   * lewy bok
   * prawy bok
* powód podróży
   * w ramach pracy
   * do/z pracy
   * wiezienie dziecka do/ze szkoły
   * inne
   * nieznane
* kierunek jazdy pojazdu, 10 możliwości, włączając samochód zaparkowany

***Szczegóły dot. poszkodowanych***
* w którym pojeździe znajdowała się ofiara
* kod pocztowy
* płeć
* typ poszkodowanego
   * kierowca
   * pasażer
   * pieszy
* wiek poszkodowanego
* powaga obrażeń
   * lekkie
   * poważne
   * śmiertelne
* umiejscowienie pieszego (np. na jezdni, na pasach, na krawężniku, na wysepce centralnej)
* kierunek podążania pieszego, podobnie jak dla pojazdów 10 możliwości, łącznie z nieruchomym pieszym
* ruch pieszego względem pojazdu
* czy pieszy był pracownikiem utrzymania dróg (road maintenance worker)
* czy kierujący rowerem miał na sobie kask
* na którym siedzeniu znajdował się pasażer
   * przednie
   * tylnie
* szczegóły pasażera autokaru lub autobusu
   * poszkodowany nie był pasażerem autobusu
   * pasażer wsiadał
   * pasażer wysiadał
   * pasażer stał
   * pasażer siedział
* pasy bezpieczeństwa
   * nie dotyczy
   * założone, potwierdzone niezależnie 
   * założone , nie potwierdzone niezależnie
   * nie założone
   * brak danych
 

### Dane z USA

**Ogólne informacje**

Zbiór danych pochodzi z portalu organizacji NHTSA (National Highway Traffic Safety Administration). Jest to jeden z kilku publicznie dostępnych zbiorów, nazywa się FARS (Fatality Analisys Reporting System). Więcej informacji [TUTAJ](http://www.nhtsa.gov/FARS). Zestaw zawiera dane ze wszystkich wypadków śmiertelnych zanotowanych na terenie Stanów Zjednoczonych. Zbiory publikowane są corocznie, w obecnej chwili dostępne są paczki z lat 1975 - 2013.

**Format danych**

Dane dostępne są w postaci plików bazy danych w jednym z wybranych formatów: **.sas7bdat** lub **.dbf**. Są to standaryzowane formaty i istnieje wiele narzędzi umożliwiających ich konwersję. Każda paczka zawiera następujące pliki:
- ACCIDENT (od 1975) - dane ogólne na temat okoliczności wypadku.
- VEHICLE (od 1975) - informacje na temat pojazdów biorących udział w wypadku, mogą być skojarzone z rekordem ACCIDENT za pomocą pola ST_CASE.
- PERSON (od 1975) - informacje na temat osób (zmotoryzowanych i pieszych) biorących udział w wypadku. Mogą być zkojarzone z rekordami ACCIDENT i VEHICLE.
- PAPERWORK (od 2010) - informacje na temat zaparkowanych pojazdów lub maszyn robót drogowych (biorących udział w wyapdku).
- CEVENT (od 2010) - lista wydarzeń, które doprowadziły do wypadku.
- VEVENT (od 2010) - opisuje sekwencje wydarzeń z CEVENT
- VSOE (od 2010) - uproszczona baza VEVENT 
- DAMAGE (od 2010) - lista uszkodzeń pojazdów
- DISTRACT (od 2010) - czynniki odwracające uwgę kierowców
- DRIMPAIR (od 2010) - dane na temat niepełnosprawności kierowców
- FACTOR (od 2010) - okoliczności pojazdów, które mogły doprowadzić do wypadku
- MANEUVER (od 2010) - manewry wykonane przez kierowcę aby uniknąć wypadku
- VIOLATN (od 2010) - wykroczenia kierowców 
- VISION (od 2010) - czynniki, które mogły zmniejszać widoczność
- NMCRASH (od 2010) - nieodpowiednie zachowania osób nieporuszających się pojazdami
- NMIMPAIR (od 2010) - dane nt. niepełnosprawości osób nieporuszających się pojazdami
- NMPRIOR (od 2010) - dane nt. czynności wykonywanych przez osoby nieporuszające się pojazdami przed wypadkiem
- SAFETYEQ (od 2010) - dane nt. wyposażenia BHP u osób nieporuszających się pojazdami przed wypadkiem
- VINDECODE (od 2013) - Kody VIN pojazdów biorących udział w wypadku


**Atrybuty**

Z racji, że większość plików dostępnych jest dopiero od 2010, nie będą one brane pod uwagę przy integracji danych. Bazy ACCIDENT, VEHICLE i PERSON zawierają bardzo szczegółowe dane, które powinny wystarczyć do analiz pod kątem przyczyn wypadków drogowych.

Poniżej przedstawiono jakie dane o wypadkach są dostępne w rozważanych bazach:

_**ACCIDENT**_
- liczba osób 
    - zmotoryzowane
    - niezmotoryzowane
- liczba pojazdów 
    - poruszające się
    - zaparkowane
    - pracujące
- miejsce
    - stan
    - miasto
    - okręg
    - rodzaj drogi
    - numer drogi i kamień milowy
    - wsp. GPS
    - jurysdykcja drogi
- data (dzień, miesiąc, rok, godzina, minuta)
- okoliczności
    - pierwsze szkodliwe wydarzenie
    - rodzaj kolizji
    - umiejscowienie względem skrzyżowania
    - udział autobusu szkolnego
    - wypadek przy torach kolejowych
    - czas zgłoszenia
    - czas przyjazdu służb na miejsce 
    - czas dotarcia do szpitala
    - **przyczyny wypadku** (np dziurawa droga, ostry zakręt, warunki pogodowe, śliska nawierzchnia)
    - pijani kierowcy
    - ofiary śmiertelne
- oświetlenie
    - dzienne
    - ciemno / ciemno, nie oświetlone
    - ciemno ale oświetlone
    - zmierzch
    - świt
    - ciemno - nieznane oświetlenie
    - inne
    - nieraportowane
    - nieznane
- warunki pogodowe
    - brak niekorzystnych warunków
    - deszcz lub mżawka
    - deszcz ze śniegiem lub grad
    - śnieg lub zamieć
    - mgła, dym lub smog
    - porywisty wiatr
    - wiatr unoszący piach, ziemię lub pył
    - inne
    - zachmurzenie
    - nie raportowane
    - nieznane

_**VEHICLE**_
- ilość pasażerów
- rodzaj pojazdu
- ucieczka z miejsca wypadku
- stan w którym pojazd został zarejestrowany
- posiadacz samochodu
- marka
- model
- typo nadwozia
- rok produkcji
- VIN
- ciągnięte przyczepy
- jackknifing
- przedział wagowy
- konfiguracja pojazdu (ciężarowe)
- rodzaj naczepy
- przewóz niebezpiecznych materiałów
- specjalne przeznaczenie pojazdu
- prędkość poruszania
- dachowanie / obrót pojazdu
- miejsce uderzenia
- rozmiar uszkodzeń
- usunięcie pojazdu z miejsca wypadku
- najbardziej szkodliwe wydarzenie
- czynniki zw. ze stanem pojazu, które mogły być **przyczyną wypadku**
- pojawienie się pożaru
- ilość ofiar
- czy kierowca pił
- obecność kierowcy
- stan, gdzie wydano prawo jazdy
- kod pocztowy kierowcy
- wzrost kierowcy
- waga kierowcy
- poprzednie wypadki kierowcy (liczba)
- poprzednie zawieszenia prawa jazdy i skazania
- ilość mandatów za prędkość i innych
- daty pierwszych i ostatnich skazań / zawieszeń
- określenie stopnia prezkroczenia prędkości
- stan kierowcy (zaspany, depresja, chory, blackout, leki, narkotyki) - bardzo dużo możliwych wartości
- ograniczenie prędkości
- nawierzchnia i jej stan
- znaki, jakie napotkał pojazd przez wypadkiem
- sposób poruszania przed wypadkiem
- krytyczne wydarzenie przed wypadkiem
- manewr wymijający
- stabilność pojazdu przed wypadkiem (np. trzyma się drogi, poślizg)
- pozycja na drodze przed wypadkiem
- rodzaj wypadku

_**PERSON**_
- wiek
- płeć
- rodzaj (pieszy, zmotoryzowany, rowerzysta etc)
- poziom obrażeń
- zajmowane miejsce w pojeździe
- użycie pasów / hełmu
- czy powyższe były używane w odpowiedni sposób
- czy poduszka się otworzyła
- czy ciało wyleciało z pojazdu, i którędy
- czy osoba musiała być wydobyta przy użyciu sprzętu lub siły
- spożycie alkoholu
- sposób określenia spożycia
- czy test na nietrzeźwość był wykonany
- udział narkotyków
- czy była transportowana do szpitala
- śmierć na miejscu lub w drodze do szpitala
- data śmierci
- **przyczyny wypadku** (dla osób niebędących kierowcą)
- czas między wypadkiem a śmiercią
- rasa (pochodzenie)
- pozycja przed wypadkiem (niezmotoryzowani)