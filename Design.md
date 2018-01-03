# OPENSABER
OPENSABER is a collection of interfaces, default implementations and configuration tools to enable any knowledge silo to publish data to the external world and allow trusted agents to issue information into it, via secure standards, privacy protected by a consent driven architecture and expressed via a explicit but extensible vocabulary. Thus allowing opensaber implementations as registries to be 5 star Open Data repositories. More on 5 star openness [here](https://www.w3.org/DesignIssues/LinkedData.html).

## Design Considerations
- OPENSABER in it's layered architecture, leverages [RDF](https://www.w3.org/RDF/) as the  model to represent data and link interralated data sets.
- OPENSABER would also help define, extend or use existing standard vocabularies to represent various domain constructs. A vocabulary search engine is at [http://lov.okfn.org/dataset/lov/](http://lov.okfn.org/dataset/lov/). It is recommended in LinkedData world to re-use vocabularies if possible.
- An LPG or [labelled property graph](https://github.com/flekschas/owl2neo4j/wiki/What-is-a-labeled-property-graph%3F) would be the internal data structure for transaction and computing purposes. Thus requiring a [transformation](https://arxiv.org/abs/1409.3288) between the external predicate driven exploded RDF model and a internal denser property Graph representation. In other words, it separates the data model from the data structure and storage.
- OPENSABER modules should be loosely coupled via published interfaces, allowing the open source community to provide implementations and deployers to have control over the choice of middlewares and implementations as necessary. For instance, OPENSABER need not force technology or vendor lock-ins, where possible.
- Trust being a core concern, OPENSABER should design for certifying digitally signed verifiable data.
- Consent driven architecture to satisfy pre or post, single or multiple participants to converge on consensus before data reads or writes. Data protection could be globally defined at the registry or the access patterns could also be modified at a record's attribute or property level.

## Design
### Functional separation
![layering](./assets/images/opensaber-layering.png)

OPENSABER expresses data semantically as in any LinkedData repository. Thus, for the consumers of data,data is expressed in vocabulary and an ontology which fits the respective domain and all URIs available for dereferencing via PURLs. So, if an OPENSABER implementation creates a new vocabulary, that implementation will also publish the vocabulary. The SURFACE FORMAT is the serialization format, and respective middleware can be chosen for the choice of format. The format which is gaining ground is [JSON-LD](https://json-ld.org/). However, the Data Model would be RDF, or the facts represented in the triple format (subject-object-predicate). [RDFS](https://www.w3.org/TR/rdf-schema/), [OWL](https://www.w3.org/OWL/), etc could be some of the many schema used for vocabulary definitions.

On the other hand, for scale and performance considerations, the RDF model would be transformed into a labelled property graph model, where Literal objects would collapse into Vertice properties and other Objects to link with labelled Predicate edges.

The Application layer would be free to choose computation in the graph layer or reasoning in the RDF model or any combination available as implemented.

Storage would be abstracted out, so that the graph data structure, could be saved in any DB Provider satisfying the storage interface.

### Processing separation

![middleware-and-services](./assets/images/middleware-and-services.png)

A Pipeline design pattern is envisioned to power the various Middlewares which could be plugged in. The Middleware could be chained before application, where we need to address concerns around access, data validations, etc or these could be chained downstream to cater to data privacy, serialization, transport optimizations, etc.

The Application stack could use a multitude of internal microservices/libraries for query, caches, RDF <-> RDF* <-> graph data transformation, crawling and following URIs, executing business functions, batch processing, traversal, storage, etc

### Interfaces

#### Property Graph Data Model

[Blueprints](https://github.com/tinkerpop/blueprints/wiki) is a collection of interfaces, implementations, ouplementations, and test suites for the property graph data model. [Providers](http://tinkerpop.apache.org/providers.html) lists out graph systems which are TinkerPop-enabled. There is also a [SQLG](https://github.com/pietermartin/sqlg) project which is an implementation of TinkerPop3 on a RDBMS. The Blueprints API is now merged under [Gremlin Structure API](http://tinkerpop.apache.org/javadocs/3.3.0/core/org/apache/tinkerpop/gremlin/structure/package-tree.html).

**Gremlin Structure API**

![gremlin structure API](./assets/images/gremlin.structure.png)

**Gremlin Traversal API**

![gremlin traversal API](./assets/images/gremlin.traversal.png)

## Good reads
[https://neo4j.com/blog/rdf-triple-store-vs-labeled-property-graph-difference/](https://neo4j.com/blog/rdf-triple-store-vs-labeled-property-graph-difference/)
[Reconciliation of RDF* and Property Graphs](https://arxiv.org/abs/1409.3288)
