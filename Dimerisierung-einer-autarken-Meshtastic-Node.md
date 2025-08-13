Im Katastrophenfall ist die bestehende Infrastruktur nicht immer zuverlässig. Fällt beispielsweise das Stromnetz aus, kann auch ein Mesh-Netzwerk schnell funktionsunfähig werden, da es darauf angewiesen ist, dass möglichst viele Knoten aktiv sind, um Nachrichten weiterzuleiten. Deshalb wurde im folgenden Untersucht wie eine Stromnetz unabhängige Lösung implementiert werden könnte.

## Energiebrauch
Am Beispiel des Heltec WiFi LoRa 32 (v3)
| Komponente                           | Stromverbrauch        | Nutzungsanteil | Bemerkung                            |
|---------------------------------------|-----------------------|----------------|---------------------------------------|
| SP32-S3 MCU + BLE                     | ~60 mA                | 80%            |                                       |
| LoRa RX                               | 4.2 mA                | 5%             |                                       |
| LoRa TX (während des Sendens, 100 Nachrichten) | ~100 mA für ~1,5 s  | ~4 mAh / 5%    | 100 Nachrichten/Tag                   |
| OLED Display                          | ~10 mA                | 10%            |                                       |

Gesamtverbrauch pro Tag ~ **1780 mAh**

In der Praxis → **2000 mAh** pro Tag

2000 mAh @ 3,3V → **6.6 Wh** pro Tag

## Energie generierung
| Jahreszeit         | ⌀ Globalstrahlung (kWh/m²/Tag) | Nennleistung für 6,6 Wh/Tag | Praxis-Nennleistung |
|--------------------|--------------------------------|-----------------------------|---------------------|
| Sommer             | 5–6                            | 1,6–1,9 W                   | 2–3 W               |
| Frühling / Herbst  | 3–4                            | 2,4–3,3 W                   | 3–5 W               |
| Winter             | 1–2                            | 4,7–9,4 W                   | 7–12 W              |

Für einen ganzjährigen Dauerbetrieb ist ein **12 W** Solar-Panel nötig.

## Energiespeicher
Ein Energiespeicher wird benötig um die Zeit ohne Sonneneinstrahlung zu überbrücken.
Um eine Nacht zu überstehen sollte bereits ein Akku mit etwa einer Tagesleistung ausreichen also etwa 2000 mAh @ 3,3V.
Um Schlechtwetterperioden ohne Ausfälle überstehen zu können ist es zu empfehlen mehrere den Akku auf mehrere Tagesleistungen zu dimensionieren, z.B 10.000 mAh wenn schlecht Wetterperioden von 5 Tagen zu erwarten sind.

Quellen:

Energieberechnung:
> ESP & Bluetooth: 
>>https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf
>>https://github.com/espressif/esp-idf/issues/947#issuecomment-500312453

>LoRa:
>>https://cdn.sparkfun.com/assets/6/b/5/1/4/SX1262_datasheet.pdf
>>https://www.thethingsnetwork.org/forum/t/sx1262-applications/28685

>OLED:
>>https://bitbanksoftware.blogspot.com/2019/06/how-much-current-do-oled-displays-use.html

Solarberechnung:
>Einstrahlung per Jahreszeit - Deutschland:
>>https://www.ise.fraunhofer.de/content/dam/ise/en/documents/publications/studies/recent-facts-about-photovoltaics-in-germany.pdf
