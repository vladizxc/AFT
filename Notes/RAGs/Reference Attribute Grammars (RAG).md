---
Authoren: Görel Hedin
Thema: Reference Attribute Grammar
Jahr: "2000"
Source: "[[2000-Hedin-RAGsInformatica-PreliminaryVersion.pdf]]"
tags:
  - RAGs
---
## 1. Problem

Klassische Attribute Grammars (AGs) eignen sich gut zur Beschreibung kontextsensitiver Eigenschaften von Programmiersprachen. Allerdings stoßen sie bei der Modellierung von nicht-lokalen Abhängigkeiten (non-local dependencies) an Grenzen.

Ein typisches Beispiel ist die Namensanalyse (Name Analysis): Die Verwendung einer Variable muss mit ihrer Deklaration verbunden werden. Beide Elemente können sich an beliebigen Stellen im Syntaxbaum befinden.

In klassischen AGs müssen Informationen über Deklarationen über Attribute durch alle dazwischenliegenden Knoten weitergegeben werden. Dafür werden häufig aggregierte Attribute wie Environments verwendet.

Dies führt zu mehreren Problemen:

- **Informationsduplikation:** Informationen über Deklarationen müssen in verschiedenen Environments wiederholt gespeichert werden.
    
- **Komplexität:** Bei objektorientierten Sprachen mit Vererbung, verschachtelten Klassen und qualifiziertem Zugriff werden die Environments zunehmend komplex.
    
- **Schwierige Erweiterbarkeit:** Neue semantische Informationen erfordern häufig Änderungen an mehreren Attributdefinitionen und semantischen Regeln.
    
- **Ineffiziente inkrementelle Auswertung:** Änderungen an einer Deklaration können zahlreiche Environments im gesamten Syntaxbaum beeinflussen, obwohl sich die tatsächlich benötigten Informationen kaum verändern.

## 2. Approach

Hedin führt **Reference Attributed Grammars (RAGs)** ein. Dabei handelt es sich um eine objektorientierte Erweiterung klassischer Attribute Grammars.

Die zentrale Idee besteht darin, dass Attribute nicht nur gewöhnliche Werte, sondern auch direkte Referenzen auf beliebige Knoten des Syntaxbaums enthalten können.

Dadurch können semantische Beziehungen zwischen weit entfernten Knoten direkt ausgedrückt werden, ohne Informationen über sämtliche Zwischenknoten weiterleiten zu müssen.

Die Attribute eines referenzierten Knotens können anschließend direkt über diese Referenz angesprochen werden.

RAGs ermöglichen somit eine deklarative Beschreibung komplexer semantischer Abhängigkeiten innerhalb einer Grammatik.

## 3. Key Concepts

### 3.1 Reference Attributes

Klassische Attribute Grammars basieren auf einer sogenannten **Value Semantics**: Attribute enthalten Werte, beispielsweise Zahlen, Zeichenketten oder komplexe Datenstrukturen.

RAGs erweitern dieses Konzept um eine **Reference Semantics**.

Ein Reference Attribute kann eine Referenz auf einen beliebigen Knoten des Syntaxbaums enthalten.

Beispielsweise kann eine Variablenverwendung direkt auf ihre Deklaration verweisen:

```
Class
 ├── FieldDeclaration
 │     ├── name = "age"
 │     └── type = int
 │
 └── Method
       └── VariableUse
             └── declaration ─────► FieldDeclaration
```

Über diese Referenz kann anschließend auf die Attribute der Deklaration zugegriffen werden:

```
VariableUse.declaration.type
```

Das Ergebnis ist `int`.

Dieser Vorgang wird als **Dereferencing** bezeichnet.

Wichtig ist, dass Reference Values auch innerhalb komplexer Datenstrukturen wie Mengen oder Dictionaries verwendet werden können.

Dadurch bleibt die ursprüngliche Information an einer Stelle gespeichert und kann bei Bedarf direkt abgerufen werden.

### 3.2 Non-local Dependencies

Reference Attributes ermöglichen die Beschreibung von Abhängigkeiten zwischen Knoten, die nicht unmittelbar miteinander verbunden sind.

In klassischen AGs entstehen Abhängigkeiten normalerweise zwischen Attributen von Symbolen derselben Grammatikproduktion.

In RAGs können zusätzliche Abhängigkeiten entstehen, wenn eine semantische Funktion über ein Reference Attribute auf ein Attribut eines entfernten Knotens zugreift.

Eine solche Abhängigkeit wird erst bekannt, nachdem das entsprechende Reference Attribute ausgewertet wurde.

Dadurch kann der Syntaxbaum um zusätzliche Verbindungen erweitert werden und als **Syntax Graph** betrachtet werden.

### 3.3 Syntax Graph vs. Dependency Graph

Ein wichtiger Punkt der Arbeit ist die Unterscheidung zwischen zwei verschiedenen Graphen.

**Syntax Graph:**

- Besteht aus den normalen Baumverbindungen und zusätzlichen Referenzen.
    
- Stellt die Beziehungen zwischen den Syntaxknoten dar.
    
- Kann Zyklen enthalten.
    

**Dependency Graph:**

- Beschreibt die Abhängigkeiten zwischen Attributen.
    
- Bestimmt die Reihenfolge der Attributauswertung.
    
- Muss bei einer nicht-zirkulären RAG azyklisch sein.
    

