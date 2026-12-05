---
name: android-project-scaffolder
description: Use when the user asks to create a new Android/Flutter/Kotlin project using the IDE's templates (Plain Editor, Library AAR/JVM, No Activity, Empty/Basic Activity, Compose Activity, Bottom Navigation, Navigation drawer, Responsive activity, Game Activity, Native C++, Flutter Activity) - e.g. "make me a native C++ calculator app". This skill gives the exact project structure, build files and config. It contains NO app logic - the app's own code (calculator, etc.) must be written fresh by Claude for each request.
---

# Android / Flutter Project Scaffolder

## How to use this skill

1. Pick the project type from the table below based on what the user asked.
2. Create the **full folder structure and every config/build file** for that type (templates are in this file). Replace the placeholders.
3. Then write the app's real code (UI, logic, JNI functions, etc.) yourself, based on the user's request (basic or advanced). This skill does **not** contain feature code such as a calculator; the placeholder "hello" code in the templates is only a starting skeleton and must be replaced.
4. Check the consistency rules at the end before delivering.

## Placeholders

| Placeholder | Meaning | Example |
|---|---|---|
| `{{APP_NAME}}` | Project / root folder name | `MyCalculator` |
| `{{PACKAGE}}` | Package / namespace | `com.example.mycalculator` |
| `{{PACKAGE_PATH}}` | Package with `/` | `com/example/mycalculator` |
| `{{LIB_NAME}}` | Native library name (CMake target) | `mycalculator` |

## Project types (the IDE's "Choose Template" list)

| IDE template | User might say | Section | Status |
|---|---|---|---|
| **Native C++** | native C++ app, JNI, NDK, C++ calculator/game/engine | 1 | verified from a real project |
| **Compose Activity** | Compose app, modern UI app | 2 | top-level structure from a screenshot |
| **Library (AAR)** | Android library, AAR, SDK for Android | 3 | verified from a real project |
| **Library (JVM)** | JVM library, Kotlin library, plain Java/Kotlin library | 4 | verified from a real project |
| **Flutter Activity** | Flutter app / template | 5 | verified from a real project |
| Empty Activity, No Activity, Basic Activity, Bottom Navigation, Navigation drawer, Responsive activity, Game Activity, Plain Editor | simple screen app, app without UI, toolbar + FAB app, tabs app, drawer app, tablet/foldable app, game, just files/scripts | 6 | derived from section 1 + standard Android patterns (file contents not seen) |

Choosing: if the user does not name a template, pick the closest one from this table and say which you chose in one line. If the request needs C++ code (calculator, game engine, heavy computation) use **Native C++** (or **Game Activity** for a real game loop). For a normal app with no C++ and no Compose, use **Empty Activity** (section 6).

## Shared toolchain (versions used in the user's existing projects)

- Android Gradle Plugin **9.4.1**, Kotlin **2.4.21**, Gradle wrapper **9.8.2**
- compileSdk **37**, minSdk **23**, JVM target **17**
- core-ktx 1.19.1, appcompat 1.8.0, material 1.14.0, constraintlayout 2.2.2, coroutines 1.11.0
- NDK **30.0.15729638**, CMake **4.1.2**
- Environment: projects are built on-device with an Android IDE (paths like `/data/data/com.acside/files/home/...`). `local.properties` is machine-specific: do not generate or overwrite it.
- Always include the Gradle wrapper files (`gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.properties`, `gradle-wrapper.jar`). The properties file uses:

