### Zadania projektowe i plan pracy

**Zadanie:** **Zebranie danych**  
**Czas realizacji:** 16.03 - 30.03  
**Opis:** Identyfikacja i ocena dostępnych źródeł danych, wstępna analiza ich przydatności i zawartości.  
**Produkty:** Artefaktem potwierdzającym ukończenie zadania i zawierającym rezultaty przeprowadzonych działań będzie dokument "Analiza źródeł danych"  

**Zadanie:** **Wybór atrybutów**  
**Czas realizacji:** 30.03 - 13.04  
**Opis:** Dogłębna analiza danych zawartych w źródłach i wybór kryteriów przyszłej analizy oraz selekcja tych atrybutów ze źródeł, które będą konieczne do realizacji celów projektowych.   
**Produkty:** Artefaktem z tego zadania będzie dokument "Kryteria analizy"  

**Zadanie:** **Opracowanie wspólnego formatu danych i schematu bazy**  
**Czas realizacji:** 06.04 - 20.04  
**Opis:** Stworzenie zgodnie z dokonaną wcześniej selekcją atrybutów wspólnego formatu danych. Obejmuje zarówno ujednolicenie formatu danych (np. data, sposób oznaczenia miejsca wypadku) jak i semantyki (np. obranie wspólnych określeń na warunki atmosferyczne panujące w momencie wypadku).  
**Produkty:** W związku z tym zadaniem powstaną następujące artefakty: dokument "Wspólny format danych" zawierający opis formatu i semantyki danych oraz schemat bazy danych.

**Zadanie:** **Integracja danych i zapis do bazy**  
**Czas realizacji:** 13.04 - 04.05  
**Opis:** Ekstrakcja danych ze źródeł, transformacja do wspólnego formatu i załadowanie do bazy danych. Obejmuje utworzenie skryptów parsujących i konwertujących na wspólny format i wspólną semantykę.  
**Produkty:** Produktami tego zadania będą skrypty oraz uzupełniona baza danych.  

**Zadanie:** **Analiza danych**    
**Czas realizacji:** 04.05 - 8.06  
**Opis:** Statystyczna analiza danych w celu wyłonienia możliwych przyczyn wypadku, zgodna z określonymi wcześniej kryteriami.  
**Produkty:** Realizacja tego zadania przejawi się w następujących produktach: skrypty przeprowadzające analizy, wykresy obrazujące przeprowadzone analizy, dokument "Raport z analiz", który będzie tworzony stopniowo, być może jako zbiór mniejszych dokumentów wraz z przeprowadzaniem kolejnych analiz oraz dokument "Wnioski z analiz", który będzie opisywał wnioski na temat przyczyn wypadków drogowych wyciągnięte na podstawie przeprowadzonych analiz.  

### Ryzyko w projekcie

Prawdopodobieństwo wystąpienia oraz wpływ na projekt podane w skali 1-5

**Ryzyko:** Problem z uzyskaniem części danych  
**Opis:** Otrzymanie danych z POBR jest uzależnione od fizycznej osoby, która musi przydzielić możliwość pełnego dostępu do danych po wcześniejszym otrzymaniu stosownego pisma. Procedura taka może za długo trwać i nie zdążymy uwzględnić tych danych w projekcie.  
**Prawdopodobieństwo wystąpienia:** 4  
**Wpływ na projekt:** 2  
**Rozwiązanie:** Praca z danymi dostępnymi i uwzględnienie niedostępnych danych w postaci statystyk    

**Ryzyko:** Problem z ustaleniem wspólnego formatu danych  
**Opis:** Dane, z których korzystamy, pochodzą z bardzo różnych źródeł, mają różną semantykę i format. Może się okazać niezwykle trudne stworzenie wspólnego formatu danych dla tych źródeł, które jednocześnie będzie maksymalnie wykorzystywał dane w nich dostępne  
**Prawdopodobieństwo wystąpienia:** 4  
**Wpływ na projekt:** 4  
**Rozwiązanie:** W razie konieczności zawężenie wspólnego formatu danych i w konsekwencji utrata części danych z niektórych źródeł  

**Ryzyko:** Duża ilość brakujących danych  
**Opis:** Wiele przydatnych informacji może brakować dla części danych. Część ta może się okazać bardzo duża  
**Prawdopodobieństwo wystąpienia:** 3  
**Wpływ na projekt:** 2  
**Rozwiązanie:** Problem brakujących danych jest trudny do zwalczenia, gdyż nie ma możliwości uzupełnienia ich wszystkich, należy więc w taki sposób zaprojektować analizy aby uwzględnić możliwość braku niektórych danych.  

**Ryzyko:** Duża ilość danych  
**Opis:** Źródła danych, z którymi będziemy pracować w projekcie zawierają dużo danych.  
**Prawdopodobieństwo wystąpienia:** 4  
**Wpływ na projekt:** 2  
**Rozwiązanie:** Duża ilość danych jest z jednej strony dobra gdyż pozwala stwierdzić reprezentatywność analiz i rozważyć wiele przypadków, może być jednak kłopotliwa w przeprowadzaniu analiz. Należy dobrze zaprojektować bazę danych i ograniczyć się do przechowywania tych atrybutów, które będą naprawdę przydatne w analizie. Analizy musza brać pod uwagę ilość danych i np. ograniczać się do analizowania w danym momencie danych z jednego roku.  