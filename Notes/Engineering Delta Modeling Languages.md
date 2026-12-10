---
Authoren: Arne Haber, Katrin Hölldobler, Carsten Kolassa, Markus Look, Klaus Müller, Bernhard Rumpe und Ina Schaefer
Thema: Grammatikbasierte, systematische Generierung von Delta Modeling Languages
Jahr: "2013"
Source: "[[2_paper.pdf]]"
tags:
  - deltamodeling
  - grammar
  - softwareproductlines
---
## 1. Grundidee

Die Publikation stellt einen systematischen Prozess vor, mit dem eine Delta Modeling Language (ΔL) automatisch aus der Grammatik einer bestehenden Modellierungs- oder Programmiersprache abgeleitet werden kann.

Die zentrale Idee:
eine vorhandene Sprachgrammatik als Grundlage für die Generierung einer entsprechenden Delta Language zu verwenden. Die generierte Sprache übernimmt dabei die Struktur und die Elemente der ursprünglichen Sprache und erweitert sie um Konstrukte zur Beschreibung von Änderungen.

Der Ansatz basiert auf drei Bestandteilen:

- Common Delta Language (commonΔ): Definiert sprachunabhängige Grundkonzepte und allgemeine Delta-Operationen.
    
- Generated Delta Language (ΔL): Wird automatisch aus der Grammatik der Ausgangssprache abgeleitet.
    
- Extended Delta Language (Extended-ΔL): Ermöglicht eine manuelle Anpassung und Erweiterung der generierten Sprache an domänenspezifische Anforderungen.
    

Das Ergebnis ist eine Delta Language, mit der Änderungen an Modellen der ursprünglichen Sprache beschrieben werden können.

---
## 2. Motivation und Problemstellung

Delta Modeling ist ein transformationaler Ansatz zur Modellierung von Variabilität. Eine Software Product Line (SPL) wird durch ein gemeinsames Core Model und mehrere Delta Module beschrieben, welche die Unterschiede zwischen den Produktvarianten festlegen.

Ein konkretes Produkt entsteht durch die Anwendung der entsprechenden Delta Operationen auf das Core Model.

Obwohl das Konzept von Delta Modeling sprachunabhängig ist, muss für jede konkrete Modellierungs- oder Programmiersprache eine passende Delta Language entwickelt werden.

Probleme:

- Die Entwicklung einer Delta Language erfolgt bisher manuell.
    
- Für verschiedene Ausgangssprachen müssen viele ähnliche Entwurfsentscheidungen wiederholt werden.
    
- Die Entwicklung ist zeitaufwendig.
    
- Es entstehen unterschiedliche und teilweise heterogene Konzepte in den jeweiligen Delta Languages.
    
- Neben der Delta Language muss auch ein Mechanismus zur Erzeugung der Produktvarianten entwickelt werden.
    

**Ziel:** 
manuellen Entwicklungsaufwand reduzieren, indem ein allgemeiner Prozess zur automatischen Ableitung von Delta Languages aus vorhandenen Sprachgrammatiken definiert wird.

---
## 3. Beschreibung des Ansatzes

### 3.1 Grundlegende Architektur

Die Generierung basiert auf einer Hierarchie von Sprachgrammatiken:

1. **L:** Die ursprüngliche Sprache, beispielsweise eine Statechart-Grammatik.
    
2. **commonΔ:** Eine vordefinierte Grammatik mit allgemeinen Delta-Konzepten.
    
3. **ΔL:** Die automatisch generierte Delta Language, welche L und commonΔ erweitert.
    
4. **Extended-ΔL:** Eine optionale, manuell entwickelte Erweiterung von ΔL.
    
### 3.2 Generierung der Delta Language

Die Autoren definieren fünf grundlegende Ableitungsregeln.

**Regel 1 – Addressing Elements**
Für jedes Nonterminal der Ausgangsgrammatik muss eine Möglichkeit zur Identifikation entsprechender Modellelemente vorhanden sein.

- **Benannte Elemente** werden standardmäßig über ihren qualifizierten Namen adressiert.
    
- **Unbenannte Elemente** werden über ihre konkrete Syntax innerhalb von eckigen Klammern identifiziert.
    

**Regel 2 – Scope Identifier**
Für jedes Nonterminal wird ein entsprechender ScopeIdentifier generiert.

Dadurch kann eine Modify-Operation festlegen, welcher Typ von Modellelement verändert werden soll.

**Regel 3 – Delta Operations**
Für jedes Nonterminal wird eine entsprechende DeltaOperation generiert.

Diese verwendet einen DeltaOperand, um die Art der Änderung festzulegen.

Dadurch können die aus der Grammatik bekannten Elemente innerhalb eines Modify-Scopes verändert werden.

**Regel 4 – Multiple Nonterminals**
Wenn dasselbe Nonterminal mehrfach innerhalb einer Grammatikproduktion vorkommt, müssen die einzelnen Vorkommen unterscheidbar sein.

Dazu werden die entsprechenden Bezeichner aus der ursprünglichen Grammatik übernommen.

**Regel 5 – Delimiter Addition**
Wenn ein Modellelement normalerweise keinen eigenen Abschlussbezeichner besitzt, kann bei der Generierung ein Delimiter ergänzt werden.

Dadurch erhalten Delta-Operationen eine einheitlichere Syntax.

### 3.3 Generierung von Context Conditions

Zusätzlich zur Grammatik werden Context Conditions automatisch abgeleitet.

1. **Existence:** Existiert das durch einen ModelElementIdentifier adressierte Element? 
    
2. **Type Compatibility:** Entspricht das adressierte Element dem angegebenen ScopeIdentifier? 
    
