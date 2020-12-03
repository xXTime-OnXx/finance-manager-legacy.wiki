## Beschreibung
Für die Versionsverwaltung und Sicherung des Quellcodes verwenden wir Git. Ein Git Workflow definiert das Vorgehen und die Struktur welche beim verwenden von Git eingehalten werden sollte. 

In unserem Projekt verwenden wir ein Feature-Branching Workflow. Wie es der Name bereits sagt gibt es pro Feature einen eigenen Branch. Dies ermöglicht eine einfache Zusammenarbeit in kleineren Teams und verhindert Zusammenführungskonflikte zwischen den Arbeitenden.

## Konventionen
Um das Naming einheitlich zu halten haben wir folgende Konventionen definiert:

### Feature Branch
```
feature/[FM-XX]_does-something
```
_**Hinweis**: "[FM-XX]" ist ein Platzhalter für die Issue-Nummer welche jedes Issue im Projekt besitzt._

## Beispiel
<img src="https://user-images.githubusercontent.com/40767324/100336129-1498d800-2fd6-11eb-947d-d7fc7e1ea735.png" alt="Git Feature-Branching Workflow" width="300"/>

In diesem Bild sieht man in Weiss den Verlauf des "Master" Branches und in Violett den eines "Feature" Branches.