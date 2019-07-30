The data in the ontology may be represented visually either in a force-directed graph layout, or in a tree structure.

# Force-Directed Graph
This representation, [WebVOWL](http://vowl.visualdataweb.org/webvowl.html), allows for a clear view of the relationships between classes, but does not provide as much detail about each element as the tree view.

1. Navigate to http://www.visualdataweb.de/webvowl/ in the [Chrome](https://www.google.com/chrome/) or [Firefox](https://www.mozilla.org/en-GB/firefox/new/) browser
2. Hover over "Ontology" in the bottom bar

then

3. Click the "Select ontology file (max. 5MB)" field
4. Find the .owl file in the file explorer
5. Click "Upload"

or

3. Enter the ontology IRI in the "Enter Ontology IRI". For example, https://haddenindustries.com/ontology/universal/core/20190730 for the 2019-07-30 version of the Core ontology
4. Click "Visualize"

You can also load an ontology directly via the URL. For example, if you would like to load the 2019-07-30 version of the Core ontology, you can navigate directly to
http://www.visualdataweb.de/webvowl/#iri=https://haddenindustries.com/ontology/universal/core/20190730


The view will start off filtered as there are many elements. Sliding the "Filter"/"Degree of collapsing" down to 0 will reveal all the classes and relationships.

There will be a search bar at the bottom, to enable one to easily find classes and relationships - try "Person" as a starting point.

# Tree
This representation allows for a clear view of the class inheritance between elements, but will not provide much detail about the relationships between them.
It can be seen in the [Protégé](https://protege.stanford.edu/products.php) editor, described below.

1. Click File/Open
2. Find the .owl file
3. Click "Open"

To see all the node and leaf classes at once, click View/Expand all.