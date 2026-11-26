# Repository Guidelines

## Project Structure & Module Organization

This repository provides reusable GitLab CI templates for 1C/EDT extension projects. Keep changes organized under `ci-templates/`:

- `templates/` contains composable pipeline YAML, including `base.yml`, `build.yml`, `checks.yml`, `tests.yml`, `publish.yml`, and `deploy.yml`.
- `scripts/` contains cross-platform OneScript (`.os`) helpers for versioning, EDT export, CFE compilation, checks, dependencies, registry access, and deployment.
- `config/` stores packaged dependencies and defaults such as platform versions, paths, and timeouts.
- `examples/` contains a minimal consumer layout, including `.gitlab-ci.yml` and `ci-config/` JSON files. Consumer projects typically keep EDT sources under `src/cfe/`, YAxUnit tests under `tests/`, and Vanessa scenarios under `features/`.

Update `CI-desc.MD` when the public layout or integration contract changes.

## Build, Test, and Development Commands

There is no package manifest or local build wrapper in this checkout. Validation is performed by GitLab CI through `templates/full-pipeline.yml`, which orchestrates versioning, build, syntax/compatibility checks, YAxUnit and smoke tests, publishing, and deployment stages. When testing a consumer project, include the template and pin a tag or stable branch:

```yaml
include:
  - project: '1c/ci-templates'
    ref: 'v1'
    file: 'templates/full-pipeline.yml'
```

Use the documented `DISABLE_*` variables only for deliberate, reviewed exceptions.

## Coding Style & Naming Conventions

Use two spaces for YAML indentation and valid JSON formatting. Preserve existing lowercase, hyphenated filenames such as `resolve-version.os` and `full-pipeline.yml`. Name OneScript files after their action, keep shared registry/logging code in `scripts/common/`, and avoid hard-coded credentials, runner paths, or environment-specific URLs.

## Testing Guidelines

For template changes, exercise the affected pipeline stages in a representative consumer project. Verify YAML syntax and inspect generated variables/artifacts; run syntax and compatibility checks, YAxUnit, and smoke tests when applicable. Keep test configuration in `tests/`, `features/`, and `tools/JSON/vrunner.json` in the consumer repository.

## Commit & Pull Request Guidelines

No Git history is available in this checkout, so no repository-specific commit convention can be inferred. Use short, imperative commits, for example `Fix CFE artifact naming`. Pull requests should explain the affected template/script, describe CI impact, link the relevant issue, and include pipeline results or screenshots/log excerpts for behavior changes. Call out breaking changes to variables, artifact names, stages, or include paths.

## Security & Configuration Tips

Keep secrets in GitLab CI/CD variables or protected environments, never in YAML, JSON, or OneScript. Review deployment and registry changes carefully, and pin shared template references for reproducible consumer builds.
