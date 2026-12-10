---
Authoren: Christoph Seidl, Ina Schaefer, Uwe Aßmann
Thema: Automatische Generierung von Delta Languages aus EMOF-basierten Metamodellen
Source: "[[1_paper.pdf]]"
tags:
  - deltamodeling
  - softwareproductlines
  - softwareecosystems
  - ecore
Jahr: "2014"
---
## 1. Grundidee

Ein Framework zur automatischen Generierung von Delta Languages für unterschiedliche Modellierungssprachen.

Die zentrale Idee besteht darin, die Struktur einer bestehenden Sprache anhand ihres Metamodells zu analysieren und daraus automatisch eine passende Delta Language abzuleiten.

Die generierte Delta Language ermöglicht es, Modelle der ursprünglichen Sprache durch definierte Delta-Operationen zu verändern.

Das Framework generiert dabei:

- Die Syntax der Delta Language.
    
- Große Teile ihrer Semantik.
    
- Die notwendigen Werkzeuge zur Verarbeitung und Anwendung von Delta Modules.
    

Die Implementierung des Frameworks heißt DeltaEcore und basiert auf Ecore aus dem Eclipse Modeling Framework (EMF).

---
## 2. Motivation und Problemstellung

Software Product Lines (SPLs) und Software Ecosystems (SECOs) bestehen aus Familien eng verwandter Softwaresysteme. Diese unterscheiden sich durch bestimmte konfigurierbare Funktionalitäten (Features).

Um unterschiedliche Produktvarianten zu erzeugen, müssen die entsprechenden Modelle und Artefakte verändert werden können.

→ Delta Modeling

Ein wesentliches Problem besteht darin, dass für jede verwendete Source Language eine eigene Delta Language benötigt wird.

Das führt zu mehreren Schwierigkeiten:

1. Hoher Entwicklungsaufwand
    
2. Fehlende Wiederverwendbarkeit
    
3. Mangelnde Interoperabilität 
    
4. Evolution von Sprachen 

---
## 3. Beschreibung des Ansatzes

### 3.1 Grundarchitektur

DeltaEcore verwendet zwei Bestandteile zur Generierung einer Delta Language:

**1. Common Base Delta Language**

Enthält allgemeine Konstrukte, die unabhängig von der jeweiligen Source Language verwendet werden können.

**2. Delta Dialect**

Enthält die spezifischen Delta-Operationen, die aus dem Metamodell der Source Language abgeleitet werden.

Durch die Kombination beider Bestandteile entsteht eine vollständige Delta Language.

### 3.2 Generierung der Delta-Operationen

Die Autoren definieren sechs Arten von Standardoperationen.

- A. Set / Unset: Verändern den Wert einer Single-Valued Reference.

- B. Add / Insert / Remove: Verändern die Werte einer Multi-Valued Reference.

- C. Modify: Verändert den Wert eines Attributes.

### 3.3 Custom Delta Operations

Nicht alle gewünschten Änderungen lassen sich durch die sechs Standardoperationen ausdrücken.

Deshalb unterstützt DeltaEcore benutzerdefinierte Operationen.

Ihre Semantik und Implementierung müssen jedoch manuell durch den Entwickler bereitgestellt werden.

---
## 4. Umsetzung und technische Architektur

Die Autoren implementieren das Framework als DeltaEcore auf Basis von Ecore und EMF.

Das Framework stellt mehrere Komponenten bereit:

|Komponente|Aufgabe|
|---|---|
|Editor Support|Syntax Highlighting und Autovervollständigung|
|Delta Parser|Erzeugt eine Modellrepräsentation aus der textuellen Delta Language|
|Delta Completer|Sammelt die zu verändernden Modelle und benötigten Delta Modules|
|Delta Sorter|Bestimmt mittels topologischer Sortierung eine geeignete Ausführungsreihenfolge|
|Delta Interpreter|Führt Delta Modules und ihre Operationen aus|
|Variant Derivator|Erstellt die resultierenden Modellvarianten|

### 4.1 Identifikation von Modellelementen

DeltaEcore muss wissen, auf welches Element eine Operation angewendet werden soll.

Dafür werden Identifier verwendet.

Die Standardimplementierung verwendet Attribute, die im Ecore-Metamodell als ID gekennzeichnet sind.

---
## 5. Case Study und Evaluation

Die Autoren evaluieren DeltaEcore anhand von vier unterschiedlichen Modellierungssprachen:

1. Software Fault Trees (SFT)
    
2. Component Fault Diagrams (CFD)
    
3. Checklists (CL)
    
4. Goal Structuring Notation (GSN)
    

Die Sprachen unterscheiden sich hinsichtlich ihrer Struktur und Darstellung:

- Baumstrukturen;
    
- reduzierbare Graphen;
    
- allgemeine Graphen;
    
- textuelle und grafische Syntax.
    

Die Autoren untersuchen drei Forschungsfragen:

**RQ1:** Können ausreichend ausdrucksstarke Delta Languages automatisch generiert werden?

**RQ2:** Können auch Operationen unterstützt werden, die nicht zu den generierten Standardoperationen gehören?

**RQ3:** Sind die generierten Operationen sinnvoll, zweckmäßig und nicht redundant?

### Ergebnisse

|Source Language|Generierte Operationen|Redundante Operationen|Custom Operations|
|---|---|---|---|
|SFT|15|2|0|
|CFD|39|12|6|
|CL|10|0|0|
|GSN|26|16|4|

Die Ergebnisse zeigen:

- Die generierten Standardoperationen waren ausreichend, um die erwarteten Variabilitätsänderungen auszudrücken.
    
- Fehlende Operationen konnten durch Custom Operations ergänzt werden.
    
- Nicht gewünschte Operationen konnten entfernt werden.
    
- Bei einigen Sprachen entstanden jedoch zahlreiche redundante Operationen.
    

Ein wesentlicher Grund für Redundanzen waren sogenannte Opposite References. Für gegenseitige Referenzen wurden Operationen auf beiden Seiten generiert.

Die Autoren beantworten RQ1 und RQ2 positiv, RQ3 jedoch negativ.

---
## 6. Vorteile des Ansatzes

1.  Automatisierung
2.  Wiederverwendbarkeit
3.  Interoperabilität
4.  Generierung der Semantik
5.  Unterstützung unterschiedlicher Sprachen
6.  Anpassbarkeit

---
## 7. Nachteile und Limitationen

1. Abhängigkeit von EMOF-basierten Metamodellen
2. Redundante Operationen
3. Manuelle Custom Operations
4. Keine universelle Replace- und Delete-Semantik
5. Nicht jede generierte Operation ist intuitiv

