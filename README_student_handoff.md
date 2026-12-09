# Orthopedic Knowledge & Decision Support

A student-built prototype for organizing, searching, and connecting orthopedic and musculoskeletal (MSK) knowledge.

This repository brings together an orthopedic information hub, a source-search and retrieval system, a Knowledge Object (KO) library and generator, an OrthoBot question-answering interface, and an experimental knowledge-network view. It is intended as a foundation that future student teams can understand, evaluate, improve, and extend—not as a clinically validated medical product.

> **Important:** This project provides educational information only. It is not a medical device, does not diagnose conditions, and must not be used to make individual treatment decisions. Users should discuss personal medical questions with a qualified healthcare professional. Content and workflows require appropriate clinical and subject-matter review before any real-world use.

---

## 1. Why this project exists

The project originated from work with the NSF IMPACT Engine at Indiana University, an initiative focused on musculoskeletal health and its partner ecosystem. The initial vision was an internal, centralized resource—a specialized knowledge hub for orthopedic/MSK information, similar in spirit to a focused compendium—where users could find information that is currently distributed across many sources and organizations.

The long-term idea is to make orthopedic knowledge easier to:

- **Find:** search across patient education, research, textbooks, guidelines, and other approved sources.
- **Understand:** present relevant information in a usable, organized form.
- **Connect:** show how conditions, anatomy, tests, treatments, procedures, devices, providers, outcomes, and rehabilitation relate to one another.
- **Maintain:** add new sources and topics through repeatable ingestion, drafting, review, and publishing workflows.
- **Reuse:** provide structured information that can support search, discovery, analysis, and future applications.

The original project discussions emphasized working toward a connected resource rather than building unrelated tools. The intended relationship is:

1. Source materials provide evidence.
2. Knowledge Objects summarize one topic and cite that evidence.
3. Relationships connect Knowledge Objects into pathways and a broader knowledge network.
4. Search and OrthoBot help users retrieve relevant material.
5. The website provides an interface for browsing, searching, and discovering the connections.

The repository now contains an integrated prototype of several of these pieces. It does **not** yet represent a complete production implementation of the original vision or a live IMPACT partner-data platform.

## 2. What is in the repository now?

The application is a Python/Flask web app. It combines two related work areas:

### A. OrthoInfo Hub and source search

The Hub is the general entry point for exploring the available orthopedic information. The search/retrieval side includes:

- A curated dataset of public orthopedic and patient-education information.
- Topic browsing and source pages.
- Search using keyword/BM25, semantic, or hybrid retrieval (depending on installed optional dependencies and configuration).
- An OrthoBot endpoint that returns retrieved passages and associated Knowledge Objects.
- An optional AI-generated answer grounded in retrieved passages.

The current shipped dataset is `v2026-10-26`. The README and configuration should be checked before assuming a different dataset is present. Raw source downloads are not included in the repository; the app can run using the processed dataset already committed.

### B. Knowledge Object (KO) Portal

The KO Portal is available under `/ko`. A **Knowledge Object** is a structured, source-backed note about one orthopedic topic—for example, a condition, anatomical structure, diagnostic test, treatment, procedure, device, or outcome measure.

KOs are intended to be small, reviewable units of knowledge rather than long, unstructured documents. They include source markers (such as `[S1]`) and links to related topic IDs. The Markdown KO files are the source of truth.

The portal includes:

| Area | Purpose |
|---|---|
| What is a KO? | Explains the KO concept and structure |
| KO Generator | Guided workflow to create a KO from source material, using an AI draft or an empty template |
| KO Library | Browse, read, search, edit, import, export, and manage KOs |
| Topics | Registry of known topics and their KO identifiers |
| Sources | Catalog of source providers and the sources associated with KOs |
| KO OrthoBot | Search and ask questions using the KO library |
| Discovery Network | Experimental interactive view of KO topics and their relationships |
| Pipeline | Fetch source articles and prepare KO drafts |
| Review | Human review of generated drafts and uploaded data batches |
| Data Skeleton | Prototype data model and workflow for structured partner/research data |