```
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-9.8.2-bin.zip
networkTimeout=10000
validateDistributionUrl=true
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

---

# 1. Android app with native C++ (Kotlin + JNI + CMake)

## Structure

```
{{APP_NAME}}/
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/ (gradle-wrapper.jar, gradle-wrapper.properties)
└── app/
    ├── build.gradle
    ├── proguard-rules.pro
    └── src/main/
        ├── AndroidManifest.xml
        ├── cpp/
        │   ├── CMakeLists.txt
        │   └── native-lib.cpp
        ├── kotlin/{{PACKAGE_PATH}}/MainActivity.kt
        └── res/
            ├── layout/activity_main.xml
            ├── values/ (strings.xml, colors.xml, themes.xml)
            ├── values-night/ (colors.xml, themes.xml)
            ├── xml/ (backup_rules.xml, data_extraction_rules.xml)
            ├── drawable/, drawable-v24/        # launcher icon layers
            └── mipmap-*/                       # ic_launcher, ic_launcher_round
```

## Root files

`build.gradle`
```groovy
// Top-level build file where you can add configuration options common to all sub-projects/modules.
plugins {
    alias(libs.plugins.android.application) apply false
}

tasks.register('clean', Delete) {
    delete rootProject.buildDir
}
```

`settings.gradle`
```groovy
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.name = "{{APP_NAME}}"

include(":app")
```

`gradle.properties`
```properties
org.gradle.jvmargs=-Xmx1024m -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
```

`gradle/libs.versions.toml`
```toml
[versions]
agp = "9.4.1"
kotlin = "2.4.21"
coreKtx = "1.19.1"
appcompat = "1.8.0"
material = "1.14.0"
constraintlayout = "2.2.2"

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }

[libraries]
androidx-core-ktx = { group = "androidx.core", name = "core-ktx", version.ref = "coreKtx" }
androidx-appcompat = { group = "androidx.appcompat", name = "appcompat", version.ref = "appcompat" }
material = { group = "com.google.android.material", name = "material", version.ref = "material" }
androidx-constraintlayout = { group = "androidx.constraintlayout", name = "constraintlayout", version.ref = "constraintlayout" }
```

## `app/build.gradle`
```groovy
plugins {
    alias(libs.plugins.android.application)
}

android {
    namespace '{{PACKAGE}}'
    compileSdk 37
    ndkVersion '30.0.15729638'

    defaultConfig {
        applicationId '{{PACKAGE}}'
        minSdk 23
        targetSdk 34
        versionCode 1
        versionName '1.0'
    }

    buildFeatures {
        viewBinding true
    }

    externalNativeBuild {
        cmake {
            path 'src/main/cpp/CMakeLists.txt'
            version '4.1.2'
        }
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
    kotlin {
        compilerOptions {
            jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17)
        }
    }
}

dependencies {
    implementation libs.androidx.core.ktx
    implementation libs.androidx.appcompat
    implementation libs.material
    implementation libs.androidx.constraintlayout
}
```

## `AndroidManifest.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/AppTheme">
        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```
Add `<uses-permission>` lines only if the feature needs them. Do not add unused permissions or services.

## Native files (skeleton only - replace with the real logic)

`app/src/main/cpp/CMakeLists.txt`
```cmake
cmake_minimum_required(VERSION 4.1.2)

project("{{LIB_NAME}}")

add_library({{LIB_NAME}} SHARED
        native-lib.cpp)       # list every .cpp file here

target_link_libraries({{LIB_NAME}}
        android
        log)
```

`app/src/main/cpp/native-lib.cpp` (skeleton)
```cpp
#include <jni.h>
#include <string>

extern "C" JNIEXPORT jstring JNICALL
Java_{{PACKAGE_WITH_UNDERSCORES}}_MainActivity_stringFromJNI(
        JNIEnv* env,
        jobject /* this */) {
    std::string hello = "Hello from C++";
    return env->NewStringUTF(hello.c_str());
}
```

`MainActivity.kt` (skeleton, ViewBinding pattern)
```kotlin
package {{PACKAGE}}

import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import {{PACKAGE}}.databinding.ActivityMainBinding

class MainActivity : AppCompatActivity() {

