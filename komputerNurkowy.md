## Lista elementów (BOM) – Komputer nurkowy (`DivingClock`)

### 1. Główne układy, złącza i elementy na PCB

| Kategoria | Symbol (Ilość) | Komponent / Model (MPN) | Obudowa (Package) | Interfejs / Napięcie | Rola w projekcie i zakres temp. | Link / Dokumentacja |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mikrokontroler / Łączność** | `U1` (1×) | **ESP32-S3-MINI-1-N8** *(lub `-N4R2`; na ekstremalne upały `-H4` do +105°C)* | Moduł SMD 15,4 × 20,5 mm | SPI / I2C / USB / GPIO, 3,3 V | Główny procesor komputera, BLE i Wi-Fi (-40..+85°C / `-H4`: +105°C) | [ESP32-S3-MINI-1 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-mini-1_mini-1u_datasheet_en.pdf) |
| **Złącze ekranu FPC** | `J3` (1×) | **TE Connectivity 1-2328702-0** | FPC 10-pin, raster 0,5 mm, styki góra/dół | — | Taśma 10-pin ekranu Sharp `LS032B7DD02` *(piny 6, 7 i 8 połączone do `+5V`)* | [TE 1-2328702-0 Datasheet](https://s3.amazonaws.com/snapeda/datasheet/1-2328702-0_TE_Connectivity.pdf) |
| **Pompa ładunkowa 5,0 V** | `U5` (1×) | **MCP1252-33X50I/MS** (Microchip) | MSOP-8 | Wej: 3,3 V → Wyj: 5,0 V, `~SHDN` (`IO48`) | Bezcewkowe 5,0 V dla matrycy Sharp (`VDDA`/`VDD`) i translatorów (-40..+85°C) | [MCP1252 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/21752B.pdf) |
| **Translator 5 V (SPI + DISP)** | `IC1` (1×) | **SN74AHCT125DR** (TI) *(zamiennik 1:1 dla `QDREP`)* | SOIC-14 (`SOIC127P600X175-14N`) | 3,3 V → 5,0 V (`SCLK`, `SI`, `SCS`, `DISP`) | Konwersja poziomów logiki SPI i `DISP` z ESP32-S3 na 5 V (-40..+125°C) | [SN74AHCT125 Datasheet](https://www.ti.com/lit/ds/symlink/sn74ahct125.pdf) |
| **Translator 5 V (`EXTCOMIN`)** | `U6` (1×) | **SN74AHCT1G125DBVR** (TI) | SOT-23-5 | 3,3 V → 5,0 V (`IO13`) | Podnosi sygnał `EXTCOMIN` (1–30 Hz) do 5,0 V dla matrycy (-40..+125°C) | [SN74AHCT1G125 Datasheet](https://www.ti.com/lit/ds/symlink/sn74ahct1g125.pdf) |
| **Odbiornik transmitera butli** | `U9` (1×) | **AS3933-BTST** (ScioSense) | TSSOP-16 | SPI + `WAKE`/`DAT`/`CL_DAT`, 3,3 V (`VDD_LF`) | 3-kanałowy odbiornik LF 125 kHz taktowany 32,768 kHz z RTC (-40..+85°C) | [AS3933 Datasheet](https://www.mouser.de/datasheet/2/1081/AS3933_DS000353_1_00-1890431.pdf) |
| **Antena 3D LF (125 kHz)** | `ANT1` (1×) | **Sumida CAS13D31-722** | SMD 13,2 × 13,2 × 3,25 mm | 3 cewki (X/Y: 7,2 mH, Z: 10,6 mH) | Odbiór sygnału z nadajnika butli w 3 osiach (-40..+85°C) | [LCSC C312971](https://www.lcsc.com/product-detail/C312971.html) |
| **Kompas / IMU 9-DoF** | `IC2` (1×) | **BNO085** (CEVA / Hillcrest) | LGA-28 (5,2 × 3,8 × 1,18 mm) | I2C (`IO15`/`IO16`), 3,3 V | 9-osiowy kompas/IMU ze sprzętową fuzją SH-2 (-40..+85°C) | [BNO085 Datasheet](https://www.ceva-dsp.com/wp-content/uploads/2019/10/BNO080_085-Datasheet.pdf) |
| **Kwarc dla IMU** | `Y2` (1×) | **Epson `FC-135 32.7680KA-A3`** *(lub Abracon `ABS07-32.768KHZ-T` – bez `-7`!)* | SMD 3215 (3,2 × 1,5 mm, 2-pin) | 32,768 kHz, **CL = 12,5 pF**, ±20 ppm | Zewnętrzny zegar 32,768 kHz dla `BNO085` z `C18`/`C19` 18 pF (-40..+85°C) | — |
| **Zegar RTC (DTCXO)** | `Y1` (1×) | **Micro Crystal RV-8803-C7-32.768KHZ-3PPM-TA-QC** | SON-8 (3,2 × 1,5 × 0,8 mm) | I2C, 3,3 V | Zegar z kompensacją temp. ±3 ppm (-40..+85°C, do +105°C), `~INT` i `CLKOUT` dla `AS3933` | [RV-8803-C7 Datasheet](https://www.microcrystal.com/fileadmin/Media/Products/RTC/Datasheet/RV-8803-C7.pdf) |
| **Przyciski magnetyczne** | `IC5`–`IC7` (3×) | **DRV5032FADBZR** (TI) | SOT-23-3 | GPIO (`IO4`, `IO5`, `IO6`), 3,3 V (push-pull) | Hermetyczne przyciski Halla 20 Hz działające przez ściankę obudowy (-40..+85°C) | [DRV5032 Datasheet](https://www.ti.com/lit/gpn/DRV5032) |
| **Przetwornica 3,3 V** | `IC8` (1×) | **TPS63802DLAR** (TI) | VSON-10-HR | Wej: `+VSYS` → Wyj: 3,3 V (do 2 A) | Przetwornica buck-boost utrzymująca 3,3 V nawet przy spadku napięcia na mrozie (-40..+125°C) | [TPS63802 Datasheet](http://www.ti.com/lit/ds/symlink/tps63802.pdf) |
| **Cewka przetwornicy** | `L1` (1×) | **Coilcraft XFL4015-471MEC** | SMD 4,0 × 4,0 × 1,5 mm | 0,47 µH, 11,2 A, 8,36 mΩ | Ekranowana cewka mocy AEC-Q200 dla `TPS63802` (-40..+125°C) | [XFL4015 Datasheet](https://www.coilcraft.com/pdfs/xfl4015.pdf) |
| **Ładowarka + Power-Path** | `U3` (1×) | **BQ24075RGTR** *(lub `RGTT`)* (TI) | VQFN-16 (3 × 3 mm) | Wej: 5 V (`VBUS`) → `BAT` 4,2 V / `+VSYS` | Ładowanie (~495 mA), limit wejścia ~0,97 A, Power-Path i kontrola NTC `TS` (-40..+85°C) | [BQ24075 Datasheet](http://www.ti.com/lit/ds/symlink/bq24075.pdf) |
| **Pomiar naładowania baterii** | `U2` (1×) | **MAX17048G+T10** (Analog Devices) | TDFN-8 (2 × 2 mm) | I2C + `~ALERT` (`IO7`), `+BATT` | Fuel Gauge ModelGauge (-40..+85°C; *kompensuj rejestr `RCOMP` temp. w kodzie*) | [MAX17048 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX17048-MAX17049.pdf) |
| **Gniazdo USB-C** | `J2` (1×) | **GCT USB4105-GF-A** | USB-C 16-pin SMD (1-rzędowe) | USB 2.0 (`D+`/`D-`, `VBUS`, `CC1`/`CC2`) | Ładowanie baterii i programowanie/debug ESP32-S3 (-40..+85°C) | — |
| **Ochrona ESD USB** | `U4` (1×) | **USBLC6-2SC6** (STMicroelectronics) | SOT-23-6 | Linie `D+`, `D-`, `VBUS` | Zabezpieczenie przeciwprzepięciowe i ESD portu USB-C (-40..+85°C) | [USBLC6-2 Datasheet](https://www.st.com/resource/en/datasheet/usblc6-2.pdf) |
| **Sterowanie wibracją** | `Q4` (1×) | **AO3400A** | SOT-23 | N-MOSFET 30 V / 5,8 A (`IO18`) | Klucz low-side włączający silnik wibracyjny PWM (-55..+150°C) | [AO3400A Datasheet](https://www.aosmd.com/res/data_sheets/AO3400A.pdf) |
| **Dioda gasząca wibracji** | `D2` (1×) | **MBR0520LT1G** *(lub `MBR0520`)* | SOD-123 | Schottky 20 V / 0,5 A | Dioda zwrotna (flyback) równolegle do silnika wibracyjnego | [MBR0520 Datasheet](http://www.mccsemi.com/up_pdf/MBR0520~MBR0580(SOD123).pdf) |
| **Ochrona ESD piezo** | `D3`, `D4` (2×) | **TPD1E10B06DPYR** (TI) | X1SON-2 (0402) | Dwukierunkowe ±5,5 V, ±30 kV | Ochrona `IO47`/`IO37` przed szpilkami napięcia z przetwornika piezo (-40..+125°C) | [TPD1E10B06 Datasheet](https://www.ti.com/lit/ds/symlink/tpd1e10b06.pdf) |
| **Przyciski serwisowe** | `SW1`, `SW2` (2×) | **C&K PTS645SM43SMTR92 LFS** | Tactile SMD 6 × 6 mm, wys. 4,3 mm | `BOOT` (`IO0`), `RESET` (`EN`) | Wgrywanie firmware i sprzętowy reset ESP32-S3 (-40..+85°C) | — |

### 2. Elementy zewnętrzne (taśma FPC / przewody na pady `TP1`–`TP11`)

| Kategoria | Podłączenie na PCB | Komponent / Model | Obudowa / Montaż | Napięcie / Interfejs | Rola i uwagi (mróz i ciepło) | Link |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Wyświetlacz** | `J3` (taśma 10-pin) | **Sharp LS032B7DD02** | 3,2" Memory LCD (336 × 536 px) | 5,0 V (`VDDA`/`VDD`/`EXTMODE`), 3-wire SPI + `EXTCOMIN` | Czytelny w słońcu i pod wodą, pobór ~0,2 mA, zakres pracy **-20..+70°C** | [LS032B7DD02 Spec](https://www.sharpsde.com/products/displays/memory-lcd/) |
| **Sensor głębokości** | `TP5` (`IO41`), `TP6` (`IO39`), `TP10` (`+3.3V`), `TP11` (`GND`) | **MS5837-30BA** (przepust M10/M12) | Śruba M10/M12 + przewody | Osobna magistrala I2C, 3,3 V | Pomiar ciśnienia i temp. wody (-20..+85°C); **wlutuj 100 nF X7R bezpośrednio przy czujniku!** | [AliExpress](https://pl.aliexpress.com/item/1005013015345171.html) |
| **Akumulator** | `TP7` (`+BATT`), `TP8` (`GND`) | **Ogniwo 3,7 V (~1000–1400 mAh) z PCM** *(na mróz: seria Low-Temp Li-Po -40°C lub Li-Ion Molicel)* | Płaskie ogniwo / cylinder z PCM | 3,0–4,2 V | Zwykły Li-Po traci pojemność poniżej -10°C; na mróz wybierz ogniwo *Low-Temp* | — |
| **Termistor NTC baterii** | `TP9` (`TS`), `TP8` (`GND`) | **NTC 10 kΩ, 1%, B = 3380 K** *(np. **Murata `NXFT15XH103FA2B050`** lub NTC z pakietu 3-przew.)* | Sonda Ø1,5 mm z przewodami 50 mm | Wejście `TS` układu `BQ24075` | Przyklej taśmą Kapton do ogniwa; **nie montuj `R28` (DNP)!** Blokuje ładowanie <0°C i >45°C | — |
| **Alarm wibracyjny** | `TP2` (`+VSYS`), `TP3` (dren `Q4`) | **Vybronics VC1234B016F** | Silnik monetowy Ø12 × 3,4 mm | 2,7–3,3 V (typ. 48 mA, max 80 mA) | Zakres -20..+60°C; ogranicz PWM w kodzie do `≤ 3,0 V / V_BATT` (~70% przy 4,2 V) | [Vybronics VC1234B016F](https://www.digikey.be/en/products/detail/vybronics-inc/VC1234B016F/9974297) |
| **Alarm dźwiękowy** | `TP1` (`BUZ_A`), `TP4` (`BUZ_B`) | **Same Sky CEB-20D64** | Tarcza piezo Ø20 mm z przewodami ($C_0 = 13\text{ nF}$) | Mostek `IO47`/`IO37` przez `R24`/`R25` (**100 Ω**) + `R32` (**3,3 kΩ**) | Sygnał akustyczny ~6,5 kHz przez ściankę obudowy (-20..+70°C) | [Same Sky CEB-20D64](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/CEB-20D64/412385) |

### 3. Kondensatory SMD MLCC (36 szt. montowanych na PCB + 1 szt. przy `MS5837` – zero `X5R`)

| Wartość | Ilość | Oznaczenia | Obudowa | Parametry (Dielektryk / Napięcie / Tolerancja) | Sprawdzony MPN | Przeznaczenie |
| :--- | :---: | :--- | :---: | :--- | :--- | :--- |
| **100 nF** | 16 *(15 PCB + 1 przy MS5837)* | `C9`, `C11`, `C14`, `C20`, `C23`, `C25`–`C31`, `C36`–`C38` + `1× MS5837` | `0603` | **X7R, 50 V** *(lub 25 V)*, 10% (-55..+125°C) | Samsung `CL10B104KB8NNNC` *(lub Murata `GRM188R71H104KA93D`)* | Odsprzęganie `+3.3V`, `+5V`, `+BATT`, `VDD_LF`, `BNO085 CAP`, `MS5837` |
| **1 µF** | 7 | `C1`, `C6`, `C8`, `C12`, `C13`, `C16`, `C32` | `0603` | **X7R, 25 V**, 10% (-55..+125°C) | Samsung `CL10B105KA8NNNC` *(lub Murata `GRM188R71E105KA12D`)* | `VBUS`, pompa `MCP1252`, reset `EN`, `+3.3V`, `VDD_LF`, `+5V` |
| **4,7 µF** | 3 | `C33`, `C34`, `C35` | `0805` | **X7R, 25 V**, 10% (-55..+125°C) | Murata `GRM21BR71E475KA73L` *(lub Samsung `CL21B475KAFNNNE`)* | Wejście `VBUS`, wyjście `+VSYS` i bateria `+BATT` ładowarki `BQ24075` |
| **10 µF** | 4 | `C4`, `C5`, `C7`, `C10` | `0805` | **X7R, 16 V**, 10% (-55..+125°C) *(w 0805 nie 25 V, bo to X5R)* | Samsung `CL21B106KOQNNNE` *(lub Murata `GRM21BR71C106KE15L`)* | Szyny `+3.3V`, `+5V`, wejście `TPS63802` (`+VSYS`) |
| **22 µF** | 1 | `C3` | `0805` *(lub `1206`)* | W `0805`: **X6S, 16 V**, 20% (-55..+105°C); w `1206`: **X7R, 16 V** | W `0805`: Murata `GRM21BC81C226ME44L` *(lub `1206` jak `C15`)* | Wyjście przetwornicy `TPS63802` (`+3.3V`) |
| **22 µF** *(zmiana z 47 µF)* | 1 | `C15` | `1206` | **X7R, 16 V**, 10–20% (-55..+125°C) | Murata `GRM31CZ71C226ME15L` *(lub TDK `C3216X7R1C226M160AC`)* | Bufor głównej szyny `+VSYS` (suma 36,7 µF ≤ 47 µF max `BQ24075`) |
| **200 pF** | 2 | `C17`, `C21` | `0603` | **C0G / NP0, 50 V, 1%** (-55..+125°C) | Murata `GRM1885C1H201FA01D` *(lub Yageo `CC0603FRNPO9BN201`)* | Rezonans 125 kHz anteny `ANT1` (osie X i Y – 7,2 mH) |
| **130 pF** | 1 | `C22` | `0603` | **C0G / NP0, 50 V, 1%** (-55..+125°C) | Murata `GRM1885C1H131FA01D` *(lub KEMET `C0603C131F5GAC7867`)* | Rezonans 125 kHz anteny `ANT1` (oś Z – 10,6 mH) |
| **18 pF** | 2 | `C18`, `C19` | `0603` | **C0G / NP0, 50 V, 1–5%** (-55..+125°C) | Murata `GRM1885C1H180JA01D` *(lub Samsung `CL10C180JB8NNNC`)* | Kondensatory obciążenia kwarcu `Y2` (12,5 pF) przy `BNO085` |
| **560 pF** | 0 *(DNP)* | `C24` | `0603` | **DNP – nie montować** | — | Nieużywany na linii `/DISP` |

### 4. Rezystory SMD (32 szt. montowane na PCB + 1 szt. DNP – wszystkie `0603`, 1%, 0,1 W, TCR ≤ ±100 ppm/°C)

| Wartość | Ilość | Oznaczenia | Zastosowanie na schemacie |
| :--- | :---: | :--- | :--- |
| **0 Ω (zworka)** | 1 | `R31` *(zmiana z 10 kΩ)* | Sztywne podciągnięcie `XIN` (pin 11) układu `AS3933` do `VDD_LF` przy zegarze z RTC na `XOUT` |
| **10 Ω (1%)** | 1 | `R14` | Filtr RC zasilania `VDD_LF` dla odbiornika `AS3933` |
| **100 Ω (1%)** | 2 | `R24`, `R25` *(zmiana z 47 Ω)* | Szeregowe rezystory ograniczające na wyjściach piezo `CEB-20D64` (`BUZ_A`, `BUZ_B`) |
| **1,6 kΩ (1%)** | 1 | `R20` | Limit prądu wejściowego `ILIM` (~0,97 A) w `BQ24075` |
| **1,8 kΩ (1%)** | 1 | `R21` | Prąd ładowania `ISET` (~495 mA) w `BQ24075` |
| **3,3 kΩ (1%)** | 3 | `R7`, `R8` *(zmiana z 4,7 kΩ)*, `R32` *(nowy)* | `R7`, `R8`: pull-upy głównego I2C (`BNO085`, `MAX17048`, `RV-8803`); `R32`: równolegle między `TP1` a `TP4` (rozładowanie piezo) |
| **4,7 kΩ (1%)** | 2 | `R12`, `R13` | Pull-upy osobnej magistrali I2C czujnika głębokości `MS5837` |
| **5,1 kΩ (1%)** | 2 | `R1`, `R2` | Pull-downy linii `CC1`, `CC2` gniazda USB-C |
| **10 kΩ (1%)** | 11 *(+1 DNP)* | `R6`, `R9`–`R11`, `R15`–`R19`, `R29`, `R30` *(`R28` = DNP)* | Pull-upy/pull-downy linii sterujących *(`R28` na `TS` nie montować przy użyciu termistora NTC na `TP9`!)* |
| **91 kΩ (1%)** | 1 | `R4` | Dolny rezystor dzielnika `FB` w `TPS63802` *(zalecany cienkowarstwowy ±25/50 ppm/°C)* |
| **100 kΩ (1%)** | 6 *(5 + opcj. `R33`)* | `R5`, `R22`, `R23`, `R26`, `R27` + *opcj. `R33`* | Pull-downy bramki MOSFET-a wibracji, `EXTCOMIN`, `SCS`, `5V_EN`, `DISP` + *opcj. `R33` rozładowujący `+5V` do `GND`* |
| **511 kΩ (1%)** | 1 | `R3` | Górny rezystor dzielnika `FB` w `TPS63802` *(zalecany cienkowarstwowy ±25/50 ppm/°C)* |

> [!NOTE]
> - **Złącze ekranu `J3`:** Przed generowaniem PCB upewnij się na schemacie, że piny **6 (`VDDA`)**, **7 (`VDD`)** i **8 (`EXTMODE`)** złącza `J3` są wspólnie podłączone do szyny **`+5V`**, a taśma `LS032B7DD02` trafia pinem 1 (`SCLK`) w pad `1`.
> - **Ujednolicenie `C3` i `C15`:** Jeśli masz miejsce obok `TPS63802`, zmień footprint `C3` z `0805` na `1206` i użyj tego samego kondensatora **Murata `GRM31CZ71C226ME15L` (`22 µF / 16 V / X7R / 1206`)** dla `C3` i `C15`.
> - **Frontlight LED:** Goły panel `Sharp LS032B7DD02` jest czysto refleksyjny. Jeśli dodajesz przednie podświetlenie LED, dołóż przed eksportem PCB drugi klucz (`AO3400A` + rezystor szeregowy + `100 kΩ` pull-down) na wolnym GPIO.
> - **Strojenie anteny 125 kHz i zapas:** Warto dokupić po kilka sztuk kondensatorów `0603` C0G 1% o wartościach sąsiednich (`120 pF`, `150 pF`, `180 pF`, `220 pF`) do ewentualnego dostrajania rezonansu w obudowie, oraz zamówić diody `TPD1E10B06DPYR` (0402) i pasywy `0603` z zapasem min. 10 szt. na wartość.