The repository currently contains approximately 53 KO Markdown files across several specialties. Treat their review status as authoritative: a draft is not the same as a team-checked or clinician-reviewed resource.

### C. Discovery Network and relationship model

The `/ko/network` page visualizes the relationships declared in the KO files and topic registry. It currently builds its graph from local files when requested; it is **not currently backed by Neo4j**.

The network is intended to support exploration such as:

- What is related to a condition?
- Which diagnostic tests, treatments, procedures, devices, or outcomes connect to it?
- What does a possible care or knowledge journey look like?
- Where are there missing topics or relationships?

The November 6, 2026 meeting direction was to start with small, focused domains or pathways, map their connected concepts, and expand only as those relationships become clear. Examples discussed included an injury-to-treatment-to-rehabilitation pathway and a spinal-problem knowledge area. Neo4j was discussed as a possible way to represent and query these connections, not as a requirement for every part of the application.

### D. Data Skeleton

The Data Skeleton is an early structure for future partner or rehabilitation-related data. It demonstrates a model → upload → automated checks → human review → summaries/network workflow. The current repository includes a rehabilitation-oriented model and synthetic example records.

**There is no real IMPACT partner dataset included.** The meeting notes repeatedly identify access to sponsor-provided data as a dependency. Until a data agreement and actual data are provided, students should use public sources and synthetic data only.

---

## 3. Quick start

### Requirements

- Python 3.11 or newer
- Git
- Optional: Docker, if you prefer to run the container
- Optional: an AI provider API key, if you want to use AI drafting or AI-generated answers

### Clone and install

```bash
git clone https://github.com/asnyder44/Orthopedic-Knowledge-Decision-Support.git
cd Orthopedic-Knowledge-Decision-Support
git switch Ortho-Agent

python -m venv .venv
```

Activate the virtual environment:

**macOS / Linux**
```bash
source .venv/bin/activate
```

**Windows PowerShell**
```powershell
.venv\Scripts\Activate.ps1
```

Install the project and development/test dependencies:

```bash
python -m pip install --upgrade pip
pip install -e ".[dev]"
```

Run the application:

```bash
orthoinfo serve
```

Open:

- Main Hub: <http://127.0.0.1:5000/>
- Source library: <http://127.0.0.1:5000/library>
- KO Portal: <http://127.0.0.1:5000/ko/>
- Discovery Network: <http://127.0.0.1:5000/ko/network>
- KO OrthoBot: <http://127.0.0.1:5000/ko/orthobot>

Stop the server with `Ctrl+C`.

If the `orthoinfo` command is not found, first confirm that the virtual environment is active and that `pip install -e ".[dev]"` completed successfully. You can also run the package module entry point:

```bash
python -m orthoinfo serve
```

### Optional environment configuration

The project works without AI credentials. To enable AI-powered KO drafting and AI answers:

1. Copy `.env.example` to `.env`.
2. Add the appropriate provider key.
3. Keep `.env` out of Git. Never commit API keys or other credentials.

```bash
cp .env.example .env
```

The project supports Anthropic/Claude and OpenAI-compatible providers; a local Ollama model can also be configured. See `.env.example` for the current variable names and examples. A ChatGPT subscription does **not** provide an OpenAI API key.

AI features are optional. Without a configured key, students can still browse and edit existing KOs, use non-AI search, validate data, and create empty KO templates.

### Optional semantic search

The KO Portal's meaning-based search can use the `ko-semantic` extra:

```bash
pip install -e ".[ko-semantic]"
```

This downloads an embedding model the first time it is used. The broader OrthoInfo source-library semantic search has a separate optional dependency:

```bash
pip install -e ".[semantic]"
```

If these dependencies are not installed, use keyword search or configure the available fallback. Check `.env.example` and `pyproject.toml` for the current settings.

---

## 4. How to use the application

### Explore the Hub

