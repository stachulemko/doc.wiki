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
-----------------------------------------------


<html><head></head><body><p>Jasne 👍<br>Zrobimy <strong>kilka bardzo prostych, „życiowych” przykładów użycia danych w wątkach pthread</strong>, tak żebyś <strong>zobaczył różne wzorce</strong>, a nie tylko jeden.</p><p>Każdy przykład = <strong>konkretny cel + minimalny kod + co z tego wynika</strong>.</p><hr><h1>🧵 PRZYKŁADY UŻYCIA DANYCH W WĄTKACH (pthread)</h1><hr><h2>🟢 1️⃣ Każdy wątek dostaje WŁASNE dane (bez mutexa)</h2><h3>Cel</h3><p>Każdy wątek liczy coś <strong>niezależnie</strong>.</p><pre><code class="language-cpp">#include &lt;pthread.h&gt;
#include &lt;iostream&gt;

struct Args {
    int id;
};

void* worker(void* arg) {
    Args* a = (Args*)arg;
    std::cout &lt;&lt; "Wątek " &lt;&lt; a-&gt;id &lt;&lt; "\n";
    return nullptr;
}

int main() {
    pthread_t t[3];
    Args args[3];

    for (int i = 0; i &lt; 3; i++) {
        args[i].id = i;
        pthread_create(&amp;t[i], nullptr, worker, &amp;args[i]);
    }

    for (int i = 0; i &lt; 3; i++)
        pthread_join(t[i], nullptr);
}
</code></pre><h3>Co tu widzisz?</h3><p>✔ dane są na stacku <code>main</code><br>✔ każdy wątek ma własne <code>Args</code><br>✔ brak współdzielenia → brak mutexa</p><hr><h2>🟢 2️⃣ Wspólne dane + mutex (klasyka)</h2><h3>Cel</h3><p>Kilka wątków modyfikuje <strong>jedną wspólną zmienną</strong>.</p><pre><code class="language-cpp">#include &lt;pthread.h&gt;
#include &lt;iostream&gt;

pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

struct Shared {
    int counter;
};

void* worker(void* arg) {
    Shared* s = (Shared*)arg;

    pthread_mutex_lock(&amp;m);
    s-&gt;counter++;
    pthread_mutex_unlock(&amp;m);

    return nullptr;
}

int main() {
    Shared s{0};
    pthread_t t[5];

    for (int i = 0; i &lt; 5; i++)
        pthread_create(&amp;t[i], nullptr, worker, &amp;s);

    for (int i = 0; i &lt; 5; i++)
        pthread_join(t[i], nullptr);

    std::cout &lt;&lt; "counter = " &lt;&lt; s.counter &lt;&lt; "\n";
}
</code></pre><h3>Wniosek</h3><p>❌ bez mutexa → zły wynik<br>✔ mutex chroni wspólne dane</p><hr><h2>🟢 3️⃣ Dane na HEAPIE, używane przez wątki</h2><h3>Cel</h3><p>Wspólna struktura na heapie (typowe w systemach).</p><pre><code class="language-cpp">#include &lt;pthread.h&gt;
#include &lt;iostream&gt;

pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;

struct Shared {
    int value;
};

void* worker(void* arg) {
    Shared* s = (Shared*)arg;

    pthread_mutex_lock(&amp;m);
    s-&gt;value += 10;
    pthread_mutex_unlock(&amp;m);

    return nullptr;
}

int main() {
    Shared* s = new Shared{0};
    pthread_t t1, t2;

    pthread_create(&amp;t1, nullptr, worker, s);
    pthread_create(&amp;t2, nullptr, worker, s);

    pthread_join(t1, nullptr);
    pthread_join(t2, nullptr);

    std::cout &lt;&lt; s-&gt;value &lt;&lt; "\n";
    delete s;
}
</code></pre><hr><h2>🟢 4️⃣ Producer → Consumer (cond var, minimum)</h2><h3>Cel</h3><p>Jeden wątek produkuje dane, drugi je odbiera.</p><pre><code class="language-cpp">#include &lt;pthread.h&gt;
#include &lt;iostream&gt;

pthread_mutex_t m = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t cv = PTHREAD_COND_INITIALIZER;
int data = 0;
bool ready = false;

void* producer(void*) {
    pthread_mutex_lock(&amp;m);
    data = 42;
    ready = true;
    pthread_cond_signal(&amp;cv);
    pthread_mutex_unlock(&amp;m);
    return nullptr;
}

void* consumer(void*) {
    pthread_mutex_lock(&amp;m);
    while (!ready)
        pthread_cond_wait(&amp;cv, &amp;m);

    std::cout &lt;&lt; "Odebrane: " &lt;&lt; data &lt;&lt; "\n";
    pthread_mutex_unlock(&amp;m);
    return nullptr;
}

int main() {
    pthread_t p, c;
    pthread_create(&amp;c, nullptr, consumer, nullptr);
    pthread_create(&amp;p, nullptr, producer, nullptr);

    pthread_join(p, nullptr);
    pthread_join(c, nullptr);
}
</code></pre><hr><h2>🟢 5️⃣ Przekazywanie wyniku z wątku (<code>pthread_join</code>)</h2><h3>Cel</h3><p>Wątek liczy wynik i oddaje go.</p><pre><code class="language-cpp">#include &lt;pthread.h&gt;
#include &lt;iostream&gt;

void* worker(void*) {
    int* result = new int(123);
    return result;
}

int main() {
    pthread_t t;
    void* ret;

    pthread_create(&amp;t, nullptr, worker, nullptr);
    pthread_join(t, &amp;ret);

    int* value = (int*)ret;
    std::cout &lt;&lt; *value &lt;&lt; "\n";
    delete value;
}
</code></pre><p>⚠️ heap → main sprząta</p><hr><h2>🧠 JAK WYBRAĆ WZORZEC?</h2>
Sytuacja | Wzorzec
-- | --
Brak współdzielenia | osobne dane
Wspólna zmienna | mutex
Wiele zadań | thread pool
Kolejka | cond var
Wynik z wątku | join + return

<hr><h2>TL;DR</h2><ul><li><p>✔ wątki mogą używać danych na stacku <code>main</code></p></li><li><p>✔ heap jest wspólny</p></li><li><p>✔ mutex chroni dane</p></li><li><p>❌ brak synchronizacji = UB</p></li><li><p>❌ <code>delete</code> w wątku bez umowy = crash</p></li></ul><hr><p>Jeśli chcesz, następne dobre kroki:</p><ul><li><p><strong>pełny producer–consumer (queue)</strong></p></li><li><p><strong>thread pool na pthread</strong></p></li><li><p><strong>typowe bugi (race, deadlock)</strong></p></li><li><p><strong>jak Linux planuje te wątki</strong></p></li></ul><p>Napisz, co robimy dalej 👌</p></body></html>