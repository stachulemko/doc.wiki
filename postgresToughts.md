<html><head></head><body><h1>PostgreSQL: btree, MVCC i martwe krotki</h1>
<p>Notatki z rozmowy o tym, jak Postgres oznacza martwe krotki, dlaczego indeksy rosną
przy UPDATE i dlaczego btree nie wie nic o widoczności wierszy.</p>
<p>Wersje: uwagi dotyczą PostgreSQL 13–17, przy nowszych zmianach zaznaczono wersję.</p>
<hr>
<h2>Spis treści</h2>
<ol>
<li><a href="#1-jak-postgres-oznacza-martwe-krotki-w-indeksie">Jak Postgres oznacza martwe krotki w indeksie?</a></li>
<li><a href="#2-czy-update-kolumny-bez-indeksu-rusza-wszystkie-indeksy">Czy UPDATE kolumny bez indeksu rusza wszystkie indeksy?</a></li>
<li><a href="#3-czy-indeks-jest-aktualizowany-przy-ka%C5%BCdym-update">Czy indeks jest „aktualizowany" przy każdym UPDATE?</a></li>
<li><a href="#4-czy-stare-transakcje-korzystaj%C4%85-z-indeksu-dla-starych-warto%C5%9Bci">Czy stare transakcje korzystają z indeksu dla starych wartości?</a></li>
<li><a href="#5-czy-w-btree-s%C4%85-xmin-i-xmax">Czy w btree są xmin i xmax?</a></li>
<li><a href="#6-czy-btree-trzyma-liczniki-wyst%C4%85pie%C5%84-warto%C5%9Bci">Czy btree trzyma liczniki wystąpień wartości?</a></li>
<li><a href="#7-co-btree-potrafi-filtrowa%C4%87-a-czego-nie">Co btree potrafi filtrować, a czego nie?</a></li>
<li><a href="#8-czy-skan-wchodzi-tylko-w-ga%C5%82%C4%85%C5%BA-z-szukan%C4%85-warto%C5%9Bci%C4%85">Czy skan wchodzi tylko w gałąź z szukaną wartością?</a></li>
<li><a href="#9-dlaczego-nie-licznik-i-mapa-martwych-krotek-zamiast-tid-%C3%B3w">Dlaczego nie licznik i mapa martwych krotek zamiast TID-ów?</a></li>
<li><a href="#%C5%9Bci%C4%85ga">Ściąga</a></li>
<li><a href="#zapytania-diagnostyczne">Zapytania diagnostyczne</a></li>
<li><a href="#%C5%BAr%C3%B3d%C5%82a">Źródła</a></li>
</ol>
<hr>
<h2>1. Jak Postgres oznacza martwe krotki w indeksie?</h2>
<p><strong>Nie ma żadnego trwałego znacznika.</strong> Krotka indeksowa nie zna widoczności. Są tylko
dwie rzeczy: ulotna podpowiedź <code>LP_DEAD</code> i pełny skan indeksu przez VACUUM.</p>
<h3>Sterta (heap) — tam jest prawda</h3>
<p>Martwa krotka to taka, której <code>xmax</code> jest zacommitowany i <strong>starszy niż <code>OldestXmin</code></strong>.
Podczas <code>heap_page_prune</code> (opportunistic pruning przy okazji zwykłego odczytu strony)
treść krotki jest usuwana, a jej line pointer dostaje stan <code>LP_DEAD</code> — sam wskaźnik
zostaje, bo indeksy wciąż wskazują na niego przez TID. Dopiero VACUUM zamieni go
w <code>LP_UNUSED</code>.</p>
<h3>Indeks — hint bit LP_DEAD (<code>kill_prior_tuple</code>)</h3>
<ol>
<li>Skan indeksu zwraca TID, executor idzie do sterty.</li>
<li>Stwierdza, że krotka jest martwa <strong>dla wszystkich</strong> transakcji.</li>
<li>Ustawia <code>scan-&gt;kill_prior_tuple = true</code>.</li>
<li>Przy następnym <code>btgettuple</code> btree ustawia na tym ItemId flagę <code>LP_DEAD</code>
(<code>ItemIdMarkDead</code>) i podnosi <code>BTP_HAS_GARBAGE</code> w <code>BTPageOpaqueData</code>.</li>
</ol>
<p>Cechy tego mechanizmu:</p>
<ul>
<li>to <strong>hint, nie WAL-logowany</strong> — strona brudzona przez <code>MarkBufferDirtyHint</code>, więc
flaga może zniknąć po crashu albo przy wyrzuceniu strony z cache,</li>
<li><strong>nie działa na standby</strong> (nie da się tam bezpiecznie policzyć globalnego xmin),</li>
<li>wpis nadal fizycznie zajmuje miejsce; jest tylko pomijany przy kolejnych skanach.</li>
</ul>
<p>Realne sprzątanie następuje dopiero przy groźbie splitu strony:
<code>_bt_vacuum_one_page()</code> usuwa wszystkie <code>LP_DEAD</code> z tej jednej strony. Od PG 14 doszły
<em>simple index deletion</em> i <em>bottom-up index deletion</em> (<code>_bt_bottomupdel_pass</code>), które
przy podejrzeniu version churn sprawdzają dodatkowo sąsiednie wersje przez
<code>table_index_delete_tuples()</code>.</p>
<h3>VACUUM — brute force, bez żadnych znaczników</h3>
<p>VACUUM <strong>nie korzysta</strong> z <code>LP_DEAD</code> w indeksie do znajdowania wpisów:</p>
<ol>
<li><strong>Faza 1</strong> — skan sterty, zbieranie TID-ów martwych krotek do struktury w pamięci
(do PG 16 tablica <code>ItemPointerData</code>, limit <code>maintenance_work_mem</code> i 1 GB;
od PG 17 <code>TidStore</code> oparty na radix tree, znacznie oszczędniejszy).</li>
<li><strong>Faza 2</strong> — <code>index_bulk_delete</code> dla <strong>każdego</strong> indeksu. Btree robi <code>btvacuumscan</code>:
liniowy przelot po wszystkich stronach liścia, dla każdego wpisu callback
<code>lazy_tid_reaped</code> sprawdza, czy jego TID jest na liście.</li>
<li><strong>Faza 3</strong> — dopiero teraz <code>LP_DEAD</code> w stercie → <code>LP_UNUSED</code>.</li>
</ol>
<p>Koszt to zawsze pełny skan indeksu, niezależnie od liczby martwych krotek. Jeśli lista
TID-ów się przepełni, VACUUM robi kolejny cykl i skanuje wszystkie indeksy ponownie —
stąd rada o dużym <code>maintenance_work_mem</code>.</p>
<p>Kolejność faz jest wymuszona poprawnością: gdyby <code>LP_UNUSED</code> powstało przed usunięciem
wpisów z indeksu, nowa krotka mogłaby zająć ten sam TID i osierocony wpis wskazywałby
na cudzy wiersz.</p>
<hr>
<h2>2. Czy UPDATE kolumny bez indeksu rusza wszystkie indeksy?</h2>
<p>Decyzja jest <strong>binarna dla całej krotki</strong>, nie per-indeks.</p>
<h3>HOT update</h3>
<p>Jeśli żadna z kolumn objętych <strong>jakimkolwiek</strong> indeksem się nie zmieniła <em>i</em> nowa wersja
mieści się na tej samej stronie sterty — Postgres nie dotyka <strong>żadnego</strong> indeksu.
Stara krotka dostaje <code>HEAP_HOT_UPDATED</code>, nowa <code>HEAP_ONLY_TUPLE</code>. Wpis indeksowy wciąż
wskazuje na TID starej wersji, a skan przechodzi po <code>t_ctid</code> do aktualnej.</p>
<h3>Non-HOT update</h3>
<p>Jeśli którykolwiek warunek nie jest spełniony — nowa wersja dostaje nowy TID, więc
<strong>wszystkie indeksy</strong> dostają nowy wpis. Także te na kolumnach, których nie ruszałeś.
Bo indeks adresuje wiersz przez TID, a TID się zmienił.</p>
<h3>Co psuje HOT</h3>
<ul>
<li>Zmiana kolumny objętej <strong>którymkolwiek</strong> indeksem. Jeden indeks na <code>status</code> sprawia,
że każdy update <code>status</code> dopisuje entry również do indeksu na <code>email</code>.</li>
<li>Brak miejsca na stronie → dlatego dla często aktualizowanych tabel obniża się
<code>fillfactor</code> (np. 80–90).</li>
<li>Indeksy funkcyjne i częściowe liczą się przez kolumny, na których są zbudowane —
predykat <code>WHERE deleted_at IS NULL</code> czyni <code>deleted_at</code> kolumną „indeksowaną".</li>
<li><strong>Wyjątek od PG 16:</strong> indeksy sumaryzujące (BRIN) nie blokują HOT, bo wskazują na
zakresy stron, nie na TID-y.</li>
</ul>
<h3>Dlaczego to ważne</h3>
<p>Martwe krotki w łańcuchu HOT sprząta <code>heap_page_prune</code> przy okazji odczytu strony —
bez VACUUM, bez ruszania indeksów. Stary line pointer zamienia się w <code>LP_REDIRECT</code>
wskazujący na żywą wersję, więc wpis indeksowy pozostaje poprawny. To główna obrona
przed rozdęciem indeksów.</p>
<hr>
<h2>3. Czy indeks jest „aktualizowany" przy każdym UPDATE?</h2>
<p><strong>Wpis w indeksie nigdy nie jest modyfikowany w miejscu.</strong> Krotka indeksowa jest
niezmienna — klucz plus TID, nikt jej nie nadpisuje.</p>
<p>Przy non-HOT update w każdym indeksie dzieje się jedno: <strong>wstawiany jest nowy wpis</strong>.
Stary zostaje nietknięty i wskazuje na starą wersję. Przez pewien czas w indeksie na
<code>email</code> są dwa wpisy z tą samą wartością, wskazujące na dwa różne TID-y. Skan znajdzie
oba, a wizyta w stercie rozstrzygnie, która wersja jest widoczna.</p>
<p>Usunięcie starego wpisu to osobna, późniejsza sprawa: hint <code>LP_DEAD</code>,
<code>_bt_vacuum_one_page</code> przy groźbie splitu, bottom-up deletion albo VACUUM. Nic z tego
nie dzieje się w ramach UPDATE.</p>
<p>Sam insert do indeksu jest <strong>synchroniczny</strong> — w trakcie UPDATE, w tej samej transakcji,
przed commitem. Zapis idzie do strony w shared buffers plus rekord WAL, nie prosto na
dysk. (<code>DEFERRABLE</code> dotyczy tylko momentu weryfikacji unikalności, nie samego zapisu.)</p>
<p><strong>Konsekwencja:</strong> pięć indeksów = pięć wstawek na każdy non-HOT update, każda z własnym
WAL-em, każda potencjalnie powodująca split strony. Dlatego bloat indeksów bywa gorszy
niż bloat tabeli — sterta ma opportunistic pruning przy każdym odczycie, indeks nie ma
tak taniego mechanizmu.</p>
<p>Usunięcie jednego zbędnego indeksu z często aktualizowanej kolumny daje nieproporcjonalny
zysk: nie tylko oszczędzasz ten indeks, ale często odblokowujesz HOT i wtedy
<strong>wszystkie</strong> pozostałe przestają rosnąć przy tych update'ach.</p>
<hr>
<h2>4. Czy stare transakcje korzystają z indeksu dla starych wartości?</h2>
<p>Tak — i to jest powód, dla którego stary wpis musi zostać.</p>
<p>Transakcja REPEATABLE READ rozpoczęta przed UPDATE widzi starą wersję wiersza. Musi mieć
jak do niej dotrzeć. Gdyby stary wpis znikał od razu, transakcja nie znalazłaby wiersza
i dostała wynik niezgodny ze swoim snapshotem.</p>
<p>Skan zwraca <strong>oba</strong> TID-y, executor sprawdza widoczność każdego względem swojego
snapshotu. Stara transakcja odrzuci nową wersję (<code>xmin</code> za świeży), przyjmie starą.
Nowa zrobi odwrotnie. Ten sam indeks obsługuje obie, bo sam nie rozstrzyga nic
o widoczności — jest mapą „wartość → TID-y kandydatów".</p>
<h3>Przypadek zmienionego klucza</h3>
<p>Indeks na <code>status</code>, zmiana <code>'active'</code> → <code>'archived'</code>:</p>
<ul>
<li>stary wpis siedzi pod kluczem <code>'active'</code>, nowy pod <code>'archived'</code>,</li>
<li>stara transakcja pytająca o <code>'active'</code> zejdzie do tej gałęzi, znajdzie stary TID,
sprawdzi widoczność — trafienie,</li>
<li>ta sama transakcja pytająca o <code>'archived'</code> znajdzie nowy TID i odrzuci go przy
sprawdzaniu widoczności.</li>
</ul>
<p>Wszystko się zgadza, choć indeks przechowuje wartości wzajemnie sprzeczne.</p>
<h3>Stąd rola <code>OldestXmin</code></h3>
<p>Martwa krotka to nie „ma zacommitowany xmax", tylko „ma xmax starszy niż najstarszy
snapshot w systemie". Dopóki żyje transakcja mogąca zobaczyć starą wersję, ani pruning,
ani VACUUM, ani <code>kill_prior_tuple</code> nie tkną wpisu — <code>heap_hot_search_buffer</code> nie ustawi
flagi, bo krotka nie jest martwa <em>dla wszystkich</em>.</p>
<p>Jeden zapomniany <code>BEGIN</code> trzyma <code>OldestXmin</code> w miejscu, więc żadna nowsza krotka nie może
zostać uznana za martwą — nawet w tabelach, których ta transakcja nigdy nie dotknęła.
<code>idle in transaction</code> to najczęstsza przyczyna bloatu, który „nie chce zejść mimo VACUUM".</p>
<hr>
<h2>5. Czy w btree są xmin i xmax?</h2>
<p><strong>Nie.</strong> Krotka indeksowa nie ma żadnych pól transakcyjnych.</p>
<p><code>IndexTupleData</code> to 8 bajtów nagłówka:</p>