Start at `/`. Use the Hub and library pages to browse the available patient-education topics and search the processed source collection. The search interface retrieves relevant source passages; it should not be treated as a diagnostic or treatment recommendation tool.

The command line can also be used to test search:

```bash
orthoinfo search "why do my fingers go numb"
```

Useful commands:

```bash
orthoinfo --help
orthoinfo collect --help
orthoinfo build --help
orthoinfo evaluate --help
```

The `collect` and `build` commands rebuild the OrthoInfo source dataset. Raw downloads are not shipped, and rebuilding fetches data again from external providers; results may differ from the committed processed dataset.

### Browse and create Knowledge Objects

Open `/ko/` and read the KO introduction before editing anything.

A typical KO workflow is:

1. **Choose a topic.** Use an existing topic in the registry or add a new one.
2. **Gather sources.** Use the source catalog, collected source packs, or approved source documents.
3. **Generate a draft.** Use the Generator's AI option if credentials are configured, or create an empty template.
4. **Verify every claim.** Read the cited source material. Do not assume an AI-generated draft is correct.
5. **Check the structure.** Confirm the KO ID, specialty, topic type, source markers, and relationship targets.
6. **Save and validate.** Use the portal checks and run the command-line validator.
7. **Review status.** A person must make the review decision. AI generation does not make a KO reviewed or approved.

Useful commands:

```bash
okds validate
okds list
okds build-json
okds ask "What is carpal tunnel syndrome?"
```

The KO schema, allowed relationship vocabulary, and generator prompts are in `src/okds/schema/`, `src/okds/prompts/`, and `docs/ko/`. Follow those definitions rather than inventing new fields or relationship labels.

### Collect candidate sources

The KO source collector searches supported open-access and public-information providers. For example:

```bash
okds collect "trigger finger" --alt "stenosing tenosynovitis"
okds collect-topics
okds sources show KO-FOOT-COND-002 -v
```

Collection results are candidates, not automatically approved evidence. Check the source's relevance, publication details, full text availability, licence, and suitability for the intended audience. Respect each source's `permitted_use` field and provider terms. Do not bypass paywalls or copy copyrighted full text without permission.

### Run the KO pipeline and review queue

The pipeline has two main jobs:

- **Fetch:** find candidate source articles for topics that do not yet have a KO and place eligible material in the article inbox.
- **Generate:** create a KO draft from sufficient source material (or an empty template if run without AI).

A human then reviews the draft and accepts or rejects it.

```bash
okds pipeline status
okds pipeline fetch
okds pipeline generate
okds pipeline generate --template
okds pipeline run
```

The Pipeline and Review pages provide a graphical way to inspect runs, drafts, sources, and decisions. Do not schedule automated collection or generation against a production environment until the team has reviewed source selection, API costs, licences, error handling, and the review process.

### Explore the network

Open `/ko/network`. The current visualization is generated from the KO Markdown and topic registry. To add meaningful connections:

- Add or update relationships in the relevant KO using valid target topic IDs and allowed relationship types.
- Ensure the target topic exists in the registry.
- Cite the source supporting the relationship when the KO format requires it.
- Run `okds validate` and inspect the network again.

The graph is a discovery aid, not proof that a relationship is clinically causal or appropriate.

### Work with the Data Skeleton

The Data Skeleton is a prototype for structured datasets; it is not a mechanism for uploading arbitrary real patient records. Useful commands include:

```bash
okds data model
okds data template out/
okds data sample out/ --patients 40
okds data check out/
```

The repository's sample data is synthetic. Do not upload identifiable patient information. Real patient-level or partner data requires explicit authorization, an appropriate data-use agreement, privacy/security review, and any required IRB or institutional approvals before it is collected or loaded.

---

## 5. Repository map

