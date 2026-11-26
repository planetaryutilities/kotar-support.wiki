New to Kotar? [Watch the 4-minute overview](https://youtu.be/BubWTDQcesU).

**Contents**

- [Major features](#major-features)
  1. [Kotari AI assistant](#1-kotari-ai-assistant)
  2. [Graphical editor overhaul](#2-graphical-editor-overhaul)
  3. [Cameo v1 to Kotar v2 migration](#3-cameo-v1-to-kotar-v2-migration)
  4. [Standard library browser](#4-standard-library-browser)
  5. [Documents](#5-documents)
  6. [Web app installs and works offline](#6-web-app-installs-and-works-offline)
  7. [Kotar Desktop app](#7-kotar-desktop-app)
- [Minor features](#minor-features)
- [Bug fixes](#bug-fixes)
- [Performance](#performance)

## Major features

Seven headline features: an AI assistant, a rebuilt graphical editor, Cameo migration, a library browser, documents, offline install and a desktop app.

### 1. Kotari AI assistant

- **A chat that keeps your context.** Kotari has its own tab, with conversations saved per workspace. Fork, rename, resume or export any session.

  ![Asking Kotari to explain a model, with elements shown as clickable chips](images/whats-new-1.2/kotari-chat.gif)
- **Review every change before it lands.** Kotari's edits arrive as a changeset grouped by model element. Apply all of it or just part, discard it, or undo it later.

  ![Asking Kotari to add an enum value, then applying the staged change to the model](images/whats-new-1.2/kotari-edit-model.gif)
- **Ask in place.** Open an inline chat right in the editor, then accept or discard its edit on the spot.
- **Point at your model.** Answers show model elements as clickable chips, and typing `#` in the message box completes element references.
- **Pick the model and effort level,** with built-in skills, memory and a usage tracking.
- **Quick Fixes.** Kotari's lint fixes appear in Quick Fix menus, and you can hand it a text selection, a finding or diagram elements to work on.
- **Safe scripting.** Scripts Kotari writes are type-checked and run in a locked-down sandbox.
- **Use Kotari's tools from other AI clients.** They're available over MCP, and on desktop through a local endpoint.
- **Bring your own provider key,** and set a personal budget.

### 2. Graphical editor overhaul

- **Palette:** create elements straight from the canvas with the quick palette, or right-click the diagram for the full create menu.

  ![Creating a package and a part from the canvas palette](images/whats-new-1.2/palette.gif)
- **Element editing:**
  - Copy, paste and duplicate elements.

    ![Duplicating a part from the right-click menu](images/whats-new-1.2/duplicate.gif)
  - Edit lists and enum values in their own editors.
  - Add ports and nested attributes inline, right on the card.

    ![Adding a part, then a port and an attribute with a value, inline](images/whats-new-1.2/ports-attributes.gif)
  - Redefine nested features.
- **Hide, show and pin:** shape the diagram around what matters. Hide or show children and grandchildren, and pin elements so they stay where you put them.

  ![Hiding an element and showing it again](images/whats-new-1.2/hide-show.gif)
- **Auto layout:** arrange the diagram automatically, and switch between vertical and horizontal layouts.

  ![Switching between horizontal and vertical auto layout](images/whats-new-1.2/auto-layout.gif)
- **Element icons:** a refreshed icon for each element type.
- **Outline:** drag elements from the Outline onto the canvas.
- **Connections:** drag from an element's connect handle to another element to create a relationship. Drop it on empty space to create the target element too.
- **Semantic zoom:** as you zoom out, elements fold their contents so names stay readable.

  ![Zooming in and out with semantic zoom](images/whats-new-1.2/semantic-zoom.gif)
- **Comments:** comments and docs appear as sticky notes on the diagram, with a toggle to show or hide them.
- **Validation:** findings show in both the text and diagram editors, with details on what's wrong.
- **Custom views:** load a view defined in your model into the diagram editor.

  ![Loading a view defined in the model into the diagram](images/whats-new-1.2/custom-view.gif)

### 3. Cameo v1 to Kotar v2 migration

▶ Video: [Selective, AI-assisted migration from SysML v1 to v2](https://youtu.be/b5e3GQ7dUZU) · [Full feature list](https://github.com/planetaryutilities/kotar-support/wiki/Selective,-AI%E2%80%90Assisted-SysML-v1-to-SysML-v2-Migration-with-Kotar-&-Kotari)

- **Migrate only what you need.** Pick packages, elements or diagram symbols in Cameo, and Kotar brings along the dependencies they need.
- **Explore the v1 model in plain language.** Ask Kotari to find and explain content before you migrate it.
- **Connect to Cameo your way:** to a running Cameo from the browser or from desktop, or import saved `.mdzip`, `.xmi`, `.xml` or `.uml` files without opening Cameo. Supports Cameo 2022x and 2024x.
- **What converts:** blocks, parts, types, multiplicities, inheritance, ports, connectors, requirements and references across packages.
- **Check the results.** The generated SysML v2 is checked by the kernel. A migration report shows what was converted, approximated or skipped. Nothing applies until you accept it.
- **Traceable updates.** Every element links back to its Cameo source. Running the migration again picks up renames and moves, and flags conflicts with edits you made since.
- Kotari can also create packages, blocks and properties in Cameo, with your approval each time.
- Covers the SysML v1 constructs implemented so far. Conversion isn't guaranteed lossless, and diagrams, layouts and custom profiles aren't carried over. [Details](https://github.com/planetaryutilities/kotar-support/wiki/Selective,-AI%E2%80%90Assisted-SysML-v1-to-SysML-v2-Migration-with-Kotar-&-Kotari).

### 4. Standard library browser

- **Browse the standard library.** It appears as a read-only Kotar Libraries tree in the Explorer.

  ![Opening a standard library file from the Kotar Libraries tree](images/whats-new-1.2/library-browser.gif)
- **Search it, or leave it out.** A toggle in Search includes or excludes the library.

### 5. Documents

- **Write documents with elements from your model.** Author in Markdown and pull in elements and values from the live model.

  ![A documentation site whose values are read live from the model, beside the model's source](images/whats-new-1.2/document-site.png)
- **Edit the model from the document.** Edit components change model values in place.

  ![Editing a value in the document updates the textual model, and editing the model updates the document](images/whats-new-1.2/document-edit.gif)
- **Changes are staged.** Review them and apply them when you're ready.

### 6. Web app installs and works offline

- **Install Kotar as an app** from your browser, with its own window and icon.
- **Keep working offline.** Once installed, it opens without a connection.

### 7. Kotar Desktop app

▶ Video: [Using the SysML v2 API with OpenMBEE Flexo in Kotar Desktop](https://youtu.be/j4HgtYPaakg)

- A native desktop app, with Windows and macOS builds.
- **The SysML v2 standard API is built in.** Desktop runs a local Flexo server, so Python notebooks and other tools can read your model through the standard REST API. Copy the address and token from Kotar to connect.
- **Change your model from code.** Edit values in a notebook, commit them to Flexo, then review the diff in Kotar and apply it.
- **Your model history is saved to Flexo.** Edits are committed to an autosave branch automatically, and you can promote them to the main branch when they're ready.
- **You review changes before they land.** Changes made outside Kotar show up as a text diff, and you apply them to your workspace.
- Each workspace shows which Flexo project it belongs to. You can push to a shared Flexo server later to work with others.
- Try it: [example notebook](https://github.com/planetaryutilities/kotar-support/blob/main/examples/local-flexo-api/notebooks/basic_usage.ipynb).

## Minor features

Smaller additions, numbered on from the major features.

8. Find usages and references in the textual notation
9. Quick fix to turn off a lint rule for one line.
10. Clean up unused imports.
11. Connect to a local Sysand package index.
12. Improved version history.
13. Import a payload file by right-clicking it in the Explorer.
14. The terminal gains about 50 Unix commands (find, tree, ps, man, column, iconv, time, and more).
15. A live services Mesh view showing the service stack and its traffic.
16. Widget improvements across the app.
17. A light/dark mode toggle.
18. Validation for requirement satisfy evaluations.
19. Easier workspace navigation: workspaces now live in the title bar menu.
20. Improved autocomplete.

## Bug fixes

Fixes across the app make Kotar more reliable day to day.

- **Evaluation:** calculations, constraints and units behave the way you expect.
- **Documents:** values resolve reliably and stay up to date.
- **Git and Flexo:** cloning, pushing and commit history are smoother and more consistent.
- **Diagrams:** fixes to zooming, menus, editing and export.
- **Security and sign-in:** updated dependencies and more dependable sign-in.

## Performance

Kotar starts faster, responds faster and does more with less.

- **Faster startup:** features load when you need them, not before.
- **Snappier editing:** analysis keeps up as you type, and findings appear sooner.
- **Lighter downloads:** smaller files that stay cached.
- **Bigger models:** the kernel and Desktop's Flexo handle larger models more efficiently.
- **Less background work:** Kotar idles quietly when you're not using it.