    private var _binding: ActivityMainBinding? = null
    private val binding: ActivityMainBinding
        get() = checkNotNull(_binding) { "Activity has been destroyed" }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        _binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.textView.text = stringFromJNI()
    }

    override fun onDestroy() {
        super.onDestroy()
        _binding = null
    }

    external fun stringFromJNI(): String

    companion object {
        init {
            System.loadLibrary("{{LIB_NAME}}")
        }
    }
}
```

## Resources

`res/layout/activity_main.xml` (skeleton, ConstraintLayout root with `@+id/textView`; replace with the real UI)

`res/values/strings.xml`
```xml
<resources>
    <string name="app_name">{{APP_NAME}}</string>
</resources>
```

`res/values/themes.xml` and `res/values-night/themes.xml`
```xml
<resources xmlns:tools="http://schemas.android.com/tools">
  <style name="Base.AppTheme" parent="Theme.Material3.DayNight.NoActionBar">
  </style>

  <style name="AppTheme" parent="Base.AppTheme" />
</resources>
```

`res/values/colors.xml` and `res/values-night/colors.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>

</resources>
```

`res/xml/backup_rules.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<full-backup-content>
</full-backup-content>
```

`res/xml/data_extraction_rules.xml`
```xml
<?xml version="1.0" encoding="utf-8"?>
<data-extraction-rules>
  <cloud-backup>
  </cloud-backup>
</data-extraction-rules>
```

`app/proguard-rules.pro`: default comment-only file (no rules needed unless minify is enabled).

Launcher icons: the manifest references `@mipmap/ic_launcher` and `@mipmap/ic_launcher_round`. Generate/copy adaptive icon resources (`mipmap-anydpi-v26/*.xml`, `drawable/ic_launcher_background.xml`, `drawable-v24/ic_launcher_foreground.xml`, `mipmap-*/*.webp`), or remove the `icon`/`roundIcon` attributes if no icons are created.

## Native-specific rules
- JNI function name = `Java_` + package (dots to `_`) + `_` + ClassName + `_` + methodName. A literal `_` in a package/class/method name is written `_1`.
- `System.loadLibrary("X")` must match `add_library(X ...)` in CMake.
- Every new `.cpp` file must be added to `add_library(...)`.
- Prefer `extern "C"` for JNI entry points; keep the real logic in plain C++ classes/functions called from them.
- For a larger native app, put headers and sources in `cpp/` (or subfolders) and list them in CMake.

---

# 2. Android Compose app

Observed structure (from the user's `MyComposeActivity4` project; only the top-level layout was visible):

```
{{APP_NAME}}/
├── app/
├── gradle/
├── build.gradle
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle.kts
```

Contents of the files inside `app/` and `gradle/` were not provided, so follow the same conventions as section 1 and add Compose on top:
- Root: `settings.gradle.kts` + `build.gradle` + `gradle.properties` + wrapper, with `gradle/libs.versions.toml` as the version catalog (same repositories and `FAIL_ON_PROJECT_REPOS` setup as above).
- `app/build.gradle(.kts)`: `com.android.application`, `compileSdk 37`, `minSdk 23`, JVM 17, `buildFeatures { compose true }`, Compose BOM + `material3`, `ui`, `ui-tooling-preview`, `activity-compose`.
- `app/src/main/kotlin/{{PACKAGE_PATH}}/MainActivity.kt` extending `ComponentActivity` with `setContent { ... }`.
- Look up current Compose BOM / Compose compiler plugin versions that match Kotlin 2.4.21 instead of guessing; if native code is also needed, add the CMake setup from section 1.

---

# 3. Android library (Kotlin, AAR)

## Structure

```
{{APP_NAME}}/
├── settings.gradle.kts
├── gradle.properties
├── README.md
├── gradlew
├── gradlew.bat
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
└── lib/
    ├── build.gradle.kts
    └── src/main/
        ├── kotlin/{{PACKAGE_PATH}}/Library.kt
        └── res/values/strings.xml
```

`settings.gradle.kts`
```kotlin
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
        mavenLocal()
    }
}

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        mavenLocal()
    }
}

rootProject.name = "{{APP_NAME}}"

