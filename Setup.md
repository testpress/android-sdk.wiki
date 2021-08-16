## Update the global gradle.properties
Add the following lines to `.gradle/gradle.properties` from your home directory(create the file if it's not available).

```properties
# To optimize build time add these lines
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.jvmargs=-Xmx2048M

# To support social login in debug mode & APK generated via terminal add these lines
TESTPRESS_KEYSTORE_PATH=/<path-to>/testpress.jks
TESTPRESS_KEYSTORE_PASSWORD=<password>
TESTPRESS_KEY_ALIAS=<alias>
TESTPRESS_KEY_PASSWORD=<password>

# To upload new SDK version to bintray via "./gradlew build bintrayUpload" add these lines
GITHUB_USERNAME=<your-github-username>
GITHUB_ACCESS_KEY=<your-github-personal-token> # Enable write packages permission

# Just give some developer details to display in pom file
POM_DEVELOPER_ID=<github-username
POM_DEVELOPER_NAME=<developer-name-to-be-displayed>
```

## To release new SDK version
Once you tested the SDK well & ready to publish, do the following steps.
1. Increase the version name on `VERSION_NAME` field in project level `gradle.properties`.
2. Run `./gradlew clean build publish` in the terminal from your project path (before that your global gradle.properties needs to be updated as mentioned above)
3. Commit the version update change & push it to Github & Create a release in GitHub.