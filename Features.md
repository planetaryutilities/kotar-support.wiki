# Kotar Community vs. Enterprise

Kotar is a browser-based SysML v2 engineering environment available in two editions: **Community** and **Enterprise**.

- **Kotar Community** provides a complete SysML v2 engineering environment for individual engineers and teams, including modeling, validation, analysis, model-backed documents, local workspaces, version management, and Git-based collaboration.
- **Kotar Enterprise** includes all Community capabilities and adds advanced engineering automation, digital-thread traceability, coordinated version management, enterprise integration, and quality-controlled engineering workflows.

The primary distinction is between **engineering and collaboration** (Community) and **automation, traceability, and governance** (Enterprise).

## Feature Comparison

**Legend:**
- ✅ Included
- ◐ Basic functionality included; advanced capabilities available in Enterprise
- — Available only in Enterprise

### Core Modeling and Editing

| Feature | Community | Enterprise |
|---|:---:|:---:|
| Synchronized Editing of Textual / Graphical | ✅ | ✅ |
| Browser-Based SysML v2 Model Development and Integration | ✅ | ✅ |
| Serverless / Local Execution | ✅ | ✅ |
| Local File System Access | ✅ | ✅ |
| Engineering Workspaces | ✅ | ✅ |
| SysML v2 / KerML Text Editor | ✅ | ✅ |
| Diagnostics | ✅ | ✅ |
| Model Validation | ✅ | ✅ |
| Model Linting | ✅ | ✅ |
| Quick Fixes | ✅ | ✅ |
| SysML Formatting | ✅ | ✅ |
| Graphical Modeling | ✅ | ✅ |
| Model-Backed Documents | ✅ | ✅ |
| Model Tables and Relationship Matricies | ✅ | ✅ |
| Workspace Search | ✅ | ✅ |

### Analysis and Model Intelligence

| Feature | Community | Enterprise |
|---|:---:|:---:|
| Constraint Propagation | ✅ | ✅ |
| Requirement & Constraint Verification | ✅ | ✅ |
| Solver-Based Analysis | ✅ | ✅ |
| Unit-Aware Value Evaluation | ✅ | ✅ |
| Interactive REPL | ✅ | ✅ |
| Browser Terminal | ✅ | ✅ |
| SysML v2 CLI | ✅ | ✅ |
| Model Query & Inspection (incl. SPARQL) | ✅ | ✅ |
| Semantic Diff | ✅ | ✅ |
| Model-Aware Refactoring | ✅ | ✅ |
| Diagram Generation | ✅ | ✅ |

### Services and Integrations

| Feature | Community | Enterprise |
|---|:---:|:---:|
| Local Engineering Services | ◐ | ✅ |
| Service/API Interface | ◐ | ✅ |
| Flexo / MMS Integration | ✅ | ✅ |
| Remote Model Repository Access | ✅ | ✅ |

### Engineering Data and Transformations

| Feature | Community | Enterprise |
|---|:---:|:---:|
| SQLite Engineering Data | ✅ | ✅ |
| CSV / XLSX Data Interface | ✅ | ✅ |
| Data-to-Model Transformation | ◐ | ✅ |
| TypeScript Transformations | ◐ | ✅ |
| Transformation Review | ✅ | ✅ |
| Generated-Element Identification | ✅ | ✅ |
| Digital Thread Engine | ◐ | ✅ |
| Transformation Change Detection | — | ✅ |

### Version Management and Traceability

| Feature | Community | Enterprise |
|---|:---:|:---:|
| Automatic Workspace Revision History | ✅ | ✅ |
| Non-Destructive Revision Restore | ✅ | ✅ |
| Autosave Git History | ◐ | ✅ |
| Git / Flexo Traceability | — | ✅ |
| Model Quality Gates | — | ✅ |
| External Tool Compatibility | ✅ | ✅ |
| Git Integration | ✅ | ✅ |
| Public Remote GitHub / GitLab Repositories | ✅ | ✅ |
| Private Remote GitHub / GitLab Repositories | — | ✅ |

### Deployment

| Feature | Community | Enterprise |
|---|:---:|:---:|
| Hosted and Desktop Deployment | ◐ | ✅ |

### AI Integration

| Feature | Community | Enterprise |
|---|:---:|:---:|
| AI Integration (Kotari) | — | ✅ |

### Security and Assurance

| Feature | Community | Enterprise |
|---|:---:|:---:|
| Hardened Container Images (non-root, read-only filesystem, minimal runtime) | — | ✅ |
| Vulnerability-Scanned Releases (no fixable high or critical findings at release) | ✅ | ✅ |
| Software Bill of Materials (SBOM) per Release | — | ✅ |
| Signed Container Images with Offline Verification | — | ✅ |
| Vulnerability Disclosure Policy and Published Security Advisories | — | ✅ |
| Air-Gapped Operation | — | ✅ |
| Hardened Kubernetes Deployment | — | ✅ |
| Single Sign-On (OIDC) with Group-Based Access Control | — | ✅ |
| Authentication Audit Events (sign-in, denial, sign-out) | — | ✅ |
| Private Registry Distribution | — | ✅ |
| Organization-Supplied AI Provider (prompts go only to your configured provider and are not stored) | — | ✅ |

