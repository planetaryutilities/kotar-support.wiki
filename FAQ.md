# This is a web interface — doesn't that mean our data goes to a server?

No. The WebIDE is a **serverless web application** that runs locally in your browser.

Your models and workspace data remain on your local machine. Normal editing and modeling operations do not require sending your data to a WebIDE server.

# How does the WebIDE interact with the file system?

The WebIDE uses a **virtual file system** that is local to your browser and laptop.

Files in your workspace remain local to you and are not automatically uploaded or shared with other users or a remote service.

# What about the Flexo integration — can we point Flexo to a local container?

The WebIDE includes a **local Flexo environment** that runs in the browser. This Flexo instance is private to the individual user and is not shared with other users.

In the **Enterprise Edition**, the WebIDE can optionally connect to a remote, shared Flexo instance. This enables collaborative workflows such as:

* Cloning models from a shared repository
* Pulling model changes
* Pushing model changes
* Collaborating through a shared model repository

Using a remote Flexo instance is optional. Local modeling can remain entirely within the user's browser environment.

# What kind of model queries are supported?

The WebIDE lets you develop and test queries directly from files in your workspace. This can be more convenient for developing and experimenting with queries than using the web service's stored-query functionality.

The query type is determined by the file extension:

| Extension | Query Type | Target |
|---|---|---|
| `.json` / `.jsonc` | JSON query | Model/query services |
| `.rq` | SPARQL | MMS |
| `.sql` | SQL | Relational database |
| `.kq` | KerML Query | Live, in-memory model |

To workshop a query, create a file with the appropriate extension in your workspace, enter the query, and execute it from the WebIDE.

For example, create a `.json` or `.jsonc` file to develop a JSON-based model query:

![JSON query example](https://raw.githubusercontent.com/planetaryutilities/webide-support/main/images/Queries01.png)

Similarly:

* Use `.rq` files for **SPARQL queries against MMS**
* Use `.sql` files for **SQL queries against the relational database**
* Use `.kq` files for **KerML queries against the live, in-memory model**

# Why are some SysML v2 properties missing when I query the RDF graph?

The RDF graph uses a **minified storage representation** of the SysML v2 model. To reduce database size and avoid storing redundant information, `flexo-sysml` does not persist properties that are implied by the model or can be re-derived from other information.

This does **not** mean that these properties are lost. When accessing the model through the SysML v2 service endpoints, the service reconstructs the omitted properties and returns the expected SysML v2 representation.

As a result, there is an important distinction between:

* **SysML v2 API queries** — return the reconstructed SysML v2 model, including properties that can be derived from the stored representation.
* **Direct SPARQL queries against the RDF graph** — currently operate on the lower-level, minified RDF storage representation and may therefore not expose all properties that would appear in the SysML v2 API representation.

A future capability is planned to provide a **SysML v2 view of the RDF graph** for SPARQL queries. This may use a rule engine or "magic property" layer to derive the omitted properties dynamically, allowing SPARQL queries to operate against a logically fully materialized SysML v2 representation without requiring all derived information to be physically stored in the graph.

> **Note:** This SysML v2 SPARQL view has not yet been implemented. When writing `.rq` queries today, be aware that you are querying the minified RDF storage representation directly.