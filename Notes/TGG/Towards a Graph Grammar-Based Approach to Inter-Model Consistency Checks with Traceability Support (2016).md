---
Authoren: Erhan Leblebici
Thema: TTG für Inter-Model Consistency Check
Jahr: "2016"
Source: "[[Towards_a_GG-Based_Approach_to_Inter-Model_Consistency_Checks_With_Traceability.pdf]]"
tags:
  - TTG
  - consistency
  - multimodeling
---
## 1. Problemstellung

Bei der Entwicklung komplexer Systeme werden häufig mehrere Modelle verwendet, die ein und dasselbe System aus unterschiedlichen Blickwinkeln beschreiben.

Beispielsweise:

- Das UML-Modell beschreibt die Struktur des Systems.

- Das Java-Modell stellt die entsprechende Software-Implementierung dar.

Beide Modelle enthalten miteinander verknüpfte Informationen, weshalb überprüft werden muss, inwieweit sie miteinander übereinstimmen.

Hier ist es wichtig, zwischen zwei Aufgaben zu unterscheiden:

- **Consistency Restoration** – die Korrektur inkonsistenter Modelle.

- **Consistency Checking** – die Feststellung, ob die Modelle konsistent sind und welche Elemente genau inkonsistent sind.

Der Artikel konzentriert sich auf die zweite Aufgabe.

Die Autoren weisen darauf hin, dass Triple Graph Grammars (TGG) sich bereits gut zur Beschreibung der Konsistenz und zur Wiederherstellung der Konsistenz von Modellen eignen, jedoch bleibt gerade die Konsistenzprüfung eine noch unzureichend erforschte Aufgabe.
### 1.2 Warum Triple Graph Grammars?

TGG ist eine Variante der Graph Grammars, die zur Beschreibung von Beziehungen zwischen zwei Modellen dient.

Sie arbeitet mit drei Graphen:

|Graph|Zweck|
|---|---|
|Source Model (MS)|Erstes Modell|
|Target Model (MT)|Zweites Modell|
|Correspondence Model (MC)|Beziehungen zwischen den entsprechenden Elementen der beiden Modelle|

Die Grundidee:
Zwei Modelle gelten als aufeinander abgestimmt, wenn sich mit TGG eine entsprechende Struktur aus drei Graphen zwischen ihnen aufbauen lässt:

`MS ← MC → MT`

Somit beschreibt das Korrespondenzmodell explizit, welche Elemente des einen Modells den Elementen des anderen Modells entsprechen.

Dies bietet zwei Vorteile:

1. **Formale Konsistenzdefinition** – Die Konsistenz wird formal durch Grammatikregeln definiert.
2. **Rückverfolgbarkeit** – Das Korrespondenzmodell ermöglicht es, die Beziehungen zwischen den Modellelementen nachzuverfolgen, beispielsweise bei der Analyse der Auswirkungen von Änderungen.

---
## 2. Das Hauptproblem der TGG-basierten Konsistenzprüfung

Die Autoren zeigen, dass das Vorhandensein von TGG noch nicht bedeutet, dass die Konsistenzprüfung durch einfache Anwendung ihrer Regeln durchgeführt werden kann.

Betrachten wir ein Beispiel aus dem Artikel.

Es gibt ein UML-Modell und ein Java-Modell. Beide beschreiben zwei Operationen namens `substring`. Jede Operation hat einen Parameter `beginIndex`, aber nur eine davon verfügt zusätzlich über `length`.

TGG enthält zwei Regeln:

- `OperationRule` – verknüpft die entsprechenden UML- und Java-Operationen.

- `ParameterRule` – verknüpft die entsprechenden Parameter bereits verknüpfter Operationen.

Das Problem besteht darin, dass es in beiden Modellen Elemente mit identischen Namen gibt. Daher kann der Algorithmus bei der Erstellung des Correspondence-Modells möglicherweise falsche Paare auswählen.

