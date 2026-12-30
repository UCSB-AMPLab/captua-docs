---
title: "Captua — Git workflow"
linkTitle: "Git workflow"
url: /docs/developers/git-workflow/
translationKey: docs-developers-git-workflow
docs_section: developers
---

This page describes how Captua's repository uses Git: branches, pull requests, checks and releases. To set up the development stack, see [Developer setup](/docs/developers/developer-setup/).

## Repository structure {#repository-structure}

One repository, [`UCSB-AMPLab/captua`](https://github.com/UCSB-AMPLab/captua), holds all of Captua:

- `backend/`: the FastAPI application
- `frontend/`: the SvelteKit application
- `scripts/`: the setup, update, rollback and provisioning scripts, and the systemd units
- at the root: the Docker Compose files, `nginx.conf`, `.env.example`, `CHANGELOG.md` and `VERSION`

Until November 2026 the backend and the frontend were separate repositories, included here as submodules. Those two repositories are archived. Open issues and pull requests in `captua`.

## Branches {#team-branching-model}

- **`main`** holds the released code. Every change reaches it through a pull request.
- **`work/<version>`**, for example `work/0.5.2`, collects the changes for the next release. It starts from `main`.
- **`fix/<topic>`** is for a fix that cannot wait for the next release. It starts from `main` and has its own pull request.

```text
work/<version>  ──PR──►  main  ──►  tag and release
fix/<topic>     ──PR──►  main
```

## Make a change {#make-a-change}

```bash
git clone git@github.com:UCSB-AMPLab/captua.git
cd captua
git switch -c fix/<topic>
```

If you don't have write access, fork the repository and push the branch to your fork.

Run the checks for the part you changed, then push the branch and open a pull request into `main`:

```bash
# backend, from backend/
pixi run -e dev pytest tests/ -m "not camera"

# frontend, from frontend/
npx prettier --check .
npx eslint .
npm run check
npx vitest run

# scripts, from the root
bash scripts/tests/<name>.test.sh
```

## Continuous integration {#continuous-integration}

GitHub runs three workflows on pull requests, each only when files in its part change. The script tests also run when `.env.example`, `nginx.conf`, `docker-compose.yml`, `docker-compose.pi.yml` or `backend/app/core/config.py` changes:

| Workflow | What it checks |
|---|---|
| `backend.yml` | the backend tests, the PostgreSQL tests, and that the migrations match the models |
| `frontend.yml` | formatting, lint, types and unit tests (in Chromium) |
| `scripts.yml` | the script tests |

GitHub does not block a merge when a check fails. Read the results before merging.

## Merge into main {#merge-into-main}

`main` requires one approving review. Administrators can merge without one. Pull requests are merged with a merge commit, not squashed or rebased.

## Commits {#commit-guidelines}

Keep each commit to one change. Start the subject with a capitalized verb in the imperative, without a prefix:

- `Warn when a page reaches the edge of its photo`
- `Fix the exposure notice on units with mixed cameras`

When the reason is not obvious, explain in the body what the change replaces.

## Releases {#releases}

1. On `work/<version>`, update `VERSION`, the other version files and `CHANGELOG.md`.
2. Open a pull request from `work/<version>` into `main` and wait for the checks.
3. An administrator merges it.
4. Tag the merge commit with the version, without a `v` (`0.5.1-beta`), and publish a GitHub release with the notes.

Each unit builds its own Docker image when it is updated with `scripts/update.sh`. GitHub does not build images.

## Pull request checklist {#pull-request-checklist}

- [ ] The checks pass
- [ ] New behavior has tests
- [ ] `CHANGELOG.md` describes what users will notice
- [ ] The documentation is updated if needed

## Working with Docker {#working-with-docker}

On a development machine, the stack runs in Docker, and you do not need Node.js or Python installed locally. On a Raspberry Pi the backend runs natively under pixi, and the backend's CI runs its tests under pixi as well (see [Developer setup](/docs/developers/developer-setup/#option-2-raspberry-pi-mode-with-cameras)).

- Start the stack:

  ```bash
  ./scripts/start-dev.sh
  ```

  This runs `docker compose -f docker-compose.yml -f docker-compose.dev.yml --profile with-backend up --build`. A plain `docker compose up --build` builds the production frontend on port 3000 and does not start the backend, which is in the `with-backend` profile.
- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8000/health`

### Switching branches {#switching-branches}

- If only source files changed, `git checkout <branch>` is enough.
- If the frontend's dependencies changed (`package.json` or `package-lock.json`), restart the stack. The development frontend runs `npm install` each time it starts (`command` in `docker-compose.dev.yml`), which brings the `frontend_node_modules` volume in line with `package-lock.json`. If the packages still look wrong after a restart, stop the stack, remove that volume, and start again:

  ```bash
  docker compose -f docker-compose.yml -f docker-compose.dev.yml --profile with-backend down
  docker volume rm captua_frontend_node_modules
  ./scripts/start-dev.sh
  ```

  The volume name has the Compose project name `captua` (`name:` in `docker-compose.yml`) as its prefix.
- If the backend's dependencies changed (`requirements.txt`, which moves together with `pixi.toml` and `pixi.lock`), `./scripts/start-dev.sh` rebuilds the backend image with `--build`.

{{< callout type="warning" appearance="simple" >}}
Do not use `docker compose down -v` to refresh dependencies. `-v` removes the `postgres_data` volume, which deletes the development database. Without the development overlay, the same command also leaves `frontend_node_modules` in place, because only `docker-compose.dev.yml` declares that volume.
{{< /callout >}}
