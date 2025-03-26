```
find suzka we wszytkich pod katalgach 

opcje:
Polecenie find umożliwia filtrowanie wyników według różnych typów plików dzięki opcji -type. Oto kilka przykładów różnych wartości, które możesz użyć:

-type f – regularne pliki (files).

-type d – katalogi (directories).

-type l – dowiązania symboliczne (symlinks).

-type c – urządzenia znakowe (character devices).

-type b – urządzenia blokowe (block devices).

-type p – potoki nazwane (FIFO, czyli named pipes).

-type s – gniazda (sockets).

Przykładowo, jeśli chcesz znaleźć wszystkie katalogi w bieżącym katalogu (wraz z podkatalogami), użyj:

1 -- find . -type d
2 -- find . -type f -user bandit7 -group bandit6 -size 33c



```
