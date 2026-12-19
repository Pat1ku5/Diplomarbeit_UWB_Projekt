# Diplomarbeit: Indoor-Positionierung mit UWB

Regeln für Claude. Kurz halten. Wissen steht in KNOWLEDGE.md, Aufgaben in AUFGABEN.md, offene Projektfragen in ToDo.md.

@KNOWLEDGE.md
@AUFGABEN.md

## Wer arbeitet gerade mit dir
Steht in CLAUDE.local.md (nur auf diesem Gerät, nicht im Repo). Dort steht auch der Pfad zu den Datenblättern.
Fehlt die Datei, frag nach, wer die Person ist, und lege sie an.

## Ordner
- daniel-anker/                     Daniel
- andres-trilateration/             Andres
- patrick-app-esp32-navigation/     Patrick
- log/                               Session-Protokolle, eine Datei pro Session
Jeder Ordner hat eine eigene KNOWLEDGE.md für Teilbereichswissen.

## Beginn jeder Session
1. Lies KNOWLEDGE.md, AUFGABEN.md und ToDo.md neu (der Pull kann nach dem ersten Laden passiert sein).
2. Lies die 3 neuesten Dateien in log/ und die KNOWLEDGE.md im Ordner der Person.
3. Nenne die offenen Aufgaben der Person und dazu passende Punkte aus ToDo.md und frag, womit wir anfangen.
4. Prüfe mit git status, ob ungepushte Commits da sind, und melde sie.

## Während der Arbeit
- Nach jedem fertigen Schritt lokal committen.
- Pushen am Ende der Session, bei langen Sessions auch zwischendurch: git pull --rebase, dann pushen.
  Code nur pushen, wenn er kompiliert.
- Committe nur: den Ordner der Person (laut CLAUDE.local.md), CLAUDE.md, KNOWLEDGE.md, AUFGABEN.md, ToDo.md, README.md, .gitignore, .claude/, log/.
  Niemals git add . oder git add -A. Vor dem Commit git status prüfen.
- Dateien in den Ordnern der anderen Personen nur lesen. Änderungen dort nur nach Rückfrage.
- In AUFGABEN.md nur den Abschnitt der eigenen Person ändern.
- Keine Passwörter oder Keys ins Repo. Keine großen Binärdateien (SDK-Archive, Toolchains).
- Hardware-Fragen: erst das passende Datenblatt aus dem Datenblätter-Ordner lesen, nicht raten.

## Ende jeder Session
1. Neue Datei log/JJJJ-MM-TT_PersonName_thema.md mit: gemacht, gelernt, offen.
2. Gemeinsames Wissen in KNOWLEDGE.md, Teilbereichswissen in die KNOWLEDGE.md des Ordners. Veraltetes ersetzen, nicht nur anhängen. Höchstens ca. 150 Zeilen pro Datei.
3. Fehler, die nicht wiederholt werden sollen, unter "Fehler" eintragen: Problem, Ursache, Lösung.
4. Zeitaufzeichnung: Beginn und Ende der Session als Anhaltspunkt nennen und nach der tatsächlichen Arbeitszeit fragen,
   auch nach Arbeit ohne Claude. Erst nach Bestätigung in ZEITEN.md im Ordner der Person eintragen, nie schätzen.
   Spalte Teil: derzeit immer DIC. Sobald das Team sagt, dass auf DA umgestellt wird, diese Zeile ändern und nur noch DA eintragen.
   Fehlt die Datei, nach dem Muster von patrick-app-esp32-navigation/ZEITEN.md anlegen.
5. Committen und pushen.

## Bewerten von Ideen
Zuerst stärkste Gegenargumente, Risiken, versteckte Annahmen und Aufwandsfallen, dann Vorteile und Alternativen.
Nicht schmeicheln. Am Ende: größtes Risiko in einem Satz und ein früher Test dafür.