Hedin demonstriert anhand des Beispiels TINY, dass ein zyklischer Syntax Graph nicht automatisch zu einem zyklischen Dependency Graph führt.

Der Grund dafür ist, dass eine Referenz zunächst nur die Identität des referenzierten Knotens enthält. Dafür müssen die Attribute dieses Knotens noch nicht ausgewertet worden sein.

Somit können gegenseitige Referenzen zwischen zwei Knoten existieren, ohne dass eine zyklische Attributabhängigkeit entsteht.

### 3.4 Attribute Evaluation

Da nicht-lokale Abhängigkeiten erst während der Auswertung bekannt werden, kann der vollständige Dependency Graph nicht im Voraus erstellt werden.

Hedin verwendet deshalb einen **Demand-Driven Evaluation Algorithm**.

Dabei werden Attribute erst dann ausgewertet, wenn ihr Wert tatsächlich benötigt wird.

Der Algorithmus funktioniert folgendermaßen:

1. Ein Attribut wird angefordert.
    
2. Die entsprechende semantische Funktion wird ausgeführt.
    
3. Dabei werden gegebenenfalls weitere Attribute angefordert.
    
4. Bereits berechnete Attributwerte werden zwischengespeichert (Caching).
    
5. Bei einem erneuten Zugriff wird der gespeicherte Wert zurückgegeben.
    

Dadurch können auch nicht-lokale Abhängigkeiten während der Auswertung berücksichtigt werden.

Der Algorithmus ermöglicht eine optimale Auswertung für nicht-zirkuläre RAGs.

Außerdem können zyklische Abhängigkeiten während der Auswertung erkannt werden, indem markiert wird, welche Attribute sich gerade in der Berechnung befinden.

### 3.5 Object-Oriented Extensions

Hedin erweitert RAGs zusätzlich um objektorientierte Konzepte.

Dazu gehören insbesondere:

- **Class Hierarchy for Nonterminals:** Nichtterminale können in einer Klassenhierarchie organisiert werden. Dadurch lassen sich gemeinsame Eigenschaften und semantische Regeln wiederverwenden.
    
- **Virtual Function Attributes:** Attribute können virtuell definiert und in Unterklassen spezialisiert werden. Dadurch können unterschiedliche Knotentypen dieselbe Attributschnittstelle mit jeweils eigener Implementierung verwenden.
    

Diese Erweiterungen unterstützen die Modularität und Wiederverwendbarkeit semantischer Spezifikationen.

## 4. Results

### 4.1 PicoJava Example

Als praktischen Nachweis entwickelt Hedin eine vollständige statisch-semantische Spezifikation für **PicoJava**, eine vereinfachte Java-ähnliche Programmiersprache.

Das Beispiel umfasst wichtige objektorientierte Sprachkonstrukte:

- Verschachtelte Blöcke und Klassen.
    
- Vererbung und Klassenhierarchien.
    
- Qualifizierten Zugriff auf Deklarationen.
    
- Namensanalyse (Name Analysis).
    
- Typanalyse (Type Analysis).
    
- Zuweisungskompatibilität unter Berücksichtigung von Subtyping.
    

Das Beispiel demonstriert, dass sich auch komplexe semantische Analysen mit nicht-lokalen Abhängigkeiten innerhalb einer nicht-zirkulären RAG beschreiben lassen.

Besonders wichtig ist, dass die semantischen Regeln modular auf die jeweiligen Knotentypen verteilt werden können.

### 4.2 APPLAB

Hedin beschreibt außerdem die Implementierung des Formalismus in **APPLAB (Application Language Laboratory)**.

Dabei handelt es sich um eine interaktive Entwicklungsumgebung für Programmiersprachen.

APPLAB unterstützt:

- Die Definition von RAG-Spezifikationen.
    
- Die automatische Auswertung von Attributen.
    
- Die Erkennung zyklischer Attributabhängigkeiten zur Laufzeit.
    
- Das interaktive Experimentieren mit semantischen Regeln.
    

Damit zeigt die Arbeit, dass RAGs nicht nur ein theoretischer Formalismus sind, sondern praktisch implementiert werden können.

## 5. Limitations

Obwohl RAGs die Beschreibung nicht-lokaler Abhängigkeiten deutlich vereinfachen, bleiben einige Probleme offen.

**Incremental Evaluation:**

Eine effiziente inkrementelle Auswertung von RAGs wird in dieser Arbeit noch nicht implementiert.

Hedin betont jedoch, dass RAGs eine bessere Grundlage für inkrementelle Auswertung bieten als klassische AGs.

Da keine großen aggregierten Environments benötigt werden, können Änderungen potenziell weniger Attribute beeinflussen.

Die Entwicklung eines effizienten inkrementellen Evaluierungsalgorithmus wird ausdrücklich als zukünftige Forschungsaufgabe genannt.

**Static Circularity Analysis:**

Die Erkennung zyklischer Attributabhängigkeiten erfolgt dynamisch während der Auswertung.

Ein Verfahren zur statischen Überprüfung, ob eine RAG nicht-zirkulär ist, bleibt ein offenes Problem.

**Termination:**

Auch die automatische Erkennung nicht terminierender semantischer Funktionen wird nicht gelöst.

Die Autoren weisen darauf hin, dass bei rekursiven Zugriffen auf Klassenhierarchien besondere Maßnahmen erforderlich sein können, um Endlosschleifen zu vermeiden.
