# Notatki Architektoniczne: Kolejność Zdarzeń, Modele Pamięci i Struktury Danych w C/C++

Kompendium wiedzy inżynierskiej dotyczące projektowania struktur danych pod kątem wydajności ($O(1)$), zarządzania hierarchią pamięci oraz kompromisów architektonicznych.

---

## 1. Wyznaczanie Relacji Kolejności (Order Maintenance)

### Istota problemu
W strumieniu danych, w którym każda nowa wartość jest nowsza od wszystkich poprzednich, kluczowym wyzwaniem jest weryfikacja relacji „czy element $B$ wystąpił po $A$” bez konieczności kosztownego przeszukiwania sekwencyjnego ($O(N)$).

### Strategie i złożoności
* **Tablica Pozycji (Direct Addressing):**  
  * Traktuje samą wartość liczbową jako bezpośredni indeks w pamięci fizycznej.
  * Zapis, usunięcie oraz sprawdzenie relacji zachodzą w bezwzględnym czasie $O(1)$ dzięki jednokrotnemu odwołaniu do rejestru bazowego.
  * Brak konieczności przesuwania elementów przy usuwaniu: usunięcie polega jedynie na wyczyszczeniu wartości w komórce. Monotoniczność znaczników pozostałych elementów nie ulega zmianie, więc relacje czasowe pozostają nienaruszone.
* **Płaska Tablica Haszująca (Flat Hash Map):**  
  * Stosowana, gdy wartości liczb są rzadkie lub ich zakres uniemożliwia bezpośrednie zaalokowanie tablicy ciągłej.
  * Zapewnia średni czas operacji $O(1)$ przy zużyciu pamięci proporcjonalnym do liczby aktualnie żyjących elementów ($O(K)$), a nie zakresu wartości ($O(\text{MAX})$).
* **Zsuwanie elementów (Shift/Compaction) – kompromis:**  
  * Fizyczne przesuwanie elementów w zwartej tablicy w celu eliminacji dziur narzuca złożoność czasową $O(N)$.
  * Zmniejszenie tego kosztu do $O(\log N)$ wymaga struktur hierarchicznych (np. drzewo Fenwicka, Order Statistic Tree), co uniemożliwia utrzymanie czystego czasu $O(1)$.

---

## 2. Zarządzanie Znacznikiem Czasu (Timestamp Overflow)

### Zjawisko przepełnienia (Overflow)
Gdy monotoniczny licznik czasu rośnie przy każdej operacji, wyczerpuje on zakres typu danych. Wybór szerokości rejestru determinuje architekturę rozwiązania:

* **Szerokość 32-bitowa a Arytmetyka Modularna (Wzorzec TCP Sequence Number):**  
  * Wykorzystuje naturalne zawijanie liczb bez znaku modulo $2^{32}$.
  * Różnica dwóch znaczników zinterpretowana jako wartość ze znakiem pozwala poprawnie określić kierunek osi czasu nawet po przekroczeniu zera.
  * *Krytyczne ograniczenie architektoniczne (Silent Bug):* Różnica wieku między dwoma porównywanymi wpisami nie może przekroczyć $2^{31} - 1$ zdarzeń (~2,14 mld operacji). Pozostawienie w systemie starego elementu dłużej niż to okno prowadzi do inwersji znaku i błędnego wyniku relacji.
* **Szerokość 64-bitowa (`uint64_t`):**  
  * Eliminuje konieczność monitorowania okien ważności i rzutowań logicznych.
  * Przy częstotliwości 1 miliarda operacji na sekundę licznik wyczerpuje się po ponad 580 latach.
  * Na architekturach 64-bitowych (x86-64, AArch64) operacje na słowach 64-bitowych są operacjami natywnymi i nie wprowadzają narzutu cykli procesora.

---

## 3. Skalowanie Przestrzenne i Polityki Cache

