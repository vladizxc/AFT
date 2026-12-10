---
Authoren: Johannes Mey, Thomas Kühn, René Schöne, Uwe Aßmann
Thema: Entkopplung statischer Analysen von DSLs mithilfe RAGs
Jahr: "2020"
Source: "[[2002.06187v1.pdf]]"
tags:
  - grammar
  - RAGs
  - relRAGs
  - JastAdd
  - relAST
---
## 1. Problem and Motivation

Domain-Specific Languages ermöglichen es, Probleme innerhalb einer bestimmten Domäne mit geeigneten Sprachkonzepten zu beschreiben. Neben der Modellierung spielt auch die statische Analyse eine wichtige Rolle, da Fehler und Inkonsistenzen bereits während der Entwicklung erkannt werden können.

Ein Problem besteht jedoch darin, dass statische Analysen häufig eng an die jeweilige Sprache gekoppelt sind.

Obwohl die zugrunde liegenden Algorithmen häufig domänenunabhängig sind, müssen sie für jede Sprache separat implementiert werden.

Die Autoren identifizieren drei wesentliche Probleme:

**1. Language Dependency**

Bei klassischen Implementierungen greifen Analysealgorithmen direkt auf die sprachspezifischen AST-Knoten und deren Beziehungen zu. Dadurch sind sie eng an die jeweilige Grammatik gebunden.

**2. Implementation Overhead**

Eine Wiederverwendung erfordert häufig, den bestehenden Algorithmus an die Konzepte und Strukturen einer anderen Sprache anzupassen.

**3. Intermediate Representation**

Eine alternative Lösung besteht darin, eine gemeinsame Intermediate Representation (IR) einzuführen. Die Analysen arbeiten dann ausschließlich auf dieser Repräsentation.

Allerdings muss für jede Sprache eine Transformation in die IR implementiert werden. Diese kann erheblichen Aufwand verursachen, insbesondere wenn die IR viele unterschiedliche Sprachkonzepte unterstützen muss.

Ziel: 
statische Analysen von den zugrunde liegenden DSLs entkoppeln, sodass dieselben Analysealgorithmen in unterschiedlichen Sprachen wiederverwendet werden können, ohne für jede Sprache eine vollständige Transformation in eine gemeinsame IR entwickeln zu müssen.

## 2. Approach: Reusable Static Analysis with Relational RAGs

Die zentrale Idee besteht darin, die sprachspezifischen Konzepte einer DSL auf eine kleinere, problemspezifische Datenstruktur abzubilden.

Der Analysealgorithmus arbeitet ausschließlich auf dieser Datenstruktur und kennt die ursprüngliche Sprache nicht.

Für jede weitere Sprache muss lediglich eine entsprechende Abbildung implementiert werden.

Dabei kommen zwei wichtige Mechanismen von RAGs zum Einsatz:

- **Higher-Order Attributes (NTAs):** Erzeugen eine zusätzliche Datenstruktur auf Grundlage des ursprünglichen AST.
    
- **Relational RAGs:** Ermöglichen die explizite Verknüpfung der erzeugten Knoten mit den ursprünglichen sprachspezifischen Elementen.
    

Die resultierende Architektur trennt somit drei Verantwortlichkeiten:

1. Sprachspezifische Repräsentation und Traversierung.
    
2. Mapping auf eine problemspezifische Datenstruktur.
    
3. Sprachunabhängiger Analysealgorithmus.
    

Dadurch kann derselbe Analysealgorithmus mit unterschiedlichen Sprachen verwendet werden.

## 3. Key Concepts

### 3.1. Limitations of Existing Approaches

Die Autoren vergleichen vier Ansätze zur Implementierung und Wiederverwendung statischer Analysen.

**External Visitor**

Die Analyse wird außerhalb der Sprachimplementierung als Visitor implementiert.

Vorteil:
- Neue Analysen können hinzugefügt werden, ohne die Grammatik zu verändern.

Nachteil:
- Die Implementierung greift weiterhin direkt auf sprachspezifische Konzepte zu.
- Eine Wiederverwendung zwischen unterschiedlichen DSLs ist schwierig.

**Reference Attribute Grammars**

Die Analyse wird mithilfe von Attributen und Referenzen direkt in der Grammatik spezifiziert.

Vorteile:
- Deklarative Beschreibung semantischer Eigenschaften.
- Inkrementelle Auswertung.
- Modularisierung der Analyse.

