Testpress core handles authentication and authorization to access other features in testpress.

# Install

The Gradle dependency is available via jCenter.

```gradle

repositories {
  jcenter()
}

dependencies {
  compile ('com.github.testpress:core:1.0.48@aar') {
      transitive=true
  }
}

```

# Usage

## Initialize testpress SDK
This method will handle both SDK initialization & authentication.
On successful initialization, TestpressSession will be stored in shared preferences.
```java
public static void initialize(Context context,
                              InstituteSettings instituteSettings,
                              String userId,
                              String accessToken,
                              Provider provider,
                              TestpressCallback<TestpressSession> callback)
```

**Parameters:**
- context - Current activity context.
- baseUrl - Base URL of the institute.
- userId - User's social account id (if provider is FB or Google) or testpress username(for Provider.TESTPRESS).
- accessToken - User's social account access token(if the provider is FB or Google) or testpress password(for Provider.TESTPRESS).
- provider - Provider.FACEBOOK or Provider.GOOGLE or Provider.TESTPRESS.
- callback - Callback which will be called on success or failure.

#### Usage example:

```java
InstituteSettings instituteSettings = new InstituteSettings("http://demo.testpress.in");
TestpressSdk.initialize(this,
                        instituteSettings,
                        "1234567890123456",
                        "EAARr9TIe9j8BAIW4lNdY01vAHJ4IQ....",
                        TestpressSdk.Provider.FACEBOOK,
                        new TestpressCallback<TestpressSession>() {
                            @Override
                            public void onSuccess(TestpressSession session) {
                                    // your code...
                                }
                            }

                            @Override
                            public void onException(TestpressException e) {
                                if (e.isNetworkError()) {
                                        // Internet unavailable
                                 } else if (e.isClientError()) {
                                        // Wrong param(userId or accessToken or provider is wrong),
                                        // check e.getMessage()
                                 } else {
                                        // Server error or unexpected error, check e.getMessage()
                                 }
                            }
                        });

```

---

## Check Has Active Session

Check whether the active session is available in the shared preferences.
If the session is not available, the w session needs to be created by initializing the SDK again.

```java
 public static boolean hasActiveSession(Context context)
```

**Parameters:**
- context - Current activity context.

**Returns:**

boolean - True if has an active session, false otherwise.

#### Usage example:

```java
boolean hasActiveSession = TestpressSdk.hasActiveSession(this);
```

---

## Get active TestpressSession

```java
 public static TestpressSession getTestpressSession(Context context)
```

**Parameters:**
- context - Current activity context.

**Returns:**

TestpressSession - The active session if available, null otherwise.

#### Usage example:

```java
TestpressSession session = TestpressSdk.getTestpressSession(this);
```

---

## Clear Active Session

```java
 public static void clearActiveSession(Context context)
```

**Parameters:**
- context - Current activity context.

#### Usage example:

```java
TestpressSdk.clearActiveSession(this);
```

**Note:**
- If user logout, TestpressSession must have to be clear.

---

## Sample App

Refer the [samples app](https://github.com/testpress/android-sdk/tree/1.0.48/samples/src/main/java/in/testpress/samples/core) for example implementation.