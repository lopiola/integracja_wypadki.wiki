## Cel dokumentu

Niniejszy dokument ma za zadanie sprecyzowanie kreteriów analizy przyczyn wypadków. Prezentuje dane i atrybuty, na których skupimy się w naszej analizie, gdyż podejrzewamy, że mogą mieć wpływ na powstawanie wypadków drogowych

## Kryteria analizy

### 1. data
   - **pora dnia:** Należy dokonać rozróżnienia dzień/noc oraz bardziej szczegółowego - rano/popołudnie/... Przewidujemy, że noc może być czynnikiem powodującym zwiększenie ilości wypadków z powodu gorszej widoczności i gorszego stanu kierowcy(senność), z drugiej strony mniejsza liczba samochodów na drodze obniża ryzyko kolizji. Okolice godzin wieczornych mogą się również okazać okresem, gdzie narażenie na wystąpienie wypadku jest większe - zmrok powoduje znaczne pogorszenie widoczności, może również wystąpić senność a ruch nadal jest wzmożony.
   - **pora roku:** Można wnioskować, że większa liczba wypadków będzie występować w zimie, z powodu cięższych warunków atmosferycznych, jednakże mogą one skutkować większą ostrożnością ukierowców.

### 2. miejsce
   - **umiejscowienie względem skrzyżowania:** Należy zbadać, czy wypadki częściej występują na skrzyżowaniach czy poza nimi oraz w ramach wypadków na skrzyżowaniach jaka zależność występuje od rodzaju skrzyżowania i konkretnego miejsca na skrzyżowaniu. Skłaniamy się do opinii, że więcej wypadków będzie się zdarzało na skrzyżowaniach z powodu podwyższonego ryzyka błędu i przecinania się dróg pojazdów. 
   - **umiejscowienie względem przejścia dla pieszych:** Należy rozważyć jak częste są wypadki w okolicach przejścia dla pieszych. Podejrzewamy, iż obecność przejścia dla pieszych zwiększa wyzyko wypadku a w szególności wypadku śmiertelnego z powodu dodatkowego czynnika jakim są piesi, różnicy w prędkości oraz braku zabezpieczeń.
   - **współrzędne GPS:** Współrzędne mogą zostać wykorzystane do wizualizacji danych na mapie i przykładowo wnioskowaniu o większej liczbie wypadków w okolicach miast.

### 3. warunki pogodowe
   - **opady (deszcz, śnieg):** Obecność opadów niewątpliwie wpływa na pogorszenie widoczności a także warunków na drodze co może się przyczyniać do częstszego występowania wypadków. Z drugiej strony, kierowcy przejawiają tendencję do wytężonej uwagi i ostrożniejszej jazdy w takich warunkach.
   - **mgła:** Mgła jest czynnikiem zdecydowanie pogarszającym widoczność i sugerującym zwiększenie ryzyka wypadku.
   - **wiatr:** Silny wiatr może powodować zwiększenie ryzyka wypadku.

### 4. warunki środowiskowe
   - **oświetlenie:** może być kluczowym czynnikiem wpływającym na ilość wypadków, spodziewane jest znalezienie częstych wzorców zawierające niekorzystne oświetlenie i pogodę jako okoliczności wypadków.
   - **stan nawierzchni:** posłuży do poszukiwania korelacji z danymi na temat poślizgu / braku przyczepności pojazdów oraz do wnioskowania czy stan nawierzchnii może mieć duży wpływ na ilość wypadków
   - **rodzaj (klasa) drogi:** spodziewany jest wpływ tego czynnika na ilość wypadków oraz przewidywane jest znalezienie korelacji z takimi danymi jak prędkość poruszania i przekroczenie prędkości

### 5. dane o uczestnikach
   - **wiek kierowcy:** ta informacja może posłużyć do znalezienia zależności pomiędzy wiekiem kierowcy a powagą wypadku, stopniem przekroczenia prędkości, ilością ofiar etc.
   - **poprzednie wypadki kierowcy:** w celu zweryfikowania, czy osoby z historią wypadków i wykroczeń powodują więcej wypadków i czy uczą się na błędach
   - **stan kierowcy:** informacje w rodzaju czy kierowca był zaspany / zmęczony / niedołężny etc. mogą posłużyć do bezpośredniego wnioskowania o przyczynach wypadków
   - **alkohol:** pozwoli na zobrazowanie jak dużo i jak poważnych wypadków powodowanych jest przez pijanych kierowców
   - **narkotyki:** informacje te pojawiają się rzadziej niż związane z alkoholem, ale mogą pozwolić na podobne wnioskowanie
   - **typ uczestnika (pieszy, pasażer, ...):** pozwoli uzyskać statyski, między innymi jak często w wypadkach biorą udział osoby niezmotoryzowane, ile wśród nich jest ofiar, które siedzenia w samochodzie są najmniej bezpieczne
   - **użycie pasów bezpieczeństwa:** czy i jak wpływa na stopień obrażeń
   - **otwarcie poduszek powietrznych:** czy i jak wpływa na stopień obrażeń
   - **użycie kasku:** czy i jak wpływa na stopień obrażeń

### 6. dane o pojazdach 
   - **rok produkcji:** może pozwolić na szukanie wpływu na ilość i powagę wypadków, ilość ofiar
   - **marka:** do celów stastycznych, możliwe jest że posiadacze niektórych marek (Samochody sportowe) powodują więcej wypadków
   - **model:** do celów stastycznych, możliwe jest że posiadacze niektórych marek (Samochody sportowe) powodują więcej wypadków
   - **typ pojazdu (np. ciężarówka):** podobnie jak wyżej, może posłużyć do znalezienia prawidłowości jakie rodzaje samochodów częściej biorą udział w wypadkach
   - **prędkość poruszania się:** istotna informacja w kontekście korelacji z powagą wypadku, ilością ofiar
   - **przekroczenie prędkości:** istotna informacja w kontekście korelacji z powagą wypadku, ilością ofiar

## Hipotezy do weryfikacji

W ramach analizy, chcemy nie tylko przeanalizować wpływ pojedynczych atrybutów na występowanie wypadków, ale także zweryfikować bardziej zaawansowane hipotezy dotyczące wpływu złożonych czynników na bezpieczeństwo na drodze.

- ...


## Zaawansowane formy analizy

W ramach projektu, chcemy zastosować także ekstrakcji wiedzy z danych, bez stawiania wcześniejszych hipotez. Cel ten możemy osiągnąć na dwa sposoby.

Pierwszą możliwością jest przeprowadzenie klasteryzacji danych o wypadkach. Otrzymując wyniki takiej klasteryzacji, możemy przeanalizować podobieństwa pomiędzy wypadkami znajdującymi się w jednym klastrze i próbować wyciągnąć cechy reprezentatywne takich wypadków i dołączyć do analizy liczność klastrów. Można także taką analizę przeprowadzić dla reprezentantów klastrów. Istnieje ryzyko, że taka analiza może okazać się zbyt skomplikowana i dać jedynie ograniczoną liczbę istotnych wniosków.

Drugim sposobem jest przeprowadzenie na danych procesu ekstrakcji wzorców częstych. Pozwoli to na wyłonienie wartości atrybutów często występujących wspólnie w czasie wypadków. Może byś to źródłem niezwykle ciekawych wniosków. Należy wziąć pod uwagę, ze taka analiza jest bardzo intensywna obliczeniowo i może być trudna do przeprowadzenia na całości danych, należy wtedy rozważyć możliwość przeprowadzenia kilku analiz na podzbiorze danych i połączenie pośrednich wyników analiz w wynik całościowy.