```text
.
├── config/                  # Scope, search, source and appointment-question settings
├── data/
│   ├── eval/                # Search evaluation questions
│   ├── kos/                 # Source-of-truth Knowledge Objects (Markdown)
│   ├── processed/           # Committed, processed OrthoInfo dataset
│   ├── registry.csv         # KO topic registry and identifiers
│   ├── sources/             # Source catalog, candidate results and source packs
│   ├── pipeline/            # Runtime article inbox, drafts and pipeline state
│   ├── records/             # Data Skeleton batches (runtime uploads are local/ignored)
│   └── build/               # Generated JSON and caches (mostly generated/ignored)
├── docs/
│   ├── ko/                  # KO guide, source guidance and generator references
│   ├── 01_problem_statement.md
│   ├── 02_scope_agreement.md
│   ├── 03_review_plan.md
│   ├── data_dictionary.md
│   ├── experiment_plan.md
│   └── ...                  # Evaluation, pilot and handoff documents
├── src/
│   ├── orthoinfo/           # Hub, source retrieval, assistant, Flask app and CLI
│   └── okds/                # KO schema, generator, search, network, pipeline and portal
├── tests/                   # Automated tests
├── index.html               # Hub landing page
├── pyproject.toml           # Dependencies and CLI entry points
├── .env.example             # Environment variable reference
└── Dockerfile               # Container deployment
```

### Where to start reading the code

| If you want to understand… | Start here |
|---|---|
| Overall web application and routes | `src/orthoinfo/app.py` |
| Hub retrieval and search | `src/orthoinfo/search.py`, `service.py`, `assistant.py` |
| KO format and parsing | `src/okds/ko.py`, `src/okds/schema/` |
| KO generation and AI provider calls | `src/okds/generator.py`, `src/okds/llm.py`, `src/okds/prompts/` |
| KO search and question answering | `src/okds/kindex.py`, `chatbot.py`, `semantic.py` |
| Relationship graph construction | `src/okds/network.py` |
| KO Portal pages and endpoints | `src/okds/web/` |
| Source collection and pipeline | `src/okds/collect.py`, `src/okds/pipeline/` |
| Current KO storage abstraction | `src/okds/storage.py` |
| Data Skeleton model and validation | `src/okds/records/`, `src/okds/datamodels/` |
| Configuration | `.env.example`, `config/`, `src/okds/config.py` |

---

## 6. Data, review, and safety rules

These rules are important for anyone extending the project:

1. **Preserve provenance.** Every factual statement in a KO should be traceable to a source. Keep source markers accurate.
2. **Do not treat generated content as approved.** AI output is a draft. A human must review it; clinical review is a separate and higher bar.
3. **Use the KO schema.** Keep IDs unique and valid, use registered topics, and use relationship types from the controlled vocabulary.
4. **Check source permissions.** A source being accessible online does not mean its full text can be copied, stored, or redistributed.
5. **Protect private data.** Do not commit secrets, API keys, patient data, partner-confidential files, or local runtime uploads.
6. **Keep the educational boundary visible.** Do not present the application as a clinical decision-maker.
7. **Evaluate before expanding.** Search relevance, abstention, citations, and generated answers need testing against reviewed questions and expert feedback.

The current project notes identify limitations in search abstention and the draft status of appointment-preparation questions. Read the existing evaluation and review documents before interpreting performance or enabling public AI answers. In particular, do not turn on public AI answers simply because an API key is available.

---

## 7. Tests and quality checks

Run the test suite after making changes:

```bash
pytest
```

Validate the KO library:

```bash
okds validate
```

For changes to search or the source dataset, also run the relevant evaluation workflow and inspect its output:

```bash
orthoinfo validate-questions
orthoinfo evaluate --split dev
```

Add or update tests when changing data validation, source handling, relationship construction, AI prompts, API routes, or storage behavior. Avoid changing a schema or prompt without checking the existing KO files and tests that depend on it.

---

## 8. Running with Docker

The repository includes a Dockerfile for a containerized deployment:

```bash
docker build -t orthopedic-knowledge .
docker run --rm -p 8000:8000 orthopedic-knowledge
```

Then open <http://127.0.0.1:8000/>.

