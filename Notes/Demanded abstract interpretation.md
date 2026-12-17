---
Authoren: Benno Stein, Bor-Yuh Evan Chang, Manu Sridharan
Jahr: "2021"
Source: "[[Demanded abstract interpretation.pdf]]"
---
→ Die Arbeit ist kein Grammarware-Ansatz, sondern behandelt inkrementelle abstrakte Interpretation
## Problem

Klassische statische Analysen müssen nach Programmänderungen häufig große Teile der Analyse erneut ausführen. Bestehende inkrementelle oder bedarfsgesteuerte Ansätze unterstützen oft nur eingeschränkte Klassen von abstrakten Domänen.

Ziel ist die Kombination von inkrementeller und demand-driven Analyse für beliebige abstrakte Interpretationen, einschließlich unendlicher abstrakter Domänen und komplexer Widening-Operatoren.

## Approach

Die Autoren führen **Demanded Abstract Interpretation Graphs (DAIGs)** ein. Ein DAIG repräsentiert die Programmstruktur, Zwischenergebnisse der Analyse und deren Abhängigkeiten als dynamisch veränderbaren gerichteten azyklischen Hypergraphen.

Zwei zentrale Mechanismen werden kombiniert:

- **Demand-driven Evaluation:** Nur die für eine konkrete Anfrage benötigten Analyseergebnisse werden berechnet.
    
- **Incremental Evaluation:** Nach einer Programmänderung werden abhängige Ergebnisse als _dirty_ markiert und erst bei erneutem Bedarf neu berechnet.
    

## Main Idea

Die Abhängigkeiten zwischen Analyseberechnungen werden explizit im DAIG gespeichert. Dadurch können bereits berechnete Ergebnisse wiederverwendet werden.

Eine besondere Herausforderung sind Schleifen und zyklische Datenflussabhängigkeiten. Die Autoren lösen dieses Problem durch _demanded fixed points_: Die Fixpunktberechnung wird bei Bedarf schrittweise entrollt (_unrolling_), während der DAIG selbst azyklisch bleibt.

Die Autoren beweisen unter den definierten Voraussetzungen unter anderem Soundness, Termination und From-Scratch Consistency. Die Ergebnisse entsprechen damit denen einer klassischen vollständigen abstrakten Interpretation.

## Implementation and Evaluation

Das Framework wurde in ungefähr 2.500 Zeilen OCaml implementiert und ist parametrisch bezüglich der abstrakten Domäne.

Zur Demonstration wurden drei Analysearten implementiert:

- Interval Analysis
    
- Octagon Analysis
    
- Shape Analysis
    

Die Skalierbarkeit wurde anhand synthetischer Programme mit 3.000 zufälligen Änderungen und wiederholten Analyseanfragen untersucht.

Der kombinierte Ansatz (Incremental + Demand-driven) erreichte:

- Durchschnittliche Analysezeit: 0,3 Sekunden.
    
- 95. Perzentil: 1,2 Sekunden.
        

Damit war er deutlich schneller als die Batch-, rein inkrementelle und rein demand-driven Variante.