include("lib")
```

`gradle.properties`
```properties
# AndroidX
android.useAndroidX=true

# Kotlin
kotlin.code.style=official

# Gradle
org.gradle.jvmargs=-Xmx512m -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configureondemand=true

# Android
android.nonTransitiveRClass=true
```

`gradle/libs.versions.toml`
```toml
[versions]
coroutines = "1.11.0"
android-library = "9.4.1"
material = "1.14.0"
core-ktx = "1.19.1"

[libraries]
kotlinx-coroutines-core = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-core", version.ref = "coroutines" }
kotlinx-coroutines-android = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-android", version.ref = "coroutines" }
material = { module = "com.google.android.material:material", version.ref = "material" }
androidx-core-ktx = { module = "androidx.core:core-ktx", version.ref = "core-ktx" }

[plugins]
android-library = { id = "com.android.library", version.ref = "android-library" }
```

`lib/build.gradle.kts`
```kotlin
plugins { alias(libs.plugins.android.library) }

android {
    namespace = "{{PACKAGE}}"
    compileSdk = 37

    defaultConfig { minSdk = 23 }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }

    kotlin { compilerOptions { jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17) } }
}

dependencies {
    implementation(libs.kotlinx.coroutines.core)
    implementation(libs.kotlinx.coroutines.android)
    implementation(libs.material)
    implementation(libs.androidx.core.ktx)
}
```

`lib/src/main/kotlin/{{PACKAGE_PATH}}/Library.kt`: a `Library` class with KDoc-documented public methods (write the real API here).

`lib/src/main/res/values/strings.xml`: library strings (prefix resource names to avoid clashes with consuming apps).

Rules: use `api(...)` for dependencies whose types appear in the public API, `implementation(...)` otherwise; write a real `README.md` (no template checklist); add tests under `lib/src/test/kotlin/` if requested.

---

# 4. JVM Kotlin library (JAR)

## Structure (matches the user's MyLibrary3 screenshot)

```
{{APP_NAME}}/
├── gradle/
│   ├── wrapper/ (gradle-wrapper.jar, gradle-wrapper.properties)
│   └── libs.versions.toml
├── lib/
│   ├── src/
│   │   ├── main/kotlin/{{PACKAGE_PATH}}/Library.kt
│   │   └── test/kotlin/{{PACKAGE_PATH}}/LibraryTest.kt
│   └── build.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
└── settings.gradle.kts
```

`settings.gradle.kts`
```kotlin
plugins {
    // Apply the foojay-resolver plugin to allow automatic download of JDKs
    id("org.gradle.toolchains.foojay-resolver-convention") version "1.0.0"
}

rootProject.name = "{{APP_NAME}}"

include("lib")
```

`gradle.properties`
```properties
org.gradle.configuration-cache=true
org.gradle.caching=true
```

`gradle/libs.versions.toml`
```toml
[versions]
commons-math3 = "3.6.1"
guava = "33.7.2-jre"
junit-jupiter-engine = "6.1.3"

[libraries]
commons-math3 = { module = "org.apache.commons:commons-math3", version.ref = "commons-math3" }
guava = { module = "com.google.guava:guava", version.ref = "guava" }
junit-jupiter-engine = { module = "org.junit.jupiter:junit-jupiter-engine", version.ref = "junit-jupiter-engine" }

[plugins]
kotlin-jvm = { id = "org.jetbrains.kotlin.jvm", version = "2.4.21" }
```
Keep only the libraries the project really needs (commons-math3 / guava are just the defaults of the template).

`lib/build.gradle.kts`
```kotlin
plugins {
    alias(libs.plugins.kotlin.jvm)
    `java-library`
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation("org.jetbrains.kotlin:kotlin-test")
    testImplementation(libs.junit.jupiter.engine)
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")

    // exported to consumers
    api(libs.commons.math3)

    // internal only
    implementation(libs.guava)
}

