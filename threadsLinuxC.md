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
Super — poniżej masz **kompletną, praktyczną ściągę pthreads** 📌
To jest **zestaw wszystkich najważniejszych funkcji (komend)**, **co robią** i **kiedy ich używać**.
Dokładnie to, czego się używa w realnym kodzie na Linuksie.

---

# 🧵 PTHREADS – KOMPLETNA ŚCIĄGA (Linux)

---

## 🔹 1️⃣ Tworzenie i kończenie wątku

### `pthread_create`

```c
int pthread_create(
    pthread_t* thread,
    const pthread_attr_t* attr,
    void* (*start_routine)(void*),
    void* arg
);
```

➡️ **tworzy i uruchamia wątek**
➡️ `start_routine(arg)` zaczyna się wykonywać natychmiast

---

### `pthread_exit`

```c
void pthread_exit(void* retval);
```

➡️ kończy **bieżący wątek**
➡️ zwraca wartość do `pthread_join`

---

### `pthread_join`

```c
int pthread_join(pthread_t thread, void** retval);
```

➡️ **czeka aż wątek się zakończy**
➡️ **zwalnia zasoby wątku**

---

### `pthread_detach`

```c
int pthread_detach(pthread_t thread);
```

➡️ ustawia wątek jako **samoczyszczący się**
➡️ **NIE czekasz** na zakończenie

---

### `pthread_self`

```c
pthread_t pthread_self(void);
```

➡️ zwraca ID bieżącego wątku (pthread)

---

### `pthread_equal`

```c
int pthread_equal(pthread_t t1, pthread_t t2);
```

➡️ porównuje dwa `pthread_t`

---

## 🔹 2️⃣ Atrybuty wątku (`pthread_attr_*`)

### `pthread_attr_init / destroy`

```c
pthread_attr_init(&attr);
pthread_attr_destroy(&attr);
```

---

### `pthread_attr_setstacksize`

```c
pthread_attr_setstacksize(&attr, size_t size);
```

➡️ ustawia rozmiar stacka wątku

---

### `pthread_attr_setdetachstate`

```c
pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
```

➡️ wątek od razu detached

---

## 🔹 3️⃣ Mutex (blokady)

### `pthread_mutex_init / destroy`

```c
pthread_mutex_init(&m, NULL);
pthread_mutex_destroy(&m);
```

---

### `pthread_mutex_lock / unlock`

```c
pthread_mutex_lock(&m);
pthread_mutex_unlock(&m);
```

➡️ ochrona sekcji krytycznej

---

### `pthread_mutex_trylock`

```c
pthread_mutex_trylock(&m);
```

➡️ próbuje zablokować (nie czeka)

---

## 🔹 4️⃣ Condition Variable (czekanie)

### `pthread_cond_init / destroy`

```c
pthread_cond_init(&cv, NULL);
pthread_cond_destroy(&cv);
```

---

### `pthread_cond_wait`

```c
pthread_cond_wait(&cv, &mutex);
```

➡️ zwalnia mutex
➡️ usypia wątek
➡️ po sygnale **blokuje mutex z powrotem**

---

### `pthread_cond_signal`

```c
pthread_cond_signal(&cv);
```

➡️ budzi **jeden** wątek

---

### `pthread_cond_broadcast`

```c
pthread_cond_broadcast(&cv);
```

➡️ budzi **wszystkie** czekające wątki

---

## 🔹 5️⃣ Synchronizacja niskopoziomowa

### `pthread_barrier_*`

```c
pthread_barrier_init(&b, NULL, N);
pthread_barrier_wait(&b);
```

➡️ czeka aż N wątków dotrze do punktu

---

### `pthread_rwlock_*`

```c
pthread_rwlock_rdlock(&rw);
pthread_rwlock_wrlock(&rw);
```

➡️ wielu czytelników / jeden pisarz

---

## 🔹 6️⃣ Thread Local Storage (TLS)

### `pthread_key_create`

```c
pthread_key_create(&key, destructor);
```

### `pthread_setspecific / getspecific`

```c
pthread_setspecific(key, value);
pthread_getspecific(key);
```

➡️ dane prywatne dla wątku

---

## 🔹 7️⃣ Sygnały i kontrola

### `pthread_kill`

```c
pthread_kill(thread, SIGUSR1);
```

➡️ wysyła sygnał do konkretnego wątku

---

### `pthread_cancel` ⚠️

```c
pthread_cancel(thread);
```

➡️ próbuje anulować wątek
❌ ryzykowne

---

### `pthread_testcancel`

```c
pthread_testcancel();
```

➡️ punkt anulowania

---

## 🔹 8️⃣ Planowanie (zaawansowane)

### `pthread_setschedparam`

```c
pthread_setschedparam(thread, SCHED_FIFO, &param);
```

➡️ ustawia politykę schedulera

---

### `pthread_setaffinity_np`

```c
pthread_setaffinity_np(thread, sizeof(cpu_set_t), &cpuset);
```

➡️ przypisuje wątek do CPU

---

## 🔹 9️⃣ Debug / info

### Kernel TID

```c
syscall(SYS_gettid);
```

### CLI

```bash
ps -T -p PID
htop   # Show threads
```

---

# 🧠 ZŁOTA ZASADA pthread

* ✔ **create → run → exit**
* ✔ **join ALBO detach**
* ❌ brak join/detach = leak
* ❌ brak mutexa = race

---

## TL;DR

* pthreads to **niski poziom**
* wszystko jest jawne
* kernel widzi wątki jako taski
* **thread pool > milion wątków**

---

Jeśli chcesz, następnym krokiem możemy:

* napisać **pełny thread pool**
* zrobić **ściągę tylko mutex/cond**
* przeanalizować **deadlock krok po kroku**
* porównać **pthread vs C++ std::thread**

Powiedz 👍
