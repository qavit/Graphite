# Graphite

> **Status: maintenance mode (since 2026-12-10).** Only `@kakau-tw/diagram-spec` and `@kakau-tw/render-svg` are maintained, for Kakau Lab `/fbd`. Templates, export and the web editor are frozen. See [MAINTENANCE.md](./MAINTENANCE.md). The description below is the original 2026 product vision.

Graphite is an open-core, vector-first STEM diagramming tool designed for educators. It transforms standard physics and math curriculum requirements into editable, exam-ready vector diagrams.

## Key Features
- **Deterministic Rendering**: Consistent SVG output based on semantically defined `DiagramSpec`.
- **Parametric Templates**: High-fidelity templates for Physics (Inclined Planes, Electromagnetism, Circuits) and Math (Functions, Coordinate Systems).
- **Exam-Ready Output**: Professional black-and-white print-ready output.
- **Export Pipeline**: High-resolution PNG and PDF generation.

## Getting Started
Graphite is a TypeScript monorepo using `npm workspaces`.

1. **Install Dependencies**:
   ```bash
   npm install
   ```
2. **Development**:
   ```bash
   npm run dev --workspace=@graphite/web
   ```

## Architecture
See [ARCHITECTURE.md](./docs/ARCHITECTURE.md) for technical design details.

## License
Only `@kakau-tw/diagram-spec` and `@kakau-tw/render-svg` (the `packages/diagram-spec` and `packages/render-svg` directories) are MIT-licensed; see the `LICENSE` file in each. Everything else in this repository, including `apps/`, `packages/templates` and `packages/export`, is not licensed for reuse (`UNLICENSED`) unless a file says otherwise.
