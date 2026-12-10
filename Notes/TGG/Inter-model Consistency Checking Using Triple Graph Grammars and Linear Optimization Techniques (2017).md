---
Authoren: Erhan Leblebici, Anthony Anjorin, Andy Schürr.
Thema: TTG für Inter-Model Consistency Check (mathematische Formalisation)
Jahr: "2017"
Source: "[[Inter-model_Consistency_Checking_Using_Triple.pdf]]"
tags:
  - TTG
  - multimodeling
  - grammar
  - consistency
  - linearoptimisation
---
Fortsetzung von [[Towards a Graph Grammar-Based Approach to Inter-Model Consistency Checks with Traceability Support (2016)]]

## 1. Problemstellung

Im modellgetriebenen Engineering werden verwandte Modelle oft unabhängig voneinander und parallel entwickelt.

Ihre Konsistenz muss überprüft werden, auch wenn zuvor keine Rückverfolgbarkeitsinformationen verfügbar sind.

TGGs können Konsistenzbeziehungen zwischen Modellen beschreiben, doch die Konsistenzprüfung beinhaltet viele alternative Regelanwendungen.

Die Wahl falscher Zuordnungen kann zu falschen Inkonsistenzergebnissen führen.

---
## 2. Grundidee
 
Kombination von Triple-Graph-Grammatiken (TGGs) mit ganzzahliger linearer Programmierung (ILP).  

- TGGs beschreiben gültige Zuordnungen zwischen Quell- und Zielmodellen.

- ILP wählt eine kompatible Teilmenge möglicher Zuordnungen aus.

Das Ziel besteht darin, die maximal konsistenten Teile beider Modelle zu identifizieren.

---
## 3. Technischer Ansatz
### 3.1 Triple-Graph-Grammatiken

Eine TGG besteht aus Regeln, die konsistente Modellpaare bilden, sowie aus einem Korrespondenzmodell.

Ein Triple-Graph enthält:

- Quellgraph
- Zielgraph
- Korrespondenzgraph

Zwei Modelle sind konsistent, wenn sie durch Anwendung der TGG-Regeln gemeinsam konstruiert werden können.
### 3.2 Konsistenzregeln und Markierungen

Die ursprünglichen TGG-Regeln werden in **Konsistenzregeln** umgewandelt. 

Anstatt Quell- und Zielelemente zu erstellen, identifizieren und markieren Konsistenzregeln vorhandene Elemente, die miteinander korrespondieren könnten.

Jede Anwendung einer Konsistenzregel stellt eine mögliche Korrespondenzentscheidung dar.

Für dieselben Modellelemente können mehrere alternative Markierungen existieren.

### 3.3 ILP-basierte Entscheidungsfindung

Jede direkte Anwendung einer Konsistenzregel wird durch eine binäre Variable dargestellt:

- `1` — Anwendung wird ausgewählt.
- `0` — Anwendung wird abgelehnt.

Drei Gruppen von Nebenbedingungen gewährleisten eine gültige Auswahl:

1. **Höchstens einmal markiert:** Ein Modellelement darf nicht mehrfach markiert werden.

2. **Kontext:** Erforderliche Quell-/Zielelemente und Zuordnungen müssen von anderen ausgewählten Anwendungen bereitgestellt werden.

3. **Azyklizität:** Zyklische Abhängigkeiten zwischen ausgewählten Anwendungen sind verboten.

Der ILP-Löser maximiert die Anzahl der markierten Modellelemente.
### 4.4 Konsistenzentscheidung

Wenn alle Elemente beider Modelle durch eine gültige Auswahl markiert werden können, sind die Modelle konsistent.

Andernfalls ermittelt der Ansatz ihre maximalen konsistenten Teile.

Eine endgültige Schlussfolgerung zur Inkonsistenz erfordert eine abschließende Herleitung, die alle möglichen Markierungen enthält.

Die Existenz und Beendbarkeit einer solchen Herleitung kann für beliebige TGGs nicht garantiert werden.

## 4. Tool-Support und Evaluation

Implementierung eines Forschungsprototyps, der ein TGG-Tool mit dem Gurobi-ILP-Löser kombiniert.

Case study: Konsistenzprüfung zwischen Java- und UML-Modellen.
Die Modelle wurden mithilfe von MoDisco aus realen Softwareprojekten extrahiert.

Zur Bewertung der Skalierbarkeit wurden zusätzliche synthetische Modelle generiert.

**Ergebnisse:**
- Reale Modelle mit bis zu etwa 50.000 Elementen konnten innerhalb weniger Minuten verarbeitet werden.

- Die ILP-Lösung dauerte bei den realen Projekten weniger als eine Sekunde.

- Das Sammeln möglicher Markierungen stellte den größten Leistungsengpass bei realen Modellen dar.

- In synthetischen Fällen mit vielen alternativen Markierungen wurde die ILP-Lösung deutlich aufwendiger.

## 5. Limitations und Future Work

Das Erfassen aller möglichen Markierungen kann bei großen Modellen rechenintensiv werden.

Die ILP-Lösung skaliert schlecht, wenn viele alternative Markierungen vorliegen.

Die Beendigung der Suche nach allen möglichen Markierungen ist für beliebige TGGs nicht garantiert.

Weitere Fallstudien aus der Industrie und Vergleiche mit alternativen Ansätzen sind erforderlich.

Eine inkrementelle Konsistenzprüfung durch Wiederverwendung früherer Ergebnisse ist geplant, wurde jedoch noch nicht implementiert.