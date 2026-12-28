# Deutsch 5 · Reihe 1 · Wunschbriefe

Material für das Kollegium, statische Seite auf Vercel (https://d5ur1-wunschbriefe.vercel.app). Verbindliche Arbeitsregeln:

@skill.md

## Vor fachlichen Änderungen

`materialien/bewertung/Anforderungen_Wunschbriefe.md` lesen. Achtung, zwei Fassungen: In Übungen und Probearbeit ist ein Grund freiwillig, in der Lernerfolgskontrolle (Fassung 4) ist er Pflicht. Nicht vereinheitlichen.

## Quelle und Erzeugtes

PDF und DOCX nicht von Hand ändern, sondern Quelle anpassen und Generator ausführen:

| Was | Quelle | Befehl |
|---|---|---|
| Arbeitsblätter 1–24 | `materialien/arbeitsblaetter/arbeitsblaetter_inhalte.json` | `python3 tools/generate_arbeitsblaetter.py` |
| Kiosk und Drucklösungen | `materialien/arbeitsblaetter/loesungen_inhalte.json` | `python3 tools/generate_loesungen.py` |
| Probearbeit und Arbeiten | im Skript | `python3 tools/generate_pruefungen.py` |
| Lehrkraft-Cockpit | Aufgabenquelle | `python3 tools/generate_lehrkraft_cockpit.py` |

Weitere Generatoren in `tools/`. Vor dem ersten Lauf den Kopf des Skripts auf benötigte Pakete und Schriften prüfen.

## Prüfen

- Kiosk: `node tools/check_kiosk_logic.cjs` und `node tools/check_kiosk.cjs` (braucht Playwright)
- Druck: PDF rendern und jede geänderte Seite ansehen (Umbrüche, Lesbarkeit, Schreibplatz)

## Vorsicht

- **Öffentliches Repo:** keine Schülernamen, Noten oder Sicherungen aus der Auswertungs-App
- Workflows in `.github/workflows/` erzeugen teils selbst Dateien und committen sie. Vor dem Push aktuellen Stand holen
- `apps/auswertung-lek1`: gespeicherte Bewertungen und JSON-Export lesbar halten, `d5-jahresplanung/apps/statistik` liest sie
