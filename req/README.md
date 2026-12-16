# Anforderungen

Die Anforderungen an vermeter stehen als [StrictDoc](https://github.com/the78mole/strictdoc)-Dokumente
in `req/sdoc`.

| Datei | Inhalt | UIDs |
| --- | --- | --- |
| `01_nutzeranforderungen.sdoc` | Was Vermieter, Hausverwalter, Mieter und Administrator erreichen wollen | `UR-` |
| `grammar.sgra` | Gemeinsame Grammatik aller Dokumente | |

Die Systemanforderungen folgen in eigenen Dokumenten je Themengebiet. Jede
Systemanforderung verweist dann mit einer `Parent`-Relation auf die
Nutzeranforderung, aus der sie folgt.

Das Feld `STATUS` zeigt den Stand einer Anforderung: `Vorschlag`, `Abgestimmt`,
`Umgesetzt` oder `Verifiziert`. `Umgesetzt` heißt, dass der Code auf `main` die ganze Aussage
erfüllt, `Verifiziert`, dass ein automatischer Test sie nachweist. Jeder Pull Request zieht den
Status der Anforderungen nach, die er betrifft. Das Feld `AUSBAUSTUFE` hat den Wert `Basis`, wenn eine Anforderung
zum ersten Umfang gehört, und `Später`, wenn sie bewusst später kommt. Jede Anforderung trägt den Wert ausdrücklich, damit die
Auswahl-Statistik sie zählt. Das Feld `HERKUNFT` nennt die Quelle, aus der eine
Anforderung abgeleitet ist.

## HTML erzeugen

StrictDoc kommt aus dem Fork `the78mole/strictdoc`. `req/requirements.txt`
legt den Commit des Branch `integration/all-features` fest, denselben wie im
Projekt DiggerRouter. Der Branch vereint
`STATIC_EDITING`, den Single-File-Export und `CHOICE_STATISTICS_SCREEN`. Die Befehle laufen im Wurzelverzeichnis des Repos. Dort
liegt die Konfiguration `strictdoc_config.py`.

```sh
pip install -r req/requirements.txt
strictdoc export . --output-dir output
```

Der Export liegt danach in `output/html/index.html`.

## Veröffentlichung

- **GitHub Pages:** Jeder Push auf `main`, der die Anforderungen oder die
  Dokumentation betrifft, veröffentlicht den HTML-Export unter
  <https://the78mole.github.io/vermeter/anforderungen/>. Der Workflow
  `Deploy Docs to GitHub Pages` (`docs.yml`) baut dafür die
  VitePress-Dokumentation aus `docs/` und legt den Export in den Unterordner
  `anforderungen/`. Die Dokumentation verlinkt ihn in der Navigation.
- **Artefakt:** Der Workflow `Anforderungen` exportiert die Dokumente bei
  jedem Pull Request und bei jedem Push auf `main`, der die Anforderungen
  betrifft. Am Lauf hängen `anforderungen-html` (der HTML-Export) und
  `anforderungen-single` (die Datei `vermeter.html` mit dem gesamten Export.
  Mermaid, MathJax und PlantUML lädt sie vom CDN).

Die einzelne Datei entsteht lokal so:

```sh
strictdoc export . --output-dir output --formats html-single --html-single-libraries cdn
```

Sie liegt danach in `output/html-single/vermeter.html`.

## Anforderungen im Browser ändern

Das Feature `STATIC_EDITING` ist eingeschaltet. Leser des HTML-Exports ändern
Anforderungen direkt im Browser, ohne Server:

1. Im Dokument auf den Bearbeiten-Knopf eines Knotens klicken, Felder ändern
   und speichern.
2. Unten rechts den Namen eintragen und "Export changes as JSON" wählen.
3. Die JSON-Datei auf GitHub im Ordner `changes/` hochladen ("Add file",
   "Upload files") und dabei einen neuen Branch `changes/<name>` anlegen.

Der Workflow `StrictDoc` wendet die Datei auf die SDoc-Dateien an, löscht sie
aus dem Branch und öffnet einen Pull Request. Der Pull Request nennt das
Ergebnis je Knoten. Bei einem Konflikt bleibt der betroffene Knoten
unverändert. Der Workflow `Anforderungen` startet für diesen Pull Request nicht von
selbst. Er lässt sich unter "Actions", "Anforderungen", "Run workflow" für den Branch
starten.

Der Workflow braucht die Einstellung "Allow GitHub Actions to create and
approve pull requests" unter "Settings", "Actions", "General".

Lokal geht es so:

```sh
strictdoc apply-changes . strictdoc-changes-<name>-<zeit>.json --dry-run
strictdoc apply-changes . strictdoc-changes-<name>-<zeit>.json
```

Alle Knoten haben eine MID in der Quelldatei und sind damit änderbar. Neue
Knoten erhalten ihre MID mit `strictdoc format .`.

Die Dokumente nutzen kein `[DOCUMENT_FROM_FILE]`. Der statische Editor kann
Knoten aus eingebundenen Dokumenten nicht ändern.

## Neue Anforderung anlegen

1. Die Anforderung mit der nächsten freien UID und dem Status `Vorschlag` in
   das passende Dokument schreiben.
2. `strictdoc format .` ausführen. Der Befehl ergänzt die MID.
3. `strictdoc export . --output-dir output` ausführen. Der Befehl bricht bei
   unbekannten UIDs in Relationen und Links ab.

## Code mit Anforderungen verknüpfen

Code und Tests verweisen mit einem `@relation`-Marker von StrictDoc im
Kommentar auf die Anforderung, zum Beispiel im Docstring einer Funktion
`@relation(UR-016, scope=function)`. StrictDoc durchsucht dafür die
Python-Dateien unter `backend/app`.