For a hosted environment, configure secrets and persistent storage deliberately. The current Docker image runs the app, but the KO files and runtime data are not automatically durable if the container is replaced. The current README/code notes recommend mounting persistent storage for the KO files, source packs, and registry when hosting a team-editable copy.

Do not deploy a public editing instance without configuring authentication, a stable secret key, HTTPS/secure cookies, and an appropriate persistent data strategy. Review `.env.example` before deployment.

---

## 9. Recommended next steps for future student teams

The work should proceed incrementally. Meeting discussions favored focused, connected examples over attempting to model all of orthopedics at once.

### Priority 1 — Establish ownership, scope, and handoff

- Confirm who owns the repository, hosting account, API credentials, and project data.
- Confirm the intended audience and the specific problem the next student team is solving.
- Ask the sponsor whether partner-provided data is available, what it contains, and what permissions govern its use.
- Document decisions, assumptions, blockers, and changes in `docs/` so that future students do not have to reconstruct the project history.
- Keep a working demo and a known-good branch before making major changes.

### Priority 2 — Validate and improve the current experience

- Run the app locally and walk through each page.
- Identify broken, incomplete, duplicate, or confusing workflows.
- Review the existing KOs and their source links; prioritize human and, where appropriate, clinician review.
- Improve search evaluation with representative, reviewed questions and explicit answerable/unanswerable examples.
- Measure retrieval relevance, citation correctness, abstention behavior, usability, and AI answer grounding.
- Make the informational/not-medical-advice disclaimer prominent wherever users ask health questions.

### Priority 3 — Complete one end-to-end knowledge pathway

Choose one narrow area—for example, a hand condition or a spinal topic—and model its connected concepts:

- Anatomy and relevant structures
- Condition or injury
- Symptoms and clinical presentation
- Diagnostic tests
- Non-surgical and surgical treatments
- Devices or medications where relevant
- Providers and care settings
- Rehabilitation and recovery
- Outcomes and follow-up

Create or improve the relevant KOs, connect them with explicit and supported relationships, and demonstrate how a user moves from one concept to another. Only expand after the pathway is coherent and reviewed.

### Priority 4 — Integrate and evaluate the components

The intended workflow is for the KO library and its relationships to support discovery and retrieval, rather than leaving the Hub, KO Generator, and graph as disconnected features.

Potential work includes:

- Use KO metadata and relationships to improve search filters and result organization.
- Show relevant KOs alongside source passages in Hub search results.
- Make source provenance visible from search results, KOs, and network nodes.
- Compare keyword, semantic, and hybrid search on the same reviewed evaluation set.
- Evaluate whether AI-generated answers add value over showing retrieved passages alone.
- Add a user-facing journey or pathway view that is grounded in reviewed KOs.

### Priority 5 — Add a persistent external data store (future architecture option)

**The current implementation stores KOs as local Markdown files**, with generated JSON copies and source packs. The `KOStore` interface in `src/okds/storage.py` is an abstraction point, but the current implemented backend is local file storage. The S3 class is a placeholder and raises `NotImplementedError`; S3 is not ready to use. MongoDB is also mentioned in project configuration/comments as a possible future direction, but no production MongoDB backend is implemented in this branch.

A future team could evaluate an actual external database so multiple students or services can work with shared, durable data. This is an architectural option—not a prerequisite for improving the prototype.

Possible choices:

| Option | Could be useful for | Considerations |
|---|---|---|
| **PostgreSQL** | Structured KO metadata, topic registry, source records, review states, users, and relational links | Strong relational integrity and transactions; JSONB can hold flexible metadata; requires schema migrations and backups |
| **Neo4j** | Explicitly modeling and querying relationships among conditions, tests, treatments, procedures, devices, providers, and outcomes | Natural fit for multi-hop graph exploration and pathway queries; requires a clear graph schema and synchronization strategy |
| **MongoDB** | Document-oriented storage for KO records and evolving metadata | Flexible document model; relationship traversal and consistency need deliberate design |
| **Object storage (e.g., S3)** | Durable storage for source documents, exports, generated files, and backups | Not a substitute for a queryable relational or graph database; access control, encryption, retention, and backups matter |

