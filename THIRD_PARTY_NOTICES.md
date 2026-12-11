# Third-party notices · RuntimeForensix

The inventory lists each resolved module in the Android release runtime configuration, including metadata aliases and version platforms. “Archive” indicates an AAR or JAR resolved for the Android variant. R8 can remove unused classes. Compiler plugins, build tools and test libraries are outside this inventory and do not ship as app code.

Die Liste enthält alle aufgelösten Module der Android-Release-Laufzeitkonfiguration einschließlich Aliasen und Versionsvorgaben. „Archive“ kennzeichnet aufgelöste AAR- oder JAR-Dateien. R8 kann ungenutzten Code entfernen. Build-Werkzeuge und Testabhängigkeiten gehören nicht zur App.

## Licenses and attributions / Lizenzen und Urheberhinweise

- AndroidX, Jetpack Compose and Material 3 · The Android Open Source Project and contributors. [License from the AndroidX archives](licenses/AndroidX-LICENSE.txt) · [Apache License 2.0](licenses/Apache-2.0.txt).
- Kotlin standard library 2.3.0 · JetBrains s.r.o. and Kotlin contributors. [Kotlin license](licenses/Kotlin-LICENSE.txt). [Upstream Kotlin NOTICE](licenses/Kotlin-NOTICE.txt) is retained for reference and identifies the compiler distribution separately.
- Kotlin Coroutines 1.9.0 · JetBrains s.r.o. and contributors. [Coroutines license](licenses/Coroutines-LICENSE.txt).
- Kotlin Serialization 1.7.3 · JetBrains s.r.o. and contributors. [Serialization license](licenses/Serialization-LICENSE.txt).
- JetBrains Java Annotations 23.0.0 · JetBrains s.r.o. and contributors. [Annotations license](licenses/JetBrains-Annotations-LICENSE.txt).
- Guava ListenableFuture 1.0 · Copyright (C) 2007 The Guava Authors. [Guava license](licenses/Guava-LICENSE.txt).
- JSpecify 1.0.0 · The JSpecify Authors. [JSpecify license](licenses/JSpecify-LICENSE.txt).
- Shizuku API 13.1.5 · Copyright (c) 2021 RikkaW. [Full MIT license](licenses/Shizuku-API-MIT.txt). The separate Shizuku manager is installed by the user.

- GitHub mark, Primer Octicons · MIT ([Octicons-MIT.txt](licenses/Octicons-MIT.txt)) · https://github.com/primer/octicons/tree/3f36397ea8dc694ec2e5f10440a8a1baa19acaa7

These third-party terms remain in effect. RuntimeForensix's proprietary freeware terms apply to the RuntimeForensix-owned application and assets. Die Freeware-Lizenz von RuntimeForensix lässt die Bedingungen der Drittanbieter unberührt.

## Resolved runtime graph / Aufgelöster Laufzeitgraph

