# norlab-build-system (NBS)

## Description

NBS is a build-infrastructure-agnostic build system custom-made to meet the needs of robotic
software engineering at NorLab. Other repositories use it as a git submodule.

## Layout

- `src/function_library/` contains the function libraries.
- `src/utility_scripts/` contains stand-alone utility scripts.
- `import_norlab_build_system_lib.bash` imports the function libraries.
- `.env.nbs` defines the NBS environment variables.
- `build_system_templates/` contains the templates that a super project copies.
- `install_scripts/` contains the Docker tools and multi-architecture builder install scripts.
- `tests/` contains tests files.
- `tests/tests_bats/` contains N2ST bats framework files that are mainly used for unit-testing.
- `tests/tests_docker_dryrun_and_config/` and `tests/tests_docker_build/` contain integration
  tests: `.bash` files prefixed by `dryrun_` or `test_`.
- `utilities/norlab-shell-script-tools` is the N2ST git submodule.
- `.junie/plans/` contains the plans and `.junie/ai_artifact/reports/` the reports.

## Terminology

- **NBS**: _norlab-build-system_, i.e. the current repository.
- **N2ST**: the `norlab-shell-script-tools` library.
- **Super project**: a repository that uses NBS as a git submodule.

## Branches and commits

- Bleeding edge: `dev`
- Release: `main`
- Create a branch only when the user asks for one. Branch from the bleeding-edge branch.
- Name a branch `<type>-<short-description>-<ISSUE-ID>`, where `<type>` is a Conventional Commits
  type, e.g. `fix-arch-detection-logic-typo-NMO-840`.
- Never commit to a release, pre-release or bleeding-edge branch; send changes there through a
  pull request.
- Commit only when the user asks. Use a Conventional Commits message with `[ISSUE-ID]` in the
  subject.
- `CHANGELOG.md` and `version.txt` are generated from commit messages by `semantic-release`; do
  not edit them. For a breaking change, use `!` in the commit subject and include a
  `BREAKING CHANGE:` footer with the migration note.

## YouTrack

- Project key: `NMO`
- Execution-start state: `In Progress`
- Review state: `To Review`

Use these state names exactly and verify that they are permitted by the YouTrack field schema.

## How to run tests

```shell
# All unit tests (bats, in a Docker container)
bash tests/run_bats_core_test_in_n2st.bash
# One bats file
bash tests/run_bats_core_test_in_n2st.bash tests/tests_bats/<test file>.bats
# All docker dry-run and config tests
bash tests/run_all_docker_dryrun_and_config_tests.bash
# All docker build tests
bash tests/run_all_docker_build_tests.bash
```
