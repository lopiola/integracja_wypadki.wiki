## Cel dokumentu

Niniejszy dokument ma na celu przestawienie wyników przeprowadzonych analiz danych.

## Proste statystyki

Poniższa tabela przedstawia proste statystyki liczbowe dotyczące zgromadzonych danych. Widzimy dysproporcję pomiędzy ilośćią danych pochodzących z USA a ilością danych z Wielkiej Brytanii. Wynika z niej podejście do analizy, w którym przeprowadzamy badania osobno na dancyh z USA, osobno z Wielkiej Brytanii a następnie na danych połączonych. Należy jednak mieć na uwadze, że dane połączone są mocno zdominowane przez dane z USA. 

| Ilość danych | Wypadki       | Pojazdy       | Uczestniczący | Ofiary        |
|--------------|---------------|---------------|---------------|---------------|
| USA          | 1 300 141     | 1 947 730     | 3 430 324     | 1 450 505     |
| GB           | 127 245       | 217 595       | 253 528       | 138 674       |
| **USA + GB** | **1 427 386** | **2 183 616** | **3 683 852** | **1 589 179** |

**Analiza wypadków w czasie**

Dzień tygodnia:   
![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/day_of_week.png)

Rok:  
![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/year.png)

Miesiąc:  
![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/month.png)

Dzień:  
![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/day_of_year.png)

Bardzo niska wartość jest dla 29.02 - występuje tylko w latach przestępnych i istotnie jest to wartość średnio 4 razy mniejsza.

Lokalne "piki" - **USA**:
* 01.01
* 03.07
* 04.07
* 02.08
* 03.08
* 31.10
* 01.11
* 20.12
* 21.12
* 22.12
* 23.12
* 24.12
* 31.12

Lokalne "piki" - **GB**:
* 21.01
* 01.03
* 18.04
* 01.05
* 15.08
* 07.09
* 20.10
* 30.10
* 05.12
* 21.12

Ciekawy jest spadek liczby wypadków w ostatnich dniach roku - spowodowany prawdopodobnie faktem, że w tym okresie znacznie mniej osób jeździ do pracy i spędza więcej czasu w domu z rodziną.

Godzina:  
![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/hour.png)

**Ograniczenie prędkości**  

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/speed_limit.png)

**Wiek kierowcy**

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/driver_age.png)

**Wiek uczestników wypadku**

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/person_age.png)

**Kierowcy pod wpływem alkoholu**  

Dane o obecności alkoholu we krwi kierowcy są dostępne jedynie dla danych z USA.

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/drunk_drivers/hour.png)

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/drunk_drivers/day_of_week.png)

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/drunk_drivers/day_of_year.png)

**Warunki pogodowe**
Udział wypadków z różnymi kombinacjami warunków pogodowych
S - Snow
W - Wind
R - Rain
F - Fog

CONDS | USA | USA % | GB | GB % | USA+GB | USA+GB % |
------|-----|-------|----|------|--------|----------|
NONE | 1142653 | 88,17% | 104834 | 82,98% | 1247487 | 87,71% |
F | 17222 | 1,33% | 1306 | 1,03% | 18528 | 1,30% |
W | 445 | 0,03% | 2798 | 2,21% | 3243 | 0,23% |
WF | 2 | 0,00% | 0 | 0,00% | 2 | 0,00% |
R | 108652 | 8,38% | 14463 | 11,45% | 123115 | 8,66% |
RF | 1444 | 0,11% | 0 | 0,00% | 1444 | 0,10% |
RW | 65 | 0,01% | 2177 | 1,72% | 2242 | 0,16% |
RWF | 0 | 0,00% | 0 | 0,00% | 0 | 0,00% |
S | 19108 | 1,47% | 565 | 0,45% | 19673 | 1,38% |
SF | 7 | 0,00% | 0 | 0,00% | 7 | 0,00% |
SW | 2005 | 0,15% | 191 | 0,15% | 2196 | 0,15% |
SWF | 6 | 0,00% | 0 | 0,00% | 6 | 0,00% |
SR | 4283 | 0,33% | 0 | 0,00% | 4283 | 0,30% |
SRF | 12 | 0,00% | 0 | 0,00% | 12 | 0,00% |
SRW | 78 | 0,01% | 0 | 0,00% | 78 | 0,01% |
SRWF | 0 | 0,00% | 0 | 0,00% | 0 | 0,00% |

**Prędkość**

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/speed/speed.png)

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/speed/speed_exceeded_by_hour.png)

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/speed/speed_exceeded_by_day_of_week.png)

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/speed/speed_exceeded_by_month.png)

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/speed/speed_exceeded_by_day_of_year.png)

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/speed/speed_exceeded_by_percent.png)

**Oświetlenie**

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/lighting/lighting.png)

**Rodzaj drogi**  

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/statistics/road_type.png)

** Piesi **
![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/pedestrians/pedestrians.png)

Wypadki z udziałem pieszych w warunkach ograniczających widoczność.

warunki         |       procent
----------------|---------------------
wszystkie	|	16.36
deszcz		|	17.10
śnieg		|	10.37
mgła		|	13.72
ciemność	|	21.51

** 
