## Overview

The `arayabrain/araya-optinist` repository is the main development repository for the cloud-based application. Its commit history is tracked and maintained relative to `arayabrain/barebone-studio`, allowing merges between the two repositories (with some conflicts expected on each merge).

### Repository Relationships

- **`oist/optinist`** — the original upstream project. There is currently no porting between this repo and `araya-optinist`.
- **`arayabrain/barebone-studio`** — originally used for development into `oist/optinist`. Changes are occasionally ported to and from `araya-optinist`.
- **`arayabrain/araya-optinist`** — the main development repo for the cloud-based app.

The procedure below explains how to merge changes from `barebone-studio` into `araya-optinist`.

## Flow Diagram

```mermaid
graph TD
    subgraph optinist[repo: oist/optinist]
    end
    subgraph barebone_studio[repo: arayabrain/barebone-studio]
        B_dev[develop-main]
    end
    subgraph araya_optinist[repo: arayabrain/araya-optinist]
        C_merge[merge/barebone-studio]
        C_dev[develop-main]
    end

    %% Historical fork relations
    optinist -.->|original fork| barebone_studio
    barebone_studio -.->|fork| araya_optinist

    %% Active merge flow
    B_dev -->|merge| C_merge
    C_merge -->|merge| C_dev
```

## Procedure

### Prerequisites

- You have push access to `arayabrain/araya-optinist`.
- You will be merging the `arayabrain/barebone-studio/develop-feature` into `arayabrain/araya-optinist/develop-subscription`. This is because `arayabrain/barebone-studio/develop-feature` uses python 3.11, whereas `arayabrain/barebone-studio/develop-main` and `arayabrain/barebone-studio/main` use python 3.9 to align with `oist/optinist`

### Environment Setup

1. Clone the `araya-optinist` repository locally and switch to `develop-main`:
    ```bash
    git clone https://github.com/arayabrain/araya-optinist.git
    git switch develop-main
    ```

2. Create a merge working branch (if it doesn't already exist):
    ```bash
    git checkout -b merge/barebone-studio develop-main
    ```

3. Add `barebone-studio` as a remote:
    ```bash
    git remote add barebone-studio https://github.com/arayabrain/barebone-studio.git

    # Disable tag fetching to avoid conflicts with same-named version tags
    git config remote.barebone-studio.tagOpt --no-tags

    git fetch barebone-studio
    ```

4. Check out the `barebone-studio` develop-main branch locally:
    ```bash
    git checkout -b barebone-studio/develop-main barebone-studio/develop-main
    ```

### Merge Work

#### Local

1. Merge `barebone-studio/develop-main` into `merge/barebone-studio`:
    ```bash
    git switch merge/barebone-studio
    git merge barebone-studio/develop-main
    ```
    Conflicts are expected at this step. Resolve them before proceeding.

2. Conflict resolution — commonly affected files:
    - **Configuration files** — `pyproject.toml`, `package.json`, `yarn.lock`, etc.
    - **Frontend build artifacts** — `frontend/build`
      - Generally, roll back all `frontend/build` diffs before merging (these artifacts are not needed from `barebone-studio`).
      - There is an ongoing plan to remove `frontend/build` from version control entirely.

3. After conflict resolution:
    1. **Run tests** — a clean merge does not guarantee that existing logic is unbroken. Verify with functional testing.
    2. If tests pass, commit and push:
        ```bash
        git add .
        pre-commit
        git commit -m "merge: barebone-studio develop-main into araya-optinist"
        git push origin merge/barebone-studio
        ```

#### Remote (GitHub)

1. Create a pull request: `merge/barebone-studio` → `develop-main` on `arayabrain/araya-optinist`.
2. After merging the PR, run tests again on the `develop-main` branch as a final verification.