java { toolchain { languageVersion = JavaLanguageVersion.of(21) } }

tasks.named<Test>("test") {
    useJUnitPlatform()
}
```

`Library.kt` / `LibraryTest.kt`: write the real class and matching `kotlin.test` tests (`@Test`, `assertTrue`, `assertEquals`).

Commands: `./gradlew :lib:test`, `./gradlew :lib:jar`.

---

# 5. Flutter app (Material 3 template)

## Structure

```
{{APP_NAME}}/
├── pubspec.yaml
├── l10n.yaml
├── lib/
│   ├── main.dart
│   └── l10n/
│       └── app_en.arb          # app_localizations*.dart are generated
└── android/
    ├── .gitignore
    ├── settings.gradle
    ├── build.gradle
    ├── gradle.properties
    ├── gradlew, gradlew.bat, gradle/wrapper/
    └── app/
        ├── build.gradle
        ├── CMakeLists.txt        # only if native code is needed
        ├── proguard-rules.pro
        └── src/main/
            ├── AndroidManifest.xml
            ├── java/{{PACKAGE_PATH}}/MainActivity.kt
            └── res/ (values/styles.xml, drawable/launch_background.xml, mipmap-*)
```

`pubspec.yaml`
```yaml
name: {{FLUTTER_PACKAGE_NAME}}
description: A modern Flutter app template with Material 3 design
publish_to: 'none'
version: 1.0.0+1

environment:
  sdk: '>=3.5.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  dynamic_color: ^1.7.0
  flutter_localizations:
    sdk: flutter

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0

flutter:
  uses-material-design: true
  generate: true
```

`l10n.yaml`
```yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
```

`lib/l10n/app_en.arb`
```json
{
  "@@locale": "en",
  "appTitle": "{{APP_NAME}}",
  "helloMessage": "Hello"
}
```

`lib/main.dart` structure (write the real screens yourself):
- `main()` -> `runApp(const MyApp())`
- `MyApp` returns `DynamicColorBuilder` wrapping `MaterialApp` with `useMaterial3: true`, `lightDynamic?.harmonized() ?? ColorScheme.fromSeed(seedColor: ..., brightness: ...)` for light and dark, `themeMode: ThemeMode.system`, `AppLocalizations.delegate` + `GlobalMaterialLocalizations.delegate`, `GlobalWidgetsLocalizations.delegate`, `GlobalCupertinoLocalizations.delegate`, `supportedLocales: AppLocalizations.supportedLocales`, `onGenerateTitle`.
- Import own files as `package:{{FLUTTER_PACKAGE_NAME}}/...`.

`android/settings.gradle`
```groovy
pluginManagement {
    def flutterSdkPath = {
        def properties = new Properties()
        file("local.properties").withInputStream { properties.load(it) }
        def flutterSdkPath = properties.getProperty("flutter.sdk")
        assert flutterSdkPath != null, "flutter.sdk not set in local.properties"
        return flutterSdkPath
    }()

    includeBuild("$flutterSdkPath/packages/flutter_tools/gradle")

    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}

plugins {
    id "dev.flutter.flutter-plugin-loader" version "1.0.0"
    id "com.android.application" version "8.13.0" apply false
    id "org.jetbrains.kotlin.android" version "2.3.10" apply false
}

include ":app"
```

`android/build.gradle`
```groovy
buildscript {
    ext.kotlin_version = '2.3.10'
    repositories {
        google()
        mavenCentral()
    }

    dependencies {
        classpath 'com.android.tools.build:gradle:8.13.0'
        classpath "org.jetbrains.kotlin:kotlin-gradle-plugin:2.3.10"
    }
}

allprojects {
    repositories {
        google()
        mavenCentral()
    }
}

rootProject.buildDir = '../build'
subprojects {
    project.buildDir = "${rootProject.buildDir}/${project.name}"
}
subprojects {
    project.evaluationDependsOn(':app')
}

