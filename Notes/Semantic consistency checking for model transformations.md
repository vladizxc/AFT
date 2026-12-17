---
Authoren: Zhengzheng Liu, Fan Jiang, Siyou Qian
Thema:
Jahr: "2010"
Source: "[[Semantic_consistency_checking_for_model_transformations.pdf]]"
---
## Problem

Modelltransformationen können trotz syntaktischer Korrektheit semantische Eigenschaften der Ausgangsmodelle verletzen. Es fehlt ein systematischer Ansatz, um die Erhaltung solcher Eigenschaften durch Transformationsregeln zu überprüfen.

## Approach

Die Autoren schlagen ein Framework auf Basis von Graph Transformation und Critical Pair Analysis vor. Modellsprachen, Transformationsregeln und zu erhaltende semantische Eigenschaften werden als Graphen bzw. graphische Regeln repräsentiert.

## Main Idea

Semantische Eigenschaften werden durch spezielle Graphmuster beschrieben. Mithilfe der Critical Pair Analysis wird untersucht, ob eine Transformationsregel mit einer Regel zur Erhaltung einer solchen Eigenschaft in Konflikt steht.

Betrachtete Eigenschaften:

- Action Dependency
    
- Action Use Dependency
    
- State Dependency
    
- Visibility
    

## Implementation and Evaluation

Die Machbarkeit wird anhand eines C++-Beispiels zur Variablenkapselung demonstriert. Die Analyse zeigt unter anderem eine Verletzung der Action Use Dependency.

Eine vollständige Werkzeugimplementierung existiert nicht. Die Autoren nennen einen automatischen Parser und effizientere Algorithmen als zukünftige Arbeiten.

## Limitations

- Nur ausgewählte semantische Eigenschaften werden betrachtet.
    
- Die Auswahl der zu überprüfenden Eigenschaften erfordert manuelle Analyse.
    
- Keine vollständige Automatisierung.
    
- Keine umfassende empirische Evaluation.
    