Beispielsweise könnte er eine UML-Operation mit der ersten Java-Operation verknüpfen, obwohl die zweite das richtige Paar ist. Dadurch werden auch die Parameter falsch zugeordnet.

Infolgedessen kann die Konsistenzprüfung fehlschlagen, **obwohl die Modelle an sich tatsächlich konsistent sind**.

Dies geschieht, weil einzelne Regeln mehrere mögliche Zuordnungen zulassen, aber nicht garantieren, dass die gewählte Reihenfolge zum richtigen Ergebnis führt.

### 2.1 Warum kommt es zu Backtracking?

Wenn der Algorithmus eine falsche Zuordnung ausgewählt hat, muss er zu früheren Lösungen zurückkehren und andere Varianten ausprobieren.

Dies wird als **Backtracking** bezeichnet.

Das Problem liegt darin, dass:

- falsche Zuordnungen auf verschiedenen Ebenen auftreten können;

- eine falsche Zuordnung kann zu einer ganzen Kette falscher Lösungen führen;

- um die richtige Lösung zu finden, müssen die Optionen erneut durchgespielt werden;

- wenn die Modelle nicht aufeinander abgestimmt sind, kann die Suche besonders aufwendig sein.

Die Autoren halten herkömmliches Backtracking für eine unbefriedigende Lösung und schlagen zwei alternative Strategien vor.

---
## 3. Vorgeschlagene Strategien für die Konsistenzprüfung

Es werden zwei Strategien vorgestellt, mit denen sich Backtracking bei der Erstellung des Korrespondenzmodells vermeiden lässt.

Beide Strategien lösen ein und dieselbe Aufgabe: Wie wählt man die richtigen Entsprechungen zwischen den Elementen zweier Modelle aus, wenn mehrere mögliche Varianten existieren?  

### 3.1. Create all then filter

Die erste Strategie besteht darin, zunächst **alle möglichen Entsprechungen** zu erstellen und anschließend daraus die richtige Kombination auszuwählen.

Beispiel mit UML und Java.

Angenommen es gibt in beiden Modellen zwei Operationen mit dem gleichen Namen `substring`. Daher gibt es für eine UML-Operation potenziell zwei Zuordnungen zu Java-Operationen.

Anstatt sich sofort für eine davon zu entscheiden, erstellt der Algorithmus beide Varianten.

Anschließend werden die Abhängigkeiten zwischen den Korrespondenzen analysiert.

Man unterscheidet drei Arten von Einschränkungen:

| Einschränkung | Bedeutung                                                           |
| ------------- | ------------------------------------------------------------------- |
| Essentials    | Eine Korrespondenz muss zwingend vorhanden sein                     |
| Implications  | Die Auswahl einer Korrespondenz erfordert die Auswahl einer anderen |
| Alternatives  | Einige Korrespondenzen schließen sich gegenseitig aus               |
Beispiel:

- Wenn der Parameter `length` zwischen den Modellen verknüpft ist, müssen auch die Operationen, die ihn enthalten, miteinander verknüpft sein.

- Eine UML-Operation kann nicht gleichzeitig zwei verschiedenen Java-Operationen entsprechen.

- Wenn es nur eine mögliche Entsprechung für ein Element gibt, muss diese ausgewählt werden.

Diese Einschränkungen lassen sich als Boolesche Formel darstellen und an den Solver übergeben oder mit einem speziellen Algorithmus verarbeiten.

**Vorteile:**
- Es ist nicht erforderlich, dieselben Korrespondenzen immer wieder neu zu erstellen und zu verwerfen.

- Selbst für nicht abgestimmte Modelle lässt sich ein partielles Korrespondenzmodell erstellen.

**Nachteil:**
- Die Erstellung aller möglichen Varianten kann sehr viel Speicherplatz und Zeit in Anspruch nehmen.

- Die Skalierbarkeit hängt von der Anzahl der alternativen Korrespondenzen ab.

Die Autoren weisen darauf hin, dass der Ansatz besonders effektiv ist, wenn alternative Korrespondenzen lokal auftreten und keine kombinatorische Anzahl von Varianten bilden.

