# 1. Research Scope

> [!NOTE] Grammar-based specification of static semantics, with a focus on consistency checking for multi-model systems and model evolution.

| Topic                    | Searching for                                                                                                                                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Grammar-based approaches | [[Attribute Grammar\|Attribute Grammars]], [[Reference Attribute Grammars (RAG)\|Reference Attribute Grammars]], Graph Grammars, Triple Graph Grammars |
| Static Semantics         | Type checking, name resolution, constraints, validation                                                                                                |
| Model Consistency        | Intra-model и inter-model consistency                                                                                                                  |
| Model Evolution          | Delta models, model changes, incremental validation                                                                                                    |
| Non-Grammar Approaches   | OCL, Xtext Validators, VIATRA, Vitruvius                                                                                                               |

# 2. Search Sources

| Source                        | Status         |
| ----------------------------- | -------------- |
| Google Scholar                | In progress    |
| ACM Digital Library           | In progress    |
| IEEE Xplore                   | To be searched |
| SpringerLink                  | In progress    |
| DBLP                          | To be searched |
| References of selected papers | In progress    |

# 3. Search Strings

## **A. Grammar-based approaches**

| Topic                        | String                                                                                                                                                 | Papers                                                                                                                                                                                                                                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Grammar-based approaches** | "Graph Grammars" AND "Model Consistency"<br>(Google Scholar -> Springer)<br><br>same results for<br>"Triple Graph Grammars" AND "Consistency Checking" | [[Inter-model Consistency Checking Using Triple Graph Grammars and Linear Optimization Techniques (2017)]]<br><br>Schema Compliant Consistency Management via Triple Graph Grammars and Integer Linear Programming (2021)<br><br>[[Towards a Graph Grammar-Based Approach to Inter-Model Consistency Checks with Traceability Support (2016)]] |
|                              | "Attribute Grammars" AND "Model Consistency"<br>(Google Scholar -> acm)                                                                                | [[Reference Attribute Grammars as an Incremental Validation Framework for Delta-Based Multi-Model Product Lines]]                                                                                                                                                                                                                              |
|                              | "Reference Attribute Grammars" AND "Model Validation"<br>(Google Scholar -> sciencedirect)                                                             | Relational reference attribute grammars: Improving continuous model validation                                                                                                                                                                                                                                                                 |
|                              |                                                                                                                                                        |                                                                                                                                                                                                                                                                                                                                                |

# 4. Inclusion Criteria

| ID  | Criterion                                                                                   |
| --- | ------------------------------------------------------------------------------------------- |
| I1  | Publication addresses static semantics or semantic analysis of modeling languages.          |
| I2  | Publication presents or evaluates a grammar-based approach.                                 |
| I3  | Publication addresses model validation or consistency checking.                             |
| I4  | Publication considers multiple models or model evolution.                                   |
| I5  | Publication provides a concrete method, formalism, implementation, or evaluation.           |
| I6  | Publication is relevant to Model-Driven Engineering or related language engineering topics. |

# 5. Exclusion Criteria

| ID  | Criterion                                                                  |
| --- | -------------------------------------------------------------------------- |
| E1  | Publication does not address static semantics, validation, or consistency. |
| E2  | Publication is unrelated to modeling languages or language engineering.    |
| E3  | Publication provides no relevant technical contribution.                   |

# 6. Snowballing

| Seed Publication                                                                                                                                                   | Direction | Candidate Publication                                                                                                                                                      | Status    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- |
| [[Reference Attribute Grammars as an Incremental Validation Framework for Delta-Based Multi-Model Product Lines\|RAGs as Incremental Validation Framework (2026)]] | Backward  | [[Reusing Static Analysis across Different Domain-Specific Languages using Reference Attribute Grammars\|Reusing Static Analysis across Different DSLs using RAGs (2020)]] | Included  |
| RAGs as Incremental Validation Framework (2026)                                                                                                                    | Backward  | On Preserving Variability Consistency in Multiple Models (2021)                                                                                                            | Candidate |
| RAGs as Incremental Validation Framework (2026)                                                                                                                    | Backward  | Towards Consistency Preservation for Multi-Domain Variability Modeling (2025)                                                                                              | Candidate |
| RAGs as Incremental Validation Framework (2026)                                                                                                                    | Backward  | Incremental Consistency Checking in Delta-oriented UML-Models (2016)                                                                                                       | Candidate |
| RAGs as Incremental Validation Framework (2026)                                                                                                                    | Backward  | [[Engineering Delta Modeling Languages\|Engineering Delta Modeling Languages (2013)]]                                                                                      | Included  |
| RAGs as Incremental Validation Framework (2026)                                                                                                                    | Backward  | [[DeltaEcore—A Model-Based Delta LanguageGeneration Framework\|DeltaEcore - A Model-Based Delta Language Generation Framework(2014)]]                                      | Included  |
| RAGs as Incremental Validation Framework (2026)                                                                                                                    | Backward  | Variants<br>and Versions Management for Models with Integrated Consistency Preserva-<br>tion (2018)                                                                        | Candidate |
| RAGs as Incremental Validation Framework (2026)                                                                                                                    | Backward  | Consis-<br>tency Control for Model Versions in Evolving Model-Driven Software Product<br>Lines(2019)                                                                       | Candidate |
|                                                                                                                                                                    |           | [[Inter-model Consistency Checking Using Triple Graph Grammars and Linear Optimization Techniques (2017)]]                                                                 | Included  |
|                                                                                                                                                                    |           | [[Schema Compliant Consistency Management via Triple Graph Grammars and Integer Linear Programming (2021)]]                                                                | Candidate |
|                                                                                                                                                                    |           | [[Towards a Graph Grammar-Based Approach to Inter-Model Consistency Checks with Traceability Support (2016)]]                                                              | Included  |
|                                                                                                                                                                    |           | Relational reference attribute grammars: Improving continuous model validation                                                                                             | Candidate |

