# Börsenradar 1000 – v1.0.0

Eine statische, mobiloptimierte PWA für GitHub Pages. Keine Anmeldung, keine Brokerverbindung, keine Live-Kurse, kein externer Dienst. Die App speichert Daten über localStorage auf dem jeweiligen Gerät und bietet JSON-Backup/Import. Die privaten Depotdaten gehören **nicht** in das Repository.

## Einrichtung
1. Alle Dateien in diesem Ordner (außer README optional) im Hauptverzeichnis eines GitHub-Repositories ablegen.
2. Unter Settings → Pages → Build and deployment „Deploy from a branch“ wählen, main / (root) speichern.
3. Die angezeigte Pages-Adresse in Safari öffnen. Teilen → Zum Home-Bildschirm.
4. Eine separate private Depot-JSON über „Einstellungen → Backup / Depot importieren“ importieren.

## Bedienung
- Testdepot: virtuelle Käufe und Verkäufe in EUR mit manuell bestätigten Kursen und Gebühren erfassen; Risikolimit und Budget werden vor dem Kauf geprüft. Stops sind keine automatischen Orders.
- Echtgelddepot: manuell aktualisieren; bleibt unabhängig vom Testdepot.
- News: Berichte aus ChatGPT manuell hineinkopieren und Signale erfassen. ChatGPT-Automationen sind nicht mit der Website synchronisiert.
- Journal: Transaktionen, Trefferquote, Gebühren und manuell gesicherte Depotwerte.
- Backup exportieren, bevor Browserdaten gelöscht oder Geräte gewechselt werden. Die Daten sind lokal, nicht zusätzlich verschlüsselt. Keine vertraulichen JSON-Dateien in das öffentliche Repository hochladen.

Die App nutzt die festen Experimentdaten 24.12.2026 bis 23.03.2027. Bei fehlenden Marktdaten werden keine realen Kurse vorgetäuscht.
