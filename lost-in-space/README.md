# Lost in Space

![Lost in Space](bilder/lost-in-space-banner.jpg)

Ein Mech-Spiel für Windows: Du bist der Pilot, eine kleine lokale KI ist das Bordsystem deines Mechs. Sie hört auf Sprachbefehle, meldet Gegner und hilft im Gefecht, ganz ohne Internet.

Kennung: `lost-in-space`. Der Quellcode ist nicht öffentlich.

## Installieren

Am einfachsten mit dem [Elios Launcher](https://github.com/MaelVW/Elios-Launcher): im Shop **Lost in Space** holen, installieren, spielen. Elios prüft jede Datei mit SHA-256 und lädt die gewählten Zusätze gleich mit.

Von Hand geht es auch: Spiel-zip entpacken, Zusätze in denselben Ordner legen (die Pfade `engines/…` und `models/…` stehen schon in den Paketen), `Lost-in-Space.exe` starten.

## Releases

| Tag | Datei | Inhalt |
|---|---|---|
| `lost-in-space-v<version>` | `lost-in-space-<version>.zip` | Das Spiel (Windows x64) |
| `lost-in-space-ki-engine-b11960` | `lost-in-space-ki-engine-b11960.zip` | llama.cpp-Server für das Bordsystem (NVIDIA-Grafikkarte mit CUDA). Ohne Engine laufen nur die Notfallregeln. |
| `lost-in-space-modelle-1` | `qwen3-0.6b-q8_0.gguf` | Kleines Bordsystem-Modell, gehört nach `models/` |
| `lost-in-space-modelle-1` | `qwen3-1.7b-q8_0.gguf.001` und `.002` | Grösseres Modell in zwei Teilen. Zusammensetzen: `copy /b qwen3-1.7b-q8_0.gguf.001+qwen3-1.7b-q8_0.gguf.002 qwen3-1.7b-q8_0.gguf` |
| `lost-in-space-bordstimme-1` | `lost-in-space-bordstimme-1.zip` | Piper mit drei Stimmen (Deutsch, Englisch US, Englisch GB). Ohne sie spricht die Windows-Stimme. |

Die SHA-256-Prüfsummen stehen jeweils im Release-Text.

## Lizenzen

Das Spiel ist ein Werk von Xiruprojekts. Fremde Teile (llama.cpp, CUDA-Laufzeit, Qwen3, Piper, espeak-ng, Stimmen, Schrift) und ihre Lizenzen: [LIZENZEN/DRITTANBIETER.md](LIZENZEN/DRITTANBIETER.md).