A sensible design could use more than one store—for example, PostgreSQL for authoritative KO metadata and review workflow, Neo4j for graph traversal, and object storage for source files. However, avoid introducing multiple systems before there is a demonstrated need.

Before implementing an external database:

1. Define the canonical data model and decide which system owns each field.
2. Specify how KO IDs, source IDs, topic IDs, review status, and relationships map to database records.
3. Decide whether Markdown remains the authoring/export format or whether the database becomes the source of truth.
4. Implement a migration/import script from the existing Markdown KOs and registry.
5. Add automated tests for round-trip import/export, updates, deletes, duplicate IDs, and relationship integrity.
6. Add authentication, role-based permissions, backups, logging, and secret management.
7. Keep the local-file backend available for development and tests.
8. Update the network and search services to read through a shared repository/storage interface rather than directly reading files.

For Neo4j specifically, first settle the node labels, relationship types, properties, and evidence/provenance model. Then import a small reviewed pathway and test real questions against it. The current `/ko/network` graph can serve as a prototype/reference for the desired user experience, but it does not automatically imply that a Neo4j database exists.

### Priority 6 — Decide how real partner data will be handled

The original vision includes information from organizations in the MSK ecosystem. Before integrating any partner data, clarify:

- Who supplied it and who owns it?
- Is it public, licensed, confidential, or restricted?
- Can it be stored, transformed, summarized, or redistributed?
- Does it contain personal or patient information?
- What agreement, IRB determination, or institutional approval is required?
- Who is responsible for updating and correcting it?

Use public, properly licensed information and synthetic records until those questions are answered.

### Priority 7 — Prepare for sustainable hosting and handoff

- Confirm the approved IU hosting environment and repository location with the project sponsor/institution.
- Choose persistent storage before allowing shared editing.
- Configure production secrets outside source control.
- Set up automated tests and a repeatable deployment process.
- Document backup/restore and how to recover the project if a student account or server becomes unavailable.
- Provide a short demo, architecture diagram, known-issues list, and next-step plan at each handoff.

---

## 10. Project history and decisions to carry forward

The meeting notes provide useful context for future students:

- **September 28, 2026:** The initial goal was a centralized orthopedic/MSK knowledge resource that could bring together information from multiple organizations and make it searchable and connected.
- **October 19, 2026:** The team discussed parallel approaches: an AI/search experience and a more structured data/knowledge-object/graph approach. The lack of confirmed sponsor data was a major blocker, so public data was used for prototypes.
- **October 26, 2026:** The team discussed integrating the Hub, KO Generator, front end, domain/flow research, and a possible Neo4j schema. A clearer homepage and a visible educational disclaimer were identified as useful improvements.
- **November 6, 2026:** The team agreed to focus on small, connected orthopedic domains or pathways, connect search with the KO Generator, and consider graph visualization as a user-facing discovery feature. Neo4j was a possible implementation, not a fixed requirement.
- **December 7, 2026:** The team discussed preparing a README and determining where the repository should be hosted, including the possibility of IU servers. Hosting ownership and the final destination still need confirmation.

These notes describe the direction and rationale; the code in the current branch is the source of truth for what is actually implemented. Some meeting goals remain future work.

---

## 11. Before you finish your semester

A good student handoff should leave the next team with:

- A clean, working branch and reproducible setup instructions.
- A short description of what was implemented and what was not.
- A list of changed files and any schema/database migrations.
- Updated tests and evaluation results.
- A list of known bugs, limitations, and unresolved decisions.
- The status of sponsor data access, hosting, API credentials, and approvals—without including secrets.
- A demo or screenshots of the current workflow.
- A prioritized next-step list with enough detail for another team to begin.

**The most important principle:** keep the project connected to a clear user problem. The Hub, KOs, search, OrthoBot, data pipeline, and graph should reinforce one another as parts of a coherent orthopedic knowledge resource—not become separate prototypes with no shared data model or purpose.
