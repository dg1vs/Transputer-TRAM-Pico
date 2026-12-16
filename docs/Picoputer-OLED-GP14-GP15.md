# Transputer-Picoputer · OLED an GP14/GP15

**Layoutentscheidung vom 28.11.2026.** Das SSD1306-Display kommt an I²C1 des Raspberry Pi Pico 2. Für den Emulator genügt das interne RAM. Auf dieser Platine entfällt das externe SPI-RAM.

## Jetzt im KiCad-Schaltplan

| Signal am OLED | GPIO am Pico 2 | Physische Pinnummer am Pico 2 |
|---|---|---:|
| SDA | GP14 (I²C1 SDA) | 19 |
| SCL | GP15 (I²C1 SCL) | 20 |

- [ ] OLED-SDA mit Pico-Pin 19 und OLED-SCL mit Pico-Pin 20 verbinden. Versorgung und Masse nach der Pinfolge des verwendeten Displaymoduls zuordnen.
- [ ] GP16 (Pin 21) für Transputer-LinkIn und GP17 (Pin 22) für LinkOut vorsehen.

## Später in der Firmware

- [ ] In `pico_transputer_config.h` die drei OLED-Definitionen setzen und die Pinbelegung im Kommentar darüber aktualisieren.

```c
#define TP3_OLED_I2C       i2c1
#define TP3_OLED_SDA_PIN   14u
#define TP3_OLED_SCL_PIN   15u
```

- [ ] `TRANS_USE_SPI_RAM` auf `0` belassen. OLED-Adresse `0x3C` und Bustakt `400000u` sind bereits eingestellt.
- [ ] Aus `TP3_USED_GPIO_MASK` die vier Einträge `TP3_SPI_RAM_RX_PIN`, `TP3_SPI_RAM_CSN_PIN`, `TP3_SPI_RAM_SCK_PIN` und `TP3_SPI_RAM_TX_PIN` entfernen. Die letzte Zeile der Maske lautet dann `TP3_GPIO_BIT(TP3_NOT_ERROR_PIN))`. Im folgenden `_Static_assert` die erwartete Anzahl eindeutiger GPIOs von `15` auf `11` ändern.
- [ ] Firmware auf dem Entwicklungsrechner bauen, Pico 2 flashen und die Startanzeige **Picoputer** auf dem OLED prüfen.

Der Displaytreiber übernimmt Controller und Pins über `status_display`. Die Änderungen an der zentralen Konfiguration reichen für die Umstellung aus.

### Falls der SPI-RAM-Treiber später aus dem Projekt entfernt wird

CMake baut `t4mod/spi_ram.c` auch bei `TRANS_USE_SPI_RAM=0`. Solange die Datei in der Quellliste steht, benötigt sie die `TP3_SPI_RAM_*`-Definitionen zum Kompilieren. Für den Display-Umbau können diese Definitionen im Header stehen bleiben. Bei einer späteren Bereinigung zuerst `t4mod/spi_ram.c` aus `CMakeLists.txt` nehmen und dann die zugehörigen Definitionen entfernen.

## Referenzen

- [GPIO-Belegung und Kollisionsprüfung](https://github.com/dg1vs/Transputer-Picoputer/blob/main/pico_transputer_config.h#L24-L105)
- [Initialisierung des OLED-Treibers](https://github.com/dg1vs/Transputer-Picoputer/blob/main/helper/oled096.c#L314-L329)
- [CMake-Quellliste](https://github.com/dg1vs/Transputer-Picoputer/blob/main/CMakeLists.txt#L54)
- [Offizielles Pinout des Raspberry Pi Pico 2](https://pip-assets.raspberrypi.com/categories/1005-raspberry-pi-pico-2/documents/RP-008301-DS-1-Pico-2-Pinout.pdf)
