# BMAD OpenCode Extensions

Extensions for integrating the BMAD Method with the official `sst/opencode` application.

## Overview

This repository contains the foundational components for the BMAD OpenCode Engine:

- **Agent Loader**: TypeScript script that converts BMAD `.md` agent files into `opencode.json` configuration
- **Workflow Engine**: Go server plugin that executes BMAD YAML workflows within OpenCode

## Project Structure

```
/bmad-opencode-extensions
├── /packages
│   └── /workflow-engine         # Go-based server plugin
├── /scripts
│   └── /agent-loader           # TypeScript config generator
├── /bmad-core                  # BMAD core definitions (submodule)
├── /example-project            # Sample project for testing
├── package.json                # TypeScript dependencies
└── go.mod                     # Go dependencies
```

## Prerequisites

- Node.js 18+ with Bun runtime
- Go 1.21+
- `sst/opencode` binary installed globally
- Git configured for development

## Quick Start

1. **Install Dependencies**
   ```bash
   bun install
   go mod tidy
   ```

2. **Generate Config** (Story 1.2)
   ```bash
   bun run generate-config --agents-dir ./bmad-core --output ./example-project/opencode.json
   ```

3. **Build Workflow Engine** (Story 1.3)
   ```bash
   bun run build
   ```

## Development Status

- [x] Repository setup and structure
- [ ] Story 1.1: Plugin development environment + Hello World test
- [ ] Story 1.2: BMAD Agent Loader implementation
- [ ] Story 1.3: Workflow Engine proof of concept

## Contributing

This is the foundational proof of concept for the larger BMAD OpenCode Engine project. See our [architecture documentation](docs/architecture/epic-1-architecture.md) for technical details.

## License

MIT