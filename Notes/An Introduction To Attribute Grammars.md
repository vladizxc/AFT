---
Authoren: Sven Karol
Thema: Grundlagen von AG und deren Verwendung zur Spezifikation statischer Semantic
Jahr: "2006"
Source: "[[An Introduction To Attribute Grammars.pdf]]"
tags:
  - grammar
  - AttributeGrammar
---
vermittelt die theoretischen Grundlagen von Attribute Grammars und deren Verwendung zur Spezifikation statischer Semantik → Background
## 1. Problem and Motivation

Context-free Grammars beschreiben die syntaktische Struktur einer Sprache, reichen jedoch nicht aus, um kontextabhängige Eigenschaften zu spezifizieren.

Attribute Grammars erweitern kontextfreie Grammatiken um Attribute und semantische Regeln, um die statische Semantik einer Sprache deklarativ zu beschreiben.

## 2. Approach: Attribute Grammars

Die Arbeit erklärt die grundlegenden Konzepte von Attribute Grammars:

- **Inherited Attributes:** Informationsfluss von übergeordneten zu untergeordneten Knoten.
    
- **Synthesized Attributes:** Informationsfluss von untergeordneten zu übergeordneten Knoten.
    
- **Semantic Rules:** Definition der Berechnung von Attributwerten.
    

Anhand einer Grammatik für hexadezimale Zahlen wird gezeigt, wie Attribute zur Berechnung semantischer Eigenschaften verwendet werden können.

## 3. Key Concepts

Die Arbeit behandelt außerdem verschiedene Aspekte der Attributauswertung:

- Attributabhängigkeiten und zirkuläre Abhängigkeiten.
    
- Demand-driven und statische Attributauswertung.
    
- L-attributed und S-attributed Grammars.
    
- Ordered Attribute Grammars und Visit-oriented Evaluation.
    

Die verschiedenen Evaluierungsstrategien unterscheiden sich hinsichtlich ihrer Anforderungen an die Attributabhängigkeiten und der möglichen Ausführungsreihenfolge.


