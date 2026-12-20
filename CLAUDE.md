## Workflows

### Workflow Wissensdatenbank
- Beim Import neuer WhatsApp-Gruppenexporte: gegen bestehende Einträge deduplizieren, dann die Zähler auf der Startseite, die Methodik-Seite, die Sidebar und die Statistik-Seite aktualisieren, im Browser prüfen und committen. Push und Deployment erst nach meiner ausdrücklichen Freigabe (siehe ## Deployment).
- Große Importe nach Datei oder Zeitraum auf parallele Agents aufteilen. Jeder Agent schreibt in eine eigene Ausgabedatei, du führst die Ergebnisse zusammen.

## Inhaltsaktualisierungen
Nach jedem Massen-Suchen-und-Ersetzen auf Website-Inhalten (z. B. Zählerstände oder Versionsnummern) vor der Browser-Prüfung mit einer leerzeichentoleranten Regex nach übrig gebliebenen alten Werten suchen (z. B. `grep -rnE 'Chapter\s+12\s+messages'`). Melden, wie viele Vorkommen ersetzt wurden und wie viele erwartet waren.

## Deployment
1. Änderungen umsetzen.
2. Live-Seiten im Browser prüfen (claude-in-chrome): Sidebar-Zähler sowie neue Inhalte samt Navigation.
3. Mit aussagekräftiger Commit-Message committen.
4. Vor dem Deployment meine Freigabe einholen.
5. Deployen und die Release-Version taggen (z. B. v4.1).
Nie ohne ausdrückliche Freigabe deployen.
