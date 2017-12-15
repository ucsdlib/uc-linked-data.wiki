Below is a running list of commonly used terms/slang/etc. and definitions.  Please add your own and edit the rest as needed.

**Actionable [Machine]:** An object is said to be machine actionable when it is in a form that allows a computer to interact with it in some automated manner.

**Application Programming Interface (API):** An application programming interface (API) is a set of communication protocols that provide a clearly defined method of communication between various software components, programs, or network services.

**BIBFRAME:** Short for Bibliographic Framework—a data model created for bibliographic description. The design of BIBFRAME began in 2011 through a partnership between the Library of Congress and Zepheira. BIBFRAME’s goals include the replacement of MARC encoding standards with methods that integrate Linked Data principles in order to make bibliographic data more useful both within the library professional community and to the world at large.

**Controlled Vocabulary:** [Semantic Web community definition from W3C] Carefully selected sets of terms that are used to describe units of information; used to create taxonomies, thesauri and ontologies. In traditional settings the terms in the controlled vocabularies are words or phrases, in a linked data setting then they are normally assigned unique identifiers (URIs) which in turn link to descriptive phrases.

**Comma Separated Values (CSV):** A tabular data format in which columns of information are separated by comma characters. CSV files are a non-proprietary format and are considered 3-star data on the 5-star scale.

**CURIEs:** Compact URI expressions (CURIEs) are an RDFa approach for shortening URIs.

**Crosswalk:** The process of migration data from one serialized form to another.

**Data Cloud:** also called the Linked Data Cloud, is a visual representation of datasets published as Linked Data. Many academic institutions republish data from their respective governments as Linked Data, often enhancing the representation in the process.

**Dereferenceable URI:** When an HTTP client can look up a URI using the HTTP protocol and retrieve a description of the resource, it is called a dereferenceable URI. Dereferenceable URIs applies to URIs that are used to identify classic HTML documents and URIs that are used in the Linked Data context [COOL-SWURIS] to identify real-world objects and abstract concepts.

**Disambiguate:**  A process directed at distinguishing between distinct entities.
Graph:  A graph is data arrangement that consist of nodes (objects) connected to each other via edges (relationships).  A family tree is a common example of a graph where the persons represents nodes (John, Jane, etc.) and relationships represent edges (child, parent, etc.).

**DCMI:** The Dublin Core Metadata Initiative https://www.w3.org/TR/ld-glossary/#dublin-core-metadata-initiative.

**Entity:** In the sense of an entity-attribute-value model, an entity is synonymous with the Subject of an RDF Triple.

**Five Star Linked Open Data:** An incremental framework for deploying data. Tim Berners-Lee, the inventor of the Web and initiator of the Linked Data project, suggested a 5 star deployment scheme for Linked Open Data. The 5 Star Linked Data system is cumulative. Each additional star presumes the data meets the criteria of the previous step(s). 5 Star Linked Open Data includes an Open License (expression of rights) and assumes publications on the public Web.Organizations may elect to publish 5 Star Linked Data, without the word "open", implying that the data does not include an Open License (expression of rights) and does not imply publication on the public Web. The 5 stars are: 1) Publish data on the Web in any format (e.g., PDF, JPEG) accompanied by an explicit Open License (expression of rights); 2) Publish structured data on the Web in a machine-readable format (e.g., XML); 3) Publish structured data on the Web in a documented, non-proprietary data format (e.g., CSV, KML); 4) Publish structured data on the Web as RDF (eg Turtle, RDFa, JSON-LD, SPARQL); and 5) In your RDF, have the identifiers be links (URLs) to useful data sources.

**Graph [database]:** A collection of objects (represented by "nodes") any of which may be connected by links between them. This contrasts with relational databases that, with the aid of relational database management systems, permit managing the data without imposing implementation aspects like physical record chains. Graph databases, by design, allow simple and fast retrieval of complex hierarchical structures that are difficult to model in relational systems. 

