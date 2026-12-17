# Technology stack and design decisions

## 1. Product overview

The main goal is to compare related work and give AI tools structured evidence they can trace back to papers.

## 2. Design priorities

Reviewing related work took too much manual effort. A collection of summaries made it hard to see where two papers differed. The primary question is what changed across methods, datasets, claims and limitations. Exploring connections visually is a secondary use.

**Structure papers at ingestion.** Comparing papers along common dimensions was a goal from the start. For example, two studies can use the same dataset but different methods. Recording methods, datasets and limitations separately lets a reader hold the dataset constant and examine the differences. Starting from a shared method reverses the question. Which datasets did each study test it on?

**Keep the graph local.** Kuzu makes it possible to store and query the graph on the user's machine. Model execution is a separate choice. A hosted extractor receives paper content, and a connected AI client may send retrieved passages to its provider.

**Use the reader's existing AI client.** MCP lets the client ask for a comparison and retrieve evidence on demand. The goal is to spend fewer input tokens on repeated questions about the same papers. Initial extraction still has a cost, and actual savings depend on the size of the returned records.

## 3. Technology stack

| Technology | Role in the review workflow |
| --- | --- |
| Python, PyMuPDF | Read PDF pages and preserve the page references needed to check evidence. |
| OpenAI, Anthropic, Gemini, Ollama | Let each user choose the model that extracts structured records. |
| Pydantic | Check that extracted records follow a common schema across providers. |
| Kuzu | Store and query the paper graph locally without running a separate database server. |
| Neo4j | Support deployments that use a separate graph database service. |
| Keyword search, embeddings, reciprocal rank fusion (RRF) | Combine matches on specific terms with semantically related candidates. |
| MCP | Let the user's existing AI client request selected comparisons and evidence, reducing the need to resend full PDFs. |
| Typer, FastAPI | Run indexing from the CLI and expose the background service over HTTP. |
| Zotero | Bring existing library entries into the indexing workflow. |
| TypeScript, React, Three.js | Explore paper relationships in an optional visual interface. |

## 4. Implementation and trade-offs

### A comparison from the AI client

Suppose a reader asks, “These papers use the same dataset. How do their methods differ, and which limitations do the authors acknowledge?”

1. Use `search_papers` to find candidate IDs by dataset name or research topic.
2. Call `compare_papers` with the selected IDs. The [query layer](../src/litgraph/query/paper_finder.py) returns [structured rows](../src/litgraph/query/comparison.py) and a Markdown table. Check `missing_ids` and confirm that the dataset column matches before comparing methods.
3. Use `summarize_paper` for a selected paper and inspect the supporting text for a claim. Follow the page reference to the PDF when a difference matters.

These [MCP tools](../src/litgraph/mcp/tool_service.py) let the client narrow the question before requesting detailed evidence. Sharing a dataset alone does not establish that two reported scores are comparable. Check the evaluation split and metric in the source papers.

### From PDF pages to evidence

Users can choose an extraction model through the [provider factory](../src/litgraph/extractor/providers/__init__.py). The [extraction schema](../src/litgraph/extractor/schema.py) keeps downstream comparisons consistent when switching providers. Two models can still interpret the same passage differently.

The [PyMuPDF parser](../src/litgraph/parser/pdf_parser.py) reads text by page. The [extractor](../src/litgraph/extractor/llm_extractor.py) separates model calls from parsing through [provider adapters](../src/litgraph/extractor/providers/base.py). Python keeps parsing, Pydantic models and provider calls in one process. A TypeScript service could share types with the viewer, but would need a replacement for the current PDF pipeline. Schema validation checks structure. A reader still needs the page and evidence text to verify a claim.

Text extraction works well when a PDF has a usable text layer. Scanned pages warrant an OCR pass with its own error checks. For predictable metadata, deterministic parsing avoids model cost. For claims in varied prose, compare model outputs against manually checked passages before changing providers.

### Finding papers and comparing them

[Paper search](../src/litgraph/query/paper_search.py) combines keyword and embedding rankings using [reciprocal rank fusion](../src/litgraph/query/rrf.py). An exact method name is a useful keyword, while a paraphrased research question may benefit from semantic matching. RRF uses positions in ranked lists so the raw scores need not share a scale. Search identifies candidates. Structured records make it possible to compare the same fields across those candidates.

### Graph storage and queries

The [Kuzu store](../src/litgraph/graph/kuzu_store.py) keeps a graph embedded in the application. The [optional Neo4j store](../src/litgraph/graph/neo4j_store.py) introduces a database service with its own connection lifecycle. Graph patterns make a question such as “which two papers share this method?” a traversal through a common node. A relational schema can express the same question with a method table and joins. The graph model pays off when queries follow several kinds of edges. It also makes consistent entity identifiers essential, since two names for one method can split a result.

### Interfaces and visualization

[Typer commands](../src/litgraph/cli/main.py) support scripted runs. The [daemon](../src/litgraph/daemon/server.py) provides an HTTP interface, while [MCP](../src/litgraph/mcp/server.py) exposes tools for clients that discover and call them. HTTP is sufficient for a fixed client. MCP adds tool schemas and a protocol lifecycle to maintain. [File watching](../src/litgraph/core/watcher.py) reduces manual rescans but requires handling repeated changes.

