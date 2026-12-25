<p align="center"><img src=".images/icon.png" width="96" alt="actions"></p>

<h1 align="center">actions</h1>

<p align="center">The checks, builds and releases that nearly every Project Graphite repository shares.</p>

On the first day I made thirteen commits to the pipeline and eight more hunting for one missing line. I only wanted to
go through that once. So most projects here don't have a pipeline of their own. They call these workflows, and when I
fix one, it's fixed everywhere.

## What it does

- Finds the services a change touches: a top-level folder with a `Dockerfile` is a service.
- Lints, tests and builds each changed service.
- Builds each changed service's image and pushes it to GHCR.
- Records the new image tag in `platform`, which deploys it.
- Labels pull requests by size and path, and scans history for committed secrets.
- Publishes a release when a person pushes a version tag.

## How it works

A project's `pipeline.yml` calls `reusable-pipeline`, which calls the workflows below. Pull requests
stop after the image build; a push to `main` goes on to deploy.

```mermaid
flowchart LR
    P["project repo<br/>.github/workflows/pipeline.yml"] --> R[reusable-pipeline]
    R --> D[reusable-detect-services]
    D --> C[reusable-checks]
    C --> I["reusable-docker-build-push<br/>push only on main"]
    I --> Y["reusable-deploy<br/>main only"]
    R --> G[reusable-gitleaks]
    R --> PR["reusable-pr-checks<br/>pull requests only"]
    Y --> PL["platform repo<br/>deploy/slug/values"]
    PL --> V[deploy to the VPS]
```

The deploy step writes `IMAGE_TAG=<tag>` into `platform/deploy/<slug>/values`. That push runs
platform's own **Deploy** workflow, which does the rollout.

A service that builds from paths outside its folder lists them in `<service>/.build-contexts`, one
`name=path` per line. A change under a listed path counts as a change to the service, and each line
is passed to the build as a named context.

## The workflows

Call them at `@main`: `uses: project-graphite/actions/.github/workflows/<name>.yml@main`. There is no
version tag.

| Workflow | What it does | Main inputs |
| :--- | :--- | :--- |
| `reusable-pipeline` | The whole pull request and `main` pipeline, one switch per stage | `all`, `checks`, `deploy`, `secrets-scan`, `conventions`, `redis`, `node-version`, `python-version` |
| `reusable-detect-services` | Outputs the changed services as a JSON array | `all` |
| `reusable-checks` | Lint, test and build each service | `services`, `node-version`, `python-version`, `redis` |
| `reusable-docker-build-push` | Build each service; push `sha-<short>` and `latest` tags | `services`, `push` |
| `reusable-deploy` | Write the image tag into `platform` | `services`, `tag` |
| `reusable-pr-checks` | Size label and path labels | `xs-max`, `s-max`, `m-max`, `l-max` |
| `reusable-gitleaks` | Scan full history for secrets | `version` |
| `reusable-package-checks` | Lint, test, build and dry-run pack an npm package at the repo root | `node-version` |
| `reusable-release` | Build, attest and publish a release for a version tag | `artifacts`, `package`, `latest-with-assets` |

Per-service checks: a folder with `package.json` runs `npm ci`, then `lint`, `test` and `build` if
present. A folder with a `Makefile` runs `make install`, `make lint` and `make test`. A folder with
neither is gated by the image build alone.

Deploy needs `PLATFORM_APP_CLIENT_ID` and `PLATFORM_APP_PRIVATE_KEY`; call `reusable-pipeline` with
`secrets: inherit`. The slug is the repository name in lower case, and `deploy/<slug>/deployment.yml`
must exist in `platform`, or the job fails. Only `compose` and `pages` deployments record a tag.

`reusable-release` runs from a workflow triggered by `push: tags: ['v*']`. It refuses tags pushed by a
bot, and tags that are not `vX.Y.Z` or `<project>/vX.Y.Z`. Notes come from the annotated tag's
message, or are generated when the tag is lightweight. Nothing here creates a tag.

## Permissions

The organisation keeps `GITHUB_TOKEN` read-only, and a reusable workflow cannot ask for more than its
caller grants. Grant it on the calling job:

| Calling | Grant |
| :--- | :--- |
| `reusable-docker-build-push` | `contents: read`, `packages: write` |
| `reusable-pr-checks` | `contents: read`, `issues: write`, `pull-requests: write` |
| `reusable-release` | `contents: write`, `id-token: write`, `attestations: write` |

## Use it

Start from [project-template](https://github.com/Project-Graphite/project-template), which already
holds the one workflow file a project needs. This repository checks its own workflows with
actionlint on every pull request.

Part of [Project Graphite](https://project-graphite.com).