**Inference:** Inference is the process of deriving logical conclusions from a set of starting assumptions. Using Linked Data, existing relationships are modeled as a set of (named) relationships between resources. Linked Data helps humans and machines to find new relationships through automatic procedures that generate new relationships based on the data and based on some additional information in the form of a vocabulary.

**International Organization for Standards (ISO):** Refers to a network of the national standards institutes of over 160 countries that cooperate to define international standards. It defines many standards including, in the linked data context, formats for dates and currency.

**International Resource Identifier (IRI):**  An IRI is a version of a URI that is encoded in a form that can render international characters.

**JSON:** A syntax for storing and exchanging text based information. JSON has proven to be a highly useful and popular object serialization and messaging format for the Web.

**JSON-LD:** JavaScript Object Notation for Linking Data (JSON-LD) [JSON-LD] is a language-independent data format for representing Linked Data, based on JSON. JSON-LD is capable of serializing any RDF graph or dataset and most, but not all, JSON-LD documents can be directly transformed to RDF. JSON-LD Syntax is easy for humans to read and write as well as, easy for machines to parse and generate. JSON-LD is an appropriate Linked Data interchange language for JavaScript environments, Web service and NoSQL databases.

**Linked Data:** According to the W3C the term Linked Data refers to a set of best practices for publishing structured data on the Web that includes the use Uniform Resource Identifiers (URIs) as names for things, the use of HTTP URIs so that people can look up those names, insuring that when someone looks up a URI, provide useful information, and including links to other URIs so that users can discover more things.  Additionally, Linked Data describes a semantic data structure based on collections of n-triples preferably (but not necessarily) serialized as RDF.  See https://www.w3.org/wiki/LinkedData.

**Linked Data API:** A REST API that allows data publishers to provide URLs to lists of things and clients to retrieve machine-readable data from those URLs.

**LD4L:**	Acronym for Linked Data for Libraries, a Mellon funded initiative focused on examining a variety of issues surrounding Linked Data implementation in libraries.  See https://www.ld4l.org/.

**LD4P:**	Acronym for Linked Data for Production.  An extension of the LD4L project.  See https://www.ld4l.org/ld4p/.

**Linked Data Client:** A Web client that supports HTTP content negotiation for the retrieval of Linked Data from URLs and/or SPARQL endpoints. A Linked Data client understands standard REST API, for example the Linked Data REST API. Examples of Linked Data clients include: Tim Berners-Lee's early [Tabulator](http://www.w3.org/2005/ajar/tab.html) browser, [gFacet](http://www.visualdataweb.org/gfacet.php), and the [Callimachus Shell](http://callimachusproject.org/) (CaSH).

**Linked Data Platform:** A specification that defines a REST API to read and write Linked Data for the purposes of enterprise application integration. The Linked Data Platform describes the use of a REST API for accessing, updating, creating and deleting resources from servers.

**Machine Readable Data:** Data formats that may be readily parsed by computer programs without access to proprietary libraries. For example, CSV, TSV and RDF formats are machine readable, but PDF and Microsoft Excel are not. Creating and publishing data following Linked Data principles helps search engines and humans to find, access and re-use data. Once information is found, computer programs can re-use data without the need for custom scripts to manipulate the content.

**Message:** The basic unit of HTTP communication. It consists of a structured sequence of octets matching the syntax defined as an HTTP Message and transmitted via the connection.

**n-triple:**  An n-triple is the fundamental structure of Linked Data graphs, wherein relationships between objects are described through “subject::predicate::object” statements.  For example, “John::hasMother::Sarah” is an n-triple.
Resource Description Framework (RDF): A standard model by the World Wide Web Consortium (W3C) for expressing Linked Data on the Web.  See “Resource Description Framework (RDF) Model and Syntax Specification". 22 Feb 1999. Accessed August 1, 2015. http://www.w3.org/TR/1999/ REC-rdf-syntax-19990222/.