**Data handling:** In self-hosted deployments, models stay in your environment: in the browser, local folders, and your own Git server. Kotar does not send model data to Planetary Utilities. If Kotari is enabled, prompts go only to the model provider your organization configures.

## Differences in Advanced Capabilities

Some capabilities are available in both editions, with additional functionality in Enterprise.

| Capability | Community | Enterprise |
|---|---|---|
| **Local Engineering Services** | Basic local engineering services and standard model integration. | Advanced service configurations, integrations, and enterprise deployment support. |
| **Service/API Interface** | Basic API requests and local service inspection. | Advanced API workflows, service orchestration, and diagnostics. |
| **Data-to-Model Transformation** | Manual transformations from CSV and SQLite data. | Repeatable and automated transformations across engineering data sources. |
| **TypeScript Transformations** | Authoring and execution of model-aware transformation scripts. | Managed transformation pipelines, reusable workflows, and advanced integration. |
| **Digital Thread** | Basic model provenance through Git and transformation diffs. | Full source-to-model lineage, transformation provenance, source digests, and change tracking. |
| **Transformation Change Detection** | Manual review and execution of transformations. | Automatic identification of changed dependencies and outdated generated model content. |
| **Shadow Git History** | Local automatic workspace revision history. | Remote persistence and synchronization of fine-grained workspace history. |
| **Git / Flexo Traceability** | Independent Git and Flexo operations. | Explicit correspondence between Git workspace commits and authoritative Flexo model commits. |
| **Model Quality Gates** | Manual validation and commit workflows. | Automated quality-based model promotion and verification workflows. |
| **Deployment** | Hosted browser application and standard local deployment. | Enterprise-specific offline, on-premises, controlled, and supported deployments. |
| **AI Integration (Kotari)** | Not available. | AI-assisted engineering capabilities through Kotari, integrated with the Kotar modeling environment. |
| **Remote GitHub / GitLab Access** | Access to public remote GitHub and GitLab repositories. | Access to public and private remote GitHub and GitLab repositories, including authenticated repository operations. |

## Enterprise Engineering Workflows

**Kotar Enterprise** includes all Community capabilities and adds AI-assisted engineering through Kotari, access to private GitHub/GitLab repositories, advanced engineering automation, digital-thread traceability, coordinated version management, enterprise integration, and quality-controlled engineering workflows.

A representative Enterprise workflow includes:

1. **Import Engineering Data** — Connect to engineering data sources, including CSV, SQL, and model repositories.
2. **Generate Model Content** — Apply model-aware transformations to generate SysML v2 model elements.
3. **Maintain Digital Thread Traceability** — Track relationships between generated model elements, source data, transformation logic, and source versions.
4. **Detect Changes** — Identify changes in source data or transformation logic that may require model regeneration.
5. **Review Generated Changes** — Inspect semantic differences, validation results, and lint findings before accepting generated content.
6. **Validate and Verify** — Execute model validation, constraint analysis, and requirement verification.
7. **Enforce Quality Gates** — Promote model states only when defined quality and verification criteria are satisfied.
8. **Synchronize Git and Flexo** — Associate complete engineering workspace revisions with authoritative model commits.
9. **Preserve Engineering History** — Maintain traceability across workspace revisions, model changes, transformations, and engineering data.

## Enterprise Licensing and Operational Capabilities

The following capabilities are proposed as additional Enterprise differentiators and may be introduced as the product evolves.

| Capability | Community | Enterprise |
|---|:---:|:---:|
| Enterprise License Management | — | ✅ |
| Offline / Air-Gapped License Activation | — | ✅ |
| Enterprise Identity Integration (OIDC/SSO) | ◐ | ✅ |
| Anonymous Usage Analytics and Local Export | — | ✅ |
| Enterprise Configuration and Deployment Policies | — | ✅ |
| Priority Support and Defined Response Commitments | — | ✅ |
| Long-Term Supported Releases | — | ✅ |

## Choosing an Edition

### Kotar Community

**Best suited for:**
- Individual systems engineers
- Small engineering teams
- Research and education
- Open-source development
- SysML v2 modeling and validation
- Local engineering workspaces
- Git-based collaboration
- Standard model repository integration

Community provides the core capabilities required to create, edit, analyze, validate, and manage SysML v2 engineering models.

### Kotar Enterprise

**Best suited for:**
- Organizations managing complex engineering workflows
- Teams integrating multiple engineering data sources
- Engineering environments requiring end-to-end traceability
- Automated model generation and verification
- Coordinated Git and Flexo version management
- Quality-controlled model promotion
- Enterprise deployment and integration requirements
- Organizations requiring commercial support and licensing

Enterprise extends Community with advanced automation, integration, traceability, and governance capabilities.

---

**Note:** This comparison represents a proposed edition allocation. Feature availability and licensing terms should be confirmed against the applicable Kotar release and license agreement before publication.