Pole | Rozmiar | Zawartość
-- | -- | --
t_tid | 6 B | TID wskazujący na stertę
t_info | 2 B | rozmiar + INDEX_VAR_MASK + INDEX_NULL_MASK


<hr>
<h2>Zapytania diagnostyczne</h2>
<h3>Skuteczność HOT</h3>
<pre><code class="language-sql">SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables
ORDER BY n_tup_upd DESC;
</code></pre>
<p>Niski procent przy dużym <code>n_tup_upd</code> → albo indeks na ciągle updatowanej kolumnie
(kandydat do usunięcia), albo brak miejsca na stronach (kandydat na niższy fillfactor).</p>
<h3>Co blokuje VACUUM</h3>
<pre><code class="language-sql">SELECT pid, state, age(backend_xmin) AS xmin_age, query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY xmin_age DESC;
</code></pre>
<p><code>idle in transaction</code> na szczycie = najczęstsza przyczyna bloatu odpornego na VACUUM.</p>
<h3>Zajrzenie do strony indeksu</h3>
<pre><code class="language-sql">CREATE EXTENSION IF NOT EXISTS pageinspect;

-- wpisy na stronie: itemoffset, ctid, itemlen, nulls, vars, data, dead
SELECT * FROM bt_page_items('twoj_indeks', 1);

