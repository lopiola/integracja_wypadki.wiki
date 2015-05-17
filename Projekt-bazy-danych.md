## Cel dokumentu

Niniejszy dokument przedstawia schemat bazy danych wykorzystywanej w projekcie. Jest to jednocześnie określenie wspólnego formatu danych wykorzystywanego w procesie integracji. Pola tabel wraz z opisem formatu i ich dopuszczalnych wartości określają wspólny format i semantykę danych.

## Schemat bazy danych
![Projekt bazy danych](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/database.png)

## Opis tabel

### Accident
Tabela zawierająca dane i okoliczności dotyczące wypadku

**Opis pól:**  
* id - INT, klucz główny tabeli
* timestamp - TIMESTAMP
* day_of_week - INT, dzień tygodnia
* latitude - DECIMAL, szerokość geograficzna - dla USA dane dopiero od 1999
* longtitude - DECIMAL, długość geograficzna - dla USA dane dopiero od 1999
* relation_to_junction - STRING
    * NON_JUNCTION
    * INTERSECTION
    * DRIVEWAY - podjazd / prywatna droga
    * RAMP - wjazd / zjazd z autostrady 
    * UNKNOWN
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
* surface_cond - STRING, stan nawierzchni
    * DRY
    * WET
    * SNOW
    * ICE
    * FLOOD
    * OTHER (oil, mud, sand, gravel)
    * UNKNOWN
* snow - STRING, śnieg
    * YES - dangerous wind conditions
    * NO
    * UNKNOWN
* rain - STRING, deszcz
    * YES - dangerous wind conditions
    * NO
    * UNKNOWN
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
    * AUTH_PERSON - osoba uprawniona do kierowania ruchem
    * NONE - jeżeli wypadek nie na skrzyżowaniu
    * UNKNOWN

### Vehicle 

Tabela zawierająca dane na temat pojazdów biorących udział w wypadku i ich kierowców. Jest powiązana relacją n:1 z tabelą _Accident_ poprzez klucz obcy _acc_id_ - w jednym wypadku może brać udział wiele pojazdów   

**Opis pól:**
* acc_id - INT, klucz obcy z tabeli _Accident_ realizujący relację 1:n, wypadek w jakim brał udział dany pojazd
* id - INT, klucz główny tabeli
* type - STRING
    * CAR
    * MOTORCYCLE
    * BUS
    * CARGO
    * AGRICULTURAL
    * OTHER
    * UNKNOWN
* driver_sex - STRING, płeć kierowcy
    * MALE
    * FEMALE
    * UNKNOWN
* driver_age - INT, wiek kierowcy
* passenger_count - INT, liczba pasażerów
* hit_and_run - STRING, czy kierujący pojazdem uciekł z miejsca wypadku
    * YES
    * NO
    * UNKNOWN
* skidded - STRING, okoliczności dotyczące poślizgu - dla USA dane te występują tylko w latach 2010 - 2013.
    * YES
    * NO
    * UNKNOWN
* rollover - STRING, okoliczności dotyczące dachowania
    * YES
    * NO
    * UNKNOWN
* jackknifing - STRING, okoliczności dotyczące jackknifingu
    * YES
    * NO
    * UNKNOWN
* first_impact_area - STRING, pierwsze miejsce uderzenia pojazdu
    * FRONT
    * BACK
    * LEFT_SIDE
    * RIGHT_SIDE
    * NON_COLLISION
    * UNKNOWN
* maneuver - STRING - dla USA dane te występują tylko w latach 1982 - 2008.
    * STRAIGHT
    * PARKED
    * REVERSING
    * U_TURN
    * LEFT
    * RIGHT
    * CHANGING_LANE
    * OVERTAKING
    * HELD_UP
    * STOPPING
    * STARTING
    * CURVING
    * UNKNOWN
* driver_drinking - STRING, obecność alkoholu we krwi kierowcy
    * YES
    * NO
    * UNKNOWN
* fuel_type - STRING, rodzaj paliwa - dla USA, do roku 2009, te dane zbierane były tylko dla ciężarówek.
    * DIESEL
    * PETROL
    * HYBRID
    * GAS
    * OTHER    
    * UNKNOWN

### Person 

Tabela zawierająca dane na temat uczestników wypadku. Powiązana relacją n:1 z tabelą _Accident_ poprzez klucz obcy _acc_id_ - w jednym wypadku może być wiele ofiar. Powiązana relacją n:1..0 z tabelą _Vehicle_ poprzez klucz obcy _veh_id_ - w jednym pojeździe może się znajdować wielu uczestników, uczestnik może się znajdować w jednym pojeździe, lub być pieszym i nie znajdować się w żadnym pojeździe.

**Opis pól:**
* acc_idd - INT, klucz obcy z tabeli _Accident_ realizujący relację 1:n, wypadek w jakim brał udział dany uczestnik
* veh_id - INT, klucz obcy z tabeli _Vehicle_ realizujący relację 0..1:n, wypadek w jakim brał udział dany uczestnik. Może zawierać wartość NULL.
* id - INT, klucz główny tabeli 
* sex - STRING, płeć
    * MALE
    * FEMALE
    * UNKNOWN
* age - INT, wiek
* type - STRING
    * DRIVER
    * PASSENGER
    * PEDESTRIAN
    * UNKNOWN
* injury_level - STRING, powaga obrażeń
    * FATAL
    * SERIOUS
    * SLIGHT
    * NONE
    * UNKNOWN
* seatbelt - STRING, użycie pasów bezpieczeństwa
    * NOT_APPLICABLE
    * WORN_CONFIRMED
    * WORN_NOT_CONFIRMED
    * NOT_WORN
    * UNKNOWN
* seated_pos - STRING, miejsce siedzenia w pojeździe
    * DRIVER
    * PASSENGER
    * BACK
    * NONE
    * UNKNOWN