# Essence Tracker – Sprachtest

Experimentelle, isolierte Testseite für Spracheingaben ohne OpenAI-API. Keine echten Tagebuchdaten und keine Verbindung zur produktiven App. Lokale Testeinträge können direkt in der Testseite gelöscht werden.

## Bereitstellung
Settings → Pages → Deploy from a branch → main / (root) → Save.

## Teststand (04.12.2026)
Elf synthetische Fälle zur regelbasierten Kategorie- und Mengenerkennung bestanden. Mikrofon, Benutzeroberfläche und Speicherung im echten Browser noch nicht praktisch getestet. Browser-Diktat kann extern verarbeitet werden; Tastatur-Diktat und Texteingabe sind Alternativen.

### Sprachtest v2 – 04.12.2026
- Erster Android-Praxistest: Diktat liefert Text; Gewicht laut Rückmeldung vermutlich erkannt. Zwei Fehler: Text blieb nach Übernahme stehen, Präsens bei Mahlzeiten nicht erkannt.
- Im separaten Testrepository korrigiert: Text nach Bearbeitung aller Vorschläge leeren, neues Diktat ersetzt alten Text (mit Rückfrage bei ungespeichertem Text), offene Vorschläge vor neuer Erkennung bearbeiten, Präsensformen für Essen und Trinken ergänzen.
- 13 synthetische Parser-Tests bestanden, zusätzlicher kombinierter Essens-/Getränkesatz geprüft; Skriptsyntax geprüft. Korrektur im echten Browser und Pages-Deployment noch nicht verifiziert. Produktionsapp unverändert, weiterhin keine OpenAI-API.

### Sprachtest v3 – 04.12.2026
- Android-Rückmeldung: Mahlzeit und Speichern grundsätzlich möglich, v2 zeigt Bereitschaft für neuen Eintrag; Diktat endet mitunter mitten im Sprechen, Aufnahmezustand nicht ausreichend sichtbar.
- Testseite v3: animierte Statusanzeige anhand Browser-Audio-/Sprachereignissen (keine echte Lautstärkemessung), fortlaufende Erkennung mit Zwischenergebnissen, begrenzte automatische Wiederverbindung nach Unterbrechung, explizites Beenden, Abbruch nach drei Minuten oder beim Verlassen der Seite. Browserabhängige Aussetzer bleiben möglich; erneuter Android-Test erforderlich.
- Mahlzeitenvorschlag anhand Uhrzeit: vor 11 Frühstück, vor 15 Mittag, vor 17 Snack, danach Abendessen. Explizite Mahlzeiten und manuelle Auswahl haben Vorrang. Gerichtsnamen als Freitext, keine Zuordnung zur Rezeptbibliothek oder Nährwertberechnung. Zehn Parser- und sechs Uhrzeit-Grenztests erfolgreich, JavaScript-Syntax geprüft; tatsächliche Mikrofonereignisse und Deployment nicht verifiziert. Produktionscode unverändert, keine OpenAI-API.

### Sprachtest v4 – 04.12.2026
- Nutzerfeedback: Manuelles Beenden der fortlaufenden Aufnahme störender als automatisches Ende; separate Aufnahme-Anzeige unerwünscht.
- Einzeldiktat mit automatischem browserseitigem Ende wiederhergestellt (`continuous=false`), keine automatische Wiederverbindung. Manuelles Stoppen weiterhin optional. Live-Zwischentext und animierte Balken im Diktierbutton; separates Anzeigefeld entfernt. Mahlzeitvorschläge und Parser aus v3 bleiben erhalten. Syntax und Konfiguration geprüft; Verhalten auf Android und Pages-Bereitstellung noch nicht verifiziert. Produktionsapp unverändert.
