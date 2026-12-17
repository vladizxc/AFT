---
Authoren: Chen Li, Linpeng Huang, Luxi Chen
Thema: Dynamische Anpassung von Big-Data-Oriented Softwaresystemen mit BGG
Jahr: "2014"
Source: "[[Breeze graph grammar a graph grammar approach for modeling the software architecture of big data-oriented software systems.pdf]]"
tags:
  - grammar
  - consistency
  - breezegraphgrammar
---
## Problem

Big-Data-orientierte Softwaresysteme müssen ihre Architektur dynamisch an veränderte Anforderungen und Umgebungen anpassen können.

Bestehende Architecture Description Languages (ADLs) konzentrieren sich häufig auf die statische Beschreibung der Architektur und unterstützen dynamische Rekonfiguration sowie Zuverlässigkeitsanalysen nur eingeschränkt.

## Approach: Breeze Graph Grammar (BGG)

Die Autoren schlagen **Breeze Graph Grammar (BGG)** vor, einen eigenen Graph-Grammar-Formalismus, der auf Ideen von AGG, LGG und RGG basiert.

Die Softwarearchitektur wird als attributierter Graph dargestellt:

- **Nodes:** Komponenten und Konnektoren.
    
- **Edges:** Verbindungen zwischen Komponenten.
    
- **Ports:** Schnittstellen von Komponenten und Konnektoren.
    
- **Attributes:** Typen, Zustände und weitere Eigenschaften der Elemente.
    

Änderungen werden durch **Graph Productions** beschrieben. Eine Production besteht aus einem Left-Hand Side (LHS) und einem Right-Hand Side (RHS) Graphen.

Die Autoren unterscheiden drei zentrale Aspekte:

1. **Architecture Structure:** Beschreibung von Komponenten, Verbindungen und Architektur-Templates.
    
2. **Architecture Reconfiguration:** Hinzufügen und Entfernen von Komponenten und Konnektoren.
    
3. **Architecture Style Verification:** Überprüfung der Architektur anhand vorgegebener Struktur- und Stilbedingungen.
    

Beispielsweise kann für eine zentralisierte Architektur festgelegt werden, dass Komponenten nicht direkt miteinander kommunizieren dürfen, sondern Verbindungen über einen zentralen Bestandteil und Konnektoren erfolgen müssen.

## Main Idea

BGG verbindet die strukturelle Beschreibung einer Softwarearchitektur mit ihrer dynamischen Evolution.

Graph Productions dienen sowohl zur Beschreibung von Architekturänderungen als auch zur Überprüfung von Architekturbedingungen.

Zusätzlich werden vier Zustände für Komponenten definiert:

- Waiting
    
- Active
    
- Temporary Failure
    
- Fatal Failure
    

Die Zustandsübergänge werden ebenfalls durch Graph Productions beschrieben.

## Reliability Modeling

Die Autoren erweitern BGG um ein **BGG Reliability Model**, das Fehlerzustände und Fehlerereignisse von Komponenten erfasst.

Dieses Modell wird anschließend in ein **Generalized Stochastic Petri Net (GSPN)** überführt, um die Zuverlässigkeit des Systems quantitativ zu bewerten.

Damit kombiniert der Ansatz:

- Architekturmodellierung
    
- Dynamische Rekonfiguration
    
- Architekturüberprüfung
    
- Zuverlässigkeitsanalyse
    

## Implementation and Evaluation

- Fallstudie: Medical Comprehensive Analysis System (MCAS), eine zentralisierte Architektur zur Verarbeitung medizinischer Daten.
    
- Demonstration einer Architekturänderung, bei der MDC_C durch MDC_D ersetzt wird.
    
- Architekturänderungen werden durch eine Sequenz von Graph Productions beschrieben.
    
- Architekturstil wird anhand entsprechender Productions überprüft.
    
- Transformation des BGG Reliability Models in ein GSPN-Modell.
    
- Verwendung des Werkzeugs **PIPE2** zur Analyse des GSPN-Modells.
    

Ermittelte Zuverlässigkeitswerte:

- MDC_A: 46,51 %
    
- MDC_B: 27,02 %
    
- MDC_C: 54,96 %
    
- MSC: 73,25 %
    
- Gesamtsystem: ungefähr 50,43 %
    

Die Autoren entwickeln ein Breeze Tool, das zum Veröffentlichungszeitpunkt noch nicht fertiggestellt war. Die Transformation von BGG nach GSPN wurde manuell durchgeführt. Es handelt sich daher nicht um eine vollständig automatisierte Werkzeuglösung.

