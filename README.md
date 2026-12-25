# Börsenradar 1000 – v1.2.0

Mobile PWA für ein virtuelles Investmentexperiment. Keine echten Orders, keine Brokeranbindung, keine garantierten Echtzeitkurse.

## Automatische Berichte

`radar-feed.json` ist der öffentliche Index; `radar-reports/YYYY-MM-DD-HHMM.json` sind öffentliche, separat gespeicherte virtuelle Berichte (0730, 1500, 2215, Europe/Berlin). Die App lädt den neuesten Bericht beim Öffnen, bei Rückkehr in die App, online und alle fünf Minuten. Der zuletzt geladene öffentliche Stand bleibt offline verfügbar. Alte Berichte sind über das Archiv abrufbar, solange online. Die ChatGPT-Automationen pflegen den Index und die Berichtsdateien. GitHub Pages kann nach einem Commit verzögert aktualisieren.

## Datenschutz

Nur öffentliche Marktnachrichten und das virtuelle Modell werden im Repository gespeichert. Echtgeldpositionen, private Notizen, lokal erfasste Trades und Backups bleiben im Browser und werden nie an GitHub gesendet. Keine privaten JSON-Dateien hochladen. Manuelles und synchronisiertes Testdepot bleiben getrennt. Lokale Daten sind nicht zusätzlich verschlüsselt.

## Datenvertrag

Index: `{schema:1,updatedAt:ISO,reports:[{id,date,title}]}`. Bericht: `{schema:1,id,date,title,body,signals:[{id,name,status,score,note,entry,target,stop,source}],portfolio:{value,cash,invested,realized,unrealized,fees,stockAvailable,cryptoAvailable,reserve,openPositions,closedTrades,benchmark,note}}`. Numerische unbekannte Werte null; `openPositions` und `closedTrades` sind Arrays aus Textbeschreibungen. Alle Preise und Entscheidungen mit überprüfbaren Quellen, ansonsten Unsicherheit. Keine vertraulichen Chatabschnitte oder personenbezogenen Angaben.

## Marktmonitor

`market-monitor.json` enthält öffentliche, getrennt recherchierte Marktdaten (schema 1, checkedAt ISO, marketNote, quotes und news). Quellenzeit je Kurs, Börsenstatus und Veränderungszeitraum werden angezeigt. Der Browser ruft den Stand beim Öffnen, bei Rückkehr, per Knopf und alle fünf Minuten ab; die stündliche Recherche erfolgt in einer separaten ChatGPT-Automation. Veraltete Prüfungen und aktive Kurse über 90 Minuten werden gekennzeichnet. Warnschwellen: Krypto 5 %, Aktien 3 %, Indizes 2 % im belegten Zeitraum. Keine Orders und keine automatische Änderung von Positionen. Nur öffentliche Preise und Nachrichten. Die Uhr für Berichte verwendet Europe/Berlin und zeigt Verspätung nach 20 Minuten an.