### Problem pełnej przestrzeni adresowej
Rezerwacja tablicy bezpośredniej dla pełnego zakresu 32-bitowej liczby całkowitej wymaga alokacji rzędu gigabajtów (16 GB dla $2^{31}$ komórek 8-bajtowych). Prowadzi to do:
* Ryzyka przekroczenia limitu pamięci fizycznej (OOM).
* Marnotrawstwa zasobów, gdy aktywny zbiór roboczy stanowi ułamek procenta zaalokowanej przestrzeni.

### Mechanizmy ograniczenia pamięci (Bounded Memory)
Standardowa biblioteka nie posiada mechanizmu automatycznego ograniczania rozmiaru map haszujących. Gdy bufor nie może rosnąć w nieskończoność, stosuje się dedykowane wzorce:
* **LRU Cache (Least Recently Used):**  
  * Łączy mapę haszującą (szybki dostęp po kluczu) z listą powiązaną (utrzymywanie porządku według ostatniego użycia).
  * Zapewnia stałą, przewidywalną objętość pamięci RAM.
  * Po osiągnięciu zdefiniowanego limitu najstarsze pozycje są eksmitowane (usuwane z pamięci lub asynchronicznie zrzucane do warstwy trwałej / bazy dyskowej).

---

## 4. Porównanie Struktur Pamięciowych: Raw Array vs `std::array` vs `std::vector`

### Segmenty pamięci i zachowanie w runtime
* **Surowa tablica lokalna (`Raw Array na stosie`):**  
  * Umieszczana bezpośrednio w ramce stosu.
  * Obciążona sztywnym limitem stosu (zazwyczaj 1 MB na Windows, 8 MB na Linux).
  * Duże deklaracje tablic lokalnych skutkują natychmiastowym błędem przepełnienia stosu (Stack Overflow).
  * Ulega degradacji do wskaźnika (`array decay`) przy przekazaniu do funkcji, co uniemożliwia weryfikację jej rozmiaru przez kompilator.
* **Tablica statyczna / globalna (Sekcja `.bss`):**  
  * Alokowana w segmencie danych programu bez narzutu na stos i alokator sterty.
  * Strony pamięci są zerowane na poziomie jądra systemu operacyjnego z wykorzystaniem techniki Copy-on-Write (strony fizyczne są mapowane dopiero w chwili faktycznego zapisu).
  * Adres bazowy jest stały i znany na etapie konsolidacji (linkowania), co eliminuje konieczność dereferencji wskaźnika bazowego.
* **Kontener `std::array`:**  
  * Cienki obiektowy wrapper na surową tablicę o zerowym narzucie pamięciowym (`0 B`).
  * Nie podlega degradacji do wskaźnika, zachowuje pełne metadane o rozmiarze i wspiera semantykę wartości.
* **Kontener `std::vector`:**  
  * Alokuje bufor danych wyłącznie na stercie (Heap) i zarządza nim w modelu RAII.
  * Sam obiekt zajmuje na stosie 24 bajty (trzy 64-bitowe wskaźniki: początek bufora, koniec danych, koniec zaalokowanej przestrzeni).
  * Odczyt wymaga dereferencji wskaźnika bazowego, a powiększenie bufora wiąże się z reallokacją i przeniesieniem elementów.

---

## 5. Wytyczne Decyzyjne (Engineering Rules of Thumb)

1. **Gęsty zbiór kluczy o znanym, niewielkim limicie ($\le 10^7$):**  
   Wybierz statyczną tablicę bezpośrednią w sekcji `.bss` ze znacznikiem 64-bitowym. Gwarantuje to maksymalną przepustowość odczytu/zapisu bez alokacji dynamicznej.
2. **Dowolne, rzadkie identyfikatory bez limitu:**  
   Wybierz płaską mapę haszującą (`flat hash map`), minimalizując zużycie pamięci do rozmiaru zbioru roboczego.
3. **Klucze rzadkie z twardym rygorem pamięciowym:**  
   Zastosuj strukturę typu Bounded LRU Cache, która odcina nadmiarowe wpisy i zapobiega wyciekom pamięci.
4. **Zmienna liczba elementów znana dopiero w runtime:**  
   Zastosuj dynamiczny bufor na stercie (`std::vector`), chroniący przestrzeń stosu przed przepełnieniem.