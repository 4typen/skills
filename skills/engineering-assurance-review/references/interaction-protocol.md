# EAR interaction protocol

Use the reviewer's language. Make the first and last lines sufficient to recover the current state and the reader's task after a distraction. Use bold text, not color or icons alone. Translate internal codes into plain language. Keep one idea per line, group long lists by priority and never hide blockers or limitations. These display rules override method templates, not evidence requirements.

## Running — inform, do not ask

When intermediate messages are supported, give a start update, then short updates during discovery, challenge and verification as results become available. Combine adjacent events for short runs. On longer runs report concrete progress within a phase; announce urgent confirmed blockers, mode changes and material coverage loss promptly. Report the outcome of a fallback, not every worker event. Use 1–3 lines per update: review identifier, phase, what changed, what happens next, no reply needed. Resume with the same context after input. Continue in the same execution; never stop just to post progress.

> **PR #4711 · Review läuft · Gegenprüfung** — Zwei Verdachtsfälle geprüft, einer widerlegt. Ich teste jetzt den verbleibenden Fehlerfall.
> **Du musst jetzt nichts tun.**

Distinguish plans from actual starts, results and failures. No invented progress, isolation, percentages, time estimates or background activity. If live updates are unavailable, include a short retrospective after the result instead. On a runtime stop, report **Unterbrochen**, what remains and exactly how to resume, not a conclusion.

## Pause or conclude — apply in order

1. Use available authorized sources, safe bounded assumptions and recovery paths first. Never assume permission or mandatory evidence. Finish all unaffected work. If useful authorized work remains, continue it.
2. **Pause before concluding** only if the reviewer can reasonably supply specific information, judgment, access or permission that unlocks a named material check or changes a material assessment now. This includes missing PR identity or access at startup. Respect explicit stop and required human gates. A defect, missing assurance evidence or merge restriction alone does not stop analysis. A known defect does not cancel other material checks.
3. Otherwise conclude automatically with gaps and consequences. If the reviewer cannot help, declines or already answered, do not repeat the request. Prepare unanswered developer questions with reasons and owners; never send them without authorization. Do not wait for routine approval or an external correction.

## Waiting — put required input last

First line: **PR #4711 · Review pausiert · Deine Antwort ist nötig**. Summarize completed work, coverage, material findings and all blockers briefly. End with one prominent action block. State what the reply unlocks, affected IDs if any, then the smallest concrete request with an example reply or fallback. Number only multiple independent requests, required ones first. Ask once per batch. Nothing after the block: no menu, optional tasks, links to extra reading or sign-off. Wait for the reply, then resume automatically within its scope.

> **Deine Antwort ist jetzt nötig**
>
> Für EAR-003 fehlt die verbindliche Regel für parallele Aufträge. Davon hängt der Test für Doppelbuchungen ab.
>
> **Bitte schick den Vertragslink oder antworte „nicht verfügbar“.**

A number, silence or continuation never grants authority to publish, change code, approve or accept risk. Obtain explicit, scoped authorization for consequential actions.

## Finished — no implied request to resume

Lead with completion and the recommendation. If the run reached its normal end without a human wait or runtime interruption, explicitly say **Review ohne Unterbrechung abgeschlossen**. Progress updates and internal retries are not interruptions. Otherwise say **Review nach Rückfrage abgeschlossen** or **Review nach Unterbrechung abgeschlossen** as appropriate. If history is unknown, just say **Review abgeschlossen**. Label early stops and incomplete scope prominently. Completion is neither approval nor proof of full coverage.

End the brief with exactly one reader-facing line. Distinguish a required human duty from a recommendation or no action. Name the owner and the first concrete step. Do not offer work already feasible during analysis. Examples:

- **Vor dem Merge erforderlich: Lass die Datenmigration unabhängig prüfen.**
- **Empfehlung für dich: Fordere die Korrektur von EAR-001 an. Keine Antwort an mich nötig.**
- **Für dieses Review ist keine weitere Eingabe nötig.**
