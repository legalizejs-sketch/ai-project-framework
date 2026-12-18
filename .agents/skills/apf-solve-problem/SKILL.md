---
name: apf-solve-problem
description: "Einen Fehler, eine Abweichung oder einen gescheiterten Test untersuchen."
---

# Einen Fehler, eine Abweichung oder einen gescheiterten Test untersuchen

## Kontext
Lies [AGENTS.md](../../../AGENTS.md), [NEXT.md](../../../docs/tickets/NEXT.md), das relevante Ticket und die [Entscheidungen](../../../docs/DECISIONS.md).

## Vorgehen
1. Erfasse Soll, Ist, Revision und kleinsten reproduzierbaren Fall. Diagnose allein autorisiert keine Änderung.
2. Isoliere mögliche Ursachen durch kontrollierte Vergleiche. Beschreibe Belege und ändere nach Freigabe nur den betroffenen Teil.

## Prüfung
Wiederhole den ursprünglichen Test und prüfe angrenzende Funktionen oder Schnittstellen. Halte verbleibende Unsicherheiten fest.

## Freigabe
Der Skill erteilt keine Berechtigung. Halte die Auftragsgrenzen ein und benenne jede fehlende Entscheidung vor dem betroffenen Schritt.

## Ergebnis
Ursache, Korrekturvorschlag und Vorher-Nachher-Vergleich. Nenne die geprüfte Revision und alle nicht durchgeführten Prüfungen.
