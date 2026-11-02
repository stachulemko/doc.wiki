### 🤿 Hardware Architecture & BOM

| Kategoria | Komponent / Model | Obudowa (Package) | Interfejs | Napięcie | Rola w projekcie | Link / Dokumentacja |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MCU** | STM32G474RET6 | LQFP64 | Core / DMA | 3.3V | Rdzeń 170 MHz, obliczenia Bühlmann ZHL-16C, obsługa UI | [ST Microelectronics](https://www.st.com/en/microcontrollers-microprocessors/stm32g474re.html) |
| **Wyświetlacz** | 3.2" IPS TFT (ST7789V2) | 18-pin FPC | 4-wire SPI | 3.3V / 9–12V LED | Główny ekran komputera (240×320) | [AliExpress](https://pl.aliexpress.com/item/1005012627640739.html) |
| **Sensor głębokości** | Keller / MS5837 | Śruba M10/M12 | I2C | 3.3V | Pomiar ciśnienia wody i temperatury | [AliExpress](https://pl.aliexpress.com/item/1005013015345171.html) |
| **Transmiter butli** | AS3933 (ScioSense) | QFN16 / TSSOP16 | SPI | 3.3V | 3-kanałowy odbiornik niskiej częstotliwości (LF 15–150 kHz) | [ScioSense AS3933](https://www.sciosense.com/as3933-lf-receiver-ic-2/) |
| **Kompas / IMU** | BNO085 (CEVA / Hillcrest) | LGA-28 (5.2×3.8×1.1 mm) | I2C / SPI | 2.4V – 3.6V | Goły scalak 9-DoF z wbudowanym SH-2 (hardware sensor fusion) | [CEVA BNO080/085 Datasheet](https://www.ceva-ip.com/product/bno080-085/) |
| **Pamięć zewnętrzna** | W25Q128JVSIQ | SOIC-8 (208 mil) | SPI | 3.3V | Zapis logów nurkowych (LittleFS), bitmapy, fonty UI | [AliExpress](https://pl.aliexpress.com/item/1005013237105963.html) |
| **Bluetooth (BLE)** | Raytac MDBT42Q-AT, (nRF52832) | Moduł SMD | UART | 3.3V | Zrzut logów do telefonu, aktualizacja firmware | [Kamami](https://kamami.pl/moduly-bluetooth/574416-mdbt42q-512kv2-modul-bluetooth-low-energy-nrf52832-5906623429882.html) |
| **GPS** | u-blox MAX-M10S | LCC-18 (9.7×10.1 mm) | I2C / UART | 3.3V | Zapis punktu wejścia/wyjścia (na powierzchni) | [DigiKey](https://www.digikey.pl/pl/products/detail/u-blox/MAX-M10S-00B/15712906) |
| **Przyciski (x3)** | DRV5032FADBZR | SOT-23 | GPIO (EXTI) | 3.3V | Magnetyczne przyciski hermetyczne przez obudowę | [Infineon](https://www.infineon.com/part/TLV4964-5TB) |
| **Zasilanie** | Li-Po 3.7V (~1000–1400 mAh) | Płaskie ogniwo | Power Rail | 3.0V – 4.2V | Płaskie ogniwo z 
| **Antena do gps** | Taoglas SGGP.18.4.A.08	 | Power Rail | 3.0V – 4.2V | Płaskie ogniwo z wbudowanym zabezpieczeniem PCM | Dowolne z PCM (np. 503450 / 405060) |