---
Authoren: Guido H. Wachsmuth, Gabriël D.P. Konat , Vlad A. Vergu, Danny M. Groenewegen, Eelco Visser
Thema: Sprachunabhängiger Ansatz zu Incremental Type/Name Analysis
Jahr: "2013"
Source: "[[A Language Independent Task Engine for Incremental Name and Type Analysis.pdf]]"
---
Der Ansatz verwendet weder AG/RAG noch Graph Grammars /  behandelt die Analyse eines mehrteiligen Programms und nicht die Konsistenz zwischen mehreren unabhängigen Modellen.
## Problem

Inkrementelle Namens- und Typanalysen sind wichtig für responsive IDEs. Bei Änderungen am Quellcode führen herkömmliche Ansätze häufig unnötige Neuberechnungen durch, da ganze Dateien oder Programme erneut analysiert werden.

Die Autoren wollen einen sprachunabhängigen Mechanismus entwickeln, der nur die von Änderungen betroffenen Teile der Analyse erneut ausführt.

## Approach

Der Ansatz besteht aus zwei Phasen:

1. **Collection Phase:** Erfassung von Scopes, Bindings und weiteren Informationen über das Programm. Dabei werden Analyseaufgaben erzeugt.
    
2. **Evaluation Phase:** Ausführung der Aufgaben unter Berücksichtigung ihrer Abhängigkeiten.
    

Zwei zentrale Komponenten unterstützen diesen Prozess:

- **Semantic Index:** Speichert Informationen über Bindings, Aliase, Importe und Typen.
    
- **Task Engine:** Verwaltet Analyseaufgaben, ihre Abhängigkeiten und Ergebnisse.
    

Die Inkrementalität wird auf zwei Ebenen umgesetzt:

- Collection auf Dateiebene: Nur geänderte Dateien werden erneut geparst und traversiert.
    
- Evaluation auf Aufgabenebene: Nur von Änderungen betroffene Aufgaben werden erneut ausgeführt, auch wenn sie von anderen Dateien abhängen.
    

## Main Idea

Statt Namens- und Typanalysen direkt vollständig auszuführen, werden zunächst einzelne Analyseaufgaben erzeugt und ihre Abhängigkeiten verwaltet.

Bei einer Änderung werden die betroffenen Aufgaben identifiziert und erneut ausgewertet. Dadurch können Analyseergebnisse unveränderter Programmteile wiederverwendet werden.

Der Mechanismus ist sprachunabhängig und kann mit unterschiedlichen sprachspezifischen Analysebeschreibungen verwendet werden.

## Implementation and Evaluation

- Implementierung als Teil der **Spoofax Language Workbench**.
    
- NaBL für deklarative Namensbindung und Scope-Regeln.
    
- Stratego für die Typanalyse.
    
- Java-Implementierung von Semantic Index und Task Engine.
    
- Evaluation anhand der Sprache WebDSL und der Anwendungen Blog und Yellowgrass.
    

Ergebnisse:

- Inkrementelle und vollständige Analyse erzeugen identische Ergebnisse.
    
- Durchschnittliche Laufzeit der vollständigen Analyse: 9,75 Sekunden.
    
- Durchschnittliche Laufzeit der inkrementellen Analyse: 0,96 Sekunden.
    
- Die inkrementelle Analyse benötigt durchschnittlich 10,56 % der Zeit einer vollständigen Analyse.
    
- Bei Änderungen an nur einer Datei beträgt die durchschnittliche Laufzeit 0,56 Sekunden.
    

Die Evaluation ist auf zwei WebDSL-Anwendungen beschränkt; eine Verallgemeinerung auf andere Sprachen ist daher nicht unmittelbar möglich.
