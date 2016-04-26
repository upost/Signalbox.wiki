Diese App ist noch nicht fertig und läuft leider nicht 100% stabil, außerdem ist sie unvollständig. Wer möchte, kann sie auf eigenes Risiko ausprobieren.

# Kurzanleitung

Nach dem ersten Start erwartet die App die Eingabe von IP-Adresse und Port des verwendeten SRCPd-Servers. In meinem Fall ist das ein Raspberry Pi mit DDL (Digital Direct). Die Einstellung kann später geändert werden (Taste mit Schraubschlüssel). Danach wird die gewünschte Größe des Gleisbildstellpults in Segmenten horizontal/vertikal abgefragt. Achtung: Dieser Wert lässt sich später nicht mehr ändern.

Danach kann man beginnen, das Gleisbild und die Loks zu erfassen.

Die beiden oberen Tasten unten stellen die Verbindung zum Server her (grün wenn verbunden, rot wenn nicht) und schalten den Strom an oder aus (grün wenn an, rot wenn aus). Der SRCPd merkt sich das natürlich alles, d.h. wenn man bei angeschaltetem Strom die Verbindung trennt, bleibt der Strom an und wenn man die App dann erneut startet und sich wieder verbindet, ist der Strom immer noch an.

# Gleisbild

Links unten die Bleistift-Taste drücken. Ein beliebiges Feld im Gleisbild antippen. Es erscheint eine Auswahlbox mit Segmenten, die man einfügen kann. Bearbeiten beenden mit erneutem Drücken des Bleistifts. Alles wird sofort gespeichert.

Um Weichen mit realen Magnetartikeldecodern zu verknüpfen, auf eine Weiche tippen und halten. Es erscheint ein Einstellungsdielog, wo Bus und Adresse gesetzt werden können. Dort gibt's auch eine Test-Taste, um die Weiche auszuprobieren.

# Triebfahrzeuge

Rechts unten die Taste "Neue Lok" drücken. Bus und Adresse sind einzugeben, außerdem kann man ein Bild wählen. Je nach Gerät ist es hier sogar möglich, ein Foto zu schießen und sofort zu speichern. Alternativ kann man ein auf dem Gerät in der Galerie gespeichertes Foto verwenden.

# Fahren

Alle Loks erscheinen mit ihren Fotos rechts in einer scrollbaren Leiste. Einfach eine Lok antippen. Es erscheint ein Fahrregler sowie Tasten für die Funktionen Licht und F1-F4 sowie Richtung und Nothalt (0). Um den Fahrregler für diese Lok zu schließen, nochmal auf das Lok-Bildchen tippen.

Hinweis: Die App hat derzeit noch Probleme mit dem Fahren von mehreren Loks gleichzeitig.

# Programmieren

Die App unterstützt Programmieren auf dem Hauptgleis. Wählen Sie den Fahrregler einer Lok, tippen Sie das Bildchen an und halten sie gedrückt. Es erscheint der Einstellungsdialog für die Lok. Dort gibt es eine Taste "Service Mode".

Achtung: Achten Sie darauf, dass nicht zwei Loks mit der gleichen Adresse auf dem Gleis stehen. Die zu programmierende Lok sollte stehen.

Geben Sie bei CV die Nr. des zu ändernden Registers ein, dazu den gewünschten Wert und drücken Sie "schreiben". Je nach Decoder wird die Änderung mit einem kurzen Aufblitzen der Lokbeleuchtung oder einem kurzen Motorimpuls quittiert. Tippen Sie auf "fertig" und Sie können die Änderung sofort ausprobieren.

Typische CV-Register:

1 = Lok-Adresse (1..255)
2 = Startspannung (0..255)
3 = Anfahrverzögerung (0..255)
4 = Bremsverzögerung (0..255)
5 = Höchstspannung/Höchstgeschwindigkeit (0..255)
8 = Reset (Wert egal)

Bitte konsultieren Sie die Anleitung Ihres Decoders für die genauen Funktionen.

# Sicherheitskopie

Die App speichert alle Einstellungen in einer Datei namens signalbox3.db auf der SD-Karte. Legen Sie eine Sicherheitskopie an, wenn Sie Gleisplan und Loks komplett eingegeben haben. Hinweis: Leider lässt sich diese Datei derzeit nicht auf beliebige andere Geräte portieren, sie funktioniert höchstwahrscheinlich nur auf dem Gerät, auf dem sie angelegt wurde.

# Weiterentwicklung

Die App wird sporadisch weiterentwickelt. Sie können natürlich Vorschläge machen, aber es ist leider nicht sehr wahrscheinlich, dass ich sie in absehbarer Zeit berücksichtigen kann. Dass die App unvollständig und unkomfortabel ist, ist mir bewusst. Ich betreibe meine kleine Anlage damit zufriedenstellend. Wenn Sie auch damit Spaß haben, freue ich mich. Wenn nicht, wählen Sie bitte ein anderes Produkt.
