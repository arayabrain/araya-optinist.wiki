## Overview

The `arayabrain/araya-optinist` repository (renamed from `arayabrain/optinist-for-cloud`) is the main development repository for the cloud-based application. Its commit history is tracked and maintained relative to `arayabrain/barebone-studio`, allowing merges between the two repositories (with some conflicts expected on each merge).

### Repository Relationships

- **`oist/optinist`** — the original upstream project. There is currently no porting between this repo and `araya-optinist`.
- **`arayabrain/barebone-studio`** — originally used for development into `oist/optinist`. Changes are occasionally ported to and from `araya-optinist`.
- **`arayabrain/araya-optinist`** — the main development repo for the cloud-based app.

### Branch & Python Version Context

| Repository | Branch | Python Version | Notes |
|---|---|---|---|
| `oist/optinist` | `main` | 3.9 | Original upstream |
| `arayabrain/barebone-studio` | `main` | 3.9 | Aligned with `oist/optinist` |
| `arayabrain/barebone-studio` | `develop-main` | 3.9 | Aligned with `oist/optinist` |
| `arayabrain/barebone-studio` | `develop-feature` | 3.11 | Used for merging into `araya-optinist` |
| `arayabrain/araya-optinist` | `develop-subscription` | 3.11 | Main development branch for cloud app |

The procedure below explains how to merge changes from `barebone-studio/develop-feature` into `araya-optinist/develop-subscription`.

## Flow Diagram

```mermaid
graph TD
    subgraph optinist[repo: oist/optinist]
        O_main[main - Python 3.9]
    end
    subgraph barebone_studio[repo: arayabrain/barebone-studio]
        B_main[main / develop-main - Python 3.9]
        B_feat[develop-feature - Python 3.11]
    end
    subgraph araya_optinist[repo: arayabrain/araya-optinist]
        C_merge[merge/barebone-studio-develop-feature]
        C_dev[develop-subscription]
    end

    %% Historical fork relations
    optinist -.->|original fork| barebone_studio
    barebone_studio -.->|fork| araya_optinist

    %% Alignment
    O_main -.->|aligned Python 3.9| B_main

    %% Active merge flow
    B_feat -->|merge| C_merge
    C_merge -->|merge| C_dev
```

## Procedure

### Prerequisites

- You have push access to `arayabrain/araya-optinist`.
- You will be merging `arayabrain/barebone-studio/develop-feature` into `arayabrain/araya-optinist/develop-subscription`. This is because `develop-feature` uses Python 3.11, whereas `barebone-studio/develop-main` and `barebone-studio/main` use Python 3.9 to align with `oist/optinist`.

### Environment Setup

1. Clone the repository locally and switch to `develop-subscription`:
    ```bash
    git clone https://github.com/arayabrain/araya-optinist.git
    git switch develop-subscription
    ```

2. Create a merge working branch (if it doesn't already exist):
    ```bash
    git checkout -b merge/barebone-studio-develop-feature develop-subscription
    ```

3. Add `barebone-studio` as a remote named `barebone` (if not already added):
    ```bash
    git remote add barebone https://github.com/arayabrain/barebone-studio.git

    # Optionally disable tag fetching to avoid conflicts with same-named version tags
    git config remote.barebone.tagOpt --no-tags

    git fetch barebone
    ```

4. Check out the `barebone` develop-feature branch locally:
    ```bash
    git checkout -b barebone/develop-feature barebone/develop-feature
    ```

### Merge Work

#### Local

1. Merge `barebone/develop-feature` into `merge/barebone-studio-develop-feature`:
    ```bash
    git switch merge/barebone-studio-develop-feature
    git merge barebone/develop-feature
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
        git commit -m "merge: barebone develop-feature into araya-optinist"
        git push origin merge/barebone-studio-develop-feature
        ```

#### Remote (GitHub)

1. Create a pull request: `merge/barebone-studio-develop-feature` → `develop-subscription` on `arayabrain/araya-optinist`.
2. After merging the PR, run tests again on the `develop-subscription` branch as a final verification.
