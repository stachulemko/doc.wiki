### exercise with list comprehention 
Z pomocą listy składanej stwórz nową tablicę nowa na podstawie tablicy liczby. nowa ma się składać z całkowitych części nieujemnych liczb tablicy liczby. Wskazówka: liczbę rzeczywistą możemy zaokrąglić do całkowitej za pomocą **int()**, np.: int(4.3) da nam 4.
```
liczby = [34.6, -203.4, 44.9, 68.3, -12.2, 44.6, 12.7]

nowa = [liczba for liczba in liczby if liczba >=0]

print(nowa)

Output:
[34.6, 44.9, 68.3, 44.6, 12.7]
```