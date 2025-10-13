## Cache (buforowanie) to mechanizm, dzięki któremu Linux przyspiesza dostęp do danych
```
Rodzaje cache w Linuxie
Page Cache

Buforuje zawartość plików z dysku (np. gdy otwierasz plik tekstowy).

Dzięki temu kolejne odczyty tego pliku są błyskawiczne.

Dotyczy prawie wszystkich operacji na plikach.

Dentry i inode cache

Buforuje informacje o strukturze systemu plików (ścieżki, nazwy plików, metadane).

Przyspiesza operacje typu ls, cd, open().

Buffer Cache

Buforuje bloki danych na poziomie urządzenia (np. dysku).

Używane przy niskopoziomowych operacjach I/O.
```