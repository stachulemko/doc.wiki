## Lista elementów (BOM) – Komputer nurkowy (`DivingClock`)

### 1. Główne układy, złącza i elementy na PCB

| Kategoria | Symbol (Ilość) | Komponent / Model (MPN) | Obudowa (Package) | Interfejs / Napięcie | Rola w projekcie | Link / Dokumentacja |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mikrokontroler / Łączność** | `U1` (1×) | **ESP32-S3-MINI-1-N8** *(lub `-N4R2` – Quad SPI, wolne IO34/35/37)* | Moduł SMD 15,4 × 20,5 mm | SPI / I2C / USB / GPIO, 3,3 V | Główny procesor komputera, BLE i Wi-Fi | [ESP32-S3-MINI-1 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-mini-1_mini-1u_datasheet_en.pdf) |
| **Złącze ekranu FPC** | `J3` (1×) | **TE Connectivity 1-2328702-0** | FPC 10-pin, raster 0,5 mm, styki góra/dół | — | Podłączenie taśmy 10-pin ekranu Sharp LS032B7DD02 | [TE 1-2328702-0 Datasheet](https://s3.amazonaws.com/snapeda/datasheet/1-2328702-0_TE_Connectivity.pdf) |
| **Pompa ładunkowa 5,0 V** | `U5` (1×) | **MCP1252-33X50I/MS** (Microchip) | MSOP-8 | Wej: 3,3 V → Wyj: 5,0 V, `~SHDN` (`IO48`) | Bezcewkowe 5,0 V dla matrycy Sharp (`VDDA`/`VDD`) i translatorów | [MCP1252 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/21752B.pdf) |
| **Translator 5 V (SPI + DISP)** | `IC1` (1×) | **SN74AHCT125DR** (TI) *(zamiennik 1:1 dla `QDREP`)* | SOIC-14 (`SOIC127P600X175-14N`) | 3,3 V → 5,0 V (`SCLK`, `SI`, `SCS`, `DISP`) | Konwersja poziomów logiki SPI i `DISP` z ESP32-S3 na 5 V | [SN74AHCT125 Datasheet](http://www.ti.com/lit/gpn/sn74ahct125-ep) |
| **Translator 5 V (`EXTCOMIN`)** | `U6` (1×) | **SN74AHCT1G125DBVR** (TI) | SOT-23-5 | 3,3 V → 5,0 V (`IO13`) | Podnosi sygnał `EXTCOMIN` (1–60 Hz) do 5,0 V dla matrycy | [SN74AHCT1G125 Datasheet](https://www.ti.com/lit/ds/symlink/sn74ahct1g125.pdf) |
| **Odbiornik transmitera butli** | `U9` (1×) | **AS3933-BTST** (ScioSense) | TSSOP-16 | SPI + `WAKE`/`DAT`/`CL_DAT`, 3,3 V (`VDD_LF`) | 3-kanałowy odbiornik LF 125 kHz (taktowany 32,768 kHz z RTC) | [AS3933 Datasheet](https://www.mouser.de/datasheet/2/1081/AS3933_DS000353_1_00-1890431.pdf) |
| **Antena 3D LF (125 kHz)** | `ANT1` (1×) | **Sumida CAS13D31-722** | SMD 13,2 × 13,2 × 3,25 mm | 3 cewki (X/Y: 7,2 mH, Z: 10,6 mH) | Odbiór sygnału z nadajnika butli w 3 osiach niezależnie od pozycji | [LCSC C312971](https://www.lcsc.com/product-detail/C312971.html) |
| **Kompas / IMU 9-DoF** | `IC2` (1×) | **BNO085** (CEVA / Hillcrest) | LGA-28 (5,2 × 3,8 × 1,18 mm) | I2C (`IO15`/`IO16`), 3,3 V | 9-osiowy kompas/IMU ze sprzętową fuzją SH-2 | [BNO085 Datasheet](https://www.ceva-dsp.com/wp-content/uploads/2019/10/BNO080_085-Datasheet.pdf) |
| **Kwarc dla IMU** | `Y2` (1×) | **32,768 kHz, CL = 12,5 pF** (Epson `FC-135 32.7680KA-A3` lub Abracon `ABS07-32.768KHZ-T`) | SMD 3215 (3,2 × 1,5 mm, 2-pin) | `XIN32`/`XOUT32` + `C18`/`C19` 18 pF | Zewnętrzny precyzyjny zegar 32,768 kHz dla `BNO085` | — |
| **Zegar RTC** | `Y1` (1×) | **Micro Crystal RV-8803-C7-32.768KHZ-3PPM-TA-QC** | SON-8 (3,2 × 1,5 × 0,8 mm) | I2C, 3,3 V | Zegar z kompensacją temp. ±3 ppm, budzenie (`~INT`) i `CLKOUT` dla `AS3933` | [RV-8803-C7 Datasheet](https://www.microcrystal.com/fileadmin/Media/Products/RTC/Datasheet/RV-8803-C7.pdf) |
| **Przyciski magnetyczne** | `IC5`–`IC7` (3×) | **DRV5032FADBZR** (TI) | SOT-23-3 | GPIO (`IO4`, `IO5`, `IO6`), 3,3 V (push-pull) | Hermetyczne przyciski Halla działające przez ściankę obudowy | [DRV5032 Datasheet](https://www.ti.com/lit/gpn/DRV5032) |
| **Przetwornica 3,3 V** | `IC8` (1×) | **TPS63802DLAR** (TI) | VSON-10-HR | Wej: `+VSYS` → Wyj: 3,3 V (do 2 A) | Przetwornica buck-boost utrzymująca stabilne 3,3 V w całym zakresie Li-Po | [TPS63802 Datasheet](http://www.ti.com/lit/ds/symlink/tps63802.pdf) |
| **Cewka przetwornicy** | `L1` (1×) | **Coilcraft XFL4015-471MEC** | SMD 4,0 × 4,0 × 1,5 mm | 0,47 µH, 11,2 A, 8,36 mΩ | Ekranowana cewka mocy dla `TPS63802` | [XFL4015 Datasheet](https://www.coilcraft.com/pdfs/xfl4015.pdf) |
| **Ładowarka Li-Po + Power-Path** | `U3` (1×) | **BQ24075RGTR** *(lub `RGTT`)* (TI) | VQFN-16 (3 × 3 mm) | Wej: 5 V (`VBUS`) → `BAT` 4,2 V / `+VSYS` | Ładowanie Li-Po (~495 mA), limit wejścia ~1 A, ścieżka Power-Path | [BQ24075 Datasheet](http://www.ti.com/lit/ds/symlink/bq24075.pdf) |
| **Pomiar naładowania baterii** | `U2` (1×) | **MAX17048G+T10** (Analog Devices) | TDFN-8 (2 × 2 mm) | I2C + `~ALERT` (`IO7`), `+BATT` | Fuel Gauge (ModelGauge) – procent naładowania baterii | [MAX17048 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX17048-MAX17049.pdf) |
| **Gniazdo USB-C** | `J2` (1×) | **GCT USB4105-GF-A** | USB-C 16-pin SMD (1-rzędowe) | USB 2.0 (`D+`/`D-`, `VBUS`, `CC1`/`CC2`) | Ładowanie baterii i programowanie/debug ESP32-S3 | — |
| **Ochrona ESD USB** | `U4` (1×) | **USBLC6-2SC6** (STMicroelectronics) | SOT-23-6 | Linie `D+`, `D-`, `VBUS` | Zabezpieczenie przeciwprzepięciowe i ESD portu USB-C | [USBLC6-2 Datasheet](https://www.st.com/resource/en/datasheet/usblc6-2.pdf) |
| **Sterowanie wibracją** | `Q4` (1×) | **AO3400A** | SOT-23 | N-MOSFET 30 V / 5,8 A (`IO18`) | Klucz low-side włączający silnik wibracyjny (PWM) | [AO3400A Datasheet](https://www.aosmd.com/res/data_sheets/AO3400A.pdf) |
| **Dioda gasząca wibracji** | `D2` (1×) | **MBR0520** *(np. `MBR0520L`)* | SOD-123 | Schottky 20 V / 0,5 A | Dioda zwrotna (flyback) równolegle do silnika wibracyjnego | [MBR0520 Datasheet](http://www.mccsemi.com/up_pdf/MBR0520~MBR0580(SOD123).pdf) |
| **Ochrona ESD piezo** | `D3`, `D4` (2×) | **TPD1E10B06DPYR** (TI) | X1SON-2 (0402) | Dwukierunkowe ±5,5 V, ±30 kV | Ochrona `IO47`/`IO37` przed szpilkami napięcia z przetwornika piezo | [TPD1E10B06 Datasheet](https://www.ti.com/lit/ds/symlink/tpd1e10b06.pdf) |
| **Przyciski serwisowe** | `SW1`, `SW2` (2×) | **C&K PTS645SM43SMTR92 LFS** | Tactile SMD 6 × 6 mm, wys. 4,3 mm | `BOOT` (`IO0`), `RESET` (`EN`) | Wgrywanie firmware i sprzętowy reset ESP32-S3 | — |

### 2. Elementy zewnętrzne (taśma FPC / przewody na pady `TP1`–`TP11`)

| Kategoria | Podłączenie na PCB | Komponent / Model | Obudowa / Montaż | Napięcie / Interfejs | Rola i uwagi | Link |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Wyświetlacz** | `J3` (taśma 10-pin) | **Sharp LS032B7DD02** | 3,2" Memory LCD (336 × 536 px) | 5,0 V (`VDDA`/`VDD`/`EXTMODE`), 3-wire SPI + `EXTCOMIN` | Czytelny w słońcu i pod wodą, pobór ~0,2 mA | [LS032B7DD02 Spec](https://www.sharpsde.com/products/displays/memory-lcd/) |
| **Sensor głębokości** | `TP5` (`IO41`), `TP6` (`IO39`), `TP10` (`+3.3V`), `TP11` (`GND`) | **MS5837-30BA** (przepust M10/M12) | Śruba M10/M12 + przewody | Osobna magistrala I2C, 3,3 V | Pomiar ciśnienia i temperatury wody *(dodaj 100 nF przy czujniku)* | [AliExpress](https://pl.aliexpress.com/item/1005013015345171.html) |
| **Akumulator** | `TP7` (`+BATT`), `TP8` (`GND`), opcjonalnie `TP9` (`TS`) | **Li-Po 3,7 V (~1000–1400 mAh) z PCM** | Płaskie ogniwo | 3,0–4,2 V | Jeśli ogniwo ma termistor NTC 10 kΩ podłączony do `TP9`, **nie montuj `R28`** | — |
| **Alarm wibracyjny** | `TP2` (`+VSYS`), `TP3` (dren `Q4`) | **Vybronics VC1234B016F** | Silnik monetowy Ø12 × 3,4 mm | 2,7–3,3 V *(ogranicz PWM w kodzie do maks. 70% na `+VSYS`)* | Wyczuwalne alarmy wibracyjne (2,0 G) podczas nurkowania | [Vybronics VC1234B016F](https://www.digikey.be/en/products/detail/vybronics-inc/VC1234B016F/9974297) |
| **Alarm dźwiękowy** | `TP1` (`BUZ_A`), `TP4` (`BUZ_B`) | **Same Sky CEB-20D64** | Tarcza piezo Ø20 mm z przewodami | Mostek `IO47`/`IO37` przez `R24`/`R25` (47 Ω) | Sygnał akustyczny ~6,5 kHz przez ściankę obudowy | [Same Sky CEB-20D64](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/CEB-20D64/412385) |

### 3. Kondensatory SMD MLCC (37 szt. na PCB)

| Wartość | Ilość | Oznaczenia | Obudowa | Parametry (Dielektryk / Napięcie / Tolerancja) | Przeznaczenie |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **100 nF** | 15 | `C9`, `C11`, `C14`, `C20`, `C23`, `C25`–`C31`, `C36`–`C38` | `0603` | **X7R, 25 V** *(min. 16 V)*, 10% | Odsprzęganie `+3.3V`, `+5V`, `+BATT`, `VDD_LF`, `BNO085 CAP` |
| **1 µF** | 7 | `C1`, `C6`, `C8`, `C12`, `C13`, `C16`, `C32` | `0603` | **X7R, 25 V**, 10% *(np. `CL10B105KA8NNNC`)* | `VBUS`, pompa `MCP1252`, reset `EN`, `+3.3V`, `VDD_LF`, `+5V` |
| **4,7 µF** | 3 | `C33`, `C34`, `C35` | `0805` | **X7R, 25 V**, 10% | Wejście/wyjście/bateria ładowarki `BQ24075` |
| **10 µF** | 4 | `C4`, `C5`, `C7`, `C10` | `0805` | **X7R, 16 V** *(lub 25 V)*, 10% | Szyny `+3.3V`, `+5V`, `+VSYS` |
| **22 µF** | 1 | `C3` | `0805` | **X5R/X7R, 16 V** *(min. 10 V)*, 10% | Wyjście przetwornicy `TPS63802` (`+3.3V`) |
| **47 µF** | 1 | `C15` | `1206` | **X5R/X7R, 16 V** *(min. 10 V)*, 10–20% | Bufor głównej szyny `+VSYS` |
| **200 pF** | 2 | `C17`, `C21` | `0603` | **C0G / NP0, 50 V, 1%** | Rezonans 125 kHz anteny `ANT1` (osie X i Y – 7,2 mH) |
| **130 pF** | 1 | `C22` | `0603` | **C0G / NP0, 50 V, 1%** | Rezonans 125 kHz anteny `ANT1` (oś Z – 10,6 mH) |
| **18 pF** | 2 | `C18`, `C19` | `0603` | **C0G / NP0, 50 V, 1–5%** | Kondensatory obciążenia kwarcu `Y2` przy `BNO085` |
| **560 pF** | 1 | `C24` | `0603` | **C0G / NP0, 50 V** *(lub DNP)* | Filtr na linii `/DISP` |

### 4. Rezystory SMD (31 szt. na PCB – wszystkie `0603`, 1%, 0,1 W)

| Wartość | Ilość | Oznaczenia | Zastosowanie na schemacie |
| :--- | :---: | :--- | :--- |
| **10 Ω** | 1 | `R14` | Filtr RC zasilania `VDD_LF` dla `AS3933` |
| **47 Ω** | 2 | `R24`, `R25` | Szeregowe rezystory ograniczające na wyjściach piezo (`BUZ_A`, `BUZ_B`) |
| **1,6 kΩ (1%)** | 1 | `R20` | Limit prądu wejściowego `ILIM` (~1 A) w `BQ24075` |
| **1,8 kΩ (1%)** | 1 | `R21` | Prąd ładowania `ISET` (~495 mA) w `BQ24075` |
| **4,7 kΩ** | 4 | `R7`, `R8`, `R12`, `R13` | Pull-upy obu magistral I2C (wewnętrznej i zewnętrznej `MS5837`) |
| **5,1 kΩ (1%)** | 2 | `R1`, `R2` | Pull-downy linii `CC1`, `CC2` gniazda USB-C |
| **10 kΩ** | 13 | `R6`, `R9`–`R11`, `R15`–`R19`, `R28`–`R31` | Pull-upy/pull-downy linii sterujących *(`R28` = DNP przy użyciu NTC)* |
| **91 kΩ (1%)** | 1 | `R4` | Dolny rezystor dzielnika `FB` w `TPS63802` |
| **100 kΩ** | 5 | `R5`, `R22`, `R23`, `R26`, `R27` | Pull-downy bramki MOSFET-a wibracji, `5V_EN`, `SCS`, `DISP`, `EXTCOMIN` |
| **511 kΩ (1%)** | 1 | `R3` | Górny rezystor dzielnika `FB` w `TPS63802` |

> [!NOTE]
> - **Frontlight LED:** Aktualna wersja schematu zawiera jeden MOSFET `AO3400A` (`Q4`) wyłącznie dla silnika wibracyjnego. Jeśli używasz podświetlenia przedniego w ekranie Sharp, przed eksportem PCB należy dodać drugi klucz (`AO3400A` + `68 Ω` + `100 kΩ` pull-down) na wolnym GPIO.
> - **Strojenie anteny 125 kHz:** Warto dokupić po kilka sztuk kondensatorów `0603` C0G 1% o wartościach sąsiednich (`150 pF`, `180 pF`, `220 pF`) na wypadek dostrajania rezonansu na gotowej płytce.
> - **Zapas montażowy:** Diody `TPD1E10B06DPYR` (0402) oraz pasywy `0603` warto zamówić z zapasem (min. 5–10 szt. na wartość).
