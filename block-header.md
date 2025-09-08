=<html>
<body>
<!--StartFragment--><html><head></head><body><p>Świetne pytanie – omawiasz teraz <strong>nagłówek strony (Page Header)</strong> w PostgreSQL, czyli krytyczny kawałek struktury fizycznej, który decyduje o tym, <strong>jak PostgreSQL zarządza stroną danych (8 KB)</strong>.</p>
<p>Przyjrzyjmy się <strong>każdemu polu</strong>, co znaczy i <strong>do czego jest używane w praktyce</strong>, np. przy zapisie, aktualizacji, MVCC, vacuum, replikacji i walidacji.</p>
<hr>
<h2>📦 <strong>Nagłówek strony (Page Header)</strong> — pole po polu</h2>
<hr>
<h3>🧾 <code inline="">pd_lsn</code> (8 bajtów) – <strong>Log Sequence Number</strong></h3>
<ul>
<li>
<p>To <strong>pozycja w Write-Ahead Logu (WAL)</strong>, która opisuje <strong>ostatnią zmianę</strong> tej strony.</p>
</li>
<li>
<p>Dzięki niej replikacja i odzyskiwanie (recovery) wiedzą, czy strona jest aktualna.</p>
</li>
<li>
<p>Stosowane w replikacji i crash recovery.</p>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ Jeśli serwer padnie i odtworzy WAL, porównuje <code inline="">pd_lsn</code> z logiem — odtwarza tylko, jeśli <code inline="">WAL &gt; pd_lsn</code>.</p>
<hr>
<h3>🔐 <code inline="">pd_checksum</code> (2 bajty) – <strong>suma kontrolna</strong></h3>
<ul>
<li>
<p>Chroni stronę przed uszkodzeniem (bitrot, błędy dysku, RAM, I/O).</p>
</li>
<li>
<p>Obliczana z zawartości strony przy zapisie, sprawdzana przy odczycie.</p>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ Jeśli suma się nie zgadza, PostgreSQL zgłasza <strong>"invalid page checksum"</strong> i nie ładuje strony.</p>
<hr>
<h3>🚩 <code inline="">pd_flags</code> (2 bajty) – <strong>flagi stanu strony</strong></h3>
<ul>
<li>
<p>Zawiera różne flagi np. czy strona została poprawnie zainicjowana.</p>
</li>
<li>
<p>Może mieć np. flagę <code inline="">PD_HAS_FREE_LINES</code>, <code inline="">PD_PAGE_FULL</code>, itd.</p>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ Optymalizuje skanowanie i alokowanie miejsca na stronie — np. jeśli strona ma wolne sloty.</p>
<hr>
<h3>📍 <code inline="">pd_lower</code> (2 bajty) – <strong>koniec tablicy slotów (ItemId[])</strong></h3>
<ul>
<li>
<p>Offset, gdzie kończy się tablica <code inline="">ItemId[]</code> (czyli „slotów”).</p>
</li>
<li>
<p>Tu zaczyna się wolna przestrzeń na nowe wpisy.</p>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ Gdy wstawiasz nowy wiersz, PostgreSQL sprawdza, czy <code inline="">pd_upper - pd_lower</code> daje wystarczająco miejsca.</p>
<hr>
<h3>📍 <code inline="">pd_upper</code> (2 bajty) – <strong>początek danych (tuples)</strong></h3>
<ul>
<li>
<p>Offset, gdzie zaczynają się fizyczne dane wierszy (rosną od końca strony w górę).</p>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ Dzięki temu PostgreSQL może alokować dane od końca strony, a <code inline="">ItemId[]</code> od początku.</p>
<hr>
<h3>📍 <code inline="">pd_special</code> (2 bajty) – <strong>początek obszaru specjalnego</strong></h3>
<ul>
<li>
<p>Offset do obszaru specjalnego (np. dla indeksów B-Tree lub GiST).</p>
</li>
<li>
<p>W tabelach (<code inline="">heap</code>) zwykle <code inline="">pd_special = 8192</code> (czyli brak tej sekcji).</p>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ Tylko przy indeksach; pozwala im przechowywać własne metadane.</p>
<hr>
<h3>📏 <code inline="">pd_pagesize_version</code> (2 bajty) – <strong>rozmiar i wersja</strong></h3>
<ul>
<li>
<p>Zawiera:</p>
<ul>
<li>
<p>Rozmiar strony (np. 8192)</p>
</li>
<li>
<p>Wersję formatu strony</p>
</li>
</ul>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ Pozwala PostgreSQL-owi sprawdzić, czy strona ma odpowiedni format – zwłaszcza po aktualizacji wersji silnika.</p>
<hr>
<h3>🧹 <code inline="">pd_prune_xid</code> (4 bajty) – <strong>XID do czyszczenia (prune)</strong></h3>
<ul>
<li>
<p>Najmniejszy XID, który może „usunąć” (prune) martwe wersje wierszy.</p>
</li>
<li>
<p>Pomaga zoptymalizować <strong>autovacuum</strong> i czyszczenie wersji.</p>
</li>
</ul>
<p>📌 <strong>Użycie:</strong><br>
→ PostgreSQL wie, czy warto „sprzątać” starą stronę, czy nie – bez sprawdzania każdego wiersza.</p>
<hr>
<h2>📊 Jak PostgreSQL wykorzystuje ten nagłówek?</h2>

Operacja | Używane pola
-- | --
WAL / replikacja | pd_lsn
Odzyskiwanie danych | pd_lsn, pd_checksum
Wstawianie danych | pd_lower, pd_upper, pd_flags
VACUUM / pruning | pd_prune_xid
Replikacja fizyczna | wszystkie
Tworzenie indeksów | pd_special, pd_flags
Spójność | pd_pagesize_version


<hr>
<p>Chcesz, żebym rozrysował layout całej strony (8192 bajty) albo pokazał surowe bajty konkretnego bloku z Twojej tabeli?</p></body></html><!--EndFragment-->
</body>
</h