### 🤿 Hardware Architecture & BOM

| Kategoria | Komponent / Model | Interfejs | Napięcie | Rola w projekcie | Link / Dokumentacja |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MCU** | STM32G474RET6 (LQFP64) | Core / DMA | 3.3V | Rdzeń 170 MHz, obliczenia Bühlmann ZHL-16C, obsługa UI | [ST Microelectronics](https://www.st.com/en/microcontrollers-microprocessors/stm32g474re.html) |
| **Wyświetlacz** | 3.2" IPS TFT (ST7789V2) | 4-wire SPI | 3.3V / 9–12V LED | Główny ekran komputera (240×320) | [AliExpress](https://pl.aliexpress.com/item/1005012627640739.html) |
| **Sensor głębokości** | Keller / MS5837 (śruba M10/M12) | I2C | 3.3V | Pomiar ciśnienia wody i temperatury | [AliExpress](https://pl.aliexpress.com/item/1005013015345171.html) |
| **Transmiter butli** | AS3933 (ScioSense) | SPI | 3.3V | 3-kanałowy odbiornik niskiej częstotliwości (LF 15–150 kHz) | [ScioSense AS3933](https://www.sciosense.com/as3933-lf-receiver-ic-2/) |
| **Kompas / IMU** | BNO085 (9-DoF) | I2C / SPI | 3.3V | Cyfrowy kompas z kompensacją przechyłu (tilt compensation) | [AliExpress](https://pl.aliexpress.com/item/1005012691523025.html) |
| **Pamięć zewnętrzna** | W25Q128JV (16 MB / 128 Mb) | SPI | 3.3V | Zapis logów nurkowych (LittleFS), bitmapy, fonty UI | [AliExpress](https://pl.aliexpress.com/item/1005013237105963.html) |
| **Bluetooth (BLE)** | Raytac MDBT42Q (nRF52832) | UART | 3.3V | Zrzut logów do telefonu, aktualizacja firmware | [Kamami](https://kamami.pl/moduly-bluetooth/574416-mdbt42q-512kv2-modul-bluetooth-low-energy-nrf52832-5906623429882.html) |
| **GPS** | u-blox MAX-M10S | I2C / UART | 3.3V | Zapis punktu wejścia/wyjścia (na powierzchni) | [DigiKey](https://www.digikey.pl/pl/products/detail/u-blox/MAX-M10S-00B/15712906) |
| **Przyciski (x3)** | TLV4964-5TB (Omnipolar Hall) | GPIO (EXTI) | 3.3V | Magnetyczne przyciski hermetyczne przez obudowę | [Infineon](https://www.infineon.com/part/TLV4964-5TB) |
| **Zasilanie** | Akumulator Li-Po 3.7V (~1000–1400 mAh) | Power Rail | 3.0V – 4.2V | Płaskie ogniwo z wbudowanym zabezpieczeniem PCM | Dowolne z PCM (np. 503450 / 405060) |