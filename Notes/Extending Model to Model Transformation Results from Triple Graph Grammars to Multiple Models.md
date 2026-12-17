---
Authoren: Frank Trollmann, Sahin Albayrak
Thema: Graph Diagram Grammars generalisieren TGGs zu Multiple Models und Relationen
Jahr: "2015"
Source: "[[Extending Model to Model Transformation Results from Triple Graph Grammars to Multiple Models.pdf]]"
tags:
  - multimodeling
  - grammar
  - TTG
---
## Problem

Triple Graph Grammars (TGGs) sind auf die Repräsentation von zwei Modellen und deren Beziehungen beschränkt. In realen MDE-Szenarien werden jedoch häufig mehrere Modelle verwendet, die miteinander verbunden sind und in unterschiedlichen Reihenfolgen entwickelt oder transformiert werden können.

Ziel der Arbeit ist die Verallgemeinerung von TGGs auf beliebig viele Modelle und Beziehungen sowie die Übertragung grundlegender theoretischer Ergebnisse der TGG-basierten Modelltransformation.

## Approach

Die Autoren führen **Graph Diagrams** und darauf basierende **Graph Diagram Grammars (GDGs)** ein.

Ein Graph Diagram besteht aus:

- einer Menge von Modellen,
    
- einer Menge von Relationen zwischen diesen Modellen,
    
- Morphismen, die Relationen mit den entsprechenden Modellen verbinden.
    

Die Struktur wird durch eine _Diagram Base_ definiert. Graph Diagrams werden als Diagrammkategorien über einer M-adhesiven Kategorie formalisiert.

## Main Idea

**1. Graph Diagram Grammars**

Eine Graph Diagram Rule besteht wie eine TGG-Regel aus einer linken und einer rechten Seite (LHS und RHS). Eine Regel kann mehrere Modelle und ihre Beziehungen gleichzeitig verändern.

Als Beispiel dient UsiXML mit Task Model, Abstract User Interface (AUI), Concrete User Interface (CUI) und Domain Model.

**2. Model Rules**

Model Rules verändern nur eine ausgewählte, abgeschlossene Teilmenge von Modellen und Relationen. Alle anderen Komponenten bleiben leer.

**3. Transformation Rules**

Transformation Rules verwenden bereits vorhandene Modelle und erzeugen die übrigen Modelle und Relationen. Bereits vorhandene Modelle werden durch Identitätsmorphismen unverändert übernommen.

**4. Match Consistency**

Match Consistency stellt sicher, dass eine Sequenz von Model Rules und Transformation Rules zum gleichen Ergebnis führt wie die ursprüngliche Graph-Diagram-Transformation.

Die Autoren verallgemeinern zwei zentrale TGG-Ergebnisse:

- **Theorem 1 – Decomposition and Composition:** Transformationssequenzen können in match-konsistente Sequenzen zerlegt und wieder zusammengesetzt werden. Zwischen beiden Darstellungen besteht eine bijektive Korrespondenz.
    
- **Theorem 2 – Equivalence of Graph Diagram Transformation Sequences:** Match-konsistente Sequenzen führen unabhängig von der gewählten Ausgangsmenge von Modellen zum gleichen Ergebnis.
    

## Formal Results and Limitations

Die Autoren zeigen, dass die Kategorie der Graph Diagrams M-adhesiv ist. Dadurch können bestehende Resultate der algebraischen Graphtransformation, insbesondere das Local Church-Rosser Theorem und das Concurrency Theorem, verwendet werden.

Die Arbeit liefert formale Definitionen und mathematische Beweise für die verallgemeinerten Transformationsergebnisse.

Eine Einschränkung besteht darin, dass die zentralen Ergebnisse zunächst nur Transformationen abdecken, bei denen alle fehlenden Modelle in einem einzigen Transformationsschritt erzeugt werden. Mehrstufige Transformationen können durch kleinere Graph-Diagram-Strukturen modelliert werden; eine vollständige Formalisierung dieses Vorgehens bleibt zukünftige Arbeit.


