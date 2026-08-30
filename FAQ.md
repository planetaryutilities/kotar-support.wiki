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

# Is the WebIDE qualified for EAR 7x export-controlled or proprietary material?

The WebIDE is designed so that modeling can be performed **entirely locally**, without sending model data to a WebIDE backend.

The hosted WebIDE is a **serverless web application**: the application is delivered through the browser, but the modeling environment, workspace, and local Flexo instance run locally. A desktop-installable version is also available.

However, technical data locality should not be confused with formal authorization to handle export-controlled or company-proprietary information. Whether the WebIDE is approved for EAR-controlled data, proprietary information, or a particular security classification depends on the applicable IT, cybersecurity, export-control, and deployment requirements.

For environments with specific security requirements, the desktop/local deployment can be evaluated and approved within the applicable organizational security process.

# It's a web application. Does that mean my model or files are sent to a server?

No. The WebIDE is a **serverless web application**. There is no WebIDE application backend involved in normal local modeling operations.

The application runs in your browser and the modeling environment and workspace remain local to your machine.

This is different from web applications where the browser acts primarily as a front end and sends your content to a remote service for processing.

Remote services are only involved when you explicitly configure functionality that requires them, such as connecting to a shared enterprise Flexo instance.

# How does the WebIDE interact with my file system?

The WebIDE uses a **virtual file system** that is local to the user's machine.

Files in the workspace remain local and are not automatically uploaded or shared with other users or a remote WebIDE service.

# Where is the local Flexo repository stored?

The WebIDE includes a **local, in-browser Flexo instance**. Its model repository is local to the user's environment and is not a shared remote repository.

This local Flexo instance provides model persistence and identity management while allowing the WebIDE to operate without requiring a separately deployed Flexo server.

> **Note:** The exact browser persistence/storage mechanism is an implementation detail and may change. Applications should interact with the model through the provided interfaces rather than relying on the underlying storage representation.

# Can Flexo run locally rather than connecting to a remote server?

Yes. A **local Flexo instance is included with the WebIDE** and runs in the user's browser.

This allows an individual user to work with Flexo without deploying or connecting to a shared Flexo server.

For enterprise collaboration, the Enterprise Edition can optionally connect to a remote Flexo instance, enabling workflows such as cloning, pushing, and pulling shared models.

# Is Flexo required?

No. Git can be used for source-based model management without Flexo.

However, Flexo provides additional model repository capabilities, including persistence of model identities and graph-based model information. The WebIDE therefore supports a hybrid configuration-management approach in which **Git and Flexo work together**.

Every valid model can be automatically committed during editing, providing fine-grained ("micro-commit") model history while Flexo maintains the repository-level model representation.

# Can the WebIDE work with a repository other than Flexo?

Potentially. The architecture is intended to use standard SysML v2 APIs rather than make the IDE itself dependent on a particular repository implementation.

A different repository implementation could therefore potentially be integrated if it provides the required compatible APIs and semantics.

Flexo is the currently integrated model repository and provides functionality beyond basic Git-based storage.

# Could the WebIDE integrate with Teamwork Cloud?

Potentially, but this is **not currently a supported integration**.

The WebIDE is designed around the SysML v2 API and repository interfaces. If Teamwork Cloud, or an integration layer in front of it, exposes compatible APIs and the required model semantics, an integration could potentially be developed.

The current integrated solution uses Flexo/OpenMBEE together with Git.

# How are model UUIDs handled?

Flexo persists model identities, including UUIDs, as part of the repository representation.

The textual SysML v2 representation currently does not contain all of the information necessary to independently preserve UUID identity through arbitrary text operations. This is a limitation being addressed in ongoing SysML v2 standardization work.

For this reason, the WebIDE combines textual model management with repository-level identity management rather than relying exclusively on text files for model identity.

# Does Git contain the UUIDs as well as the SysML v2 text?

Currently, UUIDs are **not directly tracked in the SysML v2 textual representation**.

Git therefore primarily versions the textual model, while Flexo maintains repository-level model identities. The WebIDE combines the two mechanisms so that Git can provide familiar source configuration management while Flexo provides model-aware persistence.

# How does model versioning and diffing work?

The WebIDE uses a hybrid **Git + Flexo** configuration-management approach.

Git provides fine-grained version history of the textual SysML v2 model. Valid model states can be automatically committed while editing, providing a micro-commit history.

Because a purely textual diff is not always sufficient to understand semantic model changes, model-aware diff capabilities are also being developed. The WebIDE has an initial model diff capability, and integration with LieberLieber LemonTree is being investigated/developed for more advanced model comparison.

# Is the diagram generator based on Tom Sawyer?

The WebIDE includes an **in-house diagram generator**.

Tom Sawyer can also be used as an option for diagram generation where its automatic layout capabilities are desired.

# Can automatic detection of source changes be turned off?

User control over automatic source-change detection has been identified as a desired capability. If this option is not present in the current release, it is planned to be added.

# Can the WebIDE be deployed without an enterprise backend?

Yes.

There are two primary deployment approaches:

* **Hosted serverless WebIDE** — delivered as a web application with no WebIDE application backend.
* **Desktop installation** — installable locally for environments where a browser-hosted deployment is not appropriate.

A shared backend is only required for capabilities that inherently require shared services, such as collaborative model repository access.