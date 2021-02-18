# Adding classes
Before adding a new class, perform a thorough search of the available classes, to identify if the new class is sufficiently described by an existing one. If one is found, then a synonym of the proposed class name **MAY** be added to the existing class.
The top-level classes should cover most disciplines, so if there is no class that exactly matches the description, it may be a sub-class of an existing class. For example, if the concept being described is a 'material thing', it will necessarily be a sub-class of Material Object at some depth.

If a new class, subclass, or individual is added, it **MUST** have the following annotations:

* `dc:creator`

    The person who added the class to the Ontology.

    **MUST** be an IRI of the creator's [ORCID](https://orcid.org/).

* `dcterms:created`

    The date and time that the class was added to the Ontology.

    **MUST** have the data type of `xsd:dateTime`, and be in [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).

* `dcterms:description`

    The exact statement of the nature, scope, or meaning of the class.

    **MUST** have a language attribute (`xml:lang`) to specify the language of the description.

* `dcterms:identifier`

    The (version 4) [Universally Unique IDentifier (UUID)](https://en.wikipedia.org/wiki/Universally_unique_identifier) of the class as an IRI, that can be used to unambiguously refer to this class, expressed as an [Uniform Resource Name (URN)](https://tools.ietf.org/html/rfc8141) in the [UUID namespace](https://tools.ietf.org/html/rfc4122). At least one UUID **MUST** be present.

    Other identifiers may be added, but they **MUST** be unique to that item throughout the Ontology.

* `dcterms:title`

    The canonical name of the class.

    **MUST** have a language attribute (`xml:lang`) to specify the language of the title.

* `rdfs:label`

    The class name in [UpperCamelCase](https://en.wiktionary.org/wiki/UpperCamelCase).

    **MUST** be the same as the `dcterms:title` in the same language, with non-alphanumeric characters removed.

    **MUST** have a language attribute (`xml:lang`) to specify the language of the label.

***

# Modifying classes
When changing any information about an existing class, the following annotations **MUST** be added:

* `dcterms:modified`

    The date and time that the class was changed in the Ontology.

    **MUST** have the data type of `xsd:dateTime`, and be in [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time).

The following annotations **MAY** be added:

* `dc:contributor`

    _If_ the person who changed this class in the Ontology is different to the one referenced in `dc:creator`.

    **MUST** be an IRI of the modifier's [ORCID](https://orcid.org/).

***

# Optional Annotations

* `dcterms:references`

    Annotation for the documents referenced in such a way as to make them indispensable for the application of the referencing document. This enables traceability of the origin of the class. There **SHOULD** be at least one reference to the source of the definition as stated in `dcterms:description`.

    **MAY** occur multiple times.

* `rdfs:seeAlso`

    Uniform Resource Locator or another type of link to a resource that clarifies the origin of the term, or provides useful supplemental information.

    **MAY** occur multiple times.

* `uc:acronym`

    Universal Core ontology annotation for the abbreviation formed from the initial letters of other words and pronounced as a word.

    **MUST** occur only once per language.

* `uc:synonym`

    Universal Core ontology annotation for the word or phrase that means exactly or nearly the same as another word or phrase in the same language.

    **MAY** occur multiple times.