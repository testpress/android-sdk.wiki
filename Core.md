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

## Initialize testpress sdk
This method will handle both sdk initialization & authentication.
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
- baseUrl - Base url of institute.
- userId - User's social account id (if provider is fb or google) or testpress username(for Provider.TESTPRESS).
- accessToken - User's social account access token(if provider is fb or google) or testpress password(for Provider.TESTPRESS).
- provider - Provider.FACEBOOK or Provider.GOOGLE or Provider.TESTPRESS.
- callback - Callback which will be call on success or failure.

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
If the session is not available, New session is to be create by initialize the sdk again.

```java
 public static boolean hasActiveSession(Context context)
```

**Parameters:**
- context - Current activity context.

**Returns:**

boolean - True if has active session, false otherwise.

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