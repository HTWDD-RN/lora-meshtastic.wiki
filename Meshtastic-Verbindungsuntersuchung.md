Zur Auswertung der Netzstabilität von Meshtastic ist ein script entstanden welches automatisiert Nachrichten mit der aktuellen Zeit versendet.
Das Script basiert auf der meshtastic Library welche von Meshtastic zur verfügunggestellt wird und verbundene Meshtastic Geräte steuern und auslesen kann.

Es erkennt automatisch per serial verbundene Meshtastic Geräte und liest die verfügbaren Channel aus. Mit Abfrage über die Konsole kann der channel für den Test ausgewählt werden.

Nach dem der Channel ausgewählt ist wird nun noch das Zeitintervall abgefragt in dem Nachrichten versendet werden sollen. Für Langzeittests empfiehlt die Zeit zwischen 2 Narichten auf mehrere Minuten zu setzen um das Netzwerk nicht zu überlasten.

Das Script ist [hier](https://github.com/HTWDD-RN/lora-meshtastic/blob/main/Meshtastic%20Netzwerkqualit%C3%A4t%20Scripte/automated_send.py) zu finden