tasks.register("clean", Delete) {
    delete rootProject.buildDir
}
```

`android/gradle.properties`
```properties
android.nonTransitiveRClass=true
org.gradle.daemon.idletimeout=10800000
systemProp.user.country=US
systemProp.user.language=en
org.gradle.daemon=true
org.gradle.parallel=true
org.gradle.jvmargs=-Dfile.encoding\=UTF-8 -Dsun.jnu.encoding\=UTF-8 -Duser.language\=en -Duser.country\=US -Xmx4048m -XX\:MaxMetaspaceSize\=512m -XX\:+HeapDumpOnOutOfMemoryError
android.enableJetifier=true
android.useAndroidX=true
android.defaults.buildfeatures.buildconfig=true
systemProp.sun.jnu.encoding=UTF-8
systemProp.file.encoding=UTF-8
org.gradle.configureondemand=false
```
Flutter's Android wrapper uses Gradle **9.0.0** (`gradle-9.0.0-bin.zip`), not 9.8.2.

`android/app/build.gradle`
```groovy
plugins {
    id "com.android.application"
    id "kotlin-android"
    id "dev.flutter.flutter-gradle-plugin"
}

def localProperties = new Properties()
def localPropertiesFile = rootProject.file('local.properties')
if (localPropertiesFile.exists()) {
    localPropertiesFile.withReader('UTF-8') { reader ->
        localProperties.load(reader)
    }
}

def flutterVersionCode = localProperties.getProperty('flutter.versionCode')
if (flutterVersionCode == null) {
    flutterVersionCode = '1'
}

def flutterVersionName = localProperties.getProperty('flutter.versionName')
if (flutterVersionName == null) {
    flutterVersionName = '1.0'
}

