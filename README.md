# Pen Plotter (CoreXY, ESP32 + Arduino Nano)

Stav: kód **nebol kompilovaný ani testovaný na hardvéri**. Oživuj po krokoch (časť 6).

## 1. Rozmery
| Položka | Hodnota |
|---|---|
| Pracovná plocha stroja | 550 × 500 mm |
| A2 (594 × 420) naležato | max. 550 × 400 (okraj cca 10 mm hore/dole) |
| Kresba 500 × 500 | papier A1 (841 × 594) |

## 2. Materiál
Máš: ESP32, Nano, 2× stepper (ideálne NEMA17), 2× TB6600, 1× servo.

Dokúpiť:
- zdroj 24 V, min. 3 A; step-down 24 → 5 V / 3 A
- profily 2040: 4× 750 mm (rám), 1× 2020 alebo 2040 cca 700 mm (pohyblivý most X)
- V-slot kolieska alebo lineárne vedenia MGN12 (Y vľavo, Y vpravo, X)
- remeň GT2 6 mm cca 8 m, 2× remenica 20z, 8× kladka (idler)
- 3D tlačené/frézované diely: držiaky motorov, rohové kladky, spoje mosta, vozík s perom
- E-STOP (hríbové tlačidlo), poistka, odpory 1 kΩ a 2 kΩ, kondenzátor 470 µF k servu

STL diely tu **nie sú**. Vezmi existujúci CoreXY plotter rám alebo ich navrhni (FreeCAD/Fusion).

## 3. Mechanika
- Motory sú pevne v dvoch zadných rohoch, predné rohy majú kladky.
- Dva rovnako napnuté remene vedené podľa CoreXY schémy (kríženie v dvoch výškach, remene sa nedotýkajú).
- Most musí byť kolmý na Y. Over meraním uhlopriečok.
- Pero: zvislé vedenie, dole tlačí vlastnou váhou (prípadne slabá gumička), servo ho iba **zdvíha**.
  Tak sa vyrovnajú nerovnosti stola.
- Rám stojí na nožičkách okolo prilepeného papiera. Zafixuj ho, nesmie sa hýbať.

## 4. Zapojenie
| Odkiaľ | Kam |
|---|---|
| Nano D2 | TB6600 A: PUL+ |
| Nano D5 | TB6600 A: DIR+ |
| Nano D3 | TB6600 B: PUL+ |
| Nano D6 | TB6600 B: DIR+ |
| Nano GND | oba TB6600: PUL−, DIR− |
| TB6600 ENA+/ENA− | nezapojené |
| 24 V (+ poistka, E-STOP) | oba TB6600 VCC, GND; vstup step-downu |
| TB6600 A+ A− B+ B− | cievky motora (páry nájdeš multimetrom) |
| Step-down 5 V | ESP32 VIN, Nano 5V, servo červený |
| Nano D9 | servo signál |
| ESP32 GPIO17 (TX) | Nano D0 (RX) |
| Nano D1 (TX) | 1 kΩ → ESP32 GPIO16 (RX); z GPIO16 2 kΩ → GND |
| GND | všetko spoločne |

Delič je nutný, ESP32 nie je 5 V tolerantný.
ESP32-WROVER používa GPIO16/17 pre PSRAM, vtedy zmeň piny.

**TB6600:** mikrokrok 1/8 (1600 pulzov/ot.) a prúd nastav DIP prepínačmi podľa potlače na
tvojom kuse (klony sa líšia) a podľa štítku motora. Prepínaj len bez napájania.
Nikdy neodpájaj motor pod napätím.

## OLED displej (voliteľný)
SSD1306 128×64 I2C (adresa 0x3C):

| OLED | Nano |
|---|---|
| VCC | 5 V |
| GND | GND |
| SDA | A4 |
| SCL | A5 |

- Knižnica: **SSD1306Ascii** (Bill Greiman), cez Library Manager.
- `#define use_oled true/false` na začiatku `nano.ino`.
- 1,3" displeje bývajú SH1106: v `oled.h` zmeň typ na `SH1106_128x64`.
- I2C nie je na dlhé káble. Drž ich do cca 50 cm a ďalej od káblov motorov.
- Displej sa obnovuje len medzi ťahmi, počas dlhého ťahu teda chvíľu stojí.
- Zobrazuje: WiFi (počet pripojených), stav, priebeh, odhad času, chyby a rady.
- Po zmene nahraj znova **obe** dosky.

## 5. Nahratie
Arduino IDE (CMake netreba):
1. `nano/nano.ino`: doska Arduino Nano (klony často „Old Bootloader“), knižnica Servo.
   **Počas nahrávania odpoj D0** a externých 5 V.
2. `esp32/esp32.ino` (+ `web.h`): balík esp32 od Espressif, doska ESP32 Dev Module,
   partition scheme s LittleFS/SPIFFS (default stačí). Zmeň heslo `PASS`.

## 6. Oživenie
1. Bez remeňov: servo a smer motorov. Uprav `PEN_UP`, `PEN_DOWN`.
2. WiFi `PenPlotter` → `http://192.168.4.1`
3. Jog X+ musí ísť doprava, Y+ dozadu (od teba):

| Čo vidíš | Oprava |
|---|---|
| X aj Y opačne | zmeň `INV_A` aj `INV_B` |
| X správne, Y opačne | prehoď motory A a B |
| Y správne, X opačne | prehoď motory A a B a zmeň `INV_A` aj `INV_B` |
| X a Y sú vymenené | zmeň iba jeden `INV` a otestuj znova |

4. Kalibrácia: jog 5× 50 mm, zmeraj a uprav `STEPS_MM`.
5. Vozík ručne (bez napájania motorov) do predného ľavého rohu → zapni → **Tu je nula**.
6. **Obísť rámik**, potom nahraj súbor → **Nahrať** → **Štart**.

## 7. Súbory na kreslenie
- **SVG** (najpresnejšie): Inkscape, export z KiCad. Text preveď na krivky (Path → Object to Path),
  klony `<use>` rozpoj. Výplne sa kreslia len ako obrys.
- **PNG/JPG**: „čiary“ pre kresby a výkresy, „výplň“ pre siluety.
- Mierka sa prispôsobí zvolenej ploche (nie 1:1).

## 8. Bezpečnosť a limity
- Bez koncových spínačov: po zapnutí, STOP s vypnutím napájania či strate krokov nastav nulu znova.
- Softvérové STOP nenahrádza E-STOP na 24 V.
- Web: WPA2 heslo, hlavička proti CSRF, sanitizácia SVG. Nie je tam prihlásenie ani HTTPS:
  kto pozná WiFi heslo, ovláda stroj. Nepripájaj ho do internetu.

## 9. Ďalšie vylepšenia
Koncové spínače a homing, TMC2209 (tichšie), mierka 1:1 pre výkresy, DXF import,
FluidNC/GRBL namiesto vlastného firmvéru.
