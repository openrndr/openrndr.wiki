# OPENRNDR

Our most maintained documentation is the [OPENRNDR guide](https://guide.openrndr.org)

There is also an auto-generated [API documentation](https://api.openrndr.org/). 

To contribute to it:
1. Fork this repo, clone your fork and get familiar with OPENRNDR.
1. Take a look at https://api.openrndr.org/ and find an undocumented section you know about.
1. Find the corresponding Kotlin file in this repo and add missing comments. 
1. Read about the [suggested style](https://developers.google.com/style).
1. To generate the api page locally to verify your newly added comments appear correctly, see [this action](https://github.com/openrndr/openrndr/blob/master/.github/workflows/release-apidocs.yml). Currently on line 15 I see the following: ./gradlew dokkaHtmlMultiModule -Dorg.gradle.jvmargs=-Xmx1536M. Running that command on the command line creates the html documentation under the build/dokka/htmlMultiModule/ folder.
1. Open the index.html in that folder in your browser and if something is off, tweak your comments.
1. Either go back to 2 or send Pull Requests from your fork.