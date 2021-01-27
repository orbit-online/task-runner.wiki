To release a package use the `package-version` utility located in the which is added as a `devDependency`.
For actually releasing a package to NPM we rely on Github Actions workflow, to do so based on tagging commits in a certain way, which [@orbit-online/package-version](https://github.com/orbit-online/package-version) helps to achieve.

- [npm-pubilsh-create-task-runner.yml](https://github.com/orbit-online/task-runner/blob/main/.github/workflows/npm-pubilsh-create-task-runner.yml)
- [npm-pubilsh-task-runner.yml](https://github.com/orbit-online/task-runner/blob/main/.github/workflows/npm-pubilsh-task-runner.yml)

The goal for the release script is you shouldn't worry to much on the _how_ but on the _what_ to release, based on the state of the project.
We follow the semver versioning concept which dictates to use patch releases for critical bugfix only releases, minor releases for additional features + minor bugfixes, major releases for breaking changes.

The release tool simply updates the `VERSION` file of the package passed to the `scripts/release.sh` tool, create a release commit, and tagging the commit that fits the Github Actions `npm-publish-PACKAGE.yml` workflows setup.

NB! Don't forget to push the both the commits to the branch along with the tags after using the `package-version` tool.

```shell
$ git push && git push --tags
```


## Patch release

Creating a patch release for the install package (create-task-runner).

```shell
$ orb package-version patch create-task-runner
```

Creating a patch release for the task-runner package.

```shell
$ orb package-version patch task-runner
```

## Minor release

Creating a minor release for the install package (create-task-runner).

```shell
$ orb package-version minor create-task-runner
```

Creating a patch release for the task-runner package.

```shell
$ orb package-version minor task-runner
```

## Major release

Creating a major release for the install package (create-task-runner).

```shell
$ orb package-version major create-task-runner
```

Creating a patch release for the task-runner package.

```shell
$ orb package-version major task-runner
```

## Pre release

To create a pre release from a non pre release version just pass the optional `MODIFIER` argument after the versioning bump `COMMAND` of the release.sh script to both bump the version and add a pre release part to the version.

```shell
$ orb package-version minor alpha task-runner
```

The command above will bump the minor version, reset the patch version and add a `-alpha.1` pre release suffix.

If the package is currently in pre release, you should pass versioning bump `COMMAND` instead to the `scripts/release.sh` tool.

```shell
$ orb package-version alpha|beta|rc task-runner
```

If the package task-runner package is already in `alpha.1` pre release, passing `alpha` version bump `COMMAND` to the `package-version` utility will bump the alpha version to `alpha.2`, passing `beta` instead will set the pre release version to `beta.1` and so forth.