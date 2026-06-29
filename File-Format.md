The [Universal Ontology](https://github.com/Hadden-Industries/universal-ontology) is designed to be **open-source by default**, built upon [semantic web standards](https://www.w3.org/2001/sw/wiki/Main_Page). This open nature eliminates the vendor lock-in that is typically seen in other Knowledge Representation implementations.

## The Semantic Web Stack

<p align="center">
  <a href="https://www.semanticscholar.org/paper/The-Web-Ontology-Language-(OWL)-and-Its-Cardoso-Pinto/7b8a00206e42062ed7450fa5cd8f93c0ed0a641a/figure/0">
    <img src="images/semantic-web-layered-architecture.png" width="450" alt="Semantic Web layered architecture (Berners-Lee et al., 2001)">
  </a>
  <br>
  <em>Semantic Web layered architecture (Berners-Lee et al., 2001)</em>
</p>


The ontology leverages the following open-format standards and open-source tools:

* **[XML](https://www.w3.org/XML/) / [RDF (Resource Description Framework)](https://www.w3.org/RDF/)**: Provides the foundational open-format, machine-readable files.
* **[OWL (Web Ontology Language)](https://www.w3.org/OWL/)**: The open-format formal language used to represent the ontology itself. Formalised by the [World Wide Web Consortium (W3C)](https://www.w3.org/).
* **[Protégé](https://protege.stanford.edu/software/)**: Utilised as our open-source OWL editor.
* **[WebVOWL](http://vowl.visualdataweb.org/webvowl.html)**: Utilised as our open-source visualisation tool.

## Extensibility

Because the Universal Ontology is built on these foundational standards, it is inherently interoperable. Existing external OWL ontologies can be seamlessly imported and woven into our models without friction.

> [!WARNING]
> The [Manchester Syntax](https://www.w3.org/TR/owl2-manchester-syntax/) **MUST NOT** be used to represent the data, as it cannot fully express all the OWL constructs required by the ontology.