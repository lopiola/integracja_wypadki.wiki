## Cel dokumentu

Niniejszy dokument przedstawia schemat bazy danych wykorzystywanej w projekcie. Jest to jednocześnie określenie wspólnego formatu danych wykorzystywanego w procesie integracji. Pola tabel wraz z opisem formatu i ich dopuszczalnych wartości określają wspólny format i semantykę danych.

## Schemat bazy danych
![Projekt bazy danych](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/database.png)

## Opis tabel

### Accident
Tabela zawierająca dane i okoliczności dotyczące wypadku

**Opis pól:**  
* id - INT, klucz główny tabeli
* timestamp - INT, czas
* day_of_week - INT, dzień tygodnia
* latitude - DECIMAL, szerokość geograficzna
* longtitude - DECIMAL, długość geograficzna
* relation_to_junction - TODO 
* persons_count - INT, liczba uczestników w wypadku
* fatalities_count - INT, liczba ofiar śmiertelnych wypadku
* vehicles_count - INT, liczba pojazdów biorących udział w wypadku
* road_class - STRING, rodzaj drogi
    * MOTORWAY - amerykańskie Highway
    * PRINCIPAL - brytyjska klasa A, amerykańskie Principal Arterial
    * MAJOR - brytyjska B
    * MINOR - brytysjka C
    * UNCLASSIFIED
    * UNKNOWN
* speed_limit - INT, wartość ograniczenia prędkości na drodze [km/h] 
* surface_cond - STRING, stan nawierzchni TODO
* precipitation - STRING, opady TODO
* wind - STRING, wiatr
    * YES - dangerous wind conditions
    * NO
    * UNKNOWN
* fog - mgła
    * YES - fog, smoke or smog
    * NO
    * UNKNOWN
* lighting - warunki oświetlenia
    * DAYLIGHT 
    * DARK_LIGHTED
    * DARK
    * UNKNOWN
* traffic_control
    * TRAFFIC_SIGNAL
    * SIGNAL_MALF - nie działające światła
    * STOP_SIGN
    * YIELD_OR_NONE
    * UNKNOWN
* other_conditions


### Vehicle 

Tabela zawierająca dane na temat pojazdów biorących udział w wypadku i ich kierowców. Jest powiązana relacją n:1 z tabelą _Accident_ poprzez klucz obcy _acc_id_ - w jednym wypadku może brać udział wiele pojazdów   

**Opis pól:**
* acc_id - klucz obcy z tabeli _Accident_ realizujący relację 1:n, wypadek w jakim brał udział dany pojazd
* id - klucz główny tabeli
* type - typ pojazdu
* driver_sex - płeć kierowcy
* passenger_count - liczba pasażerów
* hit_and_run - czy kierujący pojazdem uciekł z miejsca wypadku
* skidded - okoliczności dotyczące poślizgu
* rollover_or_jackknifing - okoliczności dotyczące dachowania i jackknifingu
* first_impact_area - pierwsze miejsce uderzenia pojazdu
* maneuver - manewr wykonywany przez kierowcę w momencie wypadku
* prior_location
* alcohol_test - okoliczności wykonania testu na obecność alkoholu

moar:
driver _age


### Person 

Tabela zawierająca dane na temat uczestników wypadku. Powiązana relacją n:1 z tabelą _Accident_ poprzez klucz obcy _acc_id_ - w jednym wypadku może być wiele ofiar. Powiązana relacją n:1..0 z tabelą _Vehicle_ poprzez klucz obcy _veh_id_ - w jednym pojeździe może się znajdować wielu uczestników, uczestnik może się znajdować w jednym pojeździe, lub być pieszym i nie znajdować się w żadnym pojeździe.

**Opis pól:**
* acc_idd - klucz obcy z tabeli _Accident_ realizujący relację 1:n, wypadek w jakim brał udział dany uczestnik
* veh_id - klucz obcy z tabeli _Vehicle_ realizujący relację 0..1:n, wypadek w jakim brał udział dany uczestnik. Może zawierać wartość NULL.
* id - klucz główny tabeli 
* sex - płeć
* age - wiek
* type 
* injury_level - powaga obrażeń
* prior_location
* safety_eq
* seated_pos





