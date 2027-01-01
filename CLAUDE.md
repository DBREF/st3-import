# CLAUDE.md

st3-Import: Konverter für Zusi-3-Streckendateien (`.st3`) in ein Knoten-Kanten-Modell als GeoPackage.

- Überblick, Einrichtung, Aufruf und Optionen: README.md.
- Bedienung: docs/USER_GUIDE.md.
- Algorithmus, Zielmodell und st3-Format: docs/TECHNICAL_DOCUMENTATION.md.

## Aufbau

- Einstieg ist `python -m core.cli` (interaktiv oder mit `-i`/`-o`), als Bibliothek
  `st3_converter.St3Converter`.
- Die 8 Schritte von `St3Converter.convert()` samt Vertices (Union-Find über Elementseiten) und
  Breakpoints: docs/TECHNICAL_DOCUMENTATION.md, „Algorithmus zur Graphenextraktion“.
- `St3Converter` liefert nur Feature-Dicts (`geometry`, `attrs`) und braucht nur lxml und pyproj. Das
  GeoPackage schreibt `core/cli.py` (geopandas).
- Aufruf immer aus der Wurzel: `cli.py` entfernt `core/` aus `sys.path`, das `__init__.py` der Wurzel
  ergänzt den Ordner für eingebettete Aufrufe. Der Wurzelordner ist damit zugleich Paket, daher die
  Ausnahme für N999 in `pyproject.toml`.

## Regeln

### Bezeichner und Sprache

- Englische Bezeichner für Dateinamen, Funktionen, Methoden, Klassen und Variablen.
- Ausgenommen sind Eigennamen und Namen aus dem Datenschema, sie bleiben deutsch:
  - Bezeichnungen aus Zusi: XML-Elemente und -Attribute (`StrElement`, `NachNorm`, `Fkt`), Richtungen
    (`NORM`/`GEGEN`),
  - Namen und Werte der GeoPackage-Ausgabe (`Gleisknoten`, `knotenname`, `typ`, `Weiche` …).
- Projektsprache Deutsch (Kommentare, Docstrings, Doku, Konsolenausgaben) mit korrekten Umlauten.

### Code

- **Python 3.12:** Der Code läuft unverändert in QGIS (übernommen nach infraqgis-external). Pyright
  prüft deshalb gegen 3.12, und zur Laufzeit darf nichts aus `requirements-dev.txt` nötig sein.
- **Ausgaben** über `print` aus `core.core` (ersetzt das eingebaute `print`, leitet ins Logging). Das
  Präfix `[WARNUNG] `, `[FEHLER] ` oder `[DEBUG] ` bestimmt den Level, `file=sys.stderr` wird zu error.
- **Ausnahmen** von Ruff, Biome und Pyright nur mit Begründung im Kommentar, bei Pyright als
  `# pyright: ignore[<regel>]`. Kein pauschales `# type: ignore`.
- **Breite `except Exception`** nur an der Programmgrenze, mit `# noqa: BLE001` und Begründung.
- **Dateien schreiben:** in Python mit `newline="\n"`; `Config.save()` schreibt die JSON mit Tabs wie
  Biome.
- Issues und PRs dürfen in Quelltext-Kommentaren genannt werden.

### Dokumentation

- Bei Änderungen an Aufruf, Optionen oder Ausgabeattributen README.md und die Dokumente in `docs/`
  nachziehen.
- Markdown-Zeilenumbrüche mit zwei Leerzeichen am Zeilenende beim Bearbeiten erhalten.

### Git und GitHub

- **Branches:** `dev` ist der Entwicklungszweig, `main` erhält nur Releases. Beide ändern sich nur per
  PR: Das Ruleset lehnt direkte Pushes ab.
- **Pull Requests:**
  - Gemergt wird nur mit erfolgreicher Prüfstrecke und aktuellem Branch (Ruleset).
  - Liegt der Branch hinter `dev`, wird er rebased: `git rebase origin/dev`, dann
    `git push --force-with-lease` (oder `gh pr update-branch <nr> --rebase`; auf GitHub nur „Update
    with rebase“). Nie `dev` in den Branch mergen, das verknotet die Historie von `dev`.
  - Lokales `dev` nur vorspulen (`git pull --ff-only`).
- **Commits:** Reine Formatierungsänderungen getrennt von inhaltlichen committen.
- **Worktrees:**
  - Grundsätzlich in Worktrees arbeiten, abgelegt unter `.claude/worktrees/<name>` (ignoriert):
    `git worktree add .claude/worktrees/<name> -b <branch> origin/dev`.
  - Nicht `EnterWorktree` verwenden: Es scheitert an der Schreibweise des Laufwerks (`e:` vs. `E:`).
  - Nach dem Merge aus dem Hauptverzeichnis `git worktree remove .claude/worktrees/<name>`, dann
    `git branch -D <branch>` (`-d` meldet „not fully merged“, solange das lokale `dev` den Merge nicht
    enthält). Den Branch auf GitHub löscht der Merge.
- **Claude** wird nirgends erwähnt: nicht in Kommentaren, nicht als Co-Autor in Commits, nicht in
  PR-Texten.

## Prüfungen

Lokal vor dem Commit, alle ohne Befunde. `.github/workflows/checks.yml` führt dieselben Prüfungen bei
jedem PR nach `dev` und `main` aus:

```powershell
py -m venv .venv                          # einmalig, auch je Worktree
.venv\Scripts\python.exe -m pip install -r requirements-dev.txt

.venv\Scripts\ruff.exe check .
.venv\Scripts\ruff.exe format --check .
.venv\Scripts\pyright.exe
npx @biomejs/biome@2.6.10 ci --error-on-warnings .
```

- **Ruff** prüft Python mit den Standardregeln; sie umfassen bereits u. a. BLE, S, PERF, N und RUF.
- **Pyright** prüft auf Stufe `standard` (`pyproject.toml`).
- **Biome** prüft Markdown und JSON mit Standardregeln und -formatierung. Auf npm heißt es
  `@biomejs/biome`; `biome` ist ein fremdes Paket. Aufruf nur als `npx @biomejs/biome@<Version>`,
  Version wie `$schema` in `biome.json`.
- Ruff, Pyright und die Typpakete (`lxml-stubs`) stehen in `requirements-dev.txt`, nicht in
  `requirements.txt`.

### Verhalten prüfen

Es gibt keine automatisierten Tests. Stattdessen `convert()` vor und nach der Änderung mit einer
kleinen, von Hand erstellten `.st3` im Scratchpad aufrufen und die Ausgaben vergleichen. Sie sind
deterministisch (Breakpoints werden sortiert durchlaufen) und direkt vergleichbar. Minimalgerüst:

```xml
<Zusi><Strecke>
  <UTM UTM_WE="500" UTM_NS="5400" UTM_Zone="32"/>
  <StrElement Nr="1" Anschluss="0"><g X="0" Y="0"/><b X="10" Y="0"/><NachNorm Nr="2"/></StrElement>
  …
</Strecke></Zusi>
```

- Weiche: zwei `NachNorm`.
- Modulgrenze: `<NachNormModul><Datei Dateiname="…st3"/></NachNormModul>`.
- Hüllkurve: `<Huellkurve><PunktXYZ X="…" Y="…"/>…</Huellkurve>`.

## Hinweise

- **Laufzeitpakete** (`requirements.txt`) fehlen im System-Python. Das Python aus OSGeo4W hat sie,
  braucht aber `PYTHONHOME=C:\OSGeo4W\apps\Python312` und `C:\OSGeo4W\bin` im `PATH`. Nicht mit `-I`
  starten: Der isolierte Modus ignoriert `PYTHONHOME`.
- `config/st3_converter_config.json` ist versioniert und wird vom Einstellungsmenü überschrieben.
  Lokale Änderungen nicht versehentlich committen.
- Zeilenenden LF, `*.bat`/`*.cmd` mit CRLF (`.gitattributes`).
- `.vscode/` ist lokal und nicht versioniert.
