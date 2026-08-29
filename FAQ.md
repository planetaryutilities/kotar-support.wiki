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