### 3.2. Heuristic-based or Case-specific Look-ahead

Die zweite Strategie basiert auf einem anderen Prinzip: Anstatt alle möglichen Zuordnungen zu erstellen, versucht der Algorithmus, unter Berücksichtigung zukünftiger Modellelemente sofort die am besten geeignete Zuordnung auszuwählen.

Zu diesem Zweck führt der Autor folgende Funktion ein:

`choose(C, e) = c`

Dabei gilt:

- `C` — die Menge der möglichen Korrespondenzen für das Element `e`;

- `e` — das Modellelement, für das eine Korrespondenz gesucht wird;

- `c` — die ausgewählte Korrespondenz.

Der Algorithmus wählt nicht einfach die erste passende Option aus, sondern analysiert, welche Auswirkungen diese Wahl auf nachfolgende Elemente haben wird.

Beispielsweise können beim Abgleich einer UML-Operation mit einer Java-Operation zusätzlich deren untergeordnete Elemente – die Parameter – überprüft werden.

Wenn eine Operation den Parameter `length` hat und die andere nicht, kann dies dabei helfen, die richtige Entsprechung zu ermitteln.

Als Heuristiken schlagen die Autoren vor, Folgendes zu verwenden:

- Übereinstimmung der untergeordneten Elemente;

- Übereinstimmung der transitiven untergeordneten Elemente;

- Elementtypen;

- Attributwerte.

Dabei kann die konkrete Auswahllogik vom Fachgebiet abhängen und muss vom TGG-Entwickler implementiert werden.

**Vorteile:**
- Es müssen nicht alle möglichen Zuordnungen erstellt werden.

- Falsche Entscheidungen lassen sich bereits in der Phase der Zuordnungserstellung vermeiden.

**Nachteile:**
- Die Effizienz hängt von der Qualität der Heuristiken ab.

- Der TGG-Entwickler muss die Besonderheiten der Modelle kennen und eine geeignete Auswahlstrategie umsetzen.

- Die Autoren schlagen keinen universellen Auswahlalgorithmus vor.

Es wird die Möglichkeit einer interaktiven Auswahl durch den Benutzer erwähnt, falls eine automatische Entscheidung nicht möglich ist.

---
## 4. Vergleich zweier Strategien

| Kriterium               | Create all then filter                                            | Heuristic-based look-ahead                                              |
| ----------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Grundgedanke            | Alle Varianten erstellen und anschließend die richtigen auswählen | Übereinstimmungen unter Berücksichtigung zukünftiger Elemente auswählen |
| Entscheidungsfindung    | Nach der Erstellung der Korrespondenzen                           | Während der Erstellung der Korrespondenzen                              |
| Backtracking            | Nicht erforderlich                                                | Nicht erforderlich, wenn die Heuristiken korrekt funktionieren          |
| Skalierbarkeit          | Hängt von der Anzahl der Alternativen ab                          | Hängt von der Komplexität der Heuristiken ab                            |
| Zusätzliche Mechanismen | Boolesche Einschränkungen, Solver                                 | Heuristiken, domänenspezifische Logik                                   |
| Hauptbeschränkung       | Hoher Speicher- und Rechenaufwand                                 | Notwendigkeit, Heuristiken zu entwickeln                                |

Die Autoren lassen auch eine Kombination dieser Strategien zu: Zunächst wird „Look-Ahead“ verwendet, um offensichtlich falsche Varianten auszuschließen, und anschließend wird eine Filterung auf die verbleibenden Varianten angewendet.

---
## 5. Ergebnisse und Einschränkungen der Arbeit

Es handelt sich **nicht um ein fertiges Framework mit vollständiger Implementierung und Leistungsbewertung**.

Abschließend weist der Autor darauf hin, dass die nächsten Schritte darin bestehen, mit den vorgeschlagenen Strategien zu experimentieren, eine Tool-Unterstützung zu entwickeln und diese anhand industrieller Aufgaben zur Modellkonsistenz zu bewerten.
