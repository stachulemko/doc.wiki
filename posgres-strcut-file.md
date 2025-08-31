```
Struktura fizycznego pliku PostgreSQL
1. Poszczególne strony (pages)

Każda tabela przechowywana jest jako seria stron (każda 8 KB domyślnie).

Każda strona składa się z:

Nagłówka strony (PageHeaderData, 24 bajty) — zawiera m.in. wskaźniki wolnego miejsca.

Tablicy wskaźników do rekordów („line pointers”), po 4 bajty każdy, wskazujących pozycję każdego rekordu na stronie.

Właściwych rekordów, rosnących od końca strony w kierunku początku.

Opcjonalnie strefy specjalnej (nie używana dla zwykłych tabel). 
[Hironobu SUZUKI @ InterDB](https://www.interdb.jp/pg/pgsql01/03.html?utm_source=chatgpt.com)
[PostgreSQL](https://www.postgresql.org/docs/current/storage-page-layout.html?utm_source=chatgpt.com)

2. Format rekordu (tuple)

Każdy rekord składa się z:

Nagłówka tuple (HeapTupleHeaderData) — ok. 23 bajtów, zawiera m.in.:

t_xmin, t_xmax (ID transakcji),

t_ctid (fizyczny adres rekordu),

t_infomask, t_infomask2 (flagowe informacje o typach i nullach),

t_hoff (offset do danych kolumn) 
[PostgreSQL](https://www.postgresql.org/docs/current/storage-page-layout.html?utm_source=chatgpt.com)

Bitmapa NULL — tylko, jeśli kolumna może być NULL, bitowa mapa nullów (1 bit na kolumnę).

Dane kolumn — w tym przypadku jacek i jacke@woli.pl (oba jako text, tzn. zmienne długości). Każda zawiera:

nagłówek varlena z długością,

realny ciąg znaków,

(opcjonalne) padding dla wyrównania 
[PostgreSQL](https://www.postgresql.org/docs/current/storage-page-layout.html?utm_source=chatgpt.com)
[GitHub](https://github.com/timescale/postgresql-performance-for-rubyists/blob/main/examples/01_storage/README.md?utm_source=chatgpt.com)

Jak to wygląda w jednym rekordzie?

Wyobraź sobie stronę z jednym rekordem:
```