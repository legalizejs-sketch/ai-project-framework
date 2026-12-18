# AI Project Framework

Eine Vorlage für zwei Arbeitsbereiche und ein gemeinsames Git-Repository. ChatGPT unterstützt Planung und Review. Codex bearbeitet freigegebene Aufgaben. Du entscheidest über Umfang, Abnahme und Veröffentlichung.

## Neues Projekt starten

1. Erstelle aus dieser Vorlage ein eigenes privates Repository. Belasse die Vorlage als Ausgangspunkt für weitere Projekte. Öffne den Klon des neuen Repositories in Codex.
2. Erstelle ein ChatGPT-Planungsprojekt. Trage in den [Projekthinweisen](prompts/CHATGPT.md) den tatsächlichen Repository-Namen ein und kopiere den Text in die Projekteinstellungen. Prüfe den GitHub-Zugriff für beide Arbeitsbereiche.
3. Starte die Planung mit dem [Master-Prompt](prompts/START.md). Übergib das abgestimmte Briefing an Codex über den [Erstauftrag](prompts/CODEX.md). Nur in Git festgehaltene Inhalte sind für beide Arbeitsbereiche zuverlässig verfügbar.
4. Wähle ein oder mehrere [Fachmodule](modules/README.md). Prüfe die vorgeschlagenen Dateien und das erste Ticket. Gib die Einrichtung und die spätere Fachaufgabe getrennt frei.
5. Prüfe im neuen Repository den ersten Änderungsstand und führe den [Funktionstest](validation/SMOKE.md) durch. Bestätige anschließend die Abnahme und merge manuell.

## Im laufenden Projekt

Beginne mit [Projektsteckbrief](docs/PROJECT.md), [Entscheidungen](docs/DECISIONS.md) und [aktueller Aufgabe](docs/tickets/NEXT.md). Die [Arbeitsregeln](AGENTS.md) gelten auch ohne aktive Skills. Erzeuge Aufgaben mit der [Ticketvorlage](templates/TASK.md) und belege Ergebnisse im [Prüfprotokoll](templates/VALIDATION.md).

Beispiel für einen Neustart nach einer Pause

> Lies AGENTS.md und NEXT.md. Vergleiche den letzten dokumentierten Stand mit dem aktuellen Branch und den offenen PRs. Nenne die aktive Aufgabe, offene Freigaben und den nächsten überprüfbaren Schritt.

Die Vorlage arbeitet ohne laufenden Dienst und ohne automatische Veröffentlichungen. Neue Projekte erhalten spätere Änderungen an der Vorlage nur durch bewusste Übernahme.