3. **Path Validity:** Ist der hierarchische ModelElementIdentifierPath gültig? 
    
4. **Operation Applicability:** Ist eine DeltaOperation innerhalb des aktuellen Scopes erlaubt?
    
5. **Operand Applicability:** Ist der verwendete Operand für das jeweilige Element geeignet? 
    
6. **Duplicate Prevention:** Existiert ein Element bereits, das hinzugefügt werden soll? 
    
7. **Removal Validity:** Existiert ein Element, das entfernt werden soll? 
    

Ein Teil dieser Bedingungen kann direkt aus der ursprünglichen Grammatik abgeleitet werden.

### 3.4 Generierungsworkflow

Der Prozess besteht aus folgenden Schritten:

1. Der Benutzer stellt die Grammatik der Ausgangssprache bereit.
    
2. Der Generator liest und analysiert die Grammatik.
    
3. Die Grammatik von commonΔ wird als Grundlage eingebunden.
    
4. Die fünf Ableitungsregeln werden auf die Nonterminals der Ausgangsgrammatik angewendet.
    
5. Die Grammatik der Delta Language ΔL wird generiert.
    
6. Die entsprechenden Context Conditions werden generiert.
    
7. Optional wird ΔL durch Extended-ΔL manuell angepasst.
    
8. MontiCore generiert den Parser und die benötigten Laufzeitkomponenten.
    

Anschließend können Delta Models syntaktisch analysiert und anhand der generierten Context Conditions überprüft werden.

---
## 4. Anwendung und Case Study

### 4.1 UML/P Statecharts

Die Autoren demonstrieren ihren Ansatz anhand einer textuellen Sprache zur Modellierung von UML/P Statecharts.

Als Ausgangspunkt dient ein Statechart eines Telefonsystems.

Das Core Model enthält:

- Die Zustände `Idle` und `Active`.
    
- Die Unterzustände `Busy` und `Call`.
    
- Mehrere Transitionen zwischen den Zuständen.
    

Anschließend soll eine Produktvariante mit Voicemail-Funktionalität erzeugt werden.

Dafür sind mehrere Änderungen erforderlich:

1. Einen neuen Zustand `Dialing` hinzufügen.
    
2. Eine Transition von `Idle` nach `Dialing` hinzufügen.
    
3. Die Source-Endpunkte zweier bestehender Transitionen verändern.
    
4. Den Zustand `Busy` in `Voicemail` umbenennen.
    
5. Eine neue Transition von `Dialing` nach `Voicemail` hinzufügen.
    

### 4.2 Beispiel einer Delta-Beschreibung

Die Autoren verwenden dafür unter anderem folgende Konstrukte:

```text
delta Voicemail {
    modify statechart Telephone {
        add state Dialing;

        add Idle -> Dialing: openLine();

        modify transition [Idle -> Call;] {
            set source Dialing;
        }

        modify transition [Idle -> Busy;] {
            set source Dialing;
        }

        modify state Active.Busy {
            set name Voicemail;
        }

        add Dialing -> Voicemail:
            [waited5seconds] numberDialed();
    }
}
```

Das Beispiel zeigt, wie die generierte Delta Language die konkrete Syntax der ursprünglichen Statechart-Sprache wiederverwendet und um Delta-Konstrukte erweitert.

### 4.3 Ergebnis der Case Study

Die Autoren konnten aus der Statechart-Grammatik eine entsprechende Delta Language generieren.

Die generierte Sprache ermöglicht es, die beschriebenen Änderungen syntaktisch auszudrücken und Delta Models mit dem generierten Parser zu analysieren.

Die Case Study demonstriert damit die grundsätzliche Machbarkeit des grammatikbasierten Generierungsansatzes.

---
## 5. Vorteile des Ansatzes

- Automatisierung
- Wiederverwendbarkeit     
- Systematik 
- Sprachspezifische Anpassbarkeit    
- Wiederverwendung der Syntax    
- Semantische Prüfungen     
- Erweiterbarkeit 

---
## 6. Nachteile und Limitationen

- Abhängigkeit von der Struktur der Ausgangsgrammatik
- Sichtbarkeit interner Grammatikstrukturen
- Unvollständige Unterstützung von Sprachvererbung
- Notwendigkeit manueller Anpassungen
- Begrenzte Ausdrucksmöglichkeiten der Delta-Operationen
- Begrenzte Evaluation
- Keine vollständige automatische Produktgenerierung

---
## 7. Vergleich mit Model Transformation Languages


Die Autoren ordnen Delta Languages als eine spezielle Form von Model Transformation Languages ein.

Sie heben drei wesentliche Unterschiede zu typischen graphbasierten Transformationssprachen hervor:

**1. Context Conditions statt Negative Application Conditions (NACs)**

Graph-Transformationen verwenden NACs, um Bedingungen zu definieren, unter denen eine Transformationsregel nicht angewendet werden darf.

Der vorgestellte Ansatz verzichtet bewusst auf solche Konstrukte und verwendet stattdessen Context Conditions.

**2. Begrenzte Delta-Operationen statt beliebiger Transformationen**

Delta Languages bieten eine klar definierte Menge an Operationen.

Graph-Transformationen können dagegen grundsätzlich beliebige Modellmodifikationen ausdrücken.

Die eingeschränkte Ausdrucksmächtigkeit der Delta Languages soll ihre Verwendung vereinfachen.

**3. Wiederverwendung der konkreten Syntax**

Viele Transformationssprachen arbeiten ausschließlich auf der abstrakten Syntax.

Delta Languages können dagegen die konkrete Syntax der ursprünglichen Modellierungssprache wiederverwenden.

Dadurch muss der Entwickler nicht ausschließlich mit der internen Metamodellstruktur arbeiten.