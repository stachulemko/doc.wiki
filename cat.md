### uzywanie cat
## gdy nazwa pliku nie jest odpowiednia nie poprawna(oznacza cos innego)
```
1. Użycie ścieżki względnej lub bezwzględnej (poprzez wskazanie ścieżki pliku)
Możesz podać nazwę pliku z jej pełną ścieżką, poprzedzając ją ./, co oznacza "bieżący katalog". Przykład:

bash
Kopiuj
cat ./-plik.txt
Dzięki temu terminal rozpozna, że nie chodzi o opcję, ale o nazwę pliku.

2. Użycie -- (dwa myślniki)
Większość narzędzi w systemie Linux rozpoznaje -- jako koniec opcji. Po użyciu -- terminal nie będzie traktował niczego, co następuje po nim, jako opcję.

Przykład:

bash
Kopiuj
cat -- -plik.txt
3. Zastosowanie pełnej ścieżki z ukośnikiem
Jeśli masz pełną ścieżkę do pliku, użyj jej bezpośrednio:

bash
Kopiuj
cat /ścieżka/do/-plik.txt
```