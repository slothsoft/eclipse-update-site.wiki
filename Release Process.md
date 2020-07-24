# Release Process

_This guide was created for issue [#3 Document Release of Plug-ins](https://github.com/slothsoft/eclipse-update-site/issues/3)._

Changes to a regular Maven release are:

- addition of `tycho-versions-plugin` to handle manifest, feature and product versions
- removal of `maven-deploy-plugin`, since we don't need this application in Maven Central

More information on how to release with Tycho can be found [here](https://wiki.eclipse.org/Tycho/Release_Workflow).



# Pre-Release Steps

1. Check XXX - if the application has any of those, it's not releasable yet.
1. Check TODOs and FIXMEs: Create issues for the next milestone(s) or fix them
1. Check documentations for any obvious spelling mistakes (_README.md_ especially)



# Release

    mvn clean release:prepare -DreleaseVersion=1.0.0 -DdevelopmentVersion=1.1.0-SNAPSHOT -DscmCommentPrefix="[#3] " -B
    mvn release:perform



# Post-Release Steps

1. Find the JAR files in *target/checkout/&lt;bundle names>/target/&lt;bundle names>-&lt;version>.jar*
1. Add these JAR(s) to the update site according to [this guide](https://github.com/slothsoft/eclipse-update-site/#how-to-add-new-plug-in--version)
1. Commit changes made during the release plus the new tag
1. Create a GitHub release from the freshly created tag; the description should be taken from the README.md
    - **Title:** v&lt;version>
    - **Description:** &lt;version description>: &#91;Issues](https://github.com/slothsoft/&lt;bundle names>/milestone/x?closed=1)


