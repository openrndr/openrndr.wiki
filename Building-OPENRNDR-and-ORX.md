These are instructions for building OPENRNDR and ORX from the master branch, in case you want to start contributing to them. Typically you will clone at least three repositories: [openrndr](https://github.com/openrndr/openrndr) (the core), [orx](https://github.com/openrndr/orx) (the extensions, called addons or libraries in other frameworks) and [openrndr-template](https://github.com/openrndr/openrndr-template) which uses openrndr and orx and is what you typically use to write openrndr based projects.

1. Fork [OPENRNDR](https://github.com/openrndr/openrndr)
2. Fork [ORX](https://github.com/openrndr/orx).
3. Download a copy of each fork to your computer and build them, installing Maven artifacts in your local Maven repository:

```sh
> git clone https://github.com/[YOUR_USERNAME]/openrndr
> cd openrndr
> git remote add upstream git@github.com:openrndr/openrndr.git
> git fetch --tags upstream
> git push --tags
> ./gradlew publishToMavenLocal snapshot

# Note down the produced version. Something like `0.?.?-SNAPSHOT`.

> git clone https://github.com/[YOUR_USERNAME]/orx
> cd orx
> git remote add upstream git@github.com:openrndr/orx.git
> git fetch --tags upstream
> git push --tags
> ./gradlew publishToMavenLocal snapshot

# Note down the produced version. Something like `0.?.?-SNAPSHOT`.
```

4. In your local template's `gradle.properties`, set `openrndr.allowLocalSnapshots` to `true`. Then open [`gradle/libs.versions.toml`](https://github.com/openrndr/openrndr-template/blob/next-version/gradle/libs.versions.toml) and enter the orx and openrndr versions you noted down earlier in the lines starting with `openrndr = "..."` and `orx = "..."`. That way your template will use the local snapshot you built earlier, instead of the latest "official" release.

Note: the reason to fetch the tags above is to make sure the right snapshot version is produced by `publishToMavenLocal`.

## Getting the latest changes in openrndr and orx

Lets say some time has passed and the code has changed upstream.
To obtain the latest changes you can run the following lines in both the openrndr and orx folders.

```sh
> git pull upstream master
> git fetch --tags upstream
> git push --tags
> ./gradlew publishToMavenLocal snapshot
```

## Submitting your changes and creating a pull request

If you made changes to _openrndr_, consider creating a [demo](https://github.com/openrndr/openrndr/tree/master/openrndr-demos) or a [test](https://github.com/openrndr/openrndr/tree/master/openrndr-shape/src/commonTest/kotlin) in the right folder.

If your changes add new features to _orx_ instead, consider adding one or more [demos](https://github.com/openrndr/orx/tree/master/orx-compositor/src/jvmDemo/kotlin) as an example of how that feature can be used.

Make sure [all tests pass](https://github.com/openrndr/openrndr/wiki/Running-tests).

Next,

```sh
# Create a branch and decide a meaningful branch name
> git checkout -b aMeaningfulBranchName
# Add the relevant files to this branch, commit and push them to your repo
> git add ...
> git add ...
> git commit -m "A meaningful description of your fix or feature"
> git push --set-upstream origin aMeaningfulBranchName
```

Finally visit GitHub to create a pull request for this branch.