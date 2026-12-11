# 0002: Use a uv Workspace Modular Monolith

## What

Organize the repository as a `uv` workspace (`services/*` and `libs/*`) with one root lockfile (`uv.lock`), one shared virtual environment locally, and per-service `pyproject.toml` dependency manifests.

## Why

- Enforces clear service boundaries (`claims_api`, `ingestion`, `agent`, `ml_scoring`, `metering`) and shared libraries (`claimlens_common`, `claimlens_providers`) without code duplication.
- Allows heavy dependencies (e.g., `docling`, `faster-whisper` in `ingestion`) to stay isolated per service Dockerfile while sharing a fast, deterministic local developer experience.
- Makes importing workspace libraries (`import claimlens_providers`) work seamlessly during development and testing.

## Alternatives

- **Single flat Python package**: Simplest initial setup, but blurs boundaries between API, heavy ingestion workers, and agent code, inflating every container image.
- **Separate Git repositories per service**: Maximum isolation, but slows down cross-cutting schema/event changes and complicates local orchestration and CI.
- **Poetry / pip editable installs**: `pip` lacks a unified workspace lockfile; Poetry lacks native multi-package workspace support comparable to `uv`.

## What Breaks If Swapped

- Cross-service imports of `claimlens_common` and `claimlens_providers` would require publishing internal wheels to a private PyPI/Artifact Registry or vendoring shared code.
- `Dockerfile` build contexts and `.github/workflows/ci.yaml` (`uv sync --all-packages --frozen`) would need to be rewritten for the new packaging/build tool.

## Cost

- **Local & CI**: \$0.00 (`uv` is open source and fast on standard GitHub Actions runners).

## AWS Equivalent

- **AWS CodeArtifact** (private PyPI) if packages were ever split across separate repositories, or **Amazon ECR** per-service container images built from this workspace.
