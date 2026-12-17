---
Authoren: Lars König, Jens Kosiol
Thema: Erweiterung von TGG um weitere Operationen
Jahr: "2026"
Source: "[[Extending Triple Graph Grammars to Formalize Complex View Definitions on Families of Models - Long Version.pdf]]"
tags:
  - multimodeling
  - grammar
  - TTG
---
## Problem

In der modellgetriebenen Entwicklung werden häufig mehrere Modelle verwendet, die unterschiedliche Aspekte eines Systems beschreiben. Views ermöglichen es, relevante Informationen aus diesen Modellen zu kombinieren.

Bestehende View-Definitionen unterstützen jedoch nicht alle benötigten Abfrageoperationen. Insbesondere komplexe Aggregationen, Cross-Product Joins und überlappende Queries sind schwierig mit Triple Graph Grammars (TGGs) zu realisieren.

## Approach

Die Autoren erweitern die Übersetzung der deklarativen View-Definitionssprache NeoJoin in Triple Graph Grammars.

TGGs beschreiben die Beziehungen zwischen:

- Source Models,
    
- Target Models (Views),
    
- Correspondence Models.
    

Die Arbeit erweitert die bisherigen Übersetzungsregeln um drei komplexe Operationen.

## Main Idea

**1. Aggregation**

Aggregationsfunktionen wie `count` werden durch spezielle TGG-Regeln realisiert, die Elemente schrittweise verarbeiten und aggregierte Attributwerte aktualisieren.

Die resultierenden Regeln lassen sich nicht immer eindeutig in beide Richtungen operationalisieren.

**2. Cross-Product Joins**

Vollständige Joins zwischen mehreren Modellen werden mithilfe von Multi-Amalgamation realisiert. Dadurch können alle passenden Kombinationen von Modellelementen in die View übernommen werden.

**3. Overlapping Queries**

Wenn mehrere Queries dieselben Modellelemente auswählen, können gewöhnliche TGG-Regeln zu doppelten Elementen in der View führen.

Zur Lösung wird eine erweiterte **Skip Semantics** eingeführt. Dabei werden Aktionen in verpflichtende und optionale Aktionen aufgeteilt. Optionale Erzeugungsaktionen werden übersprungen, wenn das entsprechende Element bereits existiert.

## Implementation and Evaluation

Die Arbeit entwickelt eine formale Grundlage und konstruktive Regeln für die drei erweiterten Operationen.

Es wird jedoch noch keine vollständige Tool-Implementierung oder empirische Evaluation präsentiert.

Die Autoren planen weitere formale Untersuchungen, insbesondere bezüglich Korrektheit, Vollständigkeit und Konfluenz der generierten Regeln. Auch die Implementierung und inkrementelle Synchronisierung nach Modelländerungen bleiben zukünftige Arbeiten.
