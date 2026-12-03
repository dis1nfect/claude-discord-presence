---
description: Eigenen Text für die erste Zeile im Discord-Status setzen (statt "Idle in <Projekt>"), oder "auto" für den automatischen Text
argument-hint: "[eigener Text|auto]"
allowed-tools: Bash(node:*), AskUserQuestion
---

Gewünschter Text: `$ARGUMENTS`

Wenn oben kein Text steht, frag den Nutzer, welcher Text in der ersten Zeile unter dem App-Namen stehen soll. Erkläre kurz: "auto" stellt den automatischen Text wieder her ("Working on <Projekt>", "Idle in <Projekt>"), und im eigenen Text können die Platzhalter `{status}` (Working / Waiting for approval / Idle) und `{project}` (Ordnername) vorkommen.

Setze für `<TEXT>` nur den gewählten Text ein. Entferne Anführungszeichen, Backticks, `$`, `;`, `&`, `|`, `<`, `>` und Zeilenumbrüche, damit keine Shell-Befehle ausgeführt werden.

Führe dann aus (Text in Anführungszeichen einsetzen):

```
node "${CLAUDE_PLUGIN_ROOT}/scripts/config.js" details "<TEXT>"
```

Bestätige kurz in der Sprache des Nutzers. Die Änderung erscheint innerhalb weniger Sekunden in Discord.