| Component | Relationship | Artifact | License |
|---|---|---|---|
| `androidx.activity:activity-compose:1.13.0` | Direct | Archive | Apache-2.0 |
| `androidx.activity:activity-ktx:1.13.0` | Transitive | Archive | Apache-2.0 |
| `androidx.activity:activity:1.13.0` | Transitive | Archive | Apache-2.0 |
| `androidx.annotation:annotation-experimental:1.4.1` | Transitive | Archive | Apache-2.0 |
| `androidx.annotation:annotation-jvm:1.9.1` | Transitive | Archive | Apache-2.0 |
| `androidx.annotation:annotation:1.9.1` | Transitive | Metadata only | Apache-2.0 |
| `androidx.appcompat:appcompat-resources:1.7.1` | Transitive | Archive | Apache-2.0 |
| `androidx.appcompat:appcompat:1.7.1` | Direct | Archive | Apache-2.0 |
| `androidx.arch.core:core-common:2.2.0` | Transitive | Archive | Apache-2.0 |
| `androidx.arch.core:core-runtime:2.2.0` | Transitive | Archive | Apache-2.0 |
| `androidx.autofill:autofill:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.collection:collection-jvm:1.5.0` | Transitive | Archive | Apache-2.0 |
| `androidx.collection:collection-ktx:1.5.0` | Transitive | Archive | Apache-2.0 |
| `androidx.collection:collection:1.5.0` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.animation:animation-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.animation:animation-core-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.animation:animation-core:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.animation:animation:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.foundation:foundation-android:1.11.3` | Direct | Archive | Apache-2.0 |
| `androidx.compose.foundation:foundation-layout-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.foundation:foundation-layout:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.foundation:foundation:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.material3:material3-android:1.4.0` | Direct | Archive | Apache-2.0 |
| `androidx.compose.material:material-ripple-android:1.11.3` | Direct | Archive | Apache-2.0 |
| `androidx.compose.material:material-ripple:1.8.1` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.runtime:runtime-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.runtime:runtime-annotation-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.runtime:runtime-annotation:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.runtime:runtime-retain-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.runtime:runtime-retain:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.runtime:runtime-saveable-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.runtime:runtime-saveable:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.runtime:runtime:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.ui:ui-android:1.11.3` | Direct | Archive | Apache-2.0 |
| `androidx.compose.ui:ui-geometry-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.ui:ui-geometry:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.ui:ui-graphics-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.ui:ui-graphics:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.ui:ui-text-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.ui:ui-text:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.ui:ui-unit-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.ui:ui-unit:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.ui:ui-util-android:1.11.3` | Transitive | Archive | Apache-2.0 |
| `androidx.compose.ui:ui-util:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.compose.ui:ui:1.11.3` | Transitive | Metadata only | Apache-2.0 |
| `androidx.concurrent:concurrent-futures:1.1.0` | Transitive | Archive | Apache-2.0 |
| `androidx.core:core-ktx:1.18.0` | Transitive | Archive | Apache-2.0 |
| `androidx.core:core-viewtree:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.core:core:1.18.0` | Transitive | Archive | Apache-2.0 |
| `androidx.cursoradapter:cursoradapter:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.customview:customview-poolingcontainer:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.customview:customview:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.documentfile:documentfile:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.drawerlayout:drawerlayout:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.dynamicanimation:dynamicanimation:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.emoji2:emoji2-views-helper:1.4.0` | Transitive | Archive | Apache-2.0 |
| `androidx.emoji2:emoji2:1.4.0` | Transitive | Archive | Apache-2.0 |
| `androidx.fragment:fragment:1.5.4` | Transitive | Archive | Apache-2.0 |
| `androidx.graphics:graphics-path:1.0.1` | Transitive | Archive | Apache-2.0 |
| `androidx.interpolator:interpolator:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.legacy:legacy-support-core-utils:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-common-java8:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-common-jvm:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-common:2.9.4` | Transitive | Metadata only | Apache-2.0 |
| `androidx.lifecycle:lifecycle-livedata-core-ktx:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-livedata-core:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-livedata:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-process:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-runtime-android:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-runtime-compose-android:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-runtime-compose:2.9.4` | Transitive | Metadata only | Apache-2.0 |
| `androidx.lifecycle:lifecycle-runtime-ktx-android:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-runtime-ktx:2.9.4` | Transitive | Metadata only | Apache-2.0 |
| `androidx.lifecycle:lifecycle-runtime:2.9.4` | Transitive | Metadata only | Apache-2.0 |
| `androidx.lifecycle:lifecycle-viewmodel-android:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-viewmodel-ktx:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-viewmodel-savedstate-android:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.lifecycle:lifecycle-viewmodel-savedstate:2.9.4` | Transitive | Metadata only | Apache-2.0 |
| `androidx.lifecycle:lifecycle-viewmodel:2.9.4` | Transitive | Archive | Apache-2.0 |
| `androidx.loader:loader:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.localbroadcastmanager:localbroadcastmanager:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.navigationevent:navigationevent-android:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.navigationevent:navigationevent-compose-android:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.navigationevent:navigationevent-compose:1.0.0` | Transitive | Metadata only | Apache-2.0 |
| `androidx.navigationevent:navigationevent:1.0.0` | Transitive | Metadata only | Apache-2.0 |
| `androidx.print:print:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.profileinstaller:profileinstaller:1.4.0` | Transitive | Archive | Apache-2.0 |
| `androidx.resourceinspection:resourceinspection-annotation:1.0.1` | Transitive | Archive | Apache-2.0 |
| `androidx.savedstate:savedstate-android:1.3.2` | Transitive | Archive | Apache-2.0 |
| `androidx.savedstate:savedstate-compose-android:1.3.2` | Transitive | Archive | Apache-2.0 |
| `androidx.savedstate:savedstate-compose:1.3.2` | Transitive | Metadata only | Apache-2.0 |
| `androidx.savedstate:savedstate-ktx:1.3.2` | Transitive | Archive | Apache-2.0 |
| `androidx.savedstate:savedstate:1.3.2` | Transitive | Metadata only | Apache-2.0 |
| `androidx.startup:startup-runtime:1.1.1` | Transitive | Archive | Apache-2.0 |
| `androidx.tracing:tracing:1.2.0` | Transitive | Archive | Apache-2.0 |
| `androidx.transition:transition:1.6.0` | Transitive | Archive | Apache-2.0 |
| `androidx.vectordrawable:vectordrawable-animated:1.1.0` | Transitive | Archive | Apache-2.0 |
| `androidx.vectordrawable:vectordrawable:1.1.0` | Transitive | Archive | Apache-2.0 |
| `androidx.versionedparcelable:versionedparcelable:1.1.1` | Transitive | Archive | Apache-2.0 |
| `androidx.viewpager:viewpager:1.0.0` | Transitive | Archive | Apache-2.0 |
| `androidx.window:window-core-android:1.5.0` | Transitive | Archive | Apache-2.0 |
| `androidx.window:window-core:1.5.0` | Transitive | Metadata only | Apache-2.0 |
| `androidx.window:window:1.5.0` | Transitive | Archive | Apache-2.0 |
| `com.google.guava:listenablefuture:1.0` | Transitive | Archive | Apache-2.0 |
| `dev.rikka.shizuku:aidl:13.1.5` | Transitive | Archive | MIT |
| `dev.rikka.shizuku:api:13.1.5` | Direct | Archive | MIT |
| `dev.rikka.shizuku:provider:13.1.5` | Direct | Archive | MIT |
| `dev.rikka.shizuku:shared:13.1.5` | Transitive | Archive | MIT |
| `org.jetbrains.kotlin:kotlin-stdlib:2.3.0` | Transitive | Archive | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0` | Transitive | Archive | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-coroutines-bom:1.9.0` | Transitive | Metadata only | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm:1.9.0` | Transitive | Archive | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0` | Transitive | Metadata only | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-serialization-bom:1.7.3` | Transitive | Metadata only | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-serialization-core-jvm:1.7.3` | Transitive | Archive | Apache-2.0 |
| `org.jetbrains.kotlinx:kotlinx-serialization-core:1.7.3` | Transitive | Metadata only | Apache-2.0 |
| `org.jetbrains:annotations:23.0.0` | Transitive | Archive | Apache-2.0 |
| `org.jspecify:jspecify:1.0.0` | Transitive | Archive | Apache-2.0 |
