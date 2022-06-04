These are instructions for building OPENRNDR from the master branch. 

## Simple OPENRNDR build

```sh
> git clone https://github.com/openrndr/openrndr
> cd openrndr
> ./gradlew publishToMavenLocal -P"release.version=0.5.1-SNAPSHOT"
```

## Advanced OPENRNDR build: Setting up a Gradle composite build with a fork-based workflow.

Here you'll be configuring your openrndr-template to use your local repositories of openrndr/orx as dependencies.
This guide will also detail how to set up your forks, so you can easily contribute code back to OPENRNDR through a Pull Request, should you want to.

1. Fork [OPENRNDR](https://github.com/openrndr/openrndr) and fork [ORX](https://github.com/openrndr/orx).
2. Now you can clone your forks of those repos onto your machine.
3. If you navigate to their respective directories and list the all the remotes, you should see roughly something like this.
    ```sh
    > git remote -v
    origin  git@github.com:my-username/openrndr.git (fetch)
    origin  git@github.com:my-username/openrndr.git (push)
    ```
4. We will be adding a new remote to pull in changes from upstream openrndr/orx.
    ```sh
    # (in openrndr directory)
    > git remote add upstream git@github.com:openrndr/openrndr.git
    # (in orx directory)
    > git remote add upstream git@github.com:openrndr/orx.git
    ```
    You can verify you did this correctly by running the command in step 3 again.
    ```sh
    > git remote -v
    origin  git@github.com:my-username/openrndr.git (fetch)
    origin  git@github.com:my-username/openrndr.git (push)
    upstream        git@github.com:openrndr/openrndr.git (fetch)
    upstream        git@github.com:openrndr/openrndr.git (push)
    ```
5. Now to use these repos in your openrndr-template, you must navigate to your template's `settings.gradle.kts` file and add the following lines to it.  
    ```kt
    includeBuild("/path/to/openrndr")
    includeBuild("/path/to/orx")
    ```
    This is the most important part, as this makes your openrndr-template a composite build.
6. That's it! You might have to refresh your Gradle settings in IntelliJ for the new configuration to take effect.

PS: Run `git fetch --all` in openrndr/orx repositories to fetch changes from both `origin` and `upstream`.

### Composite build issues

IntelliJ might not work nicely with composite builds. One known fix is to have openrndr, orx and your openrndr-related projects all in one folder and then open that folder in IntelliJ.

It is true that it might not always go this smoothly. For example, every once in a while, IntelliJ may try to convince you that OPENRNDR's Drawer is broken in some way:

![](https://i.imgur.com/nG7hZTt.png)

You will have to open up the context menu for `openrndr` in the Gradle menu and select *Reload Gradle Project*. Do not expect that selecting the catch-all *Reload All Gradle Projects* will have the same effect (it won't).