Nachteil:
- Der Analysealgorithmus ist weiterhin mit den sprachspezifischen Knotentypen und deren Navigation verbunden.

**Intermediate Representation**

Eine gemeinsame IR entkoppelt die Analyse vollständig von den ursprünglichen Sprachen.

Vorteil:
- Analysealgorithmen können unabhängig von der jeweiligen DSL implementiert werden.

Nachteil:
- Für jede Sprache muss eine Transformation in die IR entwickelt und gepflegt werden.
- Die IR muss ausreichend viele Sprachkonzepte unterschiedlicher DSLs abdecken.

**Higher-Order Attributes with Relational RAGs**

Der Ansatz dieser Arbeit kombiniert die Vorteile einer separaten Repräsentation mit der Attributauswertung von RAGs.

Eine problemspezifische Datenstruktur wird mithilfe eines Higher-Order Attributes erzeugt. Relational RAGs stellen anschließend die Verbindungen zwischen den beiden Repräsentationen her.

Dadurch muss nicht die gesamte Sprache auf eine allgemeine IR abgebildet werden. Es werden nur die Konzepte transformiert, die für die jeweilige Analyse benötigt werden.

### 3.2. Relational RAGs and Higher-Order Attributes

**Higher-Order Attributes (NTAs)**

Ein Higher-Order Attribute kann neue AST-Knoten beziehungsweise Teilbäume erzeugen, die anschließend wie reguläre Teile eines AST behandelt und mit Attributen ausgewertet werden können.

Der ursprüngliche AST bleibt dabei unverändert.

Das erzeugte Modell enthält nur die Informationen, die für die jeweilige Analyse erforderlich sind.

**Relational RAGs**

Relational RAGs ermöglichen zusätzliche Beziehungen zwischen den Knoten beider Bäume.

Dadurch können die Elemente der problemspezifischen Datenstruktur auf ihre ursprünglichen sprachspezifischen Elemente verweisen.

Die Beziehungen werden deklarativ in der Grammatik definiert.

Ein wichtiger technischer Aspekt ist, dass die Beziehungen von der erzeugten Datenstruktur zurück zum ursprünglichen AST unidirektional sein müssen.

Der Grund: Eine bidirektionale Beziehung würde auch den ursprünglichen AST verändern. Dies ist während der Auswertung eines Attributes nicht zulässig.

Die Verknüpfung zwischen beiden Strukturen ermöglicht somit die Navigation von der Analyse-Repräsentation zurück zu den ursprünglichen Sprachkonzepten.

### 3.3. Externalizing Static Analysis

Die Autoren beschreiben einen Prozess aus vier Schritten, um eine bestehende Analyse wiederverwendbar zu machen.

**Step 1: Define a Problem-Specific Grammar**

Zunächst wird eine Grammatik für die Datenstruktur definiert, auf der die Analyse arbeiten soll.

Diese Struktur enthält ausschließlich die Informationen, die für den Algorithmus benötigt werden.

Sie ist unabhängig davon, ob die ursprüngliche Sprache beispielsweise eine State Machine, Java oder eine andere DSL ist.

**Step 2: Specify a Static Analysis Attribute**

Anschließend wird der eigentliche Analysealgorithmus auf der neuen Datenstruktur implementiert.

Der Algorithmus darf ausschließlich auf die problemspezifischen Knotentypen zugreifen.

Dadurch enthält er keine Abhängigkeiten zur ursprünglichen DSL.

**Step 3: Define the Mapping Relations**

Im nächsten Schritt werden Beziehungen zwischen der problemspezifischen Datenstruktur und der ursprünglichen Grammatik definiert.

**Step 4: Construct the Mapping Attribute**

Abschließend wird ein Higher-Order Attribute implementiert, das die problemspezifische Datenstruktur erzeugt.

Dabei werden:

- Die benötigten Knoten erstellt.
- Die ursprünglichen Sprachkonzepte auf die neuen Knoten abgebildet.
- Die definierten Relationen gesetzt.
- Die ursprünglichen Abhängigkeiten in die neue Struktur übertragen.

Das Ergebnis ist eine eigenständige Datenstruktur, auf der die wiederverwendbare Analyse ausgeführt werden kann.

### 3.4. Reuse across Different Languages

Ein wesentliches Ziel der Arbeit ist die Wiederverwendung derselben Analyse in unterschiedlichen Sprachen.

Die Autoren demonstrieren dies anhand zweier Analysealgorithmen.

**Cycle Detection**

