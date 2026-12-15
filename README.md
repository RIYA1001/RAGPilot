
# RAGPilot

Privacy-first Agentic RAG & Data Optimization Platform.

RAGPilot aims to reduce redundant data, optimize vector storage,
improve retrieval performance, and enable intelligent information
search across documents, structured data, and GitHub repositories.

The platform follows a browser-first architecture using open-source
AI models without requiring paid AI API credits.

## Project Status

🚧 Currently under development.

## Planned Features

- Structured and unstructured data ingestion
- Intelligent file and content deduplication
- Semantic search and hybrid retrieval
- Retrieval-Augmented Generation (RAG)
- Agentic workflows with planning, memory and tool execution
- Vector database and embedding optimization
- Browser-based AI inference
- Real-time performance benchmarking
- Public and authorized private GitHub repository integration
- OAuth 2.0 and JWT authentication
- User-specific workspace management
- Downloadable optimized files and reports
- Integrated interactive demo
- Responsive and privacy-first design

## Documentation

| Documentation | Description |
| --- | --- |
| [AI Models](docs/MODELS.md) | Model inventory, references and configuration |
| [Technology Stack](docs/TECH_STACK.md) | Technologies and architecture |
| [Project Setup](docs/SETUP.md) | Required dependencies and installation |
| [Project Structure](docs/PROJECT_STRUCTURE.md) | Directory structure and responsibilities |
| [Benchmarks](docs/BENCHMARKS.md) | Performance metrics and evaluation strategy |

## Getting Started

### Prerequisites

- Node.js
- npm
- Git
- Modern web browser
- WebGPU-compatible browser for generative AI features

### Installation

Clone the repository and navigate to the project directory.

Install the required dependencies:

```sh
npm install
```

### Development

Start the development server:

```sh
npm run dev
```

Or start the server and open the application automatically:

```sh
npm run dev -- --open
```

### Testing

```sh
# Type checking
npm run check

# Unit and component tests
npx vitest run

# Install Playwright browsers
npx playwright install

# End-to-end tests
npx playwright test

# Linting
npm run lint
```

### Building

Create a production build:

```sh
npm run build
```

Preview the production build:

```sh
npm run preview
```

## Original Project Configuration

RAGPilot was initialized using the Svelte CLI.

The original SvelteKit scaffold can be recreated using:

```sh
npx sv@1.10.0 create --template minimal --types ts --add tailwindcss="plugins:typography,forms" prettier eslint vitest="usages:unit,component" playwright="demo:no" --install npm ragpilot
```

To add additional Svelte integrations:

```sh
npx sv add
```

This command recreates the initial scaffold, not the complete
RAGPilot application.

## Performance Evaluation

RAGPilot will benchmark:

- File and vector storage consumption
- Indexing time
- Retrieval latency
- Memory consumption
- Model download size
- Retrieval accuracy
- Answer accuracy and source grounding
- Token consumption
- Agent execution performance
- Cache efficiency

Performance improvements will be reported using actual measured
results rather than estimated or hardcoded values.

## Privacy and Security

- Browser-first AI processing
- Local document and embedding storage
- User-specific workspace isolation
- Secure authentication and authorization
- No automatic deletion of original files
- User-controlled data retention and exports
- Authorized GitHub repository access

## Deployment

Planned deployment infrastructure:

- Cloudflare Workers with Static Assets
- Cloudflare D1 for account metadata
- GitHub Actions for CI/CD

The initial deployment targets free-tier infrastructure.


## License

Copyright © 2026 Riya Kushwaha. All Rights Reserved.

RAGPilot is proprietary software. The source code is publicly
visible for transparency, evaluation, and demonstration purposes.

Public availability does not constitute an open-source license
or grant general permission to copy, modify, redistribute,
independently deploy, or commercially exploit the software.

Users are permitted to access and use the official RAGPilot
web application and exercise applicable GitHub platform rights.

Third-party libraries, frameworks, and AI models remain
subject to their respective licenses.

For additional permissions, prior written authorization
from the copyright holder is required.

See the [LICENSE](LICENSE) file for complete terms.