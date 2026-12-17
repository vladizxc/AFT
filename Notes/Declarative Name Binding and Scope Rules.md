---
Authoren: Gabriël Konat, Lennart Kats, Guido Wachsmuth, Eelco Visser
Thema: deklarative domänenspezifische Sprache zur Spezifikation von Name Binding
Jahr: "2013"
Source: "[[Declarative Name Binding and Scope Rules.pdf]]"
---
## Problem

Name Binding beschreibt die Beziehungen zwischen Definitionen und den entsprechenden Verwendungsstellen von Namen.

Die Implementierung erfolgt häufig manuell durch AST-Traversierungen und Symboltabellen. Dabei müssen unterschiedliche Aspekte berücksichtigt werden:

- Scopes und Sichtbarkeitsregeln
    
- Namespaces
    
- Verschachtelte Definitionen
    
- Imports
    
- Typinformationen und Methodenüberladung
    

Da verschiedene Sprachwerkzeuge eigene Implementierungen benötigen, entstehen Code-Duplikation, Inkonsistenzen und zusätzlicher Wartungsaufwand.

## Approach: Name Binding Language (NBL)

Die Autoren führen eine deklarative domänenspezifische Sprache zur Spezifikation von Name Binding ein.

NBL bietet folgende Konzepte:

- **Definition Sites:** Stellen, an denen Namen definiert werden.
    
- **Use Sites:** Stellen, an denen Namen verwendet werden.
    
- **Namespaces:** Trennung verschiedener Kategorien von Namen, beispielsweise Klassen, Methoden und Variablen.
    
- **Scopes:** Definition von Sichtbarkeitsbereichen und deren Verschachtelung.
    
- **Imports:** Import von Definitionen aus anderen Scopes.
    
- **Types:** Verwendung von Typinformationen zur Auflösung überladener Methoden und mehrdeutiger Referenzen.
    

Aus den deklarativen Spezifikationen wird eine sprachspezifische Name-Resolution-Strategie generiert. Der Sprachentwickler beschreibt somit die Regeln der Namensbindung, ohne den eigentlichen Auflösungsalgorithmus manuell implementieren zu müssen.

## Main Idea

Die zentrale Idee besteht darin, Name Binding als eigenständigen Aspekt der Sprachsemantik deklarativ zu spezifizieren.

Ein generischer, sprachunabhängiger Algorithmus übernimmt anschließend die Namensauflösung auf Basis dieser Spezifikation.

Dadurch können dieselben Analyseergebnisse für verschiedene Sprachwerkzeuge und Editor Services wiederverwendet werden.

## Implementation and Evaluation

- Integration in die **Spoofax Language Workbench**.
    
- Generierung von Stratego-Regeln aus NBL-Spezifikationen.
    
- Verwendung eines persistenten Symbol Index zur Speicherung von Definitionen, Referenzen und Typinformationen.
    
- Unterstützung von Analysen über mehrere Dateien hinweg.
    
- Unterstützung folgender Editor Services:
    
    - Reference Resolution
        
    - Duplicate Definition Checking
        
    - Code Completion
        
    - Unterstützung der Typanalyse
        

Die Anwendbarkeit wurde anhand verschiedener Sprachen untersucht, darunter C, Java, WebDSL, HQL, Mobl und Jasmin.

Die Untersuchung zeigt eine breite Anwendbarkeit der Abstraktionen, stellt jedoch keine umfassende empirische Performance-Evaluation dar.

