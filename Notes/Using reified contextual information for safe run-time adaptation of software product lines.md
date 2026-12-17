---
Authoren: Sagar Sunkle, Mario Pukall
Thema: Validierung von dynamischen SPLs
Jahr: "2010"
Source: "[[Using reified contextual information for safe run-time adaptation of software product lines.pdf]]"
tags:
  - "#JastAdd"
  - "#softwareproductlines"
---
Schwerpunkt liegt jedoch auf der sicheren Komposition und dynamischen Anpassung von Software Product Lines → keine Konsistenz mehrerer Modelle 
## 1. Problem and Motivation

Software Product Lines ermöglichen die Entwicklung verschiedener Produktvarianten durch die Kombination gemeinsamer und variabler Features.

Bei der dynamischen Anpassung von Software Product Lines muss sichergestellt werden, dass die ausgewählten Features weiterhin gültige und kompilierbare Varianten erzeugen.

Die Arbeit untersucht, wie sichere Komposition zur Laufzeit mit FeatureJ ermöglicht werden kann.

## 2. Approach: FeatureJ and JastAdd

FeatureJ repräsentiert Features, Product Lines und Varianten als Java-Typen und basiert auf dem JastAdd-Compiler.

Die Autoren erweitern die semantischen Analysen von JastAdd, um die Korrektheit von Feature-Modellen und Produktvarianten zu überprüfen.

Dabei werden insbesondere Name Resolution, strukturelle Validierung, Feature Constraints und Java Type Checking berücksichtigt.

## 3. Reified Contextual Information

Kontextinformationen über Features werden während des Parsings im AST gespeichert.

Zur Laufzeit werden die Meta-Klassen `PL`, `PLVariant` und `Feature` verwendet, um auf Informationen über Product Lines, Varianten und Features zuzugreifen.

Dadurch können Varianten auch während der Programmausführung dynamisch angepasst werden.