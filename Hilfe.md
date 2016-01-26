## Beschreibung
Die Stud.IP-FileSync Application läd alle Dokumente Ihrer Stud.IP Veranstaltungen in einen Ordner auf Ihrem Computer herunter, dabei bleibt die Ordnerstruktur der Veranstaltungen erhalten.
___

## Erste Schritte
Starten Sie die Stud.IP-FileSync Application und klicken Sie auf "Sync".
Wenn Sie sich noch nicht eingeloggt haben, werden Sie zum Login weitergeleitet.
Es erscheint eine kurze Beschreibung des Loginvorgangs, mit einem Klick auf "Weiter" wird die Stud.IP Login-Seite geladen.
Melden Sie sich nun mit Ihren Accountdaten an und bestätigen Sie den Zugriff auf Ihre Veranstaltungen,
danach werden Sie automatisch zum Setup weitergeleitet.
Für eine ausführliche Beschreibung lesen Sie den Abschnitt "Einstellungen".
Nach der Einrichtung klicken Sie erneut auf "Sync", um das Herunterladen zu starten.
___

## Sync
Die Synchronisation läuft in zwei Schritten ab. Zuerst wird nach neuen und geänderten Dokumenten gesucht und diese Informationen werden in einer lokalen Datei gespeichert. Danach beginnt das Herunterladen.

Möchten Sie die Aktualisierung bzw. das Herunterladen abbrechen, können Sie die Application einfach beenden.
Beim Herunterladen werden aktive Downloads zuerst abgeschlossen.
___

## Einstellungen
1) **Ziel Ordner:** Alle Dokumente werden in diesem Ordner gespeichert. Am besten erstellen Sie einen neuen Ordner z.B. "FileSync".

2) **Ordnerstruktur:** Diese Einstellung gibt an welche Struktur beim Erstellen der Veranstaltungsordner benutzt werden soll. Sie können eine vordefinierte Struktur wählen oder Ihre eigene eintragen.

+ _Vorlesung und Übung zusammenführen:_ Es wird versucht Vorlesungen und Übungen anhand ihres Namens in einem gemeinsamen Veranstaltungsordner mit dem Namen der Vorlesung zu speichern. In diesem Ordner wird für jeden Veranstaltungstyp ein Unterordner erstellt ("vorlesung", "uebung", usw.). Sollte dies nicht möglich sein, werden die Veranstaltungen einzeln gespeichert.

_Beispiel: SoSe 2015/Analysis A/vorlesung und SoSe 2015/Analysis A/uebung_

+ _Alle Veranstaltungen einzeln:_ Jede Veranstaltung (Vorlesung, Übung usw.) wird in einem eigenem Veranstaltungsordner gespeichert.

_Beispiel: SoSe 2015/Analysis A und SoSe 2015/Übung: Analysis A_

+ _Materialsammlung:_ Veranstaltungen werden nach ihrem Namen, dem jeweiligen Semester und dem Typ sortiert.

_Beispiel: Analysis A/15ss/vorlesung und Analysis A/15ss/uebung_

3) **Semester:** Sie können auswählen, ob nur die Dokumente des aktuellen Semesters oder aller über Stud.IP sichtbaren Semester heruntergeladen werden sollen.

4) **Geänderte Dateien:** Werden Dateien in Stud.IP geändert / aktualisiert kann die alte Version durch die neue ersetzt oder umbenannt werden. Die aktuellste Version trägt immer den ursprünglichen Namen. Alte Versionen werden durch eine fortlaufende Nummerierung gekennzeichnet.

5) **Leerzeichen ersetzen:** Es können automatisch in Datei- und Ordnernamen auftretende Leerzeichen durch einen Binde- oder Unterstrich ersetzt werden. Diese Option soll den Zugriff über die Konsole vereinfachen.
___

## Deinstallieren / Einstellungen löschen
Die Stud.IP-FileSync Application legt einen (versteckten) Ordner _.studip-sync_ in Ihrem Benutzerverzeichnis an.
Dieser Ordner enthält alle Einstellungen und Logininformationen (OAuth-Token). Ihr Passwort wird **nicht** gespeichert.