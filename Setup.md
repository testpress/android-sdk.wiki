Add the following lines to `.gradle/gradle.properties` from your home directory.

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
BINTRAY_KEY=<your-bintray-key>
PASS_PHRASE=<your-pass-phrase>
POM_DEVELOPER_ID=<github-username/bintray-username>
POM_DEVELOPER_NAME=<developer-name-to-be-displayed>
```

