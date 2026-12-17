---
Authoren: Henriette Färber, Romain Pascual, Shobhit Singh, Terru Stübinger, Mattias Ulbrich
Thema: Planen von Konsistenzreparaturen direkt auf einer gemeinsamen semantischen Abstraktionsebene
Jahr: "2026"
Source: "[[Planning Abstract Consistency Repairs.pdf]]"
tags:
  - multimodeling
  - consistency
---
## Problem

In der modellgetriebenen Entwicklung werden häufig heterogene Modelle verwendet, die unterschiedliche Aspekte eines Systems beschreiben und unabhängig voneinander weiterentwickelt werden.

Dadurch können Inkonsistenzen zwischen Modellen entstehen. Während Konsistenzbedingungen häufig auf semantischer Ebene definiert sind, arbeiten herkömmliche Reparaturansätze meist mit sprachspezifischen Modelltransformationen.

Die Autoren schlagen deshalb vor, Konsistenzreparaturen direkt auf einer gemeinsamen semantischen Abstraktionsebene zu planen.

## Approach

Der Ansatz basiert auf vier Ebenen:

1. **Observables:** Extraktion gemeinsamer semantischer Eigenschaften aus heterogenen Modellen.
    
2. **Consistency:** Definition der Konsistenzbedingungen über diese Eigenschaften.
    
3. **Contracts:** Abstrakte Beschreibung zulässiger Änderungen der Observable-Zustände.
    
4. **Planning:** Suche nach einer Sequenz von Contracts, die einen inkonsistenten Zustand in einen konsistenten Zustand überführt.
    

## Main Idea

**1. Observables**

Observables beschreiben semantische Systemeigenschaften, die durch mehrere Modelle eingeschränkt werden können.

Jedes Modell liefert eine Menge zulässiger Werte. Konsistenz liegt vor, wenn die Schnittmenge dieser Wertemengen nicht leer ist.

Zusätzlich werden **Compound Observables** eingeführt, die aus mehreren anderen Observables berechnet werden können.

**2. Contracts**

Ein Contract abstrahiert eine Klasse konkreter Modelltransformationen. Er beschreibt deren Auswirkungen auf Observable-Zustände, ohne die konkrete Implementierung der Modelländerung festzulegen.

Die Autoren definieren wichtige Eigenschaften:

- Admissibility
    
- Locality
    
- Well-formedness
    
- Soundness
    

Insbesondere Soundness stellt sicher, dass jeder abstrakte Übergang durch mindestens eine konkrete Modelltransformation realisiert werden kann.

**3. Contract-Based Repair Planning**

Ein Repair Plan ist eine endliche Sequenz von Contracts, die einen inkonsistenten Ausgangszustand in einen konsistenten Zustand überführt.

Zwischenzustände dürfen vorübergehend inkonsistent sein.

Contracts, die auf disjunkten Modellkomponenten arbeiten, können kommutieren und somit in unterschiedlicher Reihenfolge ausgeführt werden.

**4. Logical Encoding**

Die Planung wird als Reachability Problem in einem endlichen Transitionssystem formuliert.

Observables werden mithilfe parametrischer abstrakter Domänen repräsentiert. Contracts werden als Übergangsrelationen mit Pre- und Postconditions kodiert.

Dadurch können bestehende SAT/SMT- und Model-Checking-Techniken zur automatischen Synthese von Repair Plans verwendet werden.

## Implementation and Evaluation

Der Ansatz wurde prototypisch mit **nuXmv 2.1.0** implementiert.

Die Evaluation verwendet ein vereinfachtes Elektrofahrzeug mit CAD-, ECAD- und Suspension-Modellen. Es werden unter anderem Batterieparameter, Karosseriematerial und Gewichtsgrenzen berücksichtigt.

Drei Algorithmen wurden verglichen:

|Algorithm|Runtime|Peak Memory|
|---|---|---|
|IC3|16.6 s|369 MB|
|BMC|18.6 s|149 MB|
|Incremental COI|12.7 s|197 MB|

Alle drei Algorithmen erzeugten Repair Plans mit sieben Contract-Anwendungen.

Die Evaluation demonstriert die technische Machbarkeit, stellt jedoch keinen umfassenden Skalierbarkeitsbenchmark dar.

## Limitations

- Contracts müssen so definiert werden, dass sie sound gegenüber konkreten Modelltransformationen sind.
    
- Die Qualität und Abstraktion der Observables beeinflussen die Komplexität der Planung.
    
- Die Evaluation beschränkt sich auf ein vereinfachtes Fallbeispiel.
    
- Die automatische Ableitung von Contracts und die Skalierbarkeit bleiben zukünftige Herausforderungen.
    
- Keine Grammarware-basierte Spezifikation und keine inkrementelle Attributauswertung.
    
