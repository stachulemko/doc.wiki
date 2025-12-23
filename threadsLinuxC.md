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
--------------------------------------------------------
pthread_create
int pthread_create(
    pthread_t* thread,
    const pthread_attr_t* attr,
    void* (*start_routine)(void*),
    void* arg
);


➡️ tworzy i uruchamia wątek
➡️ start_routine(arg) zaczyna się wykonywać natychmiast

pthread_exit
void pthread_exit(void* retval);


➡️ kończy bieżący wątek
➡️ zwraca wartość do pthread_join

pthread_join
int pthread_join(pthread_t thread, void** retval);


➡️ czeka aż wątek się zakończy
➡️ zwalnia zasoby wątku

pthread_detach
int pthread_detach(pthread_t thread);


➡️ ustawia wątek jako samoczyszczący się
➡️ NIE czekasz na zakończenie

pthread_self
pthread_t pthread_self(void);


➡️ zwraca ID bieżącego wątku (pthread)

pthread_equal
int pthread_equal(pthread_t t1, pthread_t t2);


➡️ porównuje dwa pthread_t

🔹 2️⃣ Atrybuty wątku (pthread_attr_*)
pthread_attr_init / destroy
pthread_attr_init(&attr);
pthread_attr_destroy(&attr);

pthread_attr_setstacksize
pthread_attr_setstacksize(&attr, size_t size);


➡️ ustawia rozmiar stacka wątku

pthread_attr_setdetachstate
pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);


➡️ wątek od razu detached

🔹 3️⃣ Mutex (blokady)
pthread_mutex_init / destroy
pthread_mutex_init(&m, NULL);
pthread_mutex_destroy(&m);

pthread_mutex_lock / unlock
pthread_mutex_lock(&m);
pthread_mutex_unlock(&m);


➡️ ochrona sekcji krytycznej

pthread_mutex_trylock
pthread_mutex_trylock(&m);


➡️ próbuje zablokować (nie czeka)

🔹 4️⃣ Condition Variable (czekanie)
pthread_cond_init / destroy
pthread_cond_init(&cv, NULL);
pthread_cond_destroy(&cv);

pthread_cond_wait
pthread_cond_wait(&cv, &mutex);


➡️ zwalnia mutex
➡️ usypia wątek
➡️ po sygnale blokuje mutex z powrotem

pthread_cond_signal
pthread_cond_signal(&cv);


➡️ budzi jeden wątek

pthread_cond_broadcast
pthread_cond_broadcast(&cv);


➡️ budzi wszystkie czekające wątki

🔹 5️⃣ Synchronizacja niskopoziomowa
pthread_barrier_*
pthread_barrier_init(&b, NULL, N);
pthread_barrier_wait(&b);


➡️ czeka aż N wątków dotrze do punktu

pthread_rwlock_*
pthread_rwlock_rdlock(&rw);
pthread_rwlock_wrlock(&rw);


➡️ wielu czytelników / jeden pisarz

🔹 6️⃣ Thread Local Storage (TLS)
pthread_key_create
pthread_key_create(&key, destructor);

pthread_setspecific / getspecific
pthread_setspecific(key, value);
pthread_getspecific(key);


➡️ dane prywatne dla wątku

🔹 7️⃣ Sygnały i kontrola
pthread_kill
pthread_kill(thread, SIGUSR1);


➡️ wysyła sygnał do konkretnego wątku

pthread_cancel ⚠️
pthread_cancel(thread);


➡️ próbuje anulować wątek
❌ ryzykowne

pthread_testcancel
pthread_testcancel();


➡️ punkt anulowania

🔹 8️⃣ Planowanie (zaawansowane)
pthread_setschedparam
pthread_setschedparam(thread, SCHED_FIFO, &param);


➡️ ustawia politykę schedulera

pthread_setaffinity_np
pthread_setaffinity_np(thread, sizeof(cpu_set_t), &cpuset);


➡️ przypisuje wątek do CPU

🔹 9️⃣ Debug / info
Kernel TID
syscall(SYS_gettid);

CLI
ps -T -p PID
htop   # Show threads

```
