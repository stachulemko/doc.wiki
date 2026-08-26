```
Jak duża jest ta liczba?

Rozmiar tej liczby (wskaźnika) zależy bezpośrednio od tego, jakiego systemu i procesora używasz:

    W architekturze 64-bitowej (x86-64, na której piszesz):

    Wskaźnik to 64-bitowa liczba (zajmuje 8 bajtów na stosie, czyli QWORD). Taka liczba jest gigantyczna — pozwala na ponumerowanie aż 18 trylionów bajtów pamięci RAM.

    W starszej architekturze 32-bitowej (x86):

    Wskaźnik to 32-bitowa liczba (zajmuje 4 bajty na stosie, czyli DWORD). Maksymalna liczba, jaką można w niej zapisać, to około 4,2 miliarda. Właśnie dlatego stare systemy operacyjne (jak 32-bitowy Windows XP) nie potrafiły obsłużyć więcej niż 4 GB pamięci RAM — po prostu brakowało im numerów do oznaczania kolejnych bajtów!
```

```
odjmuje miejsce od rspi poniewaz stack mozna powiedziec rosnie do gory nogami dlatego odjmuje bajty jezlei chemy zarezerowac memory w stacku dal fuckji i wskanziki do heap tez sa przehcowywane w stacku !
```