# Description

Please include a summary of the change and include relevant motivation and context.

The description of this pull request is used as the release notes, so write it for the people who will use the new release.

...


## Checklist:

- [ ] The `make x` command has been run successfully without any error or warning.
- [ ] Any new code line is covered by unit tests and the coverage has not dropped.
- [ ] Any new code follows the style guidelines of this project.
- [ ] The code changes have been self-reviewed.
- [ ] Corresponding changes to the documentation have been made.
- [ ] Exactly one release label has been added to this pull request (see below).

## Release label:

The next version is computed from the release label when the pull request is merged and tagged as `vMAJOR.MINOR.PATCH`.

- `patch release` → Minor non-breaking change (e.g., bug fix, dependencies updates).
- `minor release` → New feature (non-breaking change which adds functionality).
- `major release` → Breaking change (fix or feature that would cause existing functionality to not work as expected). Go requires a new `/v2` module path for a new major version, so discuss it with the maintainers first.
- `no release` → Changes that do not need a new version (e.g., CI, documentation).

## Type of change:

- [ ] Minor non-breaking change (e.g., bug fix, dependencies updates).
- [ ] New feature (non-breaking change which adds functionality).
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected).
- [ ] Dependencies.
- [ ] Automation.
- [ ] Documentation.
- [ ] Testing.