Der erste Anwendungsfall ist die Erkennung zyklischer Abhängigkeiten.

Als Grundlage dient Kosarajus Algorithmus zur Berechnung von Strongly Connected Components (SCCs).

Eine SCC ist eine Menge von Knoten, in der jeder Knoten von jedem anderen Knoten erreichbar ist.

Die Analyse wird auf folgende Sprachen und Anwendungsfälle übertragen:

|Language|Analysis|
|---|---|
|State Machine DSL|Zyklen zwischen Zuständen|
|Java|Zyklische Abhängigkeiten zwischen Typen|
|Java|Zyklische Abhängigkeiten zwischen Packages|

Für die State Machine DSL werden Zustände auf Components des Dependency Graphs abgebildet.

Übergänge zwischen Zuständen werden zu gerichteten Abhängigkeiten zwischen Components.

Für Java werden dagegen Typ- beziehungsweise Package-Abhängigkeiten auf dieselbe abstrakte Graphstruktur abgebildet.

Der eigentliche SCC-Algorithmus bleibt in allen Fällen unverändert.

**Variable Shadowing**

Der zweite Anwendungsfall ist die Erkennung von Variable Shadowing.

Shadowing tritt auf, wenn eine Deklaration eine andere Deklaration gleichen Namens innerhalb eines verschachtelten Scopes verdeckt.

Für diese Analyse verwenden die Autoren einen problemspezifischen Scope Tree.

Die Datenstruktur besteht aus:

- Scope-Knoten.
- Deklarationen innerhalb eines Scopes.
- Hierarchischen Beziehungen zwischen Scopes.
- Zusätzlichen Beziehungen zwischen Deklarationen und ihren ursprünglichen Sprachkonzepten.

Die Analyse wird auf zwei unterschiedliche Sprachen übertragen:

|Language|Analysis|
|---|---|
|Java|Erkennung von Variable Shadowing|
|Modelica|Erkennung von Variable Shadowing|

Besonders interessant ist Modelica, da die Sprache verschachtelte Klassen und Mehrfachvererbung unterstützt.

Dadurch müssen bei der Analyse zusätzlich Sichtbarkeitsregeln und Vererbungsbeziehungen berücksichtigt werden.

Trotz der unterschiedlichen Sprachkonzepte kann derselbe problemspezifische Analysealgorithmus wiederverwendet werden.

### 3.5. Separation of Concerns

Ein wesentlicher Vorteil des Ansatzes ist die klare Trennung zwischen Datenaufbereitung und Analyse.

Bei einer klassischen Implementierung sind Traversierung und Analyse häufig miteinander verbunden.

Dadurch ist es schwieriger, die Korrektheit der Datenaufbereitung unabhängig vom Analysealgorithmus zu überprüfen.

Der vorgeschlagene Ansatz trennt diese Aufgaben:

|Component|Responsibility|
|---|---|
|Domain-specific Grammar|Repräsentation der ursprünglichen Sprache|
|Mapping|Erzeugung der problemspezifischen Datenstruktur|
|Analysis Grammar|Definition der sprachunabhängigen Datenstruktur|
|Analysis Attribute|Ausführung des Analysealgorithmus|

Diese Trennung bietet mehrere Vorteile:

- Analysealgorithmen können unabhängig von einer konkreten Sprache entwickelt und getestet werden.
- Die Mapping-Implementierung kann separat überprüft werden.
- Unterschiedliche Analysen können dieselbe problemspezifische Datenstruktur verwenden.
- Ein Analysealgorithmus kann ausgetauscht werden, ohne die ursprüngliche DSL zu verändern.

## 4. Implementation with JastAdd

Die Autoren implementieren ihren Ansatz mithilfe von JastAdd und dessen relationaler Erweiterung.

Dabei werden die bestehenden Grammatiken der jeweiligen Sprachen mit der problemspezifischen Grammatik und den Mapping-Attributen kombiniert.

Als Ausgangsgrammatiken verwenden sie:

- Eine selbst definierte State Machine DSL.
- ExtendJ für Java.
- JModelica für Modelica.

Die Kombination erfolgt durch das Zusammenführen der Grammatikregeln, Relationen und Attributdefinitionen.

Ein wichtiger Bestandteil sind die relationalen NTAs.

Sie erzeugen die zusätzliche Datenstruktur während der Attributauswertung und stellen gleichzeitig die notwendigen Beziehungen zum ursprünglichen AST her.

Die Autoren verwenden dabei das `lazy`-Schlüsselwort, um die erzeugten Strukturen zu memoizieren.

