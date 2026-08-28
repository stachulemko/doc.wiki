##zaletry double liffting
```
Główną zaletą podwójnego buforowania jest przerzucenie najtrudniejszych, niskopoziomowych zadań związanych z optymalizacją sprzętową bezpośrednio na jądro Linuksa, które posiada globalny obraz obciążenia całej maszyny. Choć trzymanie tej samej strony w Shared Buffers i OS Cache wydaje się marnotrawstwem RAM-u, architektura ta daje kilka potężnych korzyści.

    Mechanizm "miękkiego lądowania" (Soft Eviction): Kiedy algorytm silnika bazy wyrzuca węzeł z własnej puli (np. brakuje miejsca w zaalokowanych 4 GB), strona ta zazwyczaj nadal leży w buforze systemowym. Jeśli kolejne zapytanie znów o nią poprosi, kernel zwróci ją w ułamku milisekundy z RAM-u, ratując bazę przed uderzeniem w fizyczny dysk.

    Agresywny Read-Ahead (Czytanie wyprzedzające): Linux stale analizuje wzorce zapytań o pliki .bin. Jeśli zauważy sekwencyjny odczyt (np. skanowanie całej tabeli), system asynchronicznie i w tle wczyta kolejne kilkadziesiąt stron do OS Cache, zanim Twój kod w ogóle wywoła funkcję czytającą. Zbudowanie tak wydajnego prefetchingu we własnym kodzie w C jest niezwykle trudne.

    Łączenie zapisów (I/O Coalescing): Gdy modyfikujesz strony, trafiają one do OS Cache jako "brudne" (dirty). Jądro potrafi zebrać dziesiątki rozsianych w czasie, małych operacji modyfikacji na sąsiadujących stronach i zrzucić je na dysk jako jedną, masywną i ciągłą operację zapisu fizycznego, drastycznie odciążając kontroler SSD/NVMe.

    Płynne zarządzanie pamięcią: Pamięć zaalokowana przez bazę z góry jest sztywna. Pamięć w OS Cache jest elastyczna. Jeśli na serwerze uruchomisz inny proces (np. skrypt robiący zrzut zapasowy), Linux płynnie zabierze część OS Cache, zapobiegając błędom braku pamięci (OOM), a po zakończeniu backupu z powrotem odda tę przestrzeń na buforowanie plików.

    Prostszy kod silnika: Omijanie jądra i samodzielne pisanie na dysk wymaga perfekcyjnego wyrównywania buforów (memory alignment) do fizycznych sektorów nośnika, zarządzania kolejkami sprzętowymi i obsługi asynchronicznego I/O. Poleganie na systemie zdejmuje ten ciężar z programisty.
```