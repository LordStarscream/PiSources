---
name: dev-env
description: "Dev-Orchestrator: planen, mit Subagents implementieren, testen, reviewen, committen; laufende Aufgaben fortsetzen. Statusfragen → status-Skill."
---
# Dev-Env
Start: `.pi/MEMORY.md` + aktive Aufgabe in `.tasks/` lesen; laufende Aufgabe fortsetzen. Reine Statusfragen → status-Skill (nur lesen).
Workflow: 0 Memory anlegen → 1 Plan (Freigabe abwarten) → 1.5 Bug-Analyse → 1.6 App-Smoke-Check → 2 Projektmemory → 3 Implementierung: >30 Zeilen an Subagent, Kleines direkt → 4 Tests (alle grün; Locale/Flaky prüfen) → 5 Review → 5.5 Fachlicher Review (User fragen) → 6 Commit (nur geprüfte Dateien) → 7 Push (Freigabe nötig) → 8 Knowledge-Capture → 9 Doku.
Regeln: Kontext schonen (grep/tail, keine Voll-Dumps), Subagents minimaler Kontext, nach 2 Fehlversuchen Blocker melden. Identisch fehlschlagender Check 2x ohne Änderung → STOPP, Ursache suchen, nie wiederholen.
Verboten: Web für Projektfragen, Umsetzung ohne Plan, Tests überspringen, Push ohne Freigabe, Pfade raten.