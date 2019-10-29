### Das Projekt lässt sich nicht initial bilden (CMake Fehler)

Falls folgende Fehler kommen:<br />
`error: could not find git for clone of googletest`<br />
`googletest-src does not contain a CMakeLists.txt file.`

Das Problem ist, dass `git` nicht in der Path-Variable gesetzt ist und somit `googletest` nicht geklont werden kann.

Hier eine Anleitung, wie das Problem gelöst werden kann:
1. CLion schließen und **lokal** alle Dateien vom Repo löschen und mit `git reset --hard` wiederherstellen (alternativ das **lokale** Repository löschen und neu clonen).
2. `Umgebungsvariablen` in der Windows-Suche eingeben -> `Umgebungsvariablen für dieses Konto bearbeiten` auswählen.
3. Systemvariablen oder Benutzervariablen anpassen (je nachdem was möglich ist, auf den Laborrechnern kann man nur Benutzervariablen anpassen).<br />
3.1. `PATH` (System) oder `Path` (Benutzer) bearbeiten.<br />
3.2. Den Pfad zum Binary-Folder von Git hinzufügen (im Fall von Laborrechnern: `C:\Program Files\Git\bin`) (Bei Windows 10 einfach `Neu` -> Pfad einfügen, bei Windows 7 `;<<Pfad>>` hinten anfügen).<br />
3.3. 2 Mal mit `OK` bestätigen.
4. CLion neu öffnen. Fall nötig zur `main.cpp` navigieren und vom Projekt die CMakeList.txt neuladen (CLion schlägt das vor, wenn man die main.cpp öffnet). Nun sollte das Projekt korrekt laden und die Main-Datei sollte ausführbar sein.

Ich hoffe, die Anleitung hilft.