-- metadane strony
SELECT * FROM bt_page_stats('twoj_indeks', 1);
</code></pre>
<p>Zdeduplikowane krotki (PG 13+) poznasz po <code>itemlen</code> wyraźnie większym niż reszta — to
klucz z doklejoną listą TID-ów.</p>
<h3>Zajrzenie do strony sterty</h3>
<pre><code class="language-sql">SELECT lp, lp_flags, t_xmin, t_xmax, t_ctid, t_infomask2, t_infomask
FROM heap_page_items(get_raw_page('twoja_tabela', 0));
</code></pre>
<p><code>lp_flags</code>: 0 = <code>LP_UNUSED</code>, 1 = <code>LP_NORMAL</code>, 2 = <code>LP_REDIRECT</code>, 3 = <code>LP_DEAD</code>.</p>
<hr>
<h2>Źródła</h2>
<ul>
<li><a href="https://www.postgresql.org/docs/current/routine-vacuuming.html">PostgreSQL docs — Routine Vacuuming</a></li>
<li><a href="https://github.com/postgres/postgres/blob/master/src/backend/access/heap/README.HOT">PostgreSQL docs — Heap-Only Tuples (HOT)</a></li>
<li><a href="https://www.postgresql.org/docs/current/btree-implementation.html">PostgreSQL docs — B-Tree Indexes: Implementation</a></li>
<li><a href="https://www.postgresql.org/docs/current/pageinspect.html">PostgreSQL docs — pageinspect</a></li>
<li><a href="https://github.com/postgres/postgres/blob/master/src/backend/access/nbtree/README">src/backend/access/nbtree/README</a></li>
<li><a href="https://www.postgresql.org/message-id/flat/20161018182843.xczrxsa2gpn64pqe%40alvherre.pgsql">Indirect indexes — wątek na pgsql-hackers</a></li>
</ul>
<hr>
<p><em>Notatki powstały z rozmowy z Claude (Anthropic). Warto zweryfikować szczegóły
implementacyjne w źródłach dla konkretnej wersji PostgreSQL.</em></p></body></html># PostgreSQL: btree, MVCC i martwe krotki

