## Automatisierte Narichten

Zur Auswertung der Netzstabilität von Meshtastic ist ein [Script](https://github.com/HTWDD-RN/lora-meshtastic/blob/main/Meshtastic%20Netzwerkqualit%C3%A4t%20Scripte/automated_send.py) entstanden welches automatisiert Nachrichten mit der aktuellen Zeit versendet.
Das Script basiert auf der meshtastic Library welche von Meshtastic zur verfügunggestellt wird und verbundene Meshtastic Geräte steuern und auslesen kann.

Es erkennt automatisch per serial verbundene Meshtastic Geräte und liest die verfügbaren Channel aus. Mit Abfrage über die Konsole kann der channel für den Test ausgewählt werden.

Nach dem der Channel ausgewählt ist wird nun noch das Zeitintervall abgefragt in dem Nachrichten versendet werden sollen. Für Langzeittests empfiehlt die Zeit zwischen 2 Narichten auf mehrere Minuten zu setzen um das Netzwerk nicht zu überlasten.

Das Script ist [hier](https://github.com/HTWDD-RN/lora-meshtastic/blob/main/Meshtastic%20Netzwerkqualit%C3%A4t%20Scripte/automated_send.py) zu finden.

## Auswertung

Um die Daten auszuwerten und zu Plotten gibt es ein weiteres [Script](https://github.com/HTWDD-RN/lora-meshtastic/tree/main/Meshtastic%20Netzwerkqualit%C3%A4t%20Scripte). Jeder Teilnehmer/Empfänger des Testchannels sollte dazu seinen Chatlog des Channels zur Verfügung stellen, dazu in der Mashtastic App lange auf eine Nachricht drücken und dann die Testnachrichten auswählen und kopieren.

Die Nachrichten müssen in der "logs" Variable des Scriptes eingefügt werden.

Das Script erstellt ein Plot über den Zeitlichenverlauf des Testzeitraums und zeigt wenn Narichten angekommen sind. Zusätzlich wird in der Konsole der Paketverlust ausgegeben pro Empfänger und pro Zeitabschnitt in dem Nachrichten angekommen sind. Da die Meshtastic Geräte nur eine bestimmte Anzahl an Empfangenen Narichen vorhalten und ältere Verloren gehen, wird im script ein Zeitabschnitt als ein Intervall definiert ohne eine Lücke von mehr als 4 Stunden.

Das script ist [hier](https://github.com/HTWDD-RN/lora-meshtastic/tree/main/Meshtastic%20Netzwerkqualit%C3%A4t%20Scripte) zu finden.

Das Auswertungsscript kann noch deutlich in dem man die Empfänger auch durch ein Script ausliest:
* so erhält man weitere details wie die route und anzahl der hopps
* es wird das Problem umgangen das das Meshtastic Gerät nur eine bestimmt Anzahl an Narichten vorhält und so verloren gehen können
