# 🐷 Meine Spardose

![Version](https://img.shields.io/badge/Version-1.8.6-green)
![Plattform](https://img.shields.io/badge/Plattform-iOS-blue)
![Kosten](https://img.shields.io/badge/Kosten-Kostenlos-green)
![Offline](https://img.shields.io/badge/Offline-Verfügbar-orange)
![Speicherung](https://img.shields.io/badge/Speicherung-Lokal-lightgrey)

## 📖 Über die App

**Meine Spardose** ist eine Progressive Web App (PWA) zur
digitalen Verwaltung einer physischen Spardose.

Die App ermöglicht die genaue Erfassung von Bargeldbeständen,
Einnahmen und Ausgaben anhand einzelner Münzen und Geldscheine.
Unterstützt werden alle regulären Euro-Münzen von 1 Cent bis
2 Euro sowie der 5-Euro-Geldschein.

Die Anwendung wurde speziell für das iPhone entwickelt und
funktioniert ohne Anmeldung, ohne laufende Kosten und auch
ohne aktive Internetverbindung.

## 🚀 App öffnen

[**Meine Spardose starten**](https://8k9fgd7kf7-art.github.io/Spardose/)

## ✨ Funktionen

### 💰 Bargeldverwaltung

- Erfassung eines Anfangsbestandes
- Stückgenaue Verwaltung des Bargeldbestandes
- Buchung von Einnahmen und Ausgaben
- Optionale Buchungsbezeichnungen
- Automatische Zeitstempel
- Bestandskorrekturen und Inventur
- Prüfung auf ausreichenden Bargeldbestand
- Realitätsnahe Geldabbildungen

### 📋 Buchungsverlauf

- Chronologische Übersicht aller Buchungen
- Auf- und einklappbare Buchungsdetails
- Nachträgliche Bearbeitung von Buchungen
- Löschen fehlerhafter Buchungen
- Automatische Neuberechnung des Bestandes

### 📊 Statistik

- Tageseinnahmen
- Monatseinnahmen
- Jahreseinnahmen
- Gesamteinnahmen
- Ausgabenübersicht
- Grafische Darstellung des Sparfortschritts
- Individuell einstellbares Sparziel

### 🎨 Darstellung

- Für das iPhone optimierte Benutzeroberfläche
- Hellmodus
- Dunkelmodus
- Automatische Anpassung an die Systemeinstellung
- Eigenes App-Icon
- Grafische Darstellung der Spardose

### 🔒 Datenschutz und Datensicherung

- Lokale Speicherung mittels IndexedDB
- Keine Registrierung erforderlich
- Keine Übertragung von Buchungsdaten an einen Server
- Offline-Nutzung
- Export und Import von JSON-Sicherungsdateien
- Sicherung sämtlicher Buchungen und Einstellungen
- Erhalt der Daten bei kompatiblen App-Updates

## 📱 Installation auf dem iPhone

1. App-Link in Safari öffnen.
2. Auf das Teilen-Symbol tippen.
3. „Zum Home-Bildschirm“ auswählen.
4. Installation bestätigen.
5. App über das neue Symbol starten.

Eine Installation über den App Store ist nicht erforderlich.

## 🛠️ Technische Umsetzung

| Technologie | Verwendung |
|---|---|
| HTML5 | Anwendungsstruktur |
| CSS3 | Design und Benutzeroberfläche |
| JavaScript | Anwendungslogik |
| IndexedDB | Lokale Datenspeicherung |
| Service Worker | Offline-Funktion und Cache |
| Web App Manifest | PWA-Installation |
| SVG | Bargeldabbildungen |
| GitHub Pages | Bereitstellung der Anwendung |

## 📦 Versionsverlauf

### Version 1.8.6 – 19.12.2026
**Übersicht & Feinschliff**

- Spartempo in Jahren, Monaten und Tagen (365 Tage pro Jahr, 30 Tage pro Monat, maximal 11 Monate je Jahr).
- Dezente Versionsanzeige auf der Übersichtsseite.
- Individuell einklappbare Übersichtskarten mit Kurzinformationen und animierten Pfeilen.
- Klappzustände lokal gespeichert und über die bestehende Übersichtskonfiguration synchronisiert.
- Bestehende Sichtbarkeit und Reihenfolge erhalten; Karten zunächst ausgeklappt.
- Service-Worker-Cache aktualisiert.

### Version 1.8.5 – 19.12.2026
**Spartempo & Designoptimierung**

- Neues dunkelblaues App-Icon mit Schweinchen.
- Hellblaue Geldscheine im Ringdiagramm.
- Gesamten Bargeldbestand beim Sparbuchübertrag übernehmen.
- Spartempo für sieben feste Sparbeträge auf Basis des Netto-Sparerfolgs.
- Optionale sortierbare Spartempo-Karte auf der Übersichtsseite.
- Eigene farblich angepasste Dialoge für Eingaben, Bestätigungen und Hinweise.
- Bestehende Datenstruktur und Cloud-Synchronisierung beibehalten.
- Service-Worker-Cache aktualisiert.

### Version 1.8.4 – 15.12.2026
**Individuelle Übersicht & Bargeldanalyse**

- Ringdiagramm für Geldscheine, Münzgeld und Kupfergeld nach Geldwert.
- Beträge, Prozentanteile und Stückzahlen in der Statistik.
- Kompakte Bargeldanalyse auf der Übersichtsseite.
- Einzel- und Gesamtansicht.
- Übersichtselemente einzeln ein- und ausblendbar und per Pfeiltasten sortierbar.
- Automatische Speicherung, Backup und Cloud-Synchronisierung der Übersichtseinstellungen.
- Zoomsperren für iPhone einschließlich Eingabefelder, soweit vom Browser unterstützt.
- Service-Worker-Cache aktualisiert.
- Vor Nutzung der neuen Einstellungen alle Geräte aktualisieren. Keine SQL-Änderung erforderlich.

### Version 1.8.3 – 15.12.2026
**Sparbuchüberträge & Sparrückblick**

- Neue Buchungsart „Sparbuchübertrag“.
- Überträge reduzieren den Bargeldbestand,
  ohne als Ausgabe gewertet zu werden.
- Nachträgliche Umwandlung von Buchungen.
- Sparrückblick für Tag, Monat, Jahr und Gesamt.
- Separate Auswertung der Sparbuchüberträge.
- Durchschnittlicher Sparerfolg pro Tag,
  Woche, Monat und Jahr.
- Hochrechnung für die nächsten 12 Monate.
- Angepasste Sparziel-Prognose.
- Darstellungsfehler der iPhone-Datumsfelder
  korrigiert.
- Backup und Cloud-Synchronisierung unterstützt.
- Service-Worker-Cache aktualisiert.

### Version 1.8.2 – 13.12.2026
**Entfernung der experimentellen Gelderkennung**

- Gelderkennung vollständig entfernt.
- Kamera- und Fotoauswahl entfernt.
- Diagnosemodus entfernt.
- Nicht mehr benötigten Programmcode bereinigt.
- Alle übrigen Funktionen unverändert.
- Bestehende Daten weiterhin kompatibel.
- Service-Worker-Cache aktualisiert.

### Version 1.8.1 – 13.12.2026
**Verbesserte Gelderkennung (Beta)**

- Mehrstufige Hintergrundanalyse.
- Farb- und Konturanalyse.
- Verbesserte Geldscheinerkennung.
- Automatische Größenreferenz.
- Nummerierte Objektdiagnose.
- Manuelle Korrektur weiterhin möglich.
- Vollständig lokale Verarbeitung.
- Service-Worker-Cache aktualisiert.

### Version 1.8.0 – 13.12.2026
**Lokale Gelderkennung (Beta)**

- Geld fotografieren oder Foto auswählen.
- Lokale Bilderkennung ohne externe API.
- Automatische Erkennung von Geldstück-Konturen.
- Nummerierte Markierungen im Foto.
- Wertvorschläge anhand einer Größenreferenz.
- Manuelle Korrektur der Erkennungswerte.
- Übernahme der Stückzahlen in die Buchungsmaske.
- Einnahme standardmäßig vorausgewählt.
- Wechsel zwischen Einnahme und Ausgabe.
- Keine automatische Buchung.
- Keine Übertragung der Fotos.
- Keine laufenden API-Kosten.
- Service-Worker-Cache aktualisiert.

### Version 1.7.2 – 13.12.2026
**Aufgeräumte Designeinstellungen**

- Designbereich standardmäßig eingeklappt.
- Ein- und ausklappbare Designauswahl.
- Button „App-Farbe übernehmen“ entfernt.
- Bestehende Designvorschau unverändert.
- Automatische Speicherung beibehalten.
- Service-Worker-Cache aktualisiert.

### Version 1.7.1 – 13.12.2026
**Vollständiges dynamisches Farbdesign**

- App-weites dynamisches Farbsystem.
- Farblich abgestimmte Hintergründe und Karten.
- Angepasste Buttons und Eingabefelder.
- Dynamische Rahmen und Trennlinien.
- Verbesserte Navigation und Diagrammfarben.
- Optimierter Textkontrast.
- Individuelle Farbabstufungen für Light- und Darkmode.
- Unabhängige Spardosenfarben beibehalten.
- Bestehende Cloud-Synchronisierung beibehalten.
- Service-Worker-Cache aktualisiert.

### Version 1.7.0 – 13.12.2026
**Individuelle Designauswahl**

- Vier unterschiedliche Spardosen-Modelle.
- Acht individuelle App-Farben.
- Separate Farbe und Modell je Spardose.
- Live-Vorschau in den Einstellungen.
- Unterstützung aller Darstellungsmodi.
- Dynamische Füllstände.
- Bestehende Buchungsanimationen beibehalten.
- Cloud-Synchronisierung der Designeinstellungen.
- Abwärtskompatibilität bestehender Daten.
- Vollständig offline nutzbar.
- Service-Worker-Cache aktualisiert.

### Version 1.6.0 – 13.12.2026
**Schönere und interaktive Spardose**

- Neues transparentes Sparglas.
- Illustrierte Münzen und Geldscheine.
- Dynamischer Füllstand entsprechend dem Sparziel.
- Animationen bei Einnahmen und Ausgaben.
- Interaktive Wackelanimation beim Antippen.
- Konfetti beim Erreichen des Sparziels.
- Optionaler Münzklang.
- Individuelle Animationseinstellungen.
- Berücksichtigung reduzierter Systemanimationen.
- Vollständig offline nutzbar.
- Bestehende Cloud-Synchronisierung beibehalten.
- Service-Worker-Cache aktualisiert.

### Version 1.5.0 – 13.12.2026
**Erweiterte Statistik und Sparziel-Prognose**

- Historische Entwicklung des Bargeldbestands.
- Interaktives Bestandsdiagramm.
- Tages-, Monats- und Jahresauswertungen.
- Einzel- und Gesamtstatistik aller Spardosen.
- Durchschnittliche Netto-Sparbeträge.
- Ermittlung des besten Sparmonats.
- Vormonats- und Vorjahresvergleich.
- Automatische Sparziel-Prognose.
- Sparbetragsberechnung zum Wunschdatum.
- Vollständig offline verfügbare Statistik.
- Bestehende Cloud-Synchronisierung beibehalten.
- Service-Worker-Cache aktualisiert.

### Version 1.4.1 – 13.12.2026
**Intelligente Cloud-Synchronisierung**

- Automatische Zusammenführung unabhängiger Änderungen.
- Abgleich anhand eindeutiger Buchungs-IDs.
- Berücksichtigung von Löschungen und Korrekturen.
- Verbesserte Offline-Synchronisierung.
- Schutz vor doppelten Buchungen.
- Prüfung des zusammengeführten Bargeldbestands.
- Verbesserte Erkennung von Datenkonflikten.
- Service-Worker-Cache aktualisiert.

### Version 1.4.0 – 13.12.2026
**Cloud-Synchronisierung**

- Optionale Cloud-Anbindung über Supabase.
- Anmeldung per E-Mail und Passwort.
- Geräteübergreifende Synchronisierung.
- Synchronisierung sämtlicher Spardosen und Buchungen.
- Weiterhin vollständige lokale Bargeldverwaltung.
- Automatische Synchronisierungsversuche.
- Manueller Synchronisierungsbutton.
- Anzeige des Synchronisierungsstatus.
- Erkennung von Datenkonflikten.
- Manuelle Konfliktauflösung.
- Lokale Datensicherung weiterhin verfügbar.
- Service-Worker-Cache aktualisiert.

### Version 1.3.0 – 13.12.2026
**Mehrere Spardosen**

- Verwaltung mehrerer unabhängiger Spardosen.
- Individuelle Namen und Sparziele.
- Separate Bargeldbestände und Buchungsverläufe.
- Gesamtübersicht aller Spardosen.
- Separate Statistiken je Spardose.
- Stückgenaue Umbuchungen zwischen Spardosen.
- Umbuchungen ohne Verfälschung der Sparstatistik.
- Gemeinsame Datensicherung aller Spardosen.
- Abwärtskompatibler Import älterer Backups.
- Automatische Migration bestehender Buchungsdaten.
- Erweiterung der Datenstruktur.
- Service-Worker-Cache aktualisiert.

### Version 1.2.3 – 13.12.2026
**Verbesserung der Datensicherheit**

- Neuer Einstellungsbereich „Speicherschutz“.
- Automatische Prüfung des Speicherstatus.
- Anzeige des aktuellen Speicherschutzes.
- Anfrage-Button nur bei fehlendem Speicherschutz.
- Erneute Prüfung bei Rückkehr zur App.
- Hinweise bei fehlender Browserunterstützung.
- Service-Worker-Cache aktualisiert.
- Bestehende Datenbankstruktur beibehalten.

### Version 1.2.2 – 12.12.2026
**Designoptimierung**

- Modernes Haus-Symbol für den Übersichtsbutton.
- Schriftzeichen durch eine SVG-Grafik ersetzt.
- Automatische Farbanpassung an Hell- und Dunkelmodus.
- Service-Worker-Cache aktualisiert.
- Bestehende Datenbankstruktur beibehalten.

### Version 1.2.1 – 12.12.2026
**Fehlerkorrektur**

- Fehlerhafte Darstellung der 1-Cent-Münze überarbeitet.
- 1-Cent-Grafik direkt in die Anwendung eingebettet.
- Service-Worker-Cache aktualisiert.
- Bestehende Datenbankstruktur beibehalten.

### Version 1.2 – 12.12.2026
**Grafische Überarbeitung**

- Realistischere Abbildungen aller Euro-Münzen.
- 5-Euro-Münze durch einen Geldschein ersetzt.
- Separate SVG-Grafiken für die Bargeldabbildungen.
- Bestandsanzeige von „da“ auf „Stk.“ geändert.
- „Münzbestand“ in „Bargeldbestand“ umbenannt.
- Bargeldabbildungen in allen Bereichen vereinheitlicht.

### Version 1.1 – 12.12.2026
**Erweiterung der Buchungsverwaltung**

- Nachträgliche Bearbeitung von Buchungen hinzugefügt.
- Änderung von Datum, Uhrzeit und Bezeichnung ermöglicht.
- Nachträgliche Korrektur der Stückzahlen ermöglicht.
- Einklappbare Buchungsdetails eingeführt.
- Automatische Neuberechnung bei Buchungskorrekturen.
- Darstellung der Münzen überarbeitet.
- Informationen zur Datensicherung verbessert.

### Version 1.0 – 12.12.2026
**Erstveröffentlichung**

- Grundlegende Spardosenverwaltung.
- Erfassung von Anfangsbeständen.
- Einnahmen- und Ausgabenbuchungen.
- Stückgenaue Bargeldverwaltung.
- Automatische Zeitstempel.
- Buchungsverlauf mit Löschfunktion.
- Tages-, Monats-, Jahres- und Gesamtstatistik.
- Grafische Spardose mit individuellem Sparziel.
- Hell- und Dunkelmodus.
- Lokale Datenspeicherung.
- Backup-Export und -Import.
- Offline-Funktion.
- Installation als iPhone-PWA.

## ⚠️ Wichtige Hinweise

Die Buchungsdaten werden ausschließlich lokal auf dem
verwendeten Gerät gespeichert.

Beim Löschen von Browser- oder App-Daten sowie bei einem
Gerätewechsel können die gespeicherten Daten verloren gehen.

Es wird daher empfohlen, regelmäßig eine Datensicherung
über die Einstellungen der App zu erstellen.

## 👨‍💻 Entwicklung

Entwickelt von Malte mit Unterstützung von ChatGPT.

Projektstart: 12. Dezember 2026

---

**Meine Spardose – Jeder Cent zählt.** 🐷
