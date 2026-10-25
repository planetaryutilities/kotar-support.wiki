**Available in Kotar 1.2**

## Selective, AI-Assisted SysML v1 to SysML v2 Migration with Kotar & Kotari

**Preserve engineering knowledge. Reduce legacy complexity. Build better models.**

Kotar and Kotari enable engineers to selectively transform valuable engineering knowledge from existing Cameo SysML v1 models into refined SysML v2 representations.

Rather than converting entire models as-is, the integration supports a more flexible, AI-assisted migration approach: **explore existing models, identify valuable content, select what matters, and progressively transform it into SysML v2.**

Part of the Starforge ecosystem, this integration complements existing Cameo workflows, allowing engineering teams to leverage their modeling investments while adopting SysML v2 at their own pace.

### Key Capabilities

- **AI-assisted model exploration** – Use natural language through Kotari to navigate Cameo models, understand their structure and relationships, and identify valuable engineering content.

- **Selective SysML v1 to v2 transformation** – Choose specific packages, model elements, and relationships for targeted migration instead of converting entire models.

- **Model restructuring and refinement** – Use selective migration as an opportunity to simplify existing structures, reduce unnecessary complexity, and develop cleaner, more purposeful SysML v2 models.

- **Incremental model migration** – Progressively transform selected portions of existing models, allowing engineers to refine and extend their SysML v2 representations over time.

- **Traceability and change management** – Maintain provenance between original Cameo elements and their SysML v2 counterparts, supporting traceable updates and conflict detection.

- **Model validation and review** – Validate generated SysML v2 models through semantic checks, review transformation reports, and approve changes before incorporating them into the destination model.

- **AI-assisted model creation** – Create supported packages, blocks, and properties in Cameo through guided, approval-based operations.

### Beyond Model Conversion

**SysML v2 migration is an opportunity to improve engineering models, not simply translate them.**

By combining AI-assisted exploration, selective semantic transformation, model validation, and traceable updates, Kotar and Kotari help engineering teams transform valuable knowledge from existing SysML v1 models into more focused, maintainable, and reusable SysML v2 models.

**Select what matters. Transform what adds value. Refine as you go.**

**Technologies:** Kotar, Kotari, Cameo, SysML v2, MBSE

## Available Features and User Benefits

| Feature | User benefit |
| --- | --- |
| **AI-assisted model exploration** | Use natural language through Kotari to explore existing Cameo projects, understand model structures, inspect elements and relationships, and identify valuable engineering knowledge for migration. |
| **Context-aware model selection** | Select packages, elements, or diagram symbols directly in Cameo and use them as explicit starting points for exploration and transformation, while distinguishing Cameo's selection from Kotar's own editor state. |
| **Seamless Cameo integration** | Connect Kotar and Kotari to an active Cameo project through a locally approved browser connection, enabling engineers to work with their existing modeling environment and investments. |
| **Desktop integration** | Access the same curated exploration, selection, and migration capabilities through the desktop host's native adapter. |
| **Selective SysML v1 → v2 migration** | Choose valuable parts of existing SysML v1 models and progressively transform supported elements and their required dependencies into SysML v2, without migrating the entire model. |
| **Saved-model migration** | Import supported `.mdzip`, `.xmi`, `.xml`, and `.uml` files for selective transformation without requiring an active Cameo connection. |
| **Semantic model transformation** | Transform supported blocks, parts, types, multiplicities, inheritance, ports, connectors, requirements, and cross-package references while preserving relevant engineering meaning. |
| **Model restructuring and refinement** | Use selective migration to reorganize model content, reduce unnecessary complexity, and progressively establish cleaner SysML v2 representations rather than reproducing legacy structures unchanged. |
| **Kernel-backed model validation** | Validate generated SysML v2 models using parsing, resolution, and semantic checks to identify issues early and support model quality improvements. |
| **Transparent migration reporting** | Understand what was successfully transformed, approximated, skipped, or remains unmapped, with explanatory notes to guide further refinement. |
| **Review before application** | Inspect generated SysML v2 changes in a staged workspace and explicitly accept or discard them, keeping engineers in control of the resulting model. |
| **Source-to-destination traceability** | Maintain provenance between original Cameo elements and generated SysML v2 elements, including source identifiers, transformation scope, converter information, and accepted baselines. |
| **Incremental model evolution** | Revisit previously migrated content, recognize supported renames and moves, and preview updates against the accepted baseline and current SysML v2 model without starting over. |
| **Conflict detection and change protection** | Identify destination modifications, ambiguous mappings, changes in migration scope, and outdated update plans before applying changes, protecting previously refined SysML v2 content. |
| **Verifiable migration history** | Preserve compact, reconstructible transformation metadata and hashes to support reproducibility, traceability, and review without unnecessary duplication. |
| **AI-assisted Cameo model creation** | Use Kotari to prepare the creation of supported packages, blocks, and typed properties in Cameo, with explicit local approval before changes are applied. |
| **Automated migration regression testing** | Verify supported structural transformations, incremental update safeguards, and provenance metadata through repeatable tests, including supplied Cameo 2024x and 2022x models, without requiring LLM API calls. |

## Key Message

**Select what matters. Transform what adds value. Refine as you go.**

Kotar and Kotari enable engineers to approach SysML v2 migration as an opportunity to improve their models, not merely translate them.

Through AI-assisted exploration, selective transformation, semantic validation, and traceable incremental updates, engineering teams can preserve valuable knowledge from existing Cameo models while progressively developing cleaner, more purposeful SysML v2 representations.

### Scope and Validation

The integration supports selective transformation of currently implemented SysML v1 constructs and relationships. Migration results remain subject to engineering review and validation.

Model restructuring and refinement are enabled through selective migration and user-guided workflows rather than automatic correction of modeling practices. Transformation reports and semantic checks help engineers assess the resulting SysML v2 models.

While model transformation can execute locally, AI-assisted capabilities may require connectivity to external LLM services.

## Disclaimer

The Cameo–SysML v2 integration provides AI-assisted model migration, creation, and update capabilities within the currently supported scope. It does not guarantee lossless conversion, certified semantic equivalence, or complete preservation of diagrams, layouts, and custom profiles.

Bidirectional operations are supported only for implemented capabilities and do not constitute full bidirectional synchronization. Updates may require user review and intervention; conflicts are not automatically resolved.

Kotari exposes selected integration capabilities rather than every endpoint of the underlying bridge. While model conversion can execute locally, the overall AI-assisted workflow may require network connectivity and access to external LLM services.

**Users should validate migrated or modified models for correctness, completeness, and suitability for their intended engineering use.**