The data in the ontology may be represented in various visual or structured formats, including force-directed graph layouts, tree structures, HTML tables, CSV files, JSON documents, and UML XMI files.

## Structured Web Representations and Exports

> [!TIP]
> The easiest way to view or export the ontology data is through our provided web endpoints.

Users can access structured representations of the ontologies directly via their web browser:

- **HTML Table**: Navigate to `.html` to view the ontology in a user-friendly HTML table format. This provides a clean, tabular layout suitable for reading and quick reference.
  - *Example*: [https://haddenindustries.com/ontology/universal/reference-data/20260714.html](https://haddenindustries.com/ontology/universal/reference-data/20260714.html)
  - **Exports**: Click the floating action button `Exports` to see a list of available formats.
    - **.csv**: Click `Comma-Separated Values` to download a representation of the vocabulary in a [CSV](https://www.loc.gov/preservation/digital/formats/fdd/fdd000323.shtml) format, suitable for importing into spreadsheet applications like Microsoft Excel or Google Sheets, or for further data processing.
    - **.jsonld**: Click `JSON for Linked Data` to download a representation of the vocabulary in a structured [JSON-LD](https://json-ld.org/) format, suitable for programmatic consumption, custom web applications, or lightweight data integration.
    - **.xmi**: Click `XML Metadata Interchange`to download a representation of the vocabulary in a structured [UML XMI (XML Metadata Interchange)](https://www.omg.org/spec/XMI/2.1/PDF) format, suitable for importing the ontology's entities and structure into UML modeling tools or enterprise architecture suites.

## Force-Directed Graph

This representation, using [WebVOWL](https://github.com/visualdataweb/webvowl#webvowl-), allows for a clear view of the relationships between classes, but does not provide as much detail about each element as the tree view.

1. Navigate to [https://haddenindustries.com/webvowl/](https://haddenindustries.com/webvowl/) in a modern browser (e.g., [Chrome](https://www.google.com/chrome/) or [Firefox](https://www.mozilla.org/en-GB/))
2. Click the **`Ontology`** button in the bottom bar

then

3. Click the **"Select ontology file"** field
4. Find the `.owl` file in the file explorer
5. Click **"Upload"**

or

3. Enter the ontology IRI in the **Ontology URL** field. For example, `https://haddenindustries.com/ontology/universal/core/20260714` for the 2026-07-14 version of the Core ontology
4. Click **"Visualize"**

> [!NOTE]
> You can also load an ontology directly via a pre-filled URL. For example, to load the above ontology, you can navigate directly to:
> [https://haddenindustries.com/webvowl/#iri=https://haddenindustries.com/ontology/universal/core/20260714](https://haddenindustries.com/webvowl/#iri=https://haddenindustries.com/ontology/universal/core/20260714)

The view will start off filtered as there are many elements. Sliding the **"Filter"** / **"Degree of collapsing"** slider down to `0` will reveal all the classes and relationships.

There will be a search bar at the bottom, to enable one to easily find classes and relationships - try searching for `Person` as a starting point.

## Tree

This representation allows for a clear view of the class inheritance between elements, but will not provide much detail about the relationships between them.
It can be seen in the [Protégé](https://protege.stanford.edu/software/) editor, described below.

1. Click **File > Open**
2. Find the `.owl` file on your system
3. Click **"Open"**

> [!TIP]
> To see all the node and leaf entities at once, click **View > Expand all** in the top menu.