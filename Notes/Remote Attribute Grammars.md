---
Authoren: JOHN TANG BOYLAND
Thema: Erweiterung von AG um direkte nicht-lokale Abhängigkeiten zwischen entfernten Knoten
Jahr: "2005"
Source: "[[Remote attribute grammars.pdf]]"
tags:
  - AttributeGrammar
  - grammar
  - incremental_model_evalluation
---
bezieht sich auf einzelne Syntaxbäume → keine mehrere Modele 
## 1. Problem and Motivation

Klassische Attribute Grammars erfordern häufig die Weitergabe von Informationen über Zwischenknoten, wenn entfernte Knoten voneinander abhängen.

Dies führt zu zusätzlichen Attributregeln und erschwert die inkrementelle Auswertung.

Die Arbeit erweitert klassische Attribute Grammars um direkte nicht-lokale Abhängigkeiten zwischen entfernten Knoten.

## 2. Approach: Remote Attribute Grammars

Remote Attribute Grammars ermöglichen die Erstellung von Objekten mit eigenen Feldern, auf die über Attributregeln zugegriffen werden kann.

Objektreferenzen werden über das Attributsystem weitergegeben. Ihre Felder können an entfernten Stellen gelesen und geschrieben werden.

Ein Beispiel ist die statische Analyse eines Programmiersprachenausschnitts:

- Deklarationen erzeugen Objekte mit Informationen über Typ und Verwendung.
- Verwendungen greifen direkt auf die entsprechenden Deklarationsobjekte zu.
- Collection Fields ermöglichen die Zusammenfassung mehrerer Schreibzugriffe.

Dadurch werden nicht-lokale Abhängigkeiten deklarativ beschrieben, ohne zahlreiche zusätzliche Kopierregeln zu benötigen.

## 3. Circularity Analysis and Scheduling

Die Bestimmung von Zirkularität ist für Remote Attribute Grammars im allgemeinen Fall unentscheidbar.

Die Arbeit entwickelt deshalb konservative Analysen zur Approximation der Abhängigkeiten und zur Erkennung möglicher Zyklen.

Für als nicht-zirkulär erkannte Grammatikbeschreibungen wird automatisch ein sicheres Auswertungsschema erzeugt.

## 4. Incremental Evaluation

Die Implementierung unterstützt inkrementelle Attributauswertung.

Änderungen an Objektfeldern führen zur erneuten Auswertung derjenigen Knoten, die von diesen Feldern abhängen.

Auch das Zurücknehmen einzelner Schreiboperationen wird unterstützt, was insbesondere für Collection Fields relevant ist.

## 5. Implementation and Evaluation

Ein Prototyp wurde auf Basis der Sprache APS implementiert. Er unterstützt Scheduling, Codegenerierung sowie Batch- und inkrementelle Auswertung.

Als größeres Beispiel dient ein statischer Semantikanalysator für die objektorientierte Sprache Cool. Die Arbeit demonstriert damit die praktische Anwendbarkeit des Ansatzes, enthält jedoch keine umfassende empirische Performance-Evaluation.

## 6. Relevance for AFT

Die Arbeit erweitert Attribute Grammars um direkte nicht-lokale Abhängigkeiten und zeigt, wie diese analysiert und inkrementell ausgewertet werden können.

Sie ist insbesondere für die Untersuchung von RAGs und inkrementeller semantischer Analyse relevant.

Die betrachteten Anwendungen beziehen sich jedoch auf einzelne Syntaxbäume und nicht auf die Konsistenz mehrerer Modelle unter Evolution.

## 7. Classification

|Dimension|Classification|
|---|---|
|Formalism|Remote Attribute Grammars|
|Model Scope|Single-Model / Single Syntax Tree|
|Change Representation|None (changes are handled as updates to attribute values and object fields)|
|Incremental Evaluation|Yes – incremental attribute evaluation with dependency tracking and retraction of writes|
|Analyses|Static Semantics, Name Resolution, Type Checking, Unused Declaration Detection, Circularity Analysis|
|Tool Support and Maturity|APS prototype with scheduling, code generation, batch and incremental evaluation|
|Evaluation|Practical example using the Cool language; generated implementation compared in size with a handwritten C++ analyzer; no comprehensive performance evaluation|
|Category|Background / Related|
