```
uper pytanie 👍
To jest dokładnie serce wątków w Linuksie.
Wyjaśnię każde pole bardzo prosto, po kolei.

Pełna deklaracja
int pthread_create(
    pthread_t* thread,
    const pthread_attr_t* attr,
    void* (*start_routine)(void*),
    void* arg
);

1️⃣ pthread_t* thread

👉 gdzie Linux zapisze ID wątku

pthread_t = „uchwyt / identyfikator wątku”

pthread_t* = wskaźnik, bo funkcja musi coś zapisać

📌 Po wywołaniu:

pthread_t t;
pthread_create(&t, ...);


➡️ t reprezentuje nowy wątek

Używany potem do:

pthread_join(t, ...);
pthread_kill(t, ...);

2️⃣ const pthread_attr_t* attr

👉 atrybuty wątku (opcjonalne)

Najczęściej:

nullptr


Ale można ustawić:

rozmiar stacka

priorytet

czy wątek jest detached

affinity CPU

Przykład:

pthread_attr_t attr;
pthread_attr_init(&attr);
pthread_attr_setstacksize(&attr, 1024 * 1024);


📌 const → pthread_create tylko czyta

3️⃣ void* (*start_routine)(void*)

👉 funkcja, która ma się wykonać w nowym wątku

To jest wskaźnik na funkcję.

Czytamy to tak:

„wskaźnik na funkcję, która:

bierze void*

zwraca void*”

Przykład:

void* worker(void* arg);


➡️ Linux uruchomi:

worker(arg);


w nowym wątku

4️⃣ void* arg

👉 argument przekazany do funkcji wątku

przekazywany 1 do 1 do start_routine

może być:

nullptr

wskaźnik do struktury

wskaźnik do obiektu

wskaźnik do czegokolwiek

Przykład:

Data d{42};
pthread_create(&t, nullptr, worker, &d);

🔁 Jak to się łączy w całość?
pthread_create(&t, nullptr, worker, &d);


Linux robi logicznie:

// w nowym wątku:
worker(&d);
```
