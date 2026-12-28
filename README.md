<p align="center"><img src=".images/icon.png" width="96" alt="actions"></p>

<h1 align="center">actions</h1>

<p align="center">The checks, builds and releases that nearly every Project Graphite repository shares.</p>

Most Project Graphite repositories use these shared GitHub Actions workflows. A fix here reaches every project that uses the updated workflow.

## What it does

- Finds the services a change touches: a top-level folder with a `Dockerfile` is a service.
- Lints, tests and builds each changed service.
- Builds each service's image and pushes it to GHCR.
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
| `reusable-pipeline` | The whole pull request and `main` pipeline, one switch per stage | `checks`, `deploy`, `secrets-scan`, `conventions`, `redis` |
| `reusable-detect-services` | Outputs the changed services as a JSON array; a push that changes one selects all | `all` |
| `reusable-checks` | Lint, test and build each service | `services`, `redis` |
| `reusable-docker-build-push` | Build each service; push `sha-<short>` and `latest` tags | `services`, `push` |
| `reusable-deploy` | Write the image tag into `platform` | `services`, `tag` |
| `reusable-pr-checks` | Size label and path labels | |
| `reusable-gitleaks` | Scan full history for secrets | |
| `reusable-package-checks` | Lint, test, build and dry-run pack an npm package at the repo root | |
| `reusable-release` | Build, attest and publish a release for a version tag | `artifacts`, `package`, `latest-with-assets`, `stage` |

Checks depend on the files in each service folder.

- `package.json` uses Node 24 to run `npm ci`, then `lint`, `test` and `build` if present.
- `Makefile` runs `make install lint test` with Python 3.14.
- Services with neither file rely on the image build alone.

`reusable-package-checks` and `reusable-release` share the Node steps in `node-checks/`.

Deploy needs `PLATFORM_APP_CLIENT_ID` and `PLATFORM_APP_PRIVATE_KEY`; call `reusable-pipeline` with
`secrets: inherit`. The slug is the repository name in lower case, and `deploy/<slug>/deployment.yml`
must exist in `platform`, or the job fails. One tag covers every service of a project, so a push to
`main` that changes one service builds them all.

`reusable-release` runs from a workflow triggered by `push: tags: ['v*']`. It refuses tags pushed by a
bot, and tags that are not `vX.Y.Z` or `<project>/vX.Y.Z`. Notes come from the annotated tag's
message, or are generated when the tag is lightweight. Nothing here creates a tag.

To build while other checks still run, call it twice in the same workflow: once with `stage: build`,
and once with `stage: publish` in a job that needs the build and the checks. Without `stage` it does
both.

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