**Persistent Identifier Scheme:** A mechanmism for resolution of virtual resources. Persistent Uniform Resource Locator (PURLs) implement one form of persistent identifier for virtual resources. PURLs are valid URLs and their components must map to the URL specification. The scheme part tells a computer program, such as a Web browser, which protocol to use when resolving the address. The scheme used for PURLs is generally HTTP. Other persistent identifier schemes include Digital Object Identifiers (DOIs), Life Sciences Identifiers (LSIDs) and INFO URIs. All persistent identification schemes provide unique identifiers for (possibly changing) virtual resources, but not all schemes provide curation opportunities.

**Quad Store:** A colloquial phrase for an RDF database that stores RDF triples plus an additional element of information, often used to collect statements into groups.

**Reconciliation:**  A process of aligning/grouping synonymous URIs (URIs that refer the same entity).

**RDFa:** Resource Description Framework in Attributes (RDFa) is a syntax encoded in HTML documents. RDFa allows web developers to imbed RDF triples in webpages using HTML attributes.  This provides a set of markup attributes to augment the visual information on the Web with machine-readable hints. It is a standard of the World Wide Web Consortium.

**Semantic Web:** An evolution or part of the World Wide Web that consists of machine-readable data in RDF and an ability to query that information in standard ways (e.g. via SPARQL).

**Serialization:**  Serialization is the process of representing data in a particular form.  In the Linked Data universe, this refers to the one of many forms that can be used to represent n-triples.  Examples of such formats include RFD, Turtle, JASON, etc.  A non-technical way to understand serialization is to think of it as the way a triple is formatted.
Schema.org:  A Linked Data standard ontology implemented by most major search engines.  See http://schema.org/.
Thin [MARC, Record, or Graph]:  A thin information is sparse collection of data that describes only the minimum necessary depth of information for a particular context as opposed to the full range of information that may be known about the object.

**SKOS:** Simple Knowledge Organisation System (SKOS) [SKOS-REFERENCE] is a vocabulary description language for RDF designed for representing traditional knowledge organization systems such as enterprise taxonomies in RDF.

**SPARQL:** SPARQL Protocol and RDF Query Language (SPARQL) defines a query language for RDF data, analogous to the Structured Query Language (SQL) for relational databases. A family of standards of the World Wide Web Consortium.

**SPARQL Endpoint:** A service that accepts SPARQL queries and returns answers to them as SPARQL result sets. It is a best practice for datasets providers to give the URL of their SPARQL endpoint to allow access to their data programmatically or through a Web interface.

**Traversable:**  When a person or computer follows the chain of relationships represented by a data graph, moving from one related node to the next, she/he/it is said to traverse the graph.

**Triple:** An RDF statement, consisting of two things (a "subject" and an "object") and a relationship between them (a verb, or "predicate"). This subject-predicate-object triple forms the smallest possible RDF graph (although most RDF graphs consist of many such statements).

**Triple Store:** A colloquial phrase for an RDF database that stores RDF triples.

**Uniform Resource Identifier (URI):** In information technology, a Uniform Resource Identifier (URI) is a string of characters used to identify a resource. Such identification enables interaction with representations of the resource over a network using specific protocols.  In practical terms, to human readers look like the URLs used to navigate the World Wide Web.  URIs, however, by convention, are intended to be permanent identifiers for a resource, regardless of it might live (or move to) on the network.  In other words, an items URL could change, if, for example, a web-based resource moved to another hosting environment, but its URI would not and any person or machine that traverses the URI would be directed to the current URL for the resource.

**Vocabulary Alignment:** The process of analyzing multiple vocabularies to determine terms that are common across them and to record those relationships. Tightly coupled with the process of URI Reconciliation.

**World Wide Web Consortium (W3C):** An international community that develops and promotes protocols and guidelines for the long-term growth for the Web. W3C's standards define key parts of the World Wide Web, including Web Design, Web Architecture and the Semantic Web.

**Workflow:** The steps involved in completing a defined task.
