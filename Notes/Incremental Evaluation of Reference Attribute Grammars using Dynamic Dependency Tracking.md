---
Authoren: Emma Söderberg, Görel Hedin
Thema:
Jahr: "2012"
Source: "[[Incremental Evaluation of Reference Attribute Grammars using Dynamic Dependency Tracking.pdf]]"
tags:
  - grammar
  - RAGs
  - incremental_model_evalluation
  - JastAdd
---
## 1. Problem and Motivation

Klassische inkrementelle Attributauswertungsalgorithmen basieren auf statisch bekannten Attributabhängigkeiten.

Reference Attribute Grammars (RAGs) ermöglichen jedoch dynamische, nicht-lokale Abhängigkeiten über Referenzattribute. Deshalb können die bisherigen statischen Algorithmen nicht direkt angewendet werden.

Die Arbeit untersucht, wie die Konsistenz einer RAG-Attribution nach Änderungen am AST effizient wiederhergestellt werden kann.

## 2. Approach: Dynamic Dependency Tracking

Die Autoren schlagen vor, Abhängigkeiten zwischen Attributinstanzen während der Attributauswertung dynamisch zu erfassen.

Wenn ein Attribut ein anderes Attribut auswertet, wird diese Abhängigkeit im Dependency Graph registriert.

Nach einer Änderung des AST kann der Graph verwendet werden, um potenziell inkonsistente Attributwerte zu identifizieren und gezielt zu verwerfen.

## 3. Consistency Maintenance

Die Arbeit definiert den Begriff der konsistenten RAG-Attribution und unterscheidet drei Strategien:

- **Batch:** Vollständiger Neuaufbau des AST durch erneutes Parsing.
- **Full Flush:** Alle berechneten Attributwerte werden verworfen, der AST bleibt erhalten.
- **Fine-Grained Incremental:** Nur potenziell betroffene Attributwerte werden mithilfe des dynamischen Dependency Graphs verworfen.

Zusätzlich wird eine Optimierung diskutiert, bei der die Weitergabe von Änderungen abgebrochen werden kann, wenn ein Attribut nach der erneuten Auswertung denselben Wert besitzt.

Die Behandlung von Rewrites und deren Umkehrung wird ebenfalls berücksichtigt.

## 4. Implementation and Evaluation

Der Algorithmus wurde in JastAdd implementiert und mit dem JastAddJ Java-Compiler getestet.

Die Implementierung unterstützt unter anderem synthetisierte, vererbte und parametrisierte Attribute, Higher-Order Attributes, Circular Attributes und Rewrites.

Änderungen durch Einfügen, Entfernen und Hinzufügen von AST-Knoten werden unterstützt.

Eine umfassende experimentelle Performance-Evaluation wurde zum Zeitpunkt der Veröffentlichung noch nicht durchgeführt. Die Autoren weisen auf erhebliche Verwaltungskosten durch die feingranulare Abhängigkeitserfassung hin.
