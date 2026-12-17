# Technology decisions

The main goal is to compare related work and give AI tools structured evidence they can trace back to papers.

## Product goals and design

Reviewing related work took too much manual effort. A collection of summaries made it hard to see where two papers differed. The primary question is what changed across methods, datasets, claims and limitations. Exploring connections visually is a secondary use.

For example, start with papers that share a dataset, compare their methods and limitations, then inspect the passage supporting each claim. Python handles PDF extraction and structured records. Graph queries connect records across papers, and MCP lets an AI client retrieve those records with supporting evidence. The comparison should remain useful even when the viewer is closed.

The goals above reflect the developer’s account. The comparisons below are retrospective. The original evaluation of individual libraries is undocumented unless stated.

## How it works and retrospective comparisons

### From PDF pages to evidence

The [PyMuPDF parser](../src/litgraph/parser/pdf_parser.py) reads text by page. The [extractor](../src/litgraph/extractor/llm_extractor.py) separates model calls from parsing through [provider adapters](../src/litgraph/extractor/providers/base.py). Python keeps parsing, Pydantic models and provider calls in one process. A TypeScript service could share types with the viewer, but would need a replacement for the current PDF pipeline. Schema validation checks structure. A reader still needs the page and evidence text to verify a claim.

Text extraction works well when a PDF has a usable text layer. Scanned pages warrant an OCR pass with its own error checks. For predictable metadata, deterministic parsing avoids model cost. For claims in varied prose, compare model outputs against manually checked passages before changing providers.

### Graph storage and queries

The [Kuzu store](../src/litgraph/graph/kuzu_store.py) keeps a graph embedded in the application. The [optional Neo4j store](../src/litgraph/graph/neo4j_store.py) introduces a database service with its own connection lifecycle. Graph patterns make a question such as “which two papers share this method?” a traversal through a common node. A relational schema can express the same question with a method table and joins. The graph model pays off when queries follow several kinds of edges. It also makes consistent entity identifiers essential, since two names for one method can split a result.

### Interfaces and visualization

[Typer commands](../src/litgraph/cli/main.py) support scripted runs. The [daemon](../src/litgraph/daemon/server.py) provides an HTTP interface, while [MCP](../src/litgraph/mcp/server.py) exposes tools for clients that discover and call them. HTTP is sufficient for a fixed client. MCP adds tool schemas and a protocol lifecycle to maintain. [File watching](../src/litgraph/core/watcher.py) reduces manual rescans but requires handling repeated changes.

The [TypeScript viewer](../website/src/components/LiteratureGraphViewer.tsx) uses React state to drive 2D and 3D force graphs with Three.js for 3D work. A flat table is easier to scan for exact values. A spatial view makes clusters visible but can move nodes during layout. Compare render time and label overlap on the same dataset before increasing the default graph size.

### Web routing and service lifecycle

[BrowserRouter](../website/src/App.tsx) maps browser history to the Explore view and redirects unknown paths. A server-rendered router would be useful for indexable paper pages, but the interactive graph would still need a browser. Vite handles the frontend build. The Python daemon uses FastAPI and Uvicorn to dispatch HTTP requests through ASGI. A short-lived CLI avoids a persistent service but cannot keep a background watcher alive after exit.

## Declared direct dependencies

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

## Reference documentation

- [neo4j.com — patterns](https://neo4j.com/docs/cypher-manual/current/patterns/)
- [fastapi.tiangolo.com — body](https://fastapi.tiangolo.com/tutorial/body/)
