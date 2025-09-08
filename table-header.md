<html>
<body>
<!--StartFragment--><html><head></head><body><p>To dobre i dość podchwytliwe pytanie, bo <strong>"header tabeli" w PostgreSQL</strong> nie istnieje w taki sposób, jak np. w klasycznych formatach plików binarnych. Ale są <strong>różne warstwy metadanych</strong>, które spełniają podobną funkcję – opisują tabelę, jej kolumny, typy, własności itd.</p>
<hr>
<h2>🧠 TL;DR — Czy tabela ma nagłówek?</h2>
<blockquote>
<p>❌ <strong>Nie ma jednego nagłówka binarnego przypisanego do całej tabeli</strong><br>
✅ <strong>Ale PostgreSQL przechowuje metadane tabeli w systemowych katalogach (<code inline="">pg_class</code>, <code inline="">pg_attribute</code>, itp.)</strong></p>
</blockquote>
<hr>
<h2>📚 Co PostgreSQL przechowuje o tabeli? – „Nagłówek” logiczny</h2>
<p>Tabela w PostgreSQL jest <strong>opisana w katalogu systemowym</strong>, który pełni funkcję „nagłówka logicznego”:</p>

Katalog systemowy | Co zawiera?
-- | --
pg_class | 1 rekord = 1 tabela/index/toast… Nazwa, typ, liczba stron, owner, OID
pg_attribute | Lista kolumn tabeli: nazwy, typy, numery kolumn, czy NULL-able
pg_type | Typy danych używane przez kolumny
pg_namespace | Schemat (np. public)
pg_constraint | Klucze, CHECK, UNIQUE itd.
pg_index | Informacje o indeksach


<hr>
<p>Chcesz, żebym pokazał, jak odczytać te metadane krok po kroku dla konkretnej tabeli? Albo zbudować SELECT pokazujący "nagłówek logiczny" tabeli?</p></body></html><!--EndFragment-->
</body>
</html>