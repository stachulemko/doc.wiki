<html><head></head><body><p data-path-to-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">W systemie Linux oraz języku C metody operacji wejścia/wyjścia (I/O) dzielą się na kilka warstw abstrakcji: od standardowych bibliotek w przestrzeni użytkownika, przez bezpośrednie wywołania systemowe jądra (syscalls), po zaawansowane mechanizmy asynchroniczne i mapowanie pamięci.</p><p data-path-to-node="1" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Oto przegląd najważniejszych metod uszeregowany od najprostszych do najbardziej wyspecjalizowanych.</p><h3 data-path-to-node="3" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">1. Buforowane I/O ze standardowej biblioteki C (<code data-path-to-node="3" data-index-in-node="48" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">&lt;stdio.h&gt;</code>)</h3><p data-path-to-node="4" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Najbardziej uniwersalna, przenośna metoda działająca w przestrzeni użytkownika. Biblioteka standardowa C alokuje wewnętrzny bufor w pamięci RAM procesu (zazwyczaj 4 KB lub 8 KB), dzięki czemu drobne zapisy/odczyty nie wykonują kosztownych przejść w przestrzeń jądra (context switch) przy każdym wywołaniu.</p><ul data-path-to-node="5" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="5,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="5,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Identyfikator zasobu:</b> wskaźnik strumienia <code data-path-to-node="5,0,0" data-index-in-node="42" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">FILE *</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="5,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="5,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Podstawowe funkcje:</b> <code data-path-to-node="5,1,0" data-index-in-node="20" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fopen</code>, <code data-path-to-node="5,1,0" data-index-in-node="27" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fclose</code>, <code data-path-to-node="5,1,0" data-index-in-node="35" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fread</code>, <code data-path-to-node="5,1,0" data-index-in-node="42" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fwrite</code>, <code data-path-to-node="5,1,0" data-index-in-node="50" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fseek</code>, <code data-path-to-node="5,1,0" data-index-in-node="57" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">ftell</code>, <code data-path-to-node="5,1,0" data-index-in-node="64" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fflush</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="5,2,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="5,2,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Zalety:</b> Przenośność (standard ANSI/ISO C), automatyczne buforowanie, wysoka wydajność przy małych, częstych operacjach.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="5,3,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="5,3,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Wady:</b> Dodatkowa kopia danych w pamięci (RAM użytkownika <span class="math-inline" data-math="\to" data-index-in-node="56" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">$\to$</span> bufor <code data-path-to-node="5,3,0" data-index-in-node="66" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">stdio</code> <span class="math-inline" data-math="\to" data-index-in-node="72" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">$\to$</span> bufor jądra / Page Cache <span class="math-inline" data-math="\to" data-index-in-node="101" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">$\to$</span> sterownik dysku).</p></li></ul><h3 data-path-to-node="7" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">2. Wywołania systemowe POSIX / Linux (<code data-path-to-node="7" data-index-in-node="38" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">POSIX Syscalls</code> – <code data-path-to-node="7" data-index-in-node="55" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">&lt;unistd.h&gt;</code>, <code data-path-to-node="7" data-index-in-node="67" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">&lt;fcntl.h&gt;</code>)</h3><p data-path-to-node="8" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Bezpośrednie operacje jądra systemu Linux bez bufora biblioteki <code data-path-to-node="8" data-index-in-node="64" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">libc</code>. Każde wywołanie przełącza proces w tryb jądra (Ring 0).</p><ul data-path-to-node="9" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Identyfikator zasobu:</b> deskryptor pliku <code data-path-to-node="9,0,0" data-index-in-node="39" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">int fd</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Podstawowe funkcje:</b> <code data-path-to-node="9,1,0" data-index-in-node="20" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">open</code>, <code data-path-to-node="9,1,0" data-index-in-node="26" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">close</code>, <code data-path-to-node="9,1,0" data-index-in-node="33" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">read</code>, <code data-path-to-node="9,1,0" data-index-in-node="39" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">write</code>, <code data-path-to-node="9,1,0" data-index-in-node="46" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">lseek</code>, <code data-path-to-node="9,1,0" data-index-in-node="53" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fsync</code>, <code data-path-to-node="9,1,0" data-index-in-node="60" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">fdatasync</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,2,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,2,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Warianty wektorowe i z przesunięciem:</b></p><ul data-path-to-node="9,2,1" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,2,1,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,2,1,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><code data-path-to-node="9,2,1,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">pread</code> / <code data-path-to-node="9,2,1,0,0" data-index-in-node="8" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">pwrite</code>:</b> Odczyt/zapis pod konkretny offset bez modyfikacji globalnego wskaźnika pliku (bezpieczne wątkowo bez muteksów).</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,2,1,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,2,1,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><code data-path-to-node="9,2,1,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">readv</code> / <code data-path-to-node="9,2,1,1,0" data-index-in-node="8" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">writev</code> (Scatter-Gather I/O):</b> Odczyt/zapis z/do wielu rozproszonych buforów w pamięci za pomocą jednego syscalla (redukcja context switchy).</p></li></ul></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,3,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,3,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Zalety:</b> Pełna kontrola nad deskryptorem i flagami jądra, brak ukrytego buforowania w bibliotece.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="9,4,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="9,4,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Wady:</b> Każde wywołanie kosztuje czas przejścia w tryb jądra; drobne zapisy pojedynczych bajtów bez własnego buforowania drastycznie degradują wydajność.</p></li></ul><h3 data-path-to-node="11" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">3. Pamięć mapowana do pliku (<code data-path-to-node="11" data-index-in-node="29" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Memory-Mapped I/O</code> – <code data-path-to-node="11" data-index-in-node="49" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">mmap</code>, <code data-path-to-node="11" data-index-in-node="55" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">&lt;sys/mman.h&gt;</code>)</h3><p data-path-to-node="12" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Linux mapuje strony pliku bezpośrednio do wirtualnej przestrzeni adresowej procesu. Zamiast wołać <code data-path-to-node="12" data-index-in-node="98" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">read</code> lub <code data-path-to-node="12" data-index-in-node="107" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">write</code>, plik traktuje się jak zwykły wskaźnik do tablicy bajtów w pamięci RAM (<code data-path-to-node="12" data-index-in-node="185" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">char *ptr</code>).</p><ul data-path-to-node="13" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="13,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="13,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Podstawowe funkcje:</b> <code data-path-to-node="13,0,0" data-index-in-node="20" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">mmap</code>, <code data-path-to-node="13,0,0" data-index-in-node="26" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">munmap</code>, <code data-path-to-node="13,0,0" data-index-in-node="34" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">msync</code>, <code data-path-to-node="13,0,0" data-index-in-node="41" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">madvise</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="13,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="13,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Mechanizm:</b> Gdy odwołujesz się do komórki w tablicy, sprzętowa jednostka zarządzania pamięcią (MMU) zgłasza brak strony (<i data-path-to-node="13,1,0" data-index-in-node="120" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Page Fault</i>), a jądro leniwie ładuje dany blok z dysku bezpośrednio do Page Cache. Zapis do tablicy oznacza zapis do pamięci podręcznej stron, synchronizowany na dysk przez <code data-path-to-node="13,1,0" data-index-in-node="292" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">msync</code> lub demona <code data-path-to-node="13,1,0" data-index-in-node="309" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">flusher</code>.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="13,2,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="13,2,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Zalety:</b> Zero-copy między buforem jądra a przestrzenią użytkownika, idealne pod bazy danych (np. silniki LMDB, SQLite z flagą mmap) oraz odczyty losowe (random access).</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="13,3,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="13,3,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Wady:</b> Narzut na modyfikację tablic stron (TLB shootdowns), ryzyko błędu <code data-path-to-node="13,3,0" data-index-in-node="72" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">SIGBUS</code>, gdy plik zostanie skrócony przez inny proces.</p></li></ul><h3 data-path-to-node="15" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">4. Pomięcie bufora jądra (<code data-path-to-node="15" data-index-in-node="26" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Direct I/O</code> – flaga <code data-path-to-node="15" data-index-in-node="45" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">O_DIRECT</code>)</h3><p data-path-to-node="16" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Domyślnie Linux przechowuje pliki w tzw. <b data-path-to-node="16" data-index-in-node="41" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Page Cache</b> w wolnym RAM-ie. Flaga <code data-path-to-node="16" data-index-in-node="75" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">O_DIRECT</code> przekazana do <code data-path-to-node="16" data-index-in-node="98" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">open()</code> instruuje jądro, aby całkowicie pominęło Page Cache.</p><ul data-path-to-node="17" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="17,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="17,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Zastosowanie:</b> <code data-path-to-node="17,0,0" data-index-in-node="14" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">open("plik.bin", O_RDWR | O_DIRECT)</code></p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="17,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="17,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Mechanizm:</b> Dane są transferowane przez kontroler DMA bezpośrednio między buforem procesu w pamięci użytkownika a nośnikiem dyskowym.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="17,2,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="17,2,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Wymagania:</b> Bufor w pamięci oraz offsety w pliku muszą być wyrównane do rozmiaru sektora logicznego/bloku (np. 512 lub 4096 bajtów, alokowane przez <code data-path-to-node="17,2,0" data-index-in-node="147" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">posix_memalign</code>).</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="17,3,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="17,3,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Zastosowanie:</b> Silniki baz danych (PostgreSQL, Oracle, MySQL InnoDB), które same zarządzają własną pamięcią podręczną (Shared Buffers / Buffer Pool) i nie chcą, by system operacyjny dublował dane w Page Cache.</p></li></ul><h3 data-path-to-node="19" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">5. Asynchroniczne operacje I/O w Linuksie</h3><p data-path-to-node="20" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Umożliwiają zlecanie operacji odczytu i zapisu bez blokowania bieżącego wątku.</p><ul data-path-to-node="21" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="21,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="21,0,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">POSIX AIO (<code data-path-to-node="21,0,0" data-index-in-node="11" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">&lt;aio.h&gt;</code> – <code data-path-to-node="21,0,0" data-index-in-node="21" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">aio_read</code>, <code data-path-to-node="21,0,0" data-index-in-node="31" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">aio_write</code>):</b> Starsza implementacja w glibc, w praktyce emulowana wewnętrzną pulą wątków. Rzadko używana w wysokowydajnych systemach z uwagi na narzut.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="21,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="21,1,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Linux Kernel AIO (<code data-path-to-node="21,1,0" data-index-in-node="18" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">io_submit</code>, <code data-path-to-node="21,1,0" data-index-in-node="29" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">io_getevents</code>):</b> Natywne I/O asynchroniczne jądra, ale działa efektywnie niemal wyłącznie w połączeniu z <code data-path-to-node="21,1,0" data-index-in-node="132" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">O_DIRECT</code>.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="21,2,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><b data-path-to-node="21,2,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><code data-path-to-node="21,2,0" data-index-in-node="0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">io_uring</code> (nowoczesny standard w Linuksie od kernela 5.1):</b></p><ul data-path-to-node="21,2,1" style="padding-inline-start: 32px; font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="21,2,1,0,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Rewolucyjny mechanizm oparty na dwóch pierścieniowych buforach pamięci współdzielonej (Submission Queue i Completion Queue) między jądrem a procesem.</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="21,2,1,1,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Umożliwia zlecenia setek operacji I/O bez ani jednego wywołania systemowego (możliwy tryb kernel-side polling <code data-path-to-node="21,2,1,1,0" data-index-in-node="110" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">IORING_SETUP_SQPOLL</code>).</p></li><li style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;"><p data-path-to-node="21,2,1,2,0" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Wykorzystywany w najnowszych implementacjach serwerów o skrajnej przepustowości (np. w Tokio w Rust, bibliotece <code data-path-to-node="21,2,1,2,0" data-index-in-node="112" style="font-family: Google Sans Text, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">liburing</code> w C).</p></li></ul></li></ul><h3 data-path-to-node="23" style="font-family: Google Sans, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important; margin-left: 0px !important; margin-right: 0px !important;">Zestawienie przekrojowe</h3>
Metoda | Poziom / API | Buforowanie | Kiedy wybrać?
-- | -- | -- | --
stdio (fread/fwrite) | Standard C (libc) | W pamięci procesu (FILE*) + Page Cache | Proste pliki, logi, konfiguracje, uniwersalny kod wieloplatformowy.







# iouring vs traditional read/write on files
By[Min Wang](https://blog.comrite.com/author/mingewang/)
Jul 16, 2024
[william_free skylarmaexo nude william_free](https://lajugadafinanciera.com/)

what is difference between iouring vs normal hard driver driver software

io_uring is a relatively new I/O interface introduced in the Linux kernel (starting from version 5.1) to provide a more efficient way to handle asynchronous I/O operations. It offers several improvements over traditional I/O mechanisms, particularly in terms of performance and scalability. Here’s a detailed comparison between io_uring and traditional methods used by hard drive drivers:
Traditional I/O Mechanisms

    Blocking I/O:
        Mechanism: When an application performs a read or write operation, the calling thread is blocked until the operation completes.
        Use Case: Simple applications where performance and latency are not critical.
        Overhead: High due to context switches and the need for the CPU to poll for completion.
    Non-blocking I/O with Polling:
        Mechanism: The application makes a non-blocking system call and then uses poll or select to check the status of the I/O operation.
        Use Case: Applications that need to handle multiple I/O operations concurrently without blocking.
        Overhead: Lower than blocking I/O but still involves significant system call overhead and context switching.
    Asynchronous I/O (AIO):
        Mechanism: The application issues an I/O request and continues processing. The kernel completes the I/O operation in the background and notifies the application via signals or callback functions.
        Use Case: High-performance applications that require non-blocking I/O with efficient resource utilization.
        Overhead: Reduced compared to blocking and non-blocking I/O but still limited by system call overhead and complexity in managing callbacks or signals.

io_uring

    Mechanism:
        Submission Queue (SQ): Applications submit I/O requests to a ring buffer, avoiding direct system calls for each operation.
        Completion Queue (CQ): The kernel completes the I/O operations and posts the results to a separate ring buffer. The application can retrieve the results in batches.
        Zero-copy: io_uring supports zero-copy operations, reducing the overhead of data copying between user space and kernel space.
    Use Case:
        High-Performance I/O: Applications that require extremely low-latency and high-throughput I/O operations, such as databases, high-frequency trading systems, and web servers.
        Concurrency: Suitable for applications with high concurrency requirements, as it significantly reduces the overhead of managing multiple I/O operations.
    Overhead:
        Low System Call Overhead: By batching I/O operations and reducing the number of system calls, io_uring minimizes context switches and system call overhead.
        Efficient Resource Utilization: Better CPU utilization due to reduced context switching and lower system call overhead.
        Scalability: Improved scalability for applications handling a large number of concurrent I/O operations.

Key Differences

    System Call Overhead:
        Traditional I/O: Each I/O operation typically involves one or more system calls, leading to higher overhead.
        io_uring: Reduces the number of system calls by using ring buffers for batching submissions and completions.
    Context Switching:
        Traditional I/O: More frequent context switches due to blocking and non-blocking I/O mechanisms.
        io_uring: Fewer context switches, as applications can batch I/O operations and check completions in bulk.
    Latency:
        Traditional I/O: Higher latency due to the need for frequent system calls and context switches.
        io_uring: Lower latency by minimizing system call overhead and context switching.
    Scalability:
        Traditional I/O: Limited scalability due to higher overhead with increasing I/O operations.
        io_uring: Better scalability, making it suitable for applications with high concurrency requirements.

Conclusion

io_uring offers significant performance improvements over traditional I/O mechanisms, particularly in reducing system call overhead, minimizing context switches, and enhancing scalability. It is particularly beneficial for high-performance applications that require efficient handling of a large number of concurrent I/O operations. Traditional I/O methods are still useful for simpler applications or those where the complexity of io_uring is not justified.
can you show sample code for each cases?

Certainly! Let’s provide sample code snippets for each of the cases discussed: Blocking I/O, Non-blocking I/O with Polling, Asynchronous I/O (AIO), and io_uring.
1. Blocking I/O
cpp

#include <iostream>
#include <fstream>

int main() {
    std::ifstream file("example.txt");

    if (!file.is_open()) {
        std::cerr << "Failed to open filen";
        return 1;
    }

    // Read file contents
    std::string content;
    file >> content;

    std::cout << "File content: " << content << std::endl;

    // Close file
    file.close();

    return 0;
}

2. Non-blocking I/O with Polling (using select)
cpp

#include <iostream>
#include <fcntl.h>
#include <unistd.h>

int main() {
    int fd = open("example.txt", O_RDONLY | O_NONBLOCK);

    if (fd == -1) {
        perror("Failed to open file");
        return 1;
    }

    char buffer[1024];
    ssize_t bytes_read;

    while (true) {
        fd_set read_fds;
        FD_ZERO(&read_fds);
        FD_SET(fd, &read_fds);

        // Timeout struct for select (1 second timeout)
        struct timeval timeout;
        timeout.tv_sec = 1;
        timeout.tv_usec = 0;

        int ready = select(fd + 1, &read_fds, NULL, NULL, &timeout);

        if (ready == -1) {
            perror("select");
            break;
        } else if (ready == 0) {
            std::cout << "Timeout occurredn";
            break;
        }

        if (FD_ISSET(fd, &read_fds)) {
            bytes_read = read(fd, buffer, sizeof(buffer));

            if (bytes_read == -1) {
                perror("read");
                break;
            }

            if (bytes_read == 0) {
                std::cout << "End of filen";
                break;
            }

            std::cout << "Read " << bytes_read << " bytes: " << buffer << std::endl;
        }
    }

    close(fd);

    return 0;
}

3. Asynchronous I/O (AIO) using aio_read
cpp

#include <iostream>
#include <fcntl.h>
#include <unistd.h>
#include <aio.h>
#include <cstring>
#include <cstdlib>
#include <cerrno>

#define BUF_SIZE 1024

int main() {
    int fd = open("example.txt", O_RDONLY);

    if (fd == -1) {
        perror("Failed to open file");
        return 1;
    }

    char buffer[BUF_SIZE];
    struct aiocb aio;
    memset(&aio, 0, sizeof(struct aiocb));

    aio.aio_fildes = fd;
    aio.aio_buf = buffer;
    aio.aio_nbytes = BUF_SIZE;
    aio.aio_offset = 0;

    // Initiate asynchronous read
    if (aio_read(&aio) == -1) {
        perror("aio_read");
        close(fd);
        return 1;
    }

    // Poll for completion
    while (aio_error(&aio) == EINPROGRESS) {
        std::cout << "Waiting for completion...n";
        sleep(1);
    }

    // Check for errors
    ssize_t bytes_read = aio_return(&aio);
    if (bytes_read == -1) {
        perror("aio_return");
    } else {
        std::cout << "Read " << bytes_read << " bytes: " << buffer << std::endl;
    }

    close(fd);

    return 0;
}

4. io_uring
cpp

#include <iostream>
#include <fcntl.h>
#include <liburing.h>
#include <cstring>
#include <unistd.h>

#define BUF_SIZE 1024

int main() {
    struct io_uring ring;
    struct io_uring_sqe *sqe;
    struct io_uring_cqe *cqe;

    // Initialize io_uring
    io_uring_queue_init(8, &ring, 0);

    // Open file
    int fd = open("example.txt", O_RDONLY);
    if (fd < 0) {
        perror("open");
        return 1;
    }

    char buffer[BUF_SIZE];
    struct iovec iov;
    iov.iov_base = buffer;
    iov.iov_len = BUF_SIZE;

    // Prepare read operation
    sqe = io_uring_get_sqe(&ring);
    io_uring_prep_readv(sqe, fd, &iov, 1, 0);

    // Submit operation
    io_uring_submit(&ring);

    // Wait for completion
    io_uring_wait_cqe(&ring, &cqe);
    if (cqe->res < 0) {
        std::cerr << "Read error: " << strerror(-cqe->res) << std::endl;
    } else {
        std::cout << "Read " << cqe->res << " bytes: " << buffer << std::endl;
    }

    // Release resources
    io_uring_cqe_seen(&ring, cqe);
    io_uring_queue_exit(&ring);
    close(fd);

    return 0;
}

Explanation

    Blocking I/O: Reads the entire content of a file synchronously, blocking the thread until the operation completes.
    Non-blocking I/O with Polling: Opens a file with non-blocking mode and uses select to poll for readability. It waits for up to 1 second and checks for data availability before reading.
    Asynchronous I/O (AIO): Initiates an asynchronous read operation using aio_read and waits for completion using a polling loop. It checks for errors and handles the retrieved data.
    io_uring: Initializes an io_uring instance, prepares a read operation, submits it, waits for completion, and retrieves the read data. io_uring provides a highly efficient asynchronous I/O mechanism with reduced overhead and improved scalability.

These examples demonstrate different I/O mechanisms in Linux, each suitable for specific use cases ranging from simple synchronous reads to highly efficient asynchronous operations using io_uring.
read / write (POSIX) | Jądro Linuksa | Tylko Page Cache jądra | Gdy potrzebujesz precyzyjnej kontroli nad flagami deskryptora (O_SYNC, O_APPEND).
pread / pwrite | Jądro Linuksa | Tylko Page Cache jądra | Odczyty wielowątkowe z jednego pliku bez muteksów na wskaźnik pliku.
mmap | MMU / Stronicowanie | Page Cache mapowany wprost do RAM | Bazy danych typu Key-Value, odczyt dużych plików z losowym dostępem.
O_DIRECT | Jądro / Kontroler DMA | Brak (pomięcie Page Cache) | Własne silniki storage (np. B-tree engine), które same buforują strony.
io_uring | Pierścienie jądra (Lock-free) | Konfigurowalne | Maksymalna przepustowość I/O, miliony operacji/s, nowoczesny Linux.

</body></html>