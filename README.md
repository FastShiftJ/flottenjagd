# Flottenjagd

Schiffe versenken in 3D für den Browser, von Fast-Shift_J Studios. Alles steckt in einer einzigen Datei, `index.html`, und läuft auch ohne Internet.

## Spielen

`index.html` herunterladen und im Browser öffnen. Es muss nichts installiert oder gebaut werden.

## Was drin ist

- Zwei Felder mit 10 mal 10 Kästchen und fünf Schiffe, die man zieht, dreht oder zufällig verteilen lässt
- KI in drei Stufen. Sie kennt nur Treffer, Wasser, versenkte Schiffe und ihr eigenes Radar
- Zu zweit an einem Gerät, mit verdecktem Wechselbildschirm
- Modus Klassisch und Modus Spezial mit je einmal Radar, Torpedo und Luftangriff
- Kamera, die mit der Granate mitfliegt, und Wasser auf der Linse bei Fehlschüssen
- 2D-Ansicht zum Umschalten. Sie springt auch ein, wenn ein Gerät kein WebGL 2 kann
- Statistik, Ton an/aus und angefangene Partien fortsetzen. Gespeichert wird nur im eigenen Browser

## Regeln in Kürze

Schiffe dürfen sich nicht berühren, auch nicht über Eck. Nach einem Treffer darf man nochmal schießen (im Menü abschaltbar). Jeder Spezialeinsatz zählt als ganzer Zug.

## Aufbau von `index.html`

- Spiellogik und KI stehen zwischen `ENGINE-START` und `ENGINE-ENDE`, unabhängig vom Bildschirm
- Die 3D-Ansicht ist das Objekt `V`, die Effekte der 2D-Ansicht sind `fx`
- Eingebettet sind three.js r159 und die Schriftfamilie Saira, Lizenzen siehe `THIRD-PARTY-LICENSES.txt`
