# GitHub settings for openjavaformat

Each file in [`.github/repos/`](.github/repos) describes one repository in the
organization, including this one. The filename selects the repository.
[GitHub Settings as Code](https://vivswan.github.io/github-settings-as-code/operate/multi-repo.html)
reads these files directly from this public repository. Keep secrets and
private repository details out of the files and workflow logs.

The files track merge methods, auto-merge, branch deletion after a merge,
default Actions permissions, workflow approval permissions and the listed
rulesets. Unlisted rulesets are left alone.

## Bootstrap this repository

From a trusted checkout of `main`, sign in to the GitHub CLI as an administrator
and run `mise run gh:bootstrap`. This uses your local GitHub login to apply
only the rulesets and environments in [this repository's settings](.github/repos/github-settings-as-code.yml).
Review the file before running the task.

The default branch accepts direct pushes of signed commits and blocks force
pushes and deletion. Only the `main` branch can use the `settings` environment.
The first workflow run can create an unrestricted environment before bootstrap.
Run bootstrap before storing the token, even if the environment already exists.

## Set up or rotate the token

1. Run `mise run setup-token`. Select only the repositories printed by the
   task, including `github-settings-as-code`. Generate the fine-grained token
   with **Administration → Read and write** and **Actions → Read-only**.
   GitHub requires write access
   even to [read ruleset bypass actors](https://docs.github.com/en/rest/repos/rules#get-a-repository-ruleset).
2. Save it in 1Password at `op://Private/open-java-format/GitHub/SETTINGS_TOKEN`.
3. Sign in to the 1Password CLI and GitHub CLI, then run `mise run gh:secrets`.
   The task verifies that only the `main` branch can deploy, then sets the
   secret in the `settings` environment of `openjavaformat/github-settings-as-code`.
   Keep this token out of repository and organization secrets.
4. Run **Repository settings** on `main` with `check`. Checks need the token
   and will fail until setup is complete.

The form requests 90 days. Rotate the token before it expires and update
its selected repositories when adding or removing targets. Restrict write
access to this repository to administrators trusted with all targets.

## Review and apply changes

The [Repository settings workflow](.github/workflows/settings.yml) checks
all files on pushes to `main` and daily at 06:17 UTC. It reports differences
in the run summary and fails if any declared setting differs. Pull requests
in the managed repositories do not trigger this workflow.

1. Edit the target YAML and commit the change to `main`. Review the check
   results for **all** repositories. A planned change will fail the check
   until GitHub matches the file.
2. To update GitHub, choose **Actions → Repository settings → Run workflow**,
   select `main` and choose `apply`. This applies every file, including this
   repository's own settings. A failure on one target does not roll back
   changes on other targets.
3. Run the workflow again with `check` to confirm that all targets match.
