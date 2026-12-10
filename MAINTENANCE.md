# Graphite — maintenance mode (since 2026-12-10)

Owner decision 2026-12-10: Graphite is a **maintenance-mode project under Kakau Lab's authority**.

## Then and now

| | Original vision (2026-05) | Current role |
|---|---|---|
| What | Open-core, vector-first STEM diagramming product for educators: parametric templates, interactive editor, PNG/PDF export | Graphics infrastructure: the DiagramSpec vocabulary and a deterministic SVG renderer |
| Consumers | Teachers (planned) | Kakau Lab `/fbd` (free-body diagrams), through the published npm packages |

## Maintained

- `packages/diagram-spec`: `@kakau-tw/diagram-spec` (npm, MIT)
- `packages/render-svg`: `@kakau-tw/render-svg` (npm, MIT)
- Their tests, versioning and npm publishing (`prepack` builds before `npm pack`/`npm publish`; see PR #9)
- Compatibility with Kakau Lab `/fbd`

## Frozen (code kept, no new development)

- `packages/templates`: `@graphite/templates` (private)
- `packages/export`: `@graphite/export` (private)
- `apps/web`: the Workbench editor; never deployed

Frozen code still has to build and pass its tests. No new features. No new consumers.

## When to change Graphite

Only when one of these happens:

- Lab needs a fix or a new geometry primitive.
- A security update affects a published package.
- A Node or TypeScript upgrade breaks the Lab build.

Lab's owner decides on releases. A release goes through a Graphite PR, a green test run and `npm publish`.

## Not planned

- Splitting the monorepo or moving the packages to another repository.
- Unpublishing packages.
- New cross-system integrations, for example BookSmith or QuizSmith figures. Graphite Stage 0 Gate 4 showed this can work, but it is not needed now.

## Reviewing the scope

- **A second real consumer appears:** reconsider widening the maintenance scope.
- **Lab drops `/fbd` or vendors the two packages:** archive the repository. Published npm versions stay.
