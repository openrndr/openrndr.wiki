It is important to run tests and make sure they pass before creating pull requests or pushing changes to the repository. They can be run with the following command:

```
./gradlew allTests
```

This will run tests in the JVM but also in a web browser. Some tests attempt to launch Chrome. You can specify which web browser is used for JS tests by editing the `build-logic/openrndr-convention/src/main/kotlin/org/openrndr/convention/kotlin-multiplatform.gradle.kts` file. Inside the `kotlin { ... }` block, after the `jvm { ... }` block, add

```
    js(IR) {
        browser {
            testTask {
                useKarma {
                    useFirefox()
                }
            }
        }
        nodejs()
    }

    wasmJs {
        browser {
            testTask {
                useKarma {
                    useFirefox()
                }
            }
        }
        nodejs()
    }
```
Multiple web browsers are available. Replace `useFirefox()` with your preferred one.