Notatki z rozmowy o tym, jak Postgres oznacza martwe krotki, dlaczego indeksy rosną
przy UPDATE i dlaczego btree nie wie nic o widoczności wierszy.

Wersje: uwagi dotyczą PostgreSQL 13–17, przy nowszych zmianach zaznaczono wersję.

---

## Spis treści

1. [[Jak Postgres oznacza martwe krotki w indeksie?](https://github.com/stachulemko/doc/wiki/_new#1-jak-postgres-oznacza-martwe-krotki-w-indeksie)](#1-jak-postgres-oznacza-martwe-krotki-w-indeksie)
2. [[Czy UPDATE kolumny bez indeksu rusza wszystkie indeksy?](https://github.com/stachulemko/doc/wiki/_new#2-czy-update-kolumny-bez-indeksu-rusza-wszystkie-indeksy)](#2-czy-update-kolumny-bez-indeksu-rusza-wszystkie-indeksy)
3. [[Czy indeks jest „aktualizowany" przy każdym UPDATE?](https://github.com/stachulemko/doc/wiki/_new#3-czy-indeks-jest-aktualizowany-przy-ka%C5%BCdym-update)](#3-czy-indeks-jest-aktualizowany-przy-każdym-update)
4. [[Czy stare transakcje korzystają z indeksu dla starych wartości?](https://github.com/stachulemko/doc/wiki/_new#4-czy-stare-transakcje-korzystaj%C4%85-z-indeksu-dla-starych-warto%C5%9Bci)](#4-czy-stare-transakcje-korzystają-z-indeksu-dla-starych-wartości)
5. [[Czy w btree są xmin i xmax?](https://github.com/stachulemko/doc/wiki/_new#5-czy-w-btree-s%C4%85-xmin-i-xmax)](#5-czy-w-btree-są-xmin-i-xmax)
6. [[Czy btree trzyma liczniki wystąpień wartości?](https://github.com/stachulemko/doc/wiki/_new#6-czy-btree-trzyma-liczniki-wyst%C4%85pie%C5%84-warto%C5%9Bci)](#6-czy-btree-trzyma-liczniki-wystąpień-wartości)
7. [[Co btree potrafi filtrować, a czego nie?](https://github.com/stachulemko/doc/wiki/_new#7-co-btree-potrafi-filtrowa%C4%87-a-czego-nie)](#7-co-btree-potrafi-filtrować-a-czego-nie)
8. [[Czy skan wchodzi tylko w gałąź z szukaną wartością?](https://github.com/stachulemko/doc/wiki/_new#8-czy-skan-wchodzi-tylko-w-ga%C5%82%C4%85%C5%BA-z-szukan%C4%85-warto%C5%9Bci%C4%85)](#8-czy-skan-wchodzi-tylko-w-gałąź-z-szukaną-wartością)
9. [[Dlaczego nie licznik i mapa martwych krotek zamiast TID-ów?](https://github.com/stachulemko/doc/wiki/_new#9-dlaczego-nie-licznik-i-mapa-martwych-krotek-zamiast-tid-%C3%B3w)](#9-dlaczego-nie-licznik-i-mapa-martwych-krotek-zamiast-tid-ów)
10. [[Ściąga](https://github.com/stachulemko/doc/wiki/_new#%C5%9Bci%C4%85ga)](#ściąga)
11. [[Zapytania diagnostyczne](https://github.com/stachulemko/doc/wiki/_new#zapytania-diagnostyczne)](#zapytania-diagnostyczne)
12. [[Źródła](https://github.com/stachulemko/doc/wiki/_new#%C5%BAr%C3%B3d%C5%82a)](#źródła)

---

## 1. Jak Postgres oznacza martwe krotki w indeksie?

**Nie ma żadnego trwałego znacznika.** Krotka indeksowa nie zna widoczności. Są tylko
dwie rzeczy: ulotna podpowiedź `LP_DEAD` i pełny skan indeksu przez VACUUM.

### Sterta (heap) — tam jest prawda

Martwa krotka to taka, której `xmax` jest zacommitowany i **starszy niż `OldestXmin`**.
Podczas `heap_page_prune` (opportunistic pruning przy okazji zwykłego odczytu strony)
treść krotki jest usuwana, a jej line pointer dostaje stan `LP_DEAD` — sam wskaźnik
zostaje, bo indeksy wciąż wskazują na niego przez TID. Dopiero VACUUM zamieni go
w `LP_UNUSED`.

### Indeks — hint bit LP_DEAD (`kill_prior_tuple`)

1. Skan indeksu zwraca TID, executor idzie do sterty.
2. Stwierdza, że krotka jest martwa **dla wszystkich** transakcji.
3. Ustawia `scan->kill_prior_tuple = true`.
4. Przy następnym `btgettuple` btree ustawia na tym ItemId flagę `LP_DEAD`
   (`ItemIdMarkDead`) i podnosi `BTP_HAS_GARBAGE` w `BTPageOpaqueData`.

Cechy tego mechanizmu:

- to **hint, nie WAL-logowany** — strona brudzona przez `MarkBufferDirtyHint`, więc
  flaga może zniknąć po crashu albo przy wyrzuceniu strony z cache,
- **nie działa na standby** (nie da się tam bezpiecznie policzyć globalnego xmin),
- wpis nadal fizycznie zajmuje miejsce; jest tylko pomijany przy kolejnych skanach.

Realne sprzątanie następuje dopiero przy groźbie splitu strony:
`_bt_vacuum_one_page()` usuwa wszystkie `LP_DEAD` z tej jednej strony. Od PG 14 doszły
*simple index deletion* i *bottom-up index deletion* (`_bt_bottomupdel_pass`), które
przy podejrzeniu version churn sprawdzają dodatkowo sąsiednie wersje przez
`table_index_delete_tuples()`.

### VACUUM — brute force, bez żadnych znaczników

VACUUM **nie korzysta** z `LP_DEAD` w indeksie do znajdowania wpisów:

1. **Faza 1** — skan sterty, zbieranie TID-ów martwych krotek do struktury w pamięci
   (do PG 16 tablica `ItemPointerData`, limit `maintenance_work_mem` i 1 GB;
   od PG 17 `TidStore` oparty na radix tree, znacznie oszczędniejszy).
2. **Faza 2** — `index_bulk_delete` dla **każdego** indeksu. Btree robi `btvacuumscan`:
   liniowy przelot po wszystkich stronach liścia, dla każdego wpisu callback
   `lazy_tid_reaped` sprawdza, czy jego TID jest na liście.
3. **Faza 3** — dopiero teraz `LP_DEAD` w stercie → `LP_UNUSED`.

Koszt to zawsze pełny skan indeksu, niezależnie od liczby martwych krotek. Jeśli lista
TID-ów się przepełni, VACUUM robi kolejny cykl i skanuje wszystkie indeksy ponownie —
stąd rada o dużym `maintenance_work_mem`.

Kolejność faz jest wymuszona poprawnością: gdyby `LP_UNUSED` powstało przed usunięciem
wpisów z indeksu, nowa krotka mogłaby zająć ten sam TID i osierocony wpis wskazywałby
na cudzy wiersz.

---

## 2. Czy UPDATE kolumny bez indeksu rusza wszystkie indeksy?

Decyzja jest **binarna dla całej krotki**, nie per-indeks.

### HOT update

Jeśli żadna z kolumn objętych **jakimkolwiek** indeksem się nie zmieniła *i* nowa wersja
mieści się na tej samej stronie sterty — Postgres nie dotyka **żadnego** indeksu.
Stara krotka dostaje `HEAP_HOT_UPDATED`, nowa `HEAP_ONLY_TUPLE`. Wpis indeksowy wciąż
wskazuje na TID starej wersji, a skan przechodzi po `t_ctid` do aktualnej.

### Non-HOT update

Jeśli którykolwiek warunek nie jest spełniony — nowa wersja dostaje nowy TID, więc
**wszystkie indeksy** dostają nowy wpis. Także te na kolumnach, których nie ruszałeś.
Bo indeks adresuje wiersz przez TID, a TID się zmienił.

### Co psuje HOT

- Zmiana kolumny objętej **którymkolwiek** indeksem. Jeden indeks na `status` sprawia,
  że każdy update `status` dopisuje entry również do indeksu na `email`.
- Brak miejsca na stronie → dlatego dla często aktualizowanych tabel obniża się
  `fillfactor` (np. 80–90).
- Indeksy funkcyjne i częściowe liczą się przez kolumny, na których są zbudowane —
  predykat `WHERE deleted_at IS NULL` czyni `deleted_at` kolumną „indeksowaną".
- **Wyjątek od PG 16:** indeksy sumaryzujące (BRIN) nie blokują HOT, bo wskazują na
  zakresy stron, nie na TID-y.

### Dlaczego to ważne

Martwe krotki w łańcuchu HOT sprząta `heap_page_prune` przy okazji odczytu strony —
bez VACUUM, bez ruszania indeksów. Stary line pointer zamienia się w `LP_REDIRECT`
wskazujący na żywą wersję, więc wpis indeksowy pozostaje poprawny. To główna obrona
przed rozdęciem indeksów.

---

## 3. Czy indeks jest „aktualizowany" przy każdym UPDATE?

**Wpis w indeksie nigdy nie jest modyfikowany w miejscu.** Krotka indeksowa jest
niezmienna — klucz plus TID, nikt jej nie nadpisuje.

Przy non-HOT update w każdym indeksie dzieje się jedno: **wstawiany jest nowy wpis**.
Stary zostaje nietknięty i wskazuje na starą wersję. Przez pewien czas w indeksie na
`email` są dwa wpisy z tą samą wartością, wskazujące na dwa różne TID-y. Skan znajdzie
oba, a wizyta w stercie rozstrzygnie, która wersja jest widoczna.

Usunięcie starego wpisu to osobna, późniejsza sprawa: hint `LP_DEAD`,
`_bt_vacuum_one_page` przy groźbie splitu, bottom-up deletion albo VACUUM. Nic z tego
nie dzieje się w ramach UPDATE.

Sam insert do indeksu jest **synchroniczny** — w trakcie UPDATE, w tej samej transakcji,
przed commitem. Zapis idzie do strony w shared buffers plus rekord WAL, nie prosto na
dysk. (`DEFERRABLE` dotyczy tylko momentu weryfikacji unikalności, nie samego zapisu.)

**Konsekwencja:** pięć indeksów = pięć wstawek na każdy non-HOT update, każda z własnym
WAL-em, każda potencjalnie powodująca split strony. Dlatego bloat indeksów bywa gorszy
niż bloat tabeli — sterta ma opportunistic pruning przy każdym odczycie, indeks nie ma
tak taniego mechanizmu.

Usunięcie jednego zbędnego indeksu z często aktualizowanej kolumny daje nieproporcjonalny
zysk: nie tylko oszczędzasz ten indeks, ale często odblokowujesz HOT i wtedy
**wszystkie** pozostałe przestają rosnąć przy tych update'ach.

---

## 4. Czy stare transakcje korzystają z indeksu dla starych wartości?

Tak — i to jest powód, dla którego stary wpis musi zostać.

Transakcja REPEATABLE READ rozpoczęta przed UPDATE widzi starą wersję wiersza. Musi mieć
jak do niej dotrzeć. Gdyby stary wpis znikał od razu, transakcja nie znalazłaby wiersza
i dostała wynik niezgodny ze swoim snapshotem.

Skan zwraca **oba** TID-y, executor sprawdza widoczność każdego względem swojego
snapshotu. Stara transakcja odrzuci nową wersję (`xmin` za świeży), przyjmie starą.
Nowa zrobi odwrotnie. Ten sam indeks obsługuje obie, bo sam nie rozstrzyga nic
o widoczności — jest mapą „wartość → TID-y kandydatów".

### Przypadek zmienionego klucza

Indeks na `status`, zmiana `'active'` → `'archived'`:

- stary wpis siedzi pod kluczem `'active'`, nowy pod `'archived'`,
- stara transakcja pytająca o `'active'` zejdzie do tej gałęzi, znajdzie stary TID,
  sprawdzi widoczność — trafienie,
- ta sama transakcja pytająca o `'archived'` znajdzie nowy TID i odrzuci go przy
  sprawdzaniu widoczności.

Wszystko się zgadza, choć indeks przechowuje wartości wzajemnie sprzeczne.

### Stąd rola `OldestXmin`

Martwa krotka to nie „ma zacommitowany xmax", tylko „ma xmax starszy niż najstarszy
snapshot w systemie". Dopóki żyje transakcja mogąca zobaczyć starą wersję, ani pruning,
ani VACUUM, ani `kill_prior_tuple` nie tkną wpisu — `heap_hot_search_buffer` nie ustawi
flagi, bo krotka nie jest martwa *dla wszystkich*.

Jeden zapomniany `BEGIN` trzyma `OldestXmin` w miejscu, więc żadna nowsza krotka nie może
zostać uznana za martwą — nawet w tabelach, których ta transakcja nigdy nie dotknęła.
`idle in transaction` to najczęstsza przyczyna bloatu, który „nie chce zejść mimo VACUUM".

---

## 5. Czy w btree są xmin i xmax?

**Nie.** Krotka indeksowa nie ma żadnych pól transakcyjnych.

`IndexTupleData` to 8 bajtów nagłówka:

| Pole | Rozmiar | Zawartość |
|---|---|---|
| `t_tid` | 6 B | TID wskazujący na stertę |
| `t_info` | 2 B | rozmiar + `INDEX_VAR_MASK` + `INDEX_NULL_MASK` |

dalej opcjonalna bitmapa NULL-i i wartości klucza. Brak `xmin`, `xmax`, `t_cid`,
`t_infomask` — czyli wszystkiego, co ma `HeapTupleHeaderData` (23 bajty: `t_xmin`,
`t_xmax`, `t_field3`, `t_ctid`, `t_infomask2`, `t_infomask`, `t_hoff`).

Cała informacja o widoczności i o łańcuchu wersji mieszka wyłącznie w stercie.

### To domyka wszystko powyżej

- **dlaczego skan zawsze idzie do sterty** — indeks nie ma jak odpowiedzieć „czy ta
  wersja jest widoczna dla mnie". Zwraca kandydatów, sterta rozstrzyga,
- **dlaczego VACUUM robi pełny skan indeksu** — nie może zapytać indeksu o martwe wpisy,
  bo indeks tego nie wie,
- **dlaczego `kill_prior_tuple` to tylko hint** — to wiedza zapożyczona ze sterty,
- **dlaczego index-only scan potrzebuje visibility map** — VM mówi „na tej stronie sterty
  wszystko jest widoczne dla wszystkich", więc skan pomija wizytę. Jeśli bit nie jest
  ustawiony, trzeba iść mimo wszystko (`Heap Fetches` w `EXPLAIN ANALYZE`).

### Wyjątek na poziomie strony

Btree ma jedno pole „prawie transakcyjne", ale per **strona**, nie per krotka. Gdy cała
strona zostaje opróżniona i wypięta z drzewa, zapisywany jest w niej XID usunięcia
i strona nie może być użyta ponownie, dopóki jakakolwiek transakcja mogłaby trafić do
niej starym wskaźnikiem. Od PG 14 jest to pełny 64-bitowy XID, żeby uniknąć problemów
z zawijaniem. Dotyczy recyklingu stron, nie widoczności wierszy.

---

## 6. Czy btree trzyma liczniki wystąpień wartości?

**Nie.** Btree nie operuje na poziomie „czy wartość X jeszcze istnieje w tabeli".

**Jedna krotka indeksowa = jedna wersja wiersza**, nie jedna wartość. 500 wierszy ze
`status = 'active'` to 500 osobnych wpisów z kluczem `'active'`, każdy z własnym TID-em.
Duplikaty leżą obok siebie, posortowane — od PG 12 TID jest formalnie ostatnią kolumną
klucza, więc duplikaty są uporządkowane także po TID.

Decyzja o usunięciu wpisu **nigdy** nie brzmi „czy ta wartość gdzieś jeszcze występuje",
tylko „czy TID, na który wskazuje ten wpis, jest martwy". Wpis `'active' → (5,12)` trzeba
usunąć, gdy krotka pod (5,12) umarła — nawet jeśli tysiąc innych żywych wierszy ma
`'active'`.

### Co jest na stronie btree

`BTPageOpaqueData`: `btpo_prev`, `btpo_next`, `btpo_level`, `btpo_flags`, `btpo_cycleid`.
Z liczników tylko to, co daje `PageHeader` — z `pd_lower` wynika liczba line pointerów.
Nic per-wartość. Z flag ciekawy jest `BTP_HAS_GARBAGE` (podpowiedź „są tu wpisy
`LP_DEAD`") — wciąż nie licznik.

### Deduplikacja (PG 13+)

*Posting list tuples*: przy groźbie splitu `_bt_dedup_pass()` zbiera sąsiadujące wpisy
o identycznym kluczu i pakuje w jedną krotkę — klucz raz + tablica TID-ów. Realna
oszczędność przy niskiej kardynalności.

To kompresja fizyczna, nie metadana o krotności. Posting listy powstają lokalnie
i leniwie, tylko na stronach zagrożonych splitem. Kasowanie pojedynczego TID-a działa
normalnie (`_bt_delitems_vacuum` potrafi rozbić posting list).

### Gdzie indziej szukać krotności

| Mechanizm | Co daje | Ograniczenie |
|---|---|---|
| `n_distinct`, `most_common_vals` w `pg_stats` | statystyki krotności | próbka z ANALYZE, tylko dla planisty, bywa nieaktualna |
| BRIN | min/max per zakres bloków | filtr zgrubny, bloki i tak trzeba przeczytać |
| `_bt_check_unique` | sprawdzenie kolizji | skan w miejscu wstawiania, **dla każdego kandydata idzie do sterty** |

---

## 7. Co btree potrafi filtrować, a czego nie?

**Po wartości klucza — tak.** Zejście do gałęzi `'active'`, przejście po duplikatach
w prawo. W całości wewnątrz indeksu, bez dotykania sterty.

**Po tym, czy wiersz żyje — nie.** Skan zwraca TID-y wszystkich wpisów z tym kluczem:
martwych, żywych, niewidocznych dla snapshotu. Rozstrzygnięcie zapada w stercie.

Jedyny wyjątek: wpis z ustawionym już hintem `LP_DEAD` zostanie pominięty od razu. Ale to
wiedza pożyczona ze sterty przy poprzednim skanie.

### Dwa znaczenia słowa „active"

- `status = 'active'` jako wartość biznesowa — zwykły klucz, indeks filtruje normalnie,
- „aktywna" w sensie „ta wersja jest widoczna" — tego indeks nie wie i nie może wiedzieć.

### Indeks częściowy

Jeśli indeks ma fizycznie zawierać tylko wybrane wiersze:

```sql
CREATE INDEX idx_users_active ON users (created_at) WHERE status = 'active';
```

Wpisy dla innych statusów w ogóle nie powstają. Ale `status` staje się przez to kolumną
indeksowaną, więc jej update wyłącza HOT.

---

## 8. Czy skan wchodzi tylko w gałąź z szukaną wartością?

Tak. Drzewo jest posortowane po kluczu, więc wszystkie wpisy z `'active'` leżą
w ciągłym zakresie:

1. **Zejście od korzenia** (`_bt_search`) — wyszukiwanie binarne po separatorach na
   każdej stronie wewnętrznej. Zwykle 3–4 poziomy nawet przy milionach wierszy.
2. **Trafienie na liść**, znalezienie pierwszej pozycji `>= 'active'`.
3. **Przejście w prawo** po `btpo_next`, aż klucz przestanie pasować.

Ale to zakres **po wartości klucza, nie po żywotności**. W tych liściach siedzą obok
siebie wpisy na żywe wiersze, na martwe wersje po update'ach i na wersje niewidoczne dla
snapshotu — nierozróżnialne dla indeksu.

**Skutek:** gdy wiersze często zmieniają status, zakres `'active'` puchnie od
nieaktualnych wpisów. Skan zejdzie do właściwej gałęzi, ale zamiast tysiąca wpisów
przejdzie pięć tysięcy, z czego cztery tysiące odpadną po wizycie w stercie:

```
Index Scan using idx_status on users
  Index Cond: (status = 'active'::text)
  Rows Removed by Filter: 0
  Buffers: shared hit=4820
```

Duże `Buffers` przy małej liczbie zwróconych wierszy to typowy objaw — sygnał, żeby
sprawdzić `n_tup_hot_upd` i długo otwarte transakcje.

**Zastrzeżenie:** przy niskiej kardynalności (kilka wartości na miliony wierszy)
planista często wybierze `Seq Scan` dla popularnej wartości, bo losowe skoki do sterty są
droższe niż liniowy przelot. Indeks na samym `status` opłaca się dla wartości rzadkich —
albo jako indeks częściowy.

---

## 9. Dlaczego nie licznik i mapa martwych krotek zamiast TID-ów?

Doprecyzowanie: TID to **dokładny wskaźnik fizyczny** — `(numer bloku, numer offsetu)`,
6 bajtów. Nie przybliżenie, nie hasz. Pomysł rozpada się na dwa osobne, i oba istnieją
w innych bazach.

### Pomysł 1: globalna mapa martwych krotek

Częściowo już istnieje — **visibility map** to taka mapa, tylko gruboziarnista:
2 bity na *stronę* sterty (`ALL_VISIBLE`, `ALL_FROZEN`). Dzięki niej działa index-only
scan. Wersja per-TID nie byłaby kosztowna pamięciowo (przy `MaxHeapTuplesPerPage` = 291
wychodzi ~37 bajtów na stronę 8 kB, poniżej 0,5% rozmiaru sterty).

Problemy:

- **„Martwa" nie jest własnością absolutną.** Krotka martwa dla Ciebie jest żywa dla
  starej transakcji REPEATABLE READ. Jeden bit tego nie wyrazi. Musiałby oznaczać
  `xmax < OldestXmin` — czyli dokładnie tę informację, którą VACUUM i tak musi wyliczyć,
  skanując stertę. Mapa nie oszczędza pracy, tylko ją duplikuje.
- **Kontencja.** Postgres celowo trzyma widoczność wewnątrz krotek, rozproszoną po
  stronach. Jedna centralna struktura dotykana przez każdy backend przy każdym
  delete/update to wąskie gardło, plus trzeba ją WAL-ować.

### Prawdziwy blocker: recykling TID-ów

Nawet gdyby mapa działała idealnie, **VACUUM dalej musiałby skanować wszystkie indeksy**.
Mapa pozwoliłaby pominąć wizytę w stercie, ale nie zwolnić slotu. Dopóki istnieje choć
jeden wpis wskazujący na `(5,12)`, tego TID-a nie wolno użyć ponownie — nowy wiersz
wylądowałby pod adresem, na który wskazuje osierocony wpis. Alternatywa to nigdy nie
recyklingować TID-ów, czyli sterta rośnie w nieskończoność.

### Pomysł 2: wyrzucić TID-y z indeksu

To działający projekt — **InnoDB w MySQL** (i clustered index w SQL Server): indeks wtórny
przechowuje nie adres fizyczny, lecz **wartość klucza głównego**. Update kolumny
nieobjętej indeksem wtórnym nie unieważnia go, bo PK się nie zmienił. Znika problem
non-HOT update rozdmuchującego wszystkie indeksy.

Cena:

- **Podwójne wyszukiwanie** — zejście po btree indeksu wtórnego, potem drugie zejście po
  indeksie klastrowym. `log(n)` zamiast `O(1)`.
- **Grubsze wpisy** — klucz główny bywa szerszy niż 6 bajtów (złożone klucze, UUID
  tekstem).
- **Wymuszony klucz główny** i fizyczne uporządkowanie tabeli po nim.

W Postgresie próbowano dwa razy: *indirect indexes* (Álvaro Herrera, 2016) — dokładnie ten
model, nie weszło; **zheap** — silnik z MVCC opartym na undo logu i aktualizacją
w miejscu, też nie trafił do mainline.

### Gdzie problem naprawdę ląduje

Żaden z tych projektów nie usuwa kosztu MVCC, tylko go **przenosi**. InnoDB nie ma bloatu
indeksów, ale ma undo log, wątek purge i *history list length*, który rośnie przy długo
otwartej transakcji i potrafi wywrócić instancję. Oracle ma segmenty undo i klasyczne
`ORA-01555 snapshot too old`. To ten sam problem co `idle in transaction`, tylko pod inną
nazwą.

Postgres wybrał wariant, w którym stare wersje leżą w tym samym miejscu co nowe. Płaci
bloatem i VACUUM-em, dostaje tani rollback (nic nie trzeba cofać), brak centralnego punktu
kontencji i czytelników, którzy nie blokują pisarzy.

---

## Ściąga

| Pytanie | Odpowiedź |
|---|---|
| Czy krotka indeksowa ma xmin/xmax? | Nie. Tylko TID + 2 bajty flag. |
| Czy indeks wie, że wpis jest martwy? | Nie. Tylko ulotny hint `LP_DEAD` pożyczony ze sterty. |
| Czy VACUUM używa tego hintu do szukania? | Nie. Robi pełny skan każdego indeksu. |
| Czy wpis indeksowy jest modyfikowany przy UPDATE? | Nie. Wstawiany jest nowy, stary zostaje. |
| Czy UPDATE kolumny bez indeksu rusza indeksy? | Tylko jeśli HOT się nie uda — wtedy **wszystkie**. |
| Czy btree liczy wystąpienia wartości? | Nie. Jeden wpis = jedna wersja wiersza. |
| Czy skan indeksu może pominąć stertę? | Tylko index-only scan przy ustawionym bicie w VM. |
| Co blokuje sprzątanie? | Najstarszy `backend_xmin` w systemie. |

---

## Zapytania diagnostyczne

### Skuteczność HOT

```sql
SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables
ORDER BY n_tup_upd DESC;
```

Niski procent przy dużym `n_tup_upd` → albo indeks na ciągle updatowanej kolumnie
(kandydat do usunięcia), albo brak miejsca na stronach (kandydat na niższy fillfactor).

### Co blokuje VACUUM

```sql
SELECT pid, state, age(backend_xmin) AS xmin_age, query
FROM pg_stat_activity
WHERE backend_xmin IS NOT NULL
ORDER BY xmin_age DESC;
```

`idle in transaction` na szczycie = najczęstsza przyczyna bloatu odpornego na VACUUM.

### Zajrzenie do strony indeksu

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;

-- wpisy na stronie: itemoffset, ctid, itemlen, nulls, vars, data, dead
SELECT * FROM bt_page_items('twoj_indeks', 1);

-- metadane strony
SELECT * FROM bt_page_stats('twoj_indeks', 1);
```

Zdeduplikowane krotki (PG 13+) poznasz po `itemlen` wyraźnie większym niż reszta — to
klucz z doklejoną listą TID-ów.

### Zajrzenie do strony sterty

```sql
SELECT lp, lp_flags, t_xmin, t_xmax, t_ctid, t_infomask2, t_infomask
FROM heap_page_items(get_raw_page('twoja_tabela', 0));
```

`lp_flags`: 0 = `LP_UNUSED`, 1 = `LP_NORMAL`, 2 = `LP_REDIRECT`, 3 = `LP_DEAD`.

---

## Źródła

- [[PostgreSQL docs — Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [[PostgreSQL docs — Heap-Only Tuples (HOT)](https://github.com/postgres/postgres/blob/master/src/backend/access/heap/README.HOT)](https://github.com/postgres/postgres/blob/master/src/backend/access/heap/README.HOT)
- [[PostgreSQL docs — B-Tree Indexes: Implementation](https://www.postgresql.org/docs/current/btree-implementation.html)](https://www.postgresql.org/docs/current/btree-implementation.html)
- [[PostgreSQL docs — pageinspect](https://www.postgresql.org/docs/current/pageinspect.html)](https://www.postgresql.org/docs/current/pageinspect.html)
- [[src/backend/access/nbtree/README](https://github.com/postgres/postgres/blob/master/src/backend/access/nbtree/README)](https://github.com/postgres/postgres/blob/master/src/backend/access/nbtree/README)
- [[Indirect indexes — wątek na pgsql-hackers](https://www.postgresql.org/message-id/flat/20161018182843.xczrxsa2gpn64pqe%40alvherre.pgsql)](https://www.postgresql.org/message-id/flat/20161018182843.xczrxsa2gpn64pqe%40alvherre.pgsql)

---

*Notatki powstały z rozmowy z Claude (Anthropic). Warto zweryfikować szczegóły
implementacyjne w źródłach dla konkretnej wersji PostgreSQL.*