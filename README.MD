# GS Design System

An Angular + Nx workspace for developing the GS Design System.

The initial `angular-test` application is a starting point for experimenting with Angular and
validating future design system components. A reusable component library has not been generated yet.

## Quick navigation

- [Technology stack](#technology-stack)
- [Development with containers](#development-with-containers)
- [Development without containers](#development-without-containers)
- [Everyday commands](#everyday-commands)
- [Code standards](#code-standards)
- [Project structure](#project-structure)
- [Troubleshooting](#troubleshooting)

## Technology stack

Versions below reflect the current dependency lockfile, not necessarily the latest available releases.

| Technology                | Version                   | Purpose                                                          |
| ------------------------- | ------------------------- | ---------------------------------------------------------------- |
| Node.js                   | 26.x                      | Development runtime; the container uses `node:26-bookworm`       |
| Angular                   | 22.2.7                    | Application framework, standalone components, forms, and routing |
| Angular CLI / build tools | 22.2.8                    | Development server, application builds, and generators           |
| TypeScript                | 6.0.3                     | Static typing                                                    |
| Nx                        | 24.1.1                    | Workspace orchestration and task caching                         |
| RxJS                      | 7.8.2                     | Reactive programming                                             |
| SCSS                      | Angular build integration | Application and component styles                                 |
| Vitest                    | 4.1.12                    | Unit testing                                                     |
| jsdom                     | 27.4.0                    | DOM environment for tests                                        |
| ESLint                    | 10.16.0                   | Static code analysis                                             |
| angular-eslint            | 22.8.0                    | Angular and template lint rules                                  |
| typescript-eslint         | 8.75.0                    | TypeScript lint rules                                            |
| Prettier                  | 3.10.2                    | Code formatting                                                  |
| eslint-config-prettier    | 10.2.0                    | Disable lint rules that conflict with formatting                 |
| EditorConfig              | Repository configuration  | Consistent indentation and line endings                          |

The workspace also includes the Nx Angular, JavaScript, and web plugins, Angular compiler and
language-service packages, Angular schematics, and runtime helpers such as `tslib` and `@swc/helpers`.
See [package.json](./package.json) for all direct dependencies and
[package-lock.json](./package-lock.json) for resolved versions.

## Development with containers

**Recommended, but optional.** A Dev Container provides a consistent Linux development environment
without requiring Node.js, Angular CLI, or Nx to be installed on your local machine.
Docker still uses local disk space and resources, but project tooling runs inside the container.

### Prerequisites

- Git.
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) or Docker Engine configured for
  Linux containers and accessible to your user.
- [Visual Studio Code](https://code.visualstudio.com/).
- The [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)
  installed in VS Code.

Docker must be running before you open the container.

### Getting started

```bash
git clone https://github.com/gusthls/gs-ds.git
cd gs-ds
code .
```

In VS Code:

1. Open the Command Palette with `Ctrl+Shift+P` (`Cmd+Shift+P` on macOS).
2. Select **Dev Containers: Reopen in Container**.
3. Wait for the image build and dependency installation to finish.
4. Open **Terminal > New Terminal** and run:

   ```bash
   npm start
   ```

The container automatically runs `npm ci` after creation. Its image includes Node.js 26, npm, and
basic Linux development utilities. No global Angular or Nx installation is necessary.

Open the forwarded address for port **4200** in VS Code's **Ports** panel, usually
<http://localhost:4200/>.

> In a standard local Dev Container, the repository folder is mounted into the container.
> Edits, generated files, and deletions inside the workspace affect your original local folder.
> The container is not a backup.

### Extensions installed automatically

| Extension    | Identifier                  | Purpose                                      |
| ------------ | --------------------------- | -------------------------------------------- |
| ESLint       | `dbaeumer.vscode-eslint`    | Inline diagnostics and automatic fixes       |
| Prettier     | `esbenp.prettier-vscode`    | Formatting on save                           |
| EditorConfig | `EditorConfig.EditorConfig` | Shared editor conventions                    |
| Nx Console   | `nrwl.angular-console`      | Visual task execution and project generators |

Prettier is the default formatter and requires a project configuration. Explicit saves also run
ESLint fixes. Live Server is not needed: Angular provides its own development server.

After changing the container image or extension configuration, run
**Dev Containers: Rebuild Container**. Use **Rebuild Container Without Cache** only when a clean
image build is necessary; ordinary rebuilds are faster.

## Development without containers

Docker and the Dev Containers extension are **not required** for this workflow.

Install Git and **Node.js 26.x with npm**, then run:

```bash
git clone https://github.com/gusthls/gs-ds.git
cd gs-ds
npm ci
npm start
```

Open <http://localhost:4200/>. Install the editor extensions listed above manually if desired;
automatic extension installation and save settings belong to the Dev Container configuration.

Prefer `npm ci` for a fresh checkout: it installs the versions recorded in the lockfile without
updating it. Use `npm install` when intentionally adding or updating dependencies, and commit both
dependency manifests.

## Everyday commands

Run all commands from the repository root.

| Command                | Action                                                    |
| ---------------------- | --------------------------------------------------------- |
| `npm start`            | Start `angular-test` on port 4200 with automatic rebuilds |
| `npm run build`        | Create the production build                               |
| `npm test`             | Run unit tests once                                       |
| `npm run lint`         | Lint the workspace; warnings fail the command             |
| `npm run lint:fix`     | Apply available ESLint fixes                              |
| `npm run format`       | Format supported files                                    |
| `npm run format:check` | Verify formatting without changing files                  |

Equivalent application commands:

```bash
npx nx run angular-test:serve
npx nx run angular-test:build
npx nx run angular-test:test
```

The development server watches source files and updates connected browsers automatically.
Leave the command running; use a second terminal for other work. Press `Ctrl+C` to stop it.

For continuous builds that write files to disk **without starting a web server**:

```bash
npx nx build angular-test --configuration=development --watch
```

Production browser assets are generated in `dist/projects/angular-test/browser/`.
The application uses client-side rendering; SSR is not enabled.

## Code standards

- Two spaces for indentation; no tabs.
- Single quotes where supported and semicolons in JavaScript/TypeScript.
- A preferred print width of 100 characters; Prettier may keep some constructs longer.
- LF line endings, UTF-8 encoding, and a final newline.
- Trailing whitespace removed, except in Markdown where it can be meaningful.
- Recommended TypeScript and Angular lint rules, including Angular template accessibility checks.
- Explicit `any` and unused variables are lint errors. Intentionally unused bindings can use an
  underscore prefix.
- Prettier handles formatting; ESLint handles code quality.

Configuration lives in [.editorconfig](./.editorconfig), [.prettierrc.json](./.prettierrc.json),
[.prettierignore](./.prettierignore), and [eslint.config.mjs](./eslint.config.mjs).

Before sharing changes:

```bash
npm run format:check
npm run lint
npm test
npm run build
```

## Project structure

```text
gs-ds/
|-- .devcontainer/              # Container image and VS Code customizations
|-- projects/
|   `-- angular-test/
|       |-- public/            # Static assets
|       |-- src/
|       |   |-- app/           # Root component, routes, configuration, and tests
|       |   |-- index.html
|       |   |-- main.ts
|       |   `-- styles.scss
|       |-- project.json       # Nx application targets
|       `-- tsconfig*.json     # Application and test TypeScript settings
|-- eslint.config.mjs
|-- nx.json
|-- package.json
|-- package-lock.json
`-- tsconfig.base.json
```

Dependencies, build output, and tool caches are not committed.

## Troubleshooting

### The browser cannot connect

1. Confirm `npm start` is still running and has printed its local URL.
2. In a Dev Container, check that port **4200** is forwarded in the **Ports** panel.
3. Open the forwarded address; VS Code may select a different local port if 4200 is already in use.
4. After changing server options, stop and restart the server.

The development server binds to `0.0.0.0` for container networking. Do not expose it directly to
untrusted networks or use it as a production server.

### Another server is already running

Stop the existing command with `Ctrl+C` before starting another instance for the same application.

### Dependencies changed

Stop the development server and run `npm ci` again. The container's automatic installation runs
after creation, not after every dependency change.

### Check the environment

```bash
node --version
npm --version
npx nx report
```