The [TypeScript viewer](../website/src/components/LiteratureGraphViewer.tsx) uses React state to drive 2D and 3D force graphs with Three.js for 3D work. A flat table is easier to scan for exact values. A spatial view makes clusters visible but can move nodes during layout. Compare render time and label overlap on the same dataset before increasing the default graph size.

### Web routing and service lifecycle

[BrowserRouter](../website/src/App.tsx) maps browser history to the Explore view and redirects unknown paths. A server-rendered router would be useful for indexable paper pages, but the interactive graph would still need a browser. Vite handles the frontend build. The Python daemon uses FastAPI and Uvicorn to dispatch HTTP requests through ASGI. A short-lived CLI avoids a persistent service but cannot keep a background watcher alive after exit.

## 5. How to evaluate the design

| Question | Proposed check |
| --- | --- |
| Can readers identify differences accurately? | Manually annotate a pair of papers that share a method and another pair that share a dataset. Check whether the comparison preserves their differences and cites the right passages. |
| Does selective retrieval save tokens? | Ask the same questions with full papers and with MCP using the same model. Count client input tokens including tool results, report initial indexing separately and check answer accuracy in both runs. |
| Can users change models reliably? | Extract the same pages through two providers and compare missing fields, unsupported claims and page references. |
| Is local storage sufficient? | Check whether indexing and querying can coexist during a [Zotero sync](../src/litgraph/integrations/zotero.py) before considering a separate database service. |

## Appendix A. Declared direct dependencies

These declarations include optional and development packages. A declaration alone does not establish runtime use. See each manifest for versions.

### [pyproject.toml](../pyproject.toml)

- dependencies · `anthropic`, `fastapi`, `google-generativeai`, `httpx`, `kuzu`, `mcp`, `openai`, `pathspec`, `pydantic`

- dependencies · `pymupdf`, `python-dotenv`, `pyyaml`, `rich`, `typer`, `uvicorn`, `watchdog`

- dev · `pytest`, `pytest-asyncio`, `pytest-cov`

- neo4j · `neo4j`

- build-system · `hatchling`

### [website/package.json](../website/package.json)

- dependencies · `@hookform/resolvers`, `@radix-ui/react-accordion`, `@radix-ui/react-alert-dialog`, `@radix-ui/react-aspect-ratio`, `@radix-ui/react-avatar`, `@radix-ui/react-checkbox`, `@radix-ui/react-collapsible`, `@radix-ui/react-context-menu`, `@radix-ui/react-dialog`

- dependencies · `@radix-ui/react-dropdown-menu`, `@radix-ui/react-hover-card`, `@radix-ui/react-label`, `@radix-ui/react-menubar`, `@radix-ui/react-navigation-menu`, `@radix-ui/react-popover`, `@radix-ui/react-progress`, `@radix-ui/react-radio-group`, `@radix-ui/react-scroll-area`

- dependencies · `@radix-ui/react-select`, `@radix-ui/react-separator`, `@radix-ui/react-slider`, `@radix-ui/react-slot`, `@radix-ui/react-switch`, `@radix-ui/react-tabs`, `@radix-ui/react-toast`, `@radix-ui/react-toggle`, `@radix-ui/react-toggle-group`

- dependencies · `@radix-ui/react-tooltip`, `@react-sigma/core`, `@react-sigma/layout-forceatlas2`, `@supabase/supabase-js`, `@tanstack/react-query`, `@types/aos`, `@vercel/analytics`, `aos`, `class-variance-authority`

- dependencies · `clsx`, `cmdk`, `date-fns`, `embla-carousel-react`, `framer-motion`, `graphology`, `graphology-layout-forceatlas2`, `input-otp`, `jszip`

- dependencies · `lucide-react`, `next-themes`, `react`, `react-day-picker`, `react-dom`, `react-force-graph-2d`, `react-force-graph-3d`, `react-hook-form`, `react-icons`

- dependencies · `react-intersection-observer`, `react-resizable-panels`, `react-router-dom`, `recharts`, `sigma`, `sonner`, `tailwind-merge`, `tailwindcss-animate`, `three`

- dependencies · `tree-sitter-wasms`, `vaul`, `web-tree-sitter`, `zod`

- devDependencies · `@eslint/js`, `@tailwindcss/typography`, `@types/node`, `@types/react`, `@types/react-dom`, `@vitejs/plugin-react-swc`, `autoprefixer`, `eslint`, `eslint-plugin-react-hooks`

- devDependencies · `eslint-plugin-react-refresh`, `globals`, `graphology-types`, `postcss`, `tailwindcss`, `typescript`, `typescript-eslint`, `vite`

## Appendix B. Reference documentation

- [neo4j.com — patterns](https://neo4j.com/docs/cypher-manual/current/patterns/)
- [fastapi.tiangolo.com — body](https://fastapi.tiangolo.com/tutorial/body/)
