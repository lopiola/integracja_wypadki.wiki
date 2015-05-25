## Cel dokumentu

Niniejszy dokument ma na celu przestawienie wyników analiz danych oraz weryfikację na podstawie danych hipotez postawionych w poprzednich dokumentach. 

## Proste statystyki

| Ilość danych | Wypadki       | Pojazdy       | Ofiary        |
|--------------|---------------|---------------|---------------|
| USA          |    1 205 588  | 1 807 561     | 3 159 723     |
| GB           | 127 245       | 217 595       | 127 245       |
| **USA + GB** | **1 332 833** | **2 042 554** | **3 479 069** |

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

Procent wypadków z udziałem kierowcy pod wpływem alkoholu w ciągu dnia  

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/drunk_drivers/hour.png)

Procent wypadków z udziałem kierowcy pod wpływem alkoholu w ciągu tygodnia  

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/drunk_drivers/day_of_week.png)

Procent wypadków z udziałem kierowcy pod wpływem alkoholu w ciągu roku  

![](https://raw.githubusercontent.com/lopiola/integracja_wypadki/master/hipotheses/drunk_drivers/day_of_year.png)