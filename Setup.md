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
BINTRAY_USER=<your-bintray-username>
BINTRAY_KEY=<your-bintray-key> # Get API key from https://bintray.com/profile/edit
# We have to provide GPG Signing key to Bintray to automatically sign our uploaded
# content(files) & Provide the passphrase(password) used to generate the private key here.
PASS_PHRASE=<your-pass-phrase>
# Just give some developer details to display in pom file
POM_DEVELOPER_ID=<github-username/bintray-username>
POM_DEVELOPER_NAME=<developer-name-to-be-displayed>
```

## To release new SDK version
Once you tested the SDK well & ready to publish, do the following steps.
1. Increase the version name on `VERSION_NAME` field in project level `gradle.properties`.
2. Run `./gradlew clean build bintrayUpload` in the terminal from your project path (before that your global gradle.properties needs to be updated as mentioned above)
3. Once it's uploaded, go to https://bintray.com/testpress and check the latest version is released for all modules under `Latest Activity`, if any module is not available with the latest version then go to the specific module & if it shows unpublished files available warning then publish it.
4. Commit the version update change & push it to Github & Create a release in GitHub.