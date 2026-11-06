### 🤿 Hardware Architecture & BOM

| Kategoria | Komponent / Model | Obudowa (Package) | Interfejs | Napięcie | Rola w projekcie | Link / Dokumentacja |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mikrokontroler / Łączność** | ESP32-S3-MINI-1 (Espressif) | Moduł SMD 15,4 × 20,5 mm | SPI / I2C / GPIO | 3.0V – 3.6V | Główny procesor komputera, BLE i Wi-Fi | [ESP32-S3-MINI-1 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-mini-1_mini-1u_datasheet_en.pdf) |
| **Wyświetlacz** | 3.2" IPS TFT (ST7789V2) | 18-pin FPC | 4-wire SPI | 3.3V / 9–12V LED | Główny ekran komputera (240×320) | [AliExpress](https://pl.aliexpress.com/item/1005012627640739.html) |
| **Sensor głębokości** | Keller / MS5837 | Śruba M10/M12 | I2C | 3.3V | Pomiar ciśnienia wody i temperatury | [AliExpress](https://pl.aliexpress.com/item/1005013015345171.html) |
| **Transmiter butli** | AS3933 (ScioSense) | QFN16 / TSSOP16 | SPI | 3.3V | 3-kanałowy odbiornik niskiej częstotliwości (LF 15–150 kHz) | [ScioSense AS3933](https://www.sciosense.com/as3933-lf-receiver-ic-2/) |
| **Kompas / IMU** | BNO085 (CEVA / Hillcrest) | LGA-28 (5.2×3.8×1.1 mm) | I2C / SPI | 2.4V – 3.6V | Goły scalak 9-DoF z wbudowanym SH-2 (hardware sensor fusion) | [CEVA BNO080/085 Datasheet](https://www.ceva-ip.com/product/bno080-085/) |
| | | | | | | [AliExpress](https://pl.aliexpress.com/item/1005013237105963.html) |
| **Przyciski (x3)** | DRV5032FADBZR | SOT-23 | GPIO (EXTI) | 3.3V | Magnetyczne przyciski hermetyczne przez obudowę | [Infineon](https://www.infineon.com/part/TLV4964-5TB) |
| **Zasilanie** | Li-Po 3.7V (~1000–1400 mAh) | Płaskie ogniwo | Power Rail | 3.0V – 4.2V | Płaskie ogniwo z | |
| **Regulator 3,3 V** | TPS63802DLAR (TI) | VSON-10 | | | Stabilne 3,3 V z baterii 3,0–4,2 V, do 2 A | |
| **Ładowarka** | MCP73831T-2ACI/OT (Microchip) | SOT-23-5 | | | Ładowanie Li-Po 4,2 V, do 500 mA | |
| **Pomiar baterii** | MAX17048G+T10 (Analog Devices) | TDFN-8 | | | Procent naładowania przez I2C | |
| **Podświetlenie** | TPS61169DCKR (TI) | SC70-5 | | | Sterowanie LED ekranu z PWM, jeśli pasuje do danych ekranu | |
| **Alarm wibracyjny** | Vybronics VC1234B016F | Silnik ~12 × 3,4 mm | | 3V (2,7–3,3V) | Wyczuwalne ostrzeżenia podczas nurkowania, 2,0 G | [Vybronics VC1234B016F](https://www.digikey.be/en/products/detail/vybronics-inc/VC1234B016F/9974297) |
| **Sterowanie alarmem** | AO3400A + dioda 1N4148W | SOT-23 + SOD-123 | | | Włączanie silnika z pinu GPIO | |
| **Alarm dźwiękowy** | Murata 7BB-20-6L0 | Tarcza piezo Ø20 mm, 0,42 mm, przewody | GPIO (PWM) | Maks. 3V AC | Sygnał dźwiękowy przez ściankę obudowy, ok. 6,3 kHz | [Murata 7BB-20-6L0](https://uk.farnell.com/murata/7bb-20-6l0/sounder-6-3khz-ext-drive/dp/1192520) |
| **Zegar RTC** | Micro Crystal RV-8803-C7 | SON-8, 3,2 × 1,5 × 0,8 mm | I2C | 1.5V – 5.5V | Zegar z kompensacją temperatury, ±3 ppm, budzenie ESP32-S3 przez INT | [RV-8803-C7 Datasheet](https://static.chipdip.ru/lib/274/DOC029274577.pdf) |
| **Złącze ekranu** | Hirose FH12-18S-0.5SH(55) | FPC 18-pin, raster 0,5 mm | | | Podłączenie wyświetlacza | |
| **Ochrona ESD** | TPD1E10B06DPYR (TI) | 0402 | | | Ochrona linii ładowania i USB, po jednej diodzie na linię | |
_____________________________________________________________________________


_______________________________________________________________________________
| Kategoria | Komponent / Model | Obudowa (Package) | Interfejs | Napięcie | Rola w projekcie | Link / Dokumentacja |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Mikrokontroler / Łączność** | **ESP32-S3-MINI-1** (Espressif) | Moduł SMD 15,4 × 20,5 mm | SPI / I2C / GPIO | 3.0V – 3.6V | Główny procesor komputera, BLE i Wi-Fi | [ESP32-S3-MINI-1 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3-mini-1_mini-1u_datasheet_en.pdf) |
| **Wyświetlacz** | **Sharp LS032B7DD02** (z panelem Frontlight LED) | 10-pin FPC (aktywny: 67 × 42 mm) | **3-wire SPI** + `EXTCOMIN` | **3.3V** (`VDD` logiki) / **5.0V** (`VDDA` matrycy) | Ekran 3.2" Memory LCD (336×536 px), widoczny w słońcu i w ciemności, pobór ~0,2 mA | [LS032B7DD02 Spec](https://www.sharpsde.com/products/displays/memory-lcd/) |
| **Złącze ekranu** | **Hirose FH12-10S-0.5SH(55)** | FPC 10-pin, raster 0,5 mm (ZIF) | — | — | Podłączenie taśmy 10-pin ekranu Sharp LS032B7DD02 | [Hirose FH12-10S-0.5SH](https://www.digikey.pl/pl/products/detail/hirose-electric-co-ltd/FH12-10S-0-5SH-55/1110356) |
| **Pompa ładunkowa 5,0 V (Matryca)** | **MCP1252-33X50I/MS** (Microchip) (zamiast TPS61169) | MSOP-8 | Pin `SHDN` (GPIO) | Wej: 3.3V $\rightarrow$ Wyj: 5.0V (do 120 mA) | Bezcewkowa pompa ładunkowa generująca czyste 5.0V dla `VDDA` ekranu i bufora `EXTCOMIN` | [MCP1252 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/21752B.pdf) |
| **Translator 5V dla `EXTCOMIN`** | **SN74AHCT1G125DBVR** (TI) | SOT-23-5 | GPIO (Timer PWM 1–60 Hz) | Zasilanie `VCC`: 5.0V (Wej: 3.3V $\rightarrow$ Wyj: 5.0V) | Podnosi poziom sygnału `EXTCOMIN` z 3.3V (ESP32-S3) do wymaganych przez matrycę 5.0V | [SN74AHCT1G125 Datasheet](https://www.ti.com/lit/ds/symlink/sn74ahct1g125.pdf) |
| **Sterowanie Frontlight LED** | **AO3400A** + rezystor **68 Ω (0603)** | SOT-23 | GPIO (LEDC PWM) | 3.3V / 5.0V | Płynna regulacja jasności przedniego podświetlenia ekranu w nocy / pod wodą (5–15 mA) | [AO3400A Datasheet](https://www.aosmd.com/res/data_sheets/AO3400A.pdf) |
| **Sensor głębokości** | Keller / MS5837-30BA | Śruba M10/M12 | I2C | 3.3V | Pomiar ciśnienia wody i temperatury | [AliExpress](https://pl.aliexpress.com/item/1005013015345171.html) |
| **Transmiter butli** | AS3933 (ScioSense) | QFN16 / TSSOP16 | SPI | 3.3V | 3-kanałowy odbiornik niskiej częstotliwości (LF 15–150 kHz) | [ScioSense AS3933](https://www.sciosense.com/as3933-lf-receiver-ic-2/) |
| **Kompas / IMU** | BNO085 (CEVA / Hillcrest) | LGA-28 (5.2×3.8×1.1 mm) | I2C / SPI | 2.4V – 3.6V | Goły scalak 9-DoF z wbudowanym SH-2 (hardware sensor fusion) | [CEVA BNO080/085 Datasheet](https://www.ceva-ip.com/product/bno080-085/) |
| **Przyciski (x3)** | DRV5032FADBZR | SOT-23 | GPIO (EXTI) | 3.3V | Magnetyczne przyciski hermetyczne przez obudowę | [TI DRV5032](https://www.ti.com/lit/ds/symlink/drv5032.pdf) |
| **Zasilanie** | Li-Po 3.7V (~1000–1400 mAh) | Płaskie ogniwo | Power Rail | 3.0V – 4.2V | Płaskie ogniwo z zabezpieczeniem PCM | — |
| **Regulator 3,3 V** | TPS63802DLAR (TI) | VSON-10 | — | 3.0–4.2V $\rightarrow$ 3.3V | Stabilne 3,3 V z baterii 3,0–4,2 V, do 2 A | [TPS63802 Datasheet](https://www.ti.com/lit/ds/symlink/tps63802.pdf) |
| **Ładowarka** | MCP73831T-2ACI/OT (Microchip) | SOT-23-5 | — | 5.0V (USB) $\rightarrow$ 4.2V | Ładowanie Li-Po 4,2 V, do 500 mA | [MCP73831 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/20001984g.pdf) |
| **Pomiar baterii** | MAX17048G+T10 (Analog Devices) | TDFN-8 | I2C | 3.3V | Procent naładowania przez I2C | [MAX17048 Datasheet](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX17048-MAX17049.pdf) |
| **Alarm wibracyjny** | Vybronics VC1234B016F | Silnik ~12 × 3,4 mm | — | 3V (2,7–3,3V) | Wyczuwalne ostrzeżenia podczas nurkowania, 2,0 G | [Vybronics VC1234B016F](https://www.digikey.be/en/products/detail/vybronics-inc/VC1234B016F/9974297) |
| **Sterowanie alarmem** | AO3400A + dioda 1N4148W | SOT-23 + SOD-123 | GPIO | 3.3V | Włączanie silnika z pinu GPIO + dioda gasząca przepięcia | — |
| **Alarm dźwiękowy** | Murata 7BB-20-6L0 | Tarcza piezo Ø20 mm, 0,42 mm, przewody | GPIO (PWM) | Maks. 3V AC | Sygnał dźwiękowy przez ściankę obudowy, ok. 6,3 kHz | [Murata 7BB-20-6L0](https://uk.farnell.com/murata/7bb-20-6l0/sounder-6-3khz-ext-drive/dp/1192520) |
| **Zegar RTC** | Micro Crystal RV-8803-C7 | SON-8, 3,2 × 1,5 × 0,8 mm | I2C | 1.5V – 5.5V | Zegar z kompensacją temperatury, ±3 ppm, budzenie ESP32-S3 przez INT | [RV-8803-C7 Datasheet](https://static.chipdip.ru/lib/274/DOC029274577.pdf) |
| **Ochrona ESD** | TPD1E10B06DPYR (TI) | 0402 | — | — | Ochrona linii ładowania i USB, po jednej diodzie na linię | [TPD1E10B06 Datasheet](https://www.ti.com/lit/ds/symlink/tpd1e10b06.pdf) |