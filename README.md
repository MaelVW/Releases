# Releases

Downloads für Spiele und Programme von Xiruprojekts. Hier liegt **kein Quellcode**, nur die fertigen Dateien in den GitHub-Releases, dazu je Projekt eine kurze Beschreibung und die Lizenzen fremder Teile.

Am einfachsten installiert man die Spiele mit dem [Elios Launcher](https://github.com/MaelVW/Elios-Launcher). Elios lädt die Dateien von hier und prüft jede mit SHA-256.

## Projekte

| Projekt | Ordner | Was |
|---|---|---|
| Lost in Space | [lost-in-space/](lost-in-space/) | Mech-Spiel mit lokaler KI als Bordsystem (Windows) |

## So ist das Repo aufgebaut

Jedes Projekt hat eine **Kennung**: klein geschrieben, nur `a-z`, `0-9` und Bindestrich (z.B. `lost-in-space`). Bei Spielen ist es dieselbe Kennung wie im Elios-Katalog.

**Tags** (jedes Release hat genau einen):

| Art | Schema | Beispiel |
|---|---|---|
| Hauptversion | `<kennung>-v<version>` | `lost-in-space-v0.5.0` |
| Zusatz, der sich unabhängig ändert (Engine, Modelle, Stimmen, Werkzeuge …) | `<kennung>-<zusatz>-<version>` | `lost-in-space-ki-engine-b11960`, `lost-in-space-modelle-1`, `lost-in-space-bordstimme-1` |

- **Dateinamen** beginnen mit der Kennung (`lost-in-space-0.5.0.zip`). Fremde Dateien, deren Name zählt, behalten ihn (z.B. `qwen3-0.6b-q8_0.gguf`).
- **Grosse Dateien:** GitHub erlaubt höchstens 2 GB pro Datei. Grössere werden in Teile `.001`, `.002` … geschnitten (Elios setzt sie zusammen; von Hand: `copy /b datei.001+datei.002 datei`).
- **Release-Text:** was drin ist, wohin es im Programmordner gehört, SHA-256 jeder Datei, Lizenzhinweise.
- **Titel:** `<Name> <Version>` bzw. `<Name>: <Zusatz> <Version>`.
- **Ordner im Repo:** `<kennung>/README.md` (Dateien und Installation), `<kennung>/LIZENZEN/` (Lizenztexte fremder Teile), optional `<kennung>/bilder/`.
- Kein Release ist «Latest» für alle: Das Repo mischt mehrere Projekte. Die neueste Version eines Projekts findet man über seinen Tag-Präfix.
- Ein veröffentlichtes Release wird nicht nachträglich verändert. Neue Dateien bekommen eine neue Version und damit einen neuen Tag, sonst stimmen die Prüfsummen in Elios nicht mehr.

## Neues Projekt aufnehmen

1. Kennung wählen, Ordner `<kennung>/` mit README und LIZENZEN anlegen, Zeile in der Tabelle oben ergänzen.
2. Release anlegen: `gh release create <kennung>-v<version> <dateien> --repo MaelVW/Releases --title "…" --notes "…" --latest=false`
3. Für Elios: Eintrag mit diesen Adressen im Katalog von `MaelVW/Elios-Launcher` (`katalog/katalog.json`).
