# Contributing to Firefox MCP

## Issues

Where a report goes depends on the build that produced it:

- **A build from this repository** — a Release tarball, the `.mcpb` bundle, a CI artifact, or a
  local `npm run build:moz` — goes to [this repository's issues](https://github.com/LTHPKBTE/firefox-devtools-mcp/issues),
  with a note on how the build was made. Reports about the `stealth` module, the all-tools
  presets, the release workflow or these documents can only be handled here.
- **The upstream package** (`@mozilla/firefox-mcp`, also published for existing setups as
  `@mozilla/firefox-devtools-mcp`) goes to
  [Bugzilla](https://bugzilla.mozilla.org), under **product: Developer Infrastructure**,
  **component: Firefox MCP**, and only after reproducing the problem with that package. Anything
  this fork changed does not reproduce there.

Upstream trackers: [file a new bug](https://bugzilla.mozilla.org/enter_bug.cgi?format=__default__&blocked=2026717&product=Developer%20Infrastructure&component=Firefox%20MCP) ·
[meta bug for Firefox MCP](https://bugzilla.mozilla.org/show_bug.cgi?id=2026717) ·
[#firefox-mcp Matrix room](https://chat.mozilla.org/#/room/#firefox-mcp:mozilla.org).

## Local development

```bash
npm install
npm run build:moz

# Run with Inspector against local build
npx @modelcontextprotocol/inspector node dist.moz/index.js --headless --viewport 1280x720

# Or run in dev with hot reload
npm run inspector:dev
```

## Adding a tool

Tools are grouped into modules, one module per file under `src/tools/`. Each
tool file declares its own module with `defineModule`, pairing every tool
definition with its handler:

```ts
import { defineModule } from './module.js';

export const module = defineModule({
  name: 'mymodule',
  description: 'What this group of tools does.',
  // privileged: true, // only if it needs the moz build + system access
  tools: [
    [myTool, handleMyTool],
    [myOtherTool, handleMyOtherTool],
  ],
});
```

To register the module, add it to the catalog in
[`src/tools/index.ts`](src/tools/index.ts): import its `module`, add it to the
`MODULES` array, and list its name in whichever presets (`SLIM`, `BASIC`,
`DEVELOPER`, `MOZILLA`) should expose it.

## Testing

```bash
npm run test:run          # all tests once (unit + integration)
npm test                  # watch mode
```

See [docs/testing.md](docs/testing.md) for full details on running specific test suites, the e2e scenario coverage, and known issues.

## CI and Release

GitHub Actions for CI and Release are included. See [docs/ci-and-release.md](docs/ci-and-release.md) for details.

## Code of Conduct

This project follows the [Mozilla Community Participation Guidelines](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions will be dual-licensed under [MIT](LICENSE-MIT) and [Apache 2.0](LICENSE-APACHE), matching the project's license.
