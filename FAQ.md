Q: This is a web interface — doesn't that mean our data goes to a server?
A: No. It's local to your browser — a serverless webapp with no server calls.

Q: How does it interact with the file system?
A: It uses a virtual file system that's local to the laptop. Everything stays local; nothing is shared.

Q: What about the Flexo integration — can we point Flexo to a local container?
A: Local Flexo runs in the browser, local to the user only — not shared. (In the enterprise edition, it can optionally connect to a remote, shared Flexo instance for collaboration — clone, push, pull models.)