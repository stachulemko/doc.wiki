##zaletry double liffting
```
Główną zaletą podwójnego buforowania jest przerzucenie najtrudniejszych, niskopoziomowych zadań związanych z optymalizacją sprzętową bezpośrednio na jądro Linuksa, które posiada globalny obraz obciążenia całej maszyny. Choć trzymanie tej samej strony w Shared Buffers i OS Cache wydaje się marnotrawstwem RAM-u, architektura ta daje kilka potężnych korzyści.

    Mechanizm "miękkiego lądowania" (Soft Eviction): Kiedy algorytm silnika bazy wyrzuca węzeł z własnej puli (np. brakuje miejsca w zaalokowanych 4 GB), strona ta zazwyczaj nadal leży w buforze systemowym. Jeśli kolejne zapytanie znów o nią poprosi, kernel zwróci ją w ułamku milisekundy z RAM-u, ratując bazę przed uderzeniem w fizyczny dysk.

    Agresywny Read-Ahead (Czytanie wyprzedzające): Linux stale analizuje wzorce zapytań o pliki .bin. Jeśli zauważy sekwencyjny odczyt (np. skanowanie całej tabeli), system asynchronicznie i w tle wczyta kolejne kilkadziesiąt stron do OS Cache, zanim Twój kod w ogóle wywoła funkcję czytającą. Zbudowanie tak wydajnego prefetchingu we własnym kodzie w C jest niezwykle trudne.

    Łączenie zapisów (I/O Coalescing): Gdy modyfikujesz strony, trafiają one do OS Cache jako "brudne" (dirty). Jądro potrafi zebrać dziesiątki rozsianych w czasie, małych operacji modyfikacji na sąsiadujących stronach i zrzucić je na dysk jako jedną, masywną i ciągłą operację zapisu fizycznego, drastycznie odciążając kontroler SSD/NVMe.

    Płynne zarządzanie pamięcią: Pamięć zaalokowana przez bazę z góry jest sztywna. Pamięć w OS Cache jest elastyczna. Jeśli na serwerze uruchomisz inny proces (np. skrypt robiący zrzut zapasowy), Linux płynnie zabierze część OS Cache, zapobiegając błędom braku pamięci (OOM), a po zakończeniu backupu z powrotem odda tę przestrzeń na buforowanie plików.

    Prostszy kod silnika: Omijanie jądra i samodzielne pisanie na dysk wymaga perfekcyjnego wyrównywania buforów (memory alignment) do fizycznych sektorów nośnika, zarządzania kolejkami sprzętowymi i obsługi asynchronicznego I/O. Poleganie na systemie zdejmuje ten ciężar z programisty.
```


## Architektura pamięci: Double Buffering

Architektura podwójnego buforowania (Shared Buffers + OS Page Cache) deleguje niskopoziomowe zarządzanie sprzętem i pamięcią bezpośrednio do jądra Linuksa. 

Mimo redundancji danych w RAM, podejście to oferuje kluczowe korzyści wydajnościowe i architektoniczne:

---

### 1. Miękkie lądowanie (*Soft Eviction*)
* **Problem:** Własny bufor silnika ma sztywny limit pamięci (np. `shared_buffers`). Usunięcie strony z powodu braku miejsca zazwyczaj oznacza kosztowny odczyt z dysku przy kolejnym zapytaniu.
* **Rozwiązanie:** Wyrzucona strona wciąż rezyduje w systemowym **Page Cache**. Ponowny odczyt przez silnik jest realizowany bezpośrednio z RAM jądra w mikrosekundy, bez fizycznego uderzenia w nośnik SSD/HDD.

---

### 2. Agresywny prefetching (*Read-Ahead*)
* Jądro analizuje wzorce odczytu plików binarnych w czasie rzeczywistym.
* Przy wykryciu skanowania sekwencyjnego (np. pełny skan tabeli lub przejście liści B-Tree), Linux asynchronicznie ładuje kolejne bloki do pamięci podręcznej wyprzedzająco, eliminując opóźnienia I/O.

---

### 3. Łączenie operacji zapisu (*I/O Coalescing*)
* Zmodyfikowane strony trafiają do bufora jądra jako **brudne** (*dirty pages*).
* Kernel agreguje małe, rozproszone operacje zapisu na sąsiadujących blokach i wykonuje jeden, ciągły zapis sekwencyjny na dysk, drastycznie zmniejszając narzut na kontroler pamięci masowej.

---

### 4. Dynamiczna gospodarka pamięcią
* **Pula bazy:** Statyczna alokacja pamięci ze stałym rozmiarem.
* **OS Cache:** Elastyczny bufor operujący na zasadzie *"wolny RAM to zmarnowany RAM"*.
* W przypadku skokowego zapotrzebowania na pamięć przez inne procesy systemowe, Linux automatycznie i bezkolizyjnie redukuje rozmiar Page Cache, zapobiegając błędom braku pamięci (**OOM Killer**).

---

### 5. Uproszczenie implementacji silnika
* Pełne ominięcie jądra (`O_DIRECT`) wymagałoby:
  * Ręcznego wyrównywania buforów w pamięci (*memory alignment*) do fizycznych sektorów (np. 512B / 4096B).
  * Samodzielnego zarządzania kolejkami asynchronicznymi (np. `io_uring` / `libaio`).
  * Ręcznej implementacji zaawansowanych polityk ewikcji i prefetchingu.
* Integracja z mechanizmami jądra pozwala zachować prostszą, bardziej niezawodną bazę kodu w C.