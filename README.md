# Graphentheorie-Kurs - Python-Übungen für die Aka Kunterbunt

Hier findest du die Programmierübungen zum Graphentheorie-Kurs. Du brauchst Python 3.11 oder neuer. Die mitgelieferte Bibliothek `lib` stellt die Graphklasse und Hilfsfunktionen bereit.

## Schnellstart

1. Öffne ein Terminal im Projektordner und prüfe deine Python-Version mit `python --version`.
2. Lege eine virtuelle Umgebung an.

   ```bash
   python -m venv .venv
   ```

3. Aktiviere die Umgebung. In PowerShell verwendest du `.\.venv\Scripts\Activate.ps1`, unter macOS oder Linux `source .venv/bin/activate`. Installiere danach die Testabhängigkeiten.

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Öffne [`exercises/01_graph_basics/task.py`](exercises/01_graph_basics/task.py). Lies die Docstrings und TODOs direkt an den Funktionen und ersetze jedes `raise NotImplementedError(...)` durch deinen Code.
5. Prüfe deine Implementierung aus dem Projektordner.

   ```bash
   python -m pytest exercises/01_graph_basics
   ```

Die Tests für die Pflichtfunktionen schlagen fehl, solange dort `NotImplementedError` ausgelöst wird. Tests für optionale Funktionen überspringt pytest, bis du sie implementiert hast.

## Übungen

| Einheit | Arbeitsaufträge | Theorie |
|---|---|---|
| 1 | [Graphen modellieren](exercises/01_graph_basics/README.md) | [Einführung](exercises/01_graph_basics/THEORIE.md) |
| 2 | [Breiten- und Tiefensuche](exercises/02_bfs_dfs/README.md) | [Einführung](exercises/02_bfs_dfs/THEORIE.md) |
| 3 | [Spannbäume und Kruskal](exercises/03_spanning_trees/README.md) | [Einführung](exercises/03_spanning_trees/THEORIE.md) |
| 4 | [Kürzeste Wege](exercises/04_shortest_paths/README.md) | [Einführung](exercises/04_shortest_paths/THEORIE.md) |
| 5 | [Euler- und Hamiltonprobleme](exercises/05_euler_hamilton/README.md) | [Einführung](exercises/05_euler_hamilton/THEORIE.md) |
| 6 | [Graphfärbung](exercises/06_graph_coloring/README.md) | [Einführung](exercises/06_graph_coloring/THEORIE.md) |

Jede Einheit enthält `task.py` zum Bearbeiten, `test_task.py` zum Prüfen und eine README mit dem Arbeitsauftrag. Du kannst die sechs Einheiten unabhängig voneinander bearbeiten.

Die [Bibliotheksdokumentation](docs/README.md) beschreibt `Graph`, die Hilfsfunktionen und den Browser-Player. Im Ordner [`examples/`](examples/) findest du lauffähige Beispiele.

## Hinweise für Lehrende

- Das [Beamer-Gesamtdeck zu Datenstrukturen und Algorithmen](teaching/graphalgorithmen.tex) enthält alle acht Informatikblöcke. `tectonic -X compile --outdir dist teaching/graphalgorithmen.tex` erstellt die PDF-Datei in `dist/` (den Ordner bei Bedarf vorher anlegen).
- Die acht Informatikblöcke lassen sich wie die Matheblöcke einzeln öffnen und kompilieren. Zum Beispiel erstellt `tectonic -X compile --outdir dist teaching/graphcs/block05_cs.tex` die Bellman-Ford-Folien.
- Das [Begleitskript](teaching/graphalgorithmen-skript/main.tex) erläutert die Folienbeispiele und enthält Hinweise zur Umsetzung sowie Fragen für den Unterricht.
- `python teaching/build_slides.py` erstellt interaktive Lehrfolien für alle sechs Einheiten. Öffne anschließend `dist/folien/index.html` im Browser. Die Folien enthalten Graphanimationen und ausklappbare Sprechnotizen.
- `python tools/make_student_version.py` erzeugt `dist/graphentheorie-kurs-studierende.zip` ohne `demo_solution.py` und `demo_animation.py`.
- `python -m pytest --impl=demo` prüft die Musterlösungen, `python -m pytest tests` die Bibliothek und die Projektstruktur.
- `python exercises/02_bfs_dfs/demo_animation.py` öffnet die Animationen der zweiten Einheit. Die Einheiten 2 bis 6 haben jeweils eine `demo_animation.py`.

| Thema | Mathefolien | Informatikfolien | Übung |
|---|---|---|---|
| Graphen modellieren | [Block 1](teaching/graphmaths/block01_mathe.tex) | [Block 1](teaching/graphcs/block01_cs.tex) | [Einheit 1](exercises/01_graph_basics/) |
| Breiten- und Tiefensuche | [Block 2](teaching/graphmaths/block02_mathe.tex) | [Block 2](teaching/graphcs/block02_cs.tex) | [Einheit 2](exercises/02_bfs_dfs/) |
| Spannbäume und Kruskal | [Block 3](teaching/graphmaths/block03_mathe.tex) | [Block 3](teaching/graphcs/block03_cs.tex) | [Einheit 3](exercises/03_spanning_trees/) |
| Dijkstra | [Block 4](teaching/graphmaths/block04_mathe.tex) | [Block 4](teaching/graphcs/block04_cs.tex) | [Einheit 4a](exercises/04_shortest_paths/) |
| Bellman-Ford | [Block 5](teaching/graphmaths/block05_mathe.tex) | [Block 5](teaching/graphcs/block05_cs.tex) | [Einheit 4b (optional)](exercises/04_shortest_paths/#optional) |
| Euler- und Hamiltonprobleme | [Block 6](teaching/graphmaths/block06_mathe.tex) | [Block 6](teaching/graphcs/block06_cs.tex) | [Einheit 5](exercises/05_euler_hamilton/) |
| Greedy-Färbung | [Block 7](teaching/graphmaths/block07_mathe.tex) | [Block 7](teaching/graphcs/block07_cs.tex) | [Einheit 6a](exercises/06_graph_coloring/) |
| Zweifärbbarkeit | [Block 8](teaching/graphmaths/block08_mathe.tex) | [Block 8](teaching/graphcs/block08_cs.tex) | [Einheit 6b](exercises/06_graph_coloring/) |

## Hinweise zum Kursmaterial

Das Kursmaterial ist für die Lehre erstellt. Die Orts- und Figurennamen stammen aus Werken Astrid Lindgrens. Die Netze, Entfernungen und Zahlen sind frei erfunden.
