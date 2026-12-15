# Publish @healthline/next

Publish from a terminal after the release changes merge to `master`. Follow the [repository setup](../readme.md#setup), renew your npm login, and confirm you have permission to publish to the healthline npm organization and push Git tags.

Sign in to GitHub CLI. Its token is used to publish to GitHub Packages, and it creates the release. The token needs the `write:packages` scope. If `gh auth status` doesn't list it, run `gh auth refresh --scopes write:packages`.

Each release goes to two registries: npm, and [GitHub Packages](https://github.com/healthline/next.js/pkgs/npm/next). Publish to both until frontend installs from GitHub Packages.

## Pick the version

Look up the latest published version. `package.json` on `master` doesn't show it: step 1 sets the version only for the publish, and step 4 restores the file.

```bash
yarn npm info @healthline/next --fields version
```

Then pick the smallest bump that covers everything merged since that release. Frontend is the only consumer, so judge each change by what frontend has to do to upgrade. The public surface is the import paths in the `exports` map of the [package manifest](../package.json) and the options and methods frontend calls on them.

| To upgrade, frontend… | Bump | For example |
| --- | --- | --- |
| must change its own code | Major: `29.0.0` to `30.0.0` | A public import path, export or option is removed or renamed, or a render method returns a different result. |
| changes nothing, and can use something new | Minor: `29.0.0` to `29.1.0` | A new import path such as `@healthline/next/router`, or a new option. |
| changes nothing, and gets a fix | Patch: `29.0.0` to `29.0.1` | A bug fix behind the same imports and options. |

If a change fits two rows, use the larger bump. [Frontend's dependency range](https://github.com/healthline/frontend/blob/main/package.json) starts with `~`, which accepts new patch versions, so a breaking change released as a patch can arrive in a lockfile update that nobody reviews as an upgrade. A minor or major reaches frontend only when someone raises that range in a frontend PR.

## 1. Set the version and do a dry run

Run all four steps in one bash or zsh terminal. Steps 2 to 4 reuse `release_version`.

1. Type the version you picked after `release_version=`.
2. Paste the block. It stops if the version is blank or the checkout has uncommitted changes.

```bash
release_version=    # the version you picked, such as 29.0.0
: "${release_version:?Type the version you picked after release_version=}" &&
test -z "$(git status --porcelain)" &&
git fetch origin master &&
git switch --detach origin/master &&
yarn install --immutable &&
yarn version "$release_version" --immediate &&
yarn npm publish --access restricted --dry-run
```

**Continue when** the dry run lists the expected files and ends with `Package would be published to https://registry.npmjs.org`. If the files look wrong, check `files` in the [package manifest](../package.json).

## 2. Publish to npm and verify the version

```bash
: "${release_version:?Set release_version as in step 1}" &&
yarn npm publish --access restricted
```

Enter the one-time password when Yarn prompts after the build. If publish returns 403, ask a healthline npm organization admin to check your publish rights.

After Yarn reports that the archive was published, look up the version.

```bash
: "${release_version:?Set release_version as in step 1}" &&
yarn npm info "@healthline/next@$release_version" --fields version
```

Continue when the returned version exactly matches `release_version`. Yarn can return the latest version when the requested one is absent.

## 3. Publish to GitHub Packages and verify the version

```bash
: "${release_version:?Set release_version as in step 1}" &&
release_archive="$(mktemp -d)/healthline-next-$release_version.tgz" &&
yarn pack --out "$release_archive" &&
env "npm_config_//npm.pkg.github.com/:_authToken=$(gh auth token)" \
  npm publish "$release_archive" --@healthline:registry=https://npm.pkg.github.com
```

Yarn packs the archive the same way it did for npm, and npm's CLI uploads it. Don't swap in `yarn npm publish` here: Yarn sends GitHub Packages whichever token `~/.yarnrc.yml` holds for the `healthline` scope or for `npm.pkg.github.com`, ahead of the one this step passes.

After npm prints `+ @healthline/next@` and the version, check the version and the package's visibility.

```bash
: "${release_version:?Set release_version as in step 1}" &&
gh api orgs/healthline/packages/npm/next/versions --jq '.[].name' | grep -Fx "$release_version" &&
gh api orgs/healthline/packages/npm/next --jq .visibility
```

Continue when the output is the version on one line and `internal` on the next. This repository is public and the package is not. If the visibility is anything else, stop and ask an owner of the healthline GitHub organization to set it back to internal in the [package settings](https://github.com/orgs/healthline/packages/npm/next/settings).

If the publish fails, npm already has the version: fix the cause and run this step again, not step 2.

- **401 or 403:** the GitHub CLI token lacks `write:packages`, the token isn't authorized for the healthline organization's single sign-on, or your account can't write to the package. For single sign-on, open the organization on github.com to sign in, then run `gh auth refresh --scopes write:packages` again. Otherwise, ask an admin of the package to check **Manage access** in the package settings.
- **409, or `Cannot publish over existing version`:** GitHub Packages already has this version. Run the check above and continue.

## 4. Record the release

Restore the temporary version bump, then tag the source commit you published.

```bash
: "${release_version:?Set release_version as in step 1}" &&
git restore -- package.json &&
git tag "v$release_version" &&
git push origin "refs/tags/v$release_version" &&
gh release create "v$release_version" --verify-tag --title "$release_version" --generate-notes
```

If you stop before publishing, restore the temporary bump with `git restore -- package.json`.

## CI install failures

The [CI workflow](../.github/workflows/ci.yml) passes `NPM_TOKEN` to the [setup action](../.github/actions/env-setup/action.yml). If CI cannot install a private package, check that the secret is set and that the token still has read access. Use a read-only token for CI.