Dadurch wird sichergestellt, dass die Datenstruktur nicht bei jedem Zugriff erneut erzeugt wird.

**Wichtige Einschränkung:**

Eine durch ein Attribut erzeugte Datenstruktur muss unveränderlich bleiben.

Wenn sich der ursprüngliche AST verändert, werden abhängige Attribute invalidiert und die erzeugte Struktur kann neu berechnet werden.

Die Autoren betonen außerdem, dass die Mapping-Implementierung weiterhin manuell erstellt werden muss. Sie verursacht also zusätzlichen Aufwand, ist aber deutlich kleiner und einfacher als eine vollständige Transformation in eine allgemeine IR.

## 5. Performance Evaluation

Die Autoren untersuchen, ob die zusätzliche Datenstruktur und die Beziehungen zwischen den beiden Repräsentationen einen erheblichen Performance-Overhead verursachen.

Für die Evaluation verwenden sie die Cycle-Detection-Analyse auf Java-Programmen.

Als Datengrundlage dient der **Qualitas Corpus**, eine Sammlung von 112 bekannten Open-Source-Java-Projekten.

Darunter befinden sich beispielsweise Eclipse, JBoss und Hibernate.

Die Autoren vergleichen jeweils:

- Eine direkte Implementierung der Analyse auf dem Java-AST.
- Eine wiederverwendbare Implementierung auf der problemspezifischen Datenstruktur.

Jede Analyse wird 101-mal ausgeführt.

### 5.1. Results

Die Ergebnisse zeigen, dass die wiederverwendbare Analyse eine vergleichbare Performance zur direkten Implementierung erreicht.

Besonders bemerkenswert ist, dass die wiederverwendbare Variante bei einigen Projekten sogar schneller ist.

Der zusätzliche Aufwand durch die Erzeugung der problemspezifischen Datenstruktur wird teilweise durch effizientere Datenstrukturen und Navigationsmöglichkeiten ausgeglichen.

Beispielsweise können bidirektionale Beziehungen im Dependency Graph direkt verwendet werden, während bei der ursprünglichen Java-Repräsentation zusätzliche Berechnungen zur Ermittlung inverser Beziehungen notwendig sein können.

Die Autoren zeigen außerdem, dass selbst sehr große Projekte mit mehr als 30.000 Java-Dateien innerhalb vertretbarer Zeit analysiert werden können.

→ Die Wiederverwendung statischer Analysen ist auch für große reale Softwareprojekte praktikabel und verursacht nur einen geringen Performance-Overhead.

## 6. Limitations and Future Work

Die Autoren identifizieren mehrere Einschränkungen.

**1. Mapping Effort**

Die problemspezifische Datenstruktur muss für jede Sprache separat erzeugt werden.

Obwohl der Aufwand geringer ist als bei einer vollständigen IR-Transformation, muss die Traversierung des ursprünglichen AST weiterhin implementiert werden.

**2. Limited Applicability**

Nicht jede statische Analyse lässt sich gleichermaßen gut mit RAGs umsetzen.

Insbesondere Analysen, die viele veränderbare Zustände benötigen, sind schwieriger abzubilden.

**3. Fine-Grained Mappings**

Bei Analysen wie Control-Flow Analysis kann eine sehr detaillierte Abbildung zwischen den Sprachkonzepten und der problemspezifischen Datenstruktur erforderlich sein.

Dadurch kann der Mapping-Aufwand erheblich steigen.

**4. Evaluation Scope**

Die Autoren demonstrieren die Wiederverwendung anhand von zwei Analysealgorithmen und drei unterschiedlichen Sprachen.

Es bleibt offen, wie gut sich der Ansatz auf eine größere Vielfalt von Analysen und Sprachkonzepten übertragen lässt.

**Future Work**

Die Autoren sehen mehrere Erweiterungsmöglichkeiten:

- Kombination mehrerer problemspezifischer Datenstrukturen.
    
- Generierung von Eingabeformaten für spezialisierte externe Analysewerkzeuge.
    
- Nutzung inkrementeller Attributauswertung, um Änderungen an der ursprünglichen Datenstruktur effizient auf die Analyse-Repräsentation zu übertragen.
    

Insbesondere die letzte Möglichkeit ist interessant: Die Autoren möchten untersuchen, ob die problemspezifische Datenstruktur inkrementell angepasst werden kann, anstatt sie nach jeder Änderung vollständig neu zu erzeugen.