android {
    namespace "{{PACKAGE}}"
    compileSdk 35

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }

    sourceSets {
        main.java.srcDirs += 'src/main/kotlin'
    }

    defaultConfig {
        applicationId "{{PACKAGE}}"
        minSdk 23
        targetSdk 35
        versionCode flutterVersionCode.toInteger()
        versionName flutterVersionName
    }

    buildTypes {
        release {
            signingConfig signingConfigs.debug   // replace with a real keystore before publishing
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}

flutter {
    source '../..'
}

dependencies {
    implementation "org.jetbrains.kotlin:kotlin-stdlib-jdk8:2.3.10"
}
```
Only if native C++ is required in the Flutter app, add `ndkVersion`, `externalNativeBuild { cmake { path "CMakeLists.txt"; version "..." } }` and a real `add_library(...)` in `android/app/CMakeLists.txt`. Otherwise leave native config out entirely.

`MainActivity.kt`
```kotlin
package {{PACKAGE}}

import io.flutter.embedding.android.FlutterActivity

class MainActivity: FlutterActivity()
```

`AndroidManifest.xml`: `INTERNET` permission, `application` with `android:enableOnBackInvokedCallback="true"`, `MainActivity` (exported, `singleTop`, `LaunchTheme`, the long `configChanges` list, `hardwareAccelerated`, `adjustResize`), `NormalTheme` meta-data, `<meta-data android:name="flutterEmbedding" android:value="2" />`, and a `<queries>` block for https VIEW intents.

`android/app/proguard-rules.pro` must contain the Flutter keep rules:
```
-keep class io.flutter.app.** { *; }
-keep class io.flutter.plugin.**  { *; }
-keep class io.flutter.util.**  { *; }
-keep class io.flutter.view.**  { *; }
-keep class io.flutter.**  { *; }
-keep class io.flutter.plugins.**  { *; }
-dontwarn io.flutter.embedding.**
```

Do not hand-write generated files: `lib/l10n/app_localizations*.dart` (run `flutter gen-l10n`), `.flutter-plugins-dependencies`, `GeneratedPluginRegistant.java`, `pubspec.lock`, `android/local.properties`.

Commands: `flutter pub get`, `flutter gen-l10n`, `flutter run`, `flutter build apk --release`.

---

# 6. Other IDE templates (derived; adapt section 1)

These templates were seen only as names/previews in the IDE's template chooser, so their exact files were not available. Build them from section 1 (same root files, same `libs.versions.toml` style, same toolchain, ViewBinding, `Theme.Material3.DayNight.NoActionBar`) and change only what is listed. Do not guess new library versions: when a template needs an extra library (Navigation, games-activity, window-size-class), look up its current stable version first.

**Empty Activity** - Section 1 without anything native: no `cpp/` folder, no `externalNativeBuild`, no `ndkVersion`, no `System.loadLibrary`. One `MainActivity` + `activity_main.xml` (ConstraintLayout) + ViewBinding.

**No Activity** - Same module setup as Empty Activity, but the manifest has an `<application>` with no `<activity>` (no launcher entry) and there is no `MainActivity.kt` / layout. Used as a base when the user will add components (services, activities) later.

**Basic Activity** - Empty Activity plus Material app-bar structure: `CoordinatorLayout` + `AppBarLayout` + `MaterialToolbar`, a `FloatingActionButton` (the preview shows a "+" FAB), an options menu (`res/menu/menu_main.xml`, inflated in `onCreateOptionsMenu`), and a content layout (`content_main.xml`).

**Bottom Navigation** - Empty Activity plus `BottomNavigationView` (`res/menu/bottom_nav_menu.xml`), a `NavHostFragment` and `res/navigation/nav_graph.xml`, with one Fragment per tab (each with its own layout and ViewBinding). Add `androidx.navigation:navigation-fragment-ktx` and `navigation-ui-ktx` to the catalog.

**Navigation drawer** - Same navigation setup as Bottom Navigation but with `DrawerLayout` + `NavigationView` (header layout `nav_header.xml`, `res/menu/drawer_menu.xml`), a toolbar with the hamburger toggle, and a FAB as in the preview.

**Responsive activity** - Navigation drawer / bottom navigation that adapts to screen size: alternate layouts under `res/layout-w600dp` / `res/layout-sw600dp` (side `NavigationRail` or permanent drawer on wide screens, bottom bar on phones), optional `SlidingPaneLayout` or a grid for content, and handling of configuration changes / window size classes.

**Game Activity** - Native game template: Section 1's CMake + JNI setup, but with Android's `GameActivity` (AndroidX Games library `androidx.games:games-activity`) instead of a normal `AppCompatActivity`, a native `android_main` entry point, the game-activity native glue sources in CMake, and full-screen/immersive window settings. If the user only wants a simple 2D game, a custom `SurfaceView` (Kotlin) or Canvas loop in an Empty Activity is also acceptable; say which approach you use.

**Plain Editor** - Not an Android project: just a folder of plain files (e.g. `README.md`, `main.sh`, scripts, notes) with no Gradle files and no manifest. Do not create build files for it.

---

# Consistency checklist (check before delivering any project)

- `namespace`, `applicationId`, the Kotlin `package` line and the folder path `{{PACKAGE_PATH}}` all match.
- (Native) JNI function name matches package + class + method; `loadLibrary` name matches CMake `add_library` name; all `.cpp` files are listed in CMake.
- (Native) `ndkVersion` and CMake `version` in Gradle match what is installed; `cmake_minimum_required` is not higher than the CMake version used.
- Every resource referenced in the manifest or layouts exists (icons, themes, strings).
- Versions come from `libs.versions.toml` (Android/JVM projects); no duplicate version numbers in module files.
- Only needed permissions are declared; no unused services.
- The wrapper files are present, and the app/library has real code for the requested feature instead of the hello-world skeleton.
- Library projects: public API documented; `api` vs `implementation` chosen deliberately.
- Flutter: no generated files written by hand; `flutter gen-l10n` run after editing `.arb` files.
- Section 6 templates: any extra library version was looked up, not guessed; non-native templates contain no CMake/NDK settings; Plain Editor has no Gradle files.
