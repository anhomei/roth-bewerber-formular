---
title: Bewerber-Anruf erfassen (Formular)
type: tool
status: aktiv
erstellt: 2026-06-19
tags: [bewerbung, recruiting, formular, frontend-tool, telefonzentrale]
verwandte_tools: [einstellungsbogen, arbeitszeiterfassung]
---

# Bewerber-Anruf erfassen

## Zweck
Schnellerfassungsformular für eingehende Bewerber-Anrufe in der Telefonzentrale.
Erfasst Kontaktdaten, Position und Rückrufwunsch, ohne dass der Anrufer warten muss.

## Architektur
- Single-File HTML/CSS/JS (kein Build-Prozess), analog zu den übrigen internen Tools.
- Datenhaltung: `localStorage` unter dem Key `bewerber_anrufe`.
- Kein Server-Backend, kein Login erforderlich.

## Datei
`bewerber-anruf-formular.html`

## Erfasste Felder
| Feld | Pflicht | Bemerkung |
|---|---|---|
| Datum / Uhrzeit | ja | wird beim Laden automatisch vorbelegt |
| Name | ja | |
| Telefonnummer | ja | |
| Interesse an (Position) | nein | Dropdown, Optionen siehe unten |
| Führerschein | nein | Freitext, z. B. „Klasse B, CE“ |
| Erfahrung / Qualifikation | nein | Kurzfreitext |
| Verfügbar ab | nein | Freitext |
| Rückruf gewünscht + Zeitfenster | nein | Checkbox + Freitext |
| Bemerkungen | nein | Freitext |
| Aufgenommen von | nein | Name des Mitarbeiters in der Zentrale |

### Positionen im Dropdown
Tiefbaufacharbeiter, Baugeräteführer, Rohrleger, Bauleiter/Polier, Auszubildender,
Gewerblicher Helfer, Sonstige/unklar.

## Funktionen
- **Eintrag speichern** → schreibt in `localStorage`, aktualisiert die Tabelle darunter.
- **Per E-Mail senden** → öffnet `mailto:` mit allen Feldern vorausgefüllt (z. B. zur Weiterleitung an Personalabteilung).
- **Als CSV exportieren** → lädt alle gespeicherten Einträge als `bewerber_anrufe.csv` (Semikolon-getrennt, Excel-kompatibel).
- **Eintrag löschen** (pro Zeile) und **Alle Einträge löschen** (Reset).

## Bekannte Einschränkungen
- Daten liegen nur lokal im jeweiligen Browser – kein Geräte-/Mitarbeiter-übergreifender Zugriff.
- Kein automatischer Abgleich mit dem Einstellungsbogen; Übertrag erfolgt manuell bzw. per CSV-Export.
- Keine Validierung der Telefonnummer (Freitext).

## Mögliche Erweiterungen
- Verknüpfung mit Einstellungsbogen: bei "Rückruf erfolgreich" direkt Einstellungsbogen-Link mitschicken.
- Export-Format an Aufmaß-/Nachkalkulations-Workflow angleichen (gleiches CSV-Schema wie andere Tools).
- Mehrere Mitarbeiter / gemeinsamer Datenspeicher statt localStorage, falls Zugriff von mehreren PCs nötig wird.

## Status / Nächste Schritte
- [ ] Im Betrieb testen (Telefonzentrale)
- [ ] Entscheiden, ob CSV-Export regelmäßig in zentrale Bewerberliste eingepflegt wird
- [ ] Ggf. mit `einstellungsbogen.md`-Workflow verknüpfen
