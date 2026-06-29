# Ontology Structure

The [Universal Ontology](https://github.com/Hadden-Industries/universal-ontology) is composed of a modular hierarchy of interconnected ontologies. 

> [!NOTE]
> The rationale behind this modular architecture is that separate ontologies may have different stewardships, editing processes, or change requirements.

## Dependency Diagram

The following diagram illustrates the dependency structure between the various ontologies. An arrow from A to B means that B builds upon and depends on concepts established in A.

```mermaid
graph TD
    classDef external fill:#f9f2f4,stroke:#d04437,stroke-width:2px,color:#333;
    classDef universal fill:#e8f4f8,stroke:#2b73af,stroke-width:2px,color:#333;
    classDef iso fill:#f0f5e5,stroke:#5a8a29,stroke-width:2px,color:#333;

    DCMI["DCMI Metadata Terms"]:::external
    SKOS["W3C SKOS Ontology"]:::external
    W3C["W3C Time Ontology"]:::external
    
    ISO["ISO/IEC 11179-3 Ontology"]:::iso
    
    RefData["Reference Data Universal Ontology"]:::universal
    Core["Core Universal Ontology"]:::universal
    Extended["Extended Universal Ontology"]:::universal

    DCMI --> ISO
    SKOS --> ISO
    ISO --> RefData
    RefData --> Core
    W3C --> Core
    Core --> Extended
```

## Component Breakdown

### External Dependencies
* **[DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/dublin_core_terms.rdf)**: Defined by the Dublin Core Metadata Initiative in the `/terms/` namespace. It is independent, but provides foundational concepts that the ISO/IEC 11179-3 ontology relies upon.
* **[W3C SKOS Ontology](https://www.w3.org/TR/skos-reference/skos.rdf)**: Defined by the World Wide Web Consortium (Simple Knowledge Organization System). It is independent, but the ISO/IEC 11179-3 ontology depends on concepts established within it.
* **[W3C Time Ontology](https://github.com/w3c/sdw/blob/gh-pages/time/rdf/time.rdf)**: Defined by the World Wide Web Consortium. It is independent, but the Core Universal Ontology depends on concepts established within it.

### Standard-based Ontologies
* **[ISO/IEC 11179-3 Ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/iso-iec11179-3)**: Based on the schemas defined in Part 3 (Registry metamodel and basic attributes) of the [ISO/IEC 11179 standard](https://www.iso.org/standard/78915.html). It builds upon external concepts like DCMI and SKOS, and forms the basis for the Reference Data ontology.

### Universal Ontologies
* **[Reference Data Universal Ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/reference-data)**: This can be used outside the confines of the Core Universal Ontology, allowing it to be edited according to different processes and by different stewards. It provides the reference data concepts required by the Core layer.
* **[Core Universal Ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/core)**: The central layer of the ontology, designed to be highly stable and much less frequently changed than the Extended ontology. It synthesizes concepts from Reference Data and W3C Time.
* **[Extended Universal Ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/extended)**: The most specific layer, which depends entirely on the Core ontology. 

> [!TIP]
> Extensions of the Universal Ontology may build upon **any** Universal layer, depending on your specific use case and stability requirements.