---
Authoren: Christoff Bürger, Sven Karol, Christian Wende, Uwe Aßmann
Thema: Model-Driven Software Development, Metamodelling, Reference Attribute Grammars.
Jahr: "2011"
Source: "[[Reference_Attribute_Grammars_for_Metamodel_Semanti.pdf]]"
tags:
  - metamodeling
  - JastAdd
  - ecore
  - RAGs
---
## 1. Problemstellung

- Metamodellierungsframeworks wie EMF unterstützen die Definition der abstrakten Syntax und die Generierung von Werkzeugen.
- Die formale Spezifikation der statischen und dynamischen Semantik ist jedoch weniger gut unterstützt.

## 2. Grundidee

- Reference Attribute Grammars (RAGs) werden zur formalen Spezifikation der Metamodellsemantik eingesetzt.
- Metamodelle werden in syntaktische und semantische Elemente unterteilt.
- Die syntaktischen Elemente bilden einen Spanning Tree, auf dem die RAGs arbeiten.
- Semantische Informationen werden durch Attribute und Referenzen berechnet.

## 3. JastEMF

- Integration von EMF/Ecore und JastAdd.
- Ecore beschreibt die Struktur des Metamodells.
- JastAdd spezifiziert die Semantik mithilfe von RAGs.
- JastEMF generiert die notwendige Integration zwischen beiden Systemen.

## 4. Case Study: SiPLE-Statemachines

- Kombination einer imperativen Programmiersprache (SiPLE) mit Zustandsautomaten.
- RAGs implementieren unter anderem Name Analysis und Reachability Analysis.
- Die Ausführungssemantik der Zustandsautomaten wird durch eine Transformation in SiPLE-Code realisiert.

## 5. Evaluation und Limitationen

- Integration mit bestehenden EMF-Werkzeugen wie EMFText, XPand und GMF.
- Einschränkungen bei der Wiederverwendung bestehender Implementierungen und der Erweiterung von Metamodellen.
- JastAdd Rewrites werden aufgrund möglicher Probleme mit EMF nicht unterstützt.
- Inkrementelle Attributgrammatiken werden als mögliche Lösung für die effiziente Verarbeitung unvollständiger Modelle betrachtet.
