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

<img width="1378" height="254" alt="image" src="https://github.com/user-attachments/assets/987f6185-52bf-4c85-ade6-fb27f19a8287" />



<img width="1459" height="603" alt="image" src="https://github.com/user-attachments/assets/0f4271c6-f6fb-4a1c-9266-884b43b8f499" />

