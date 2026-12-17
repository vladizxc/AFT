---
Authoren: Nils Weidmann, Anthony Anjorin
Thema: TTG für Inter-Model Consistency unter Verwendung Integer Linear Programming
Jahr: "2021"
Source: "[[Schema Compliant Consistency Management via Triple Graph Grammars and Integer Linear Programming (2021).pdf]]"
tags:
  - TTG
  - linearoptimisation
  - multimodeling
  - consistency
---
### 1. Problem

Die Arbeit beschäftigt sich mit der Konsistenz zwischen miteinander verbundenen Modellen. Bei der Transformation und Synchronisation solcher Modelle können Inkonsistenzen entstehen. Eine zusätzliche Herausforderung besteht darin, dass nicht jede mögliche Transformation automatisch zu einem konsistenten Ergebnis führt.

### 2. Approach

Die Autoren kombinieren Triple Graph Grammars (TGGs) mit Integer Linear Programming (ILP).

TGGs beschreiben die Beziehungen zwischen zwei Modellen und einem Correspondence Model. ILP wird verwendet, um geeignete Regelanwendungen auszuwählen und dabei möglichst viele Konsistenzbedingungen zu erfüllen.

### 3. Main Idea

Die zentrale Idee besteht darin, Konsistenzmanagement als Optimierungsproblem zu formulieren. Mögliche TGG-Regelanwendungen werden durch binäre Variablen repräsentiert. Anschließend bestimmt der ILP-Solver eine Kombination von Regelanwendungen, die möglichst viele Elemente berücksichtigt und die definierten Konsistenzbedingungen erfüllt.

Die Arbeit unterstützt unter anderem:

- Forward und Backward Transformation
- Consistency Checking
- Erzeugung von Correspondences
- Berücksichtigung zusätzlicher Graph Constraints

### 4. Bedeutung

Die Publikation ist relevant, weil sie zeigt, wie Triple Graph Grammars zur Spezifikation und Überprüfung der Konsistenz zwischen mehreren Modellen eingesetzt werden können.

Im Gegensatz zu den RAG-basierten Ansätzen liegt der Schwerpunkt hier auf der regelbasierten Konsistenzverwaltung und Modelltransformation mithilfe von TGGs.

Die Arbeit behandelt allerdings keine explizite Delta Language und keinen inkrementellen Ansatz zur Auswertung statischer Semantik.
