The [Universal Ontology](https://github.com/Hadden-Industries/universal-ontology) is composed of a number of ontologies.
***

[DCMI Metadata Terms ontology](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/dublin_core_terms.rdf)

  ↓

[ISO/IEC 11179-3 ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/iso-iec11179-3)

  ↓

[Reference Data Universal ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/reference-data) / [W3C Time ontology](https://github.com/w3c/sdw/blob/gh-pages/time/rdf/time.rdf)

  ↓

[Core Universal ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/core)

  ↓

[Extended Universal ontology](https://github.com/Hadden-Industries/universal-ontology/tree/master/extended)
***
The rationale behind this is that the separate ontologies may have different stewardships or have different change requirements.

The **DCMI Metadata Terms** ontology is defined by the Dublin Core Metadata Initiative, in the [/terms/ namespace](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/#section-2). It is independent, but the **ISO/IEC 11179-3** Ontology depends on concepts established within it.

The **ISO/IEC 11179-3** ontology is based on the schemas defined in [Part 3 (Registry metamodel and basic attributes) of the International Organization for Standardization/International Electrotechnical Commission standard 11179 (Information technology - Metadata registries (MDR))](https://www.iso.org/standard/78915.html). It is independent, but the **Reference Data** Universal Ontology depends on concepts established within it.

The **Reference Data** Universal Ontology can be used outside of the confines of the **Core** Universal Ontology, and edited according to different processes, and by different people. It is independent, but the **Core** Universal Ontology depends on concepts established within it.

The **W3C Time** ontology is defined by the [World Wide Web Consortium](https://www.w3.org/TR/owl-time/). It is independent, but the **Core** Universal Ontology depends on concepts established within it.

The **Core** Universal Ontology is designed to be much less frequently changed than the **Extended** Universal Ontology.

The **Extended** Universal Ontology depends on the **Core** Universal Ontology.
<br>
<br>


Extensions of the Universal Ontology may build upon any Universal layer, depending on the use case.