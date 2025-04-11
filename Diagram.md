
```mermaid
graph TD
    subgraph Project Overview
        A[Android Project<br>Package: proxy.kunkka.tts<br>Gradle: 8.2.11<br>Kotlin DSL build.gradle.kts<br>Jetpack Compose-based] --> B[Goal: Integrate AppUpdater<br>Check app version<br>Open download link]
        B --> C[Library: AppUpdater:2.7<br>com.github.javiersantos<br>Uses AlertDialog]
    end

    subgraph Issues & Resolutions
        subgraph Issue 1: Duplicate Classes
            D[Error: checkReleaseDuplicateClasses<br>Duplicate class: INotificationSideChannel] --> E[Cause: Conflict<br>androidx.core:1.12.0 vs<br>com.android.support:support-compat:27.1.1]
            E --> F[Solution: Exclude Support Library<br>Enable Jetifier]
            F --> G[build.gradle.kts<br>implementation 'AppUpdater:2.7' \ exclude 'com.android.support' \]
            F --> H[gradle.properties<br>android.useAndroidX=true<br>android.enableJetifier=true]
        end

        subgraph Issue 2: ClassNotFoundException
            I[Error: ClassNotFoundException<br>android.support.v7.app.AlertDialog.Builder] --> J[Cause: AppUpdater needs AlertDialog.Builder<br>Support Library not in AndroidX project]
            J --> K[Solution: Add androidx.appcompat<br>Ensure exclusion of com.android.support]
            K --> L[build.gradle.kts<br>implementation libs.androidx.appcompat]
        end

        subgraph Issue 3: Theme Requirement
            M[Error: Need Theme.AppCompat<br>For activity with AlertDialog] --> N[Cause: Original Theme<br>android:Theme.Material.Light.NoActionBar<br>Not AppCompat-compatible]
            N --> O[Solution: Switch to Theme.MaterialComponents<br>Add material dependency<br>Define theme attributes]
            O --> P[themes.xml<br>Theme.TTSGo<br>parent=Theme.MaterialComponents.Light.NoActionBar<br>colorPrimary, colorPrimaryVariant, etc.]
            O --> Q[build.gradle.kts<br>implementation libs.material]
            P --> R[colors.xml<br>purple_500: #6200EE<br>teal_200: #03DAC5, etc.]
            O --> S[AndroidManifest.xml<br>android:theme=]
        end

        subgraph Issue 4: Test Failure
            T[Error: Test fails<br>InstrumentationRegistry.targetContext<br>Needs Theme.AppCompat] --> U[Cause: Incorrect theme in test<br>R.style.Theme_Material_Light not found]
            U --> V[Solution: Use Theme.TTSGo in test<br>Apply themed context<br>Add test dependencies]
            V --> W[Test code<br>themedContext.theme.applyStyle R.style.Theme_TTSGo]
            V --> X[build.gradle.kts<br>androidTestImplementation libs.androidx.test.junit<br>androidTestImplementation libs.androidx.test.core]
        end

        subgraph Issue 5: Resource Linking Failure
            Y[Error: processDebugResources<br>Theme.MaterialComponents.Light.NoActionBar not found<br>Missing attributes: colorPrimaryVariant, etc.] --> Z[Cause: Missing material library<br>Undefined Material attributes in themes.xml]
            Z --> AA[Solution: Add material dependency<br>Define attributes in themes.xml]
            AA --> Q
            AA --> P
        end
    end

    subgraph Final Working Setup
        AB[AppUpdater Integrated<br>Checks app version<br>Opens download link] --> AC[Dependencies<br>androidx.core.ktx<br>androidx.appcompat<br>material<br>androidx.lifecycle.runtime.ktx<br>androidx.activity.compose<br>AppUpdater:2.7 excluded com.android.support]
        AC --> AD[libs.versions.toml<br>material: 1.12.0<br>androidx-appcompat: 1.7.0, etc.]
        AB --> AE[Theme<br>Theme.TTSGo<br>Theme.MaterialComponents.Light.NoActionBar]
        AE --> AF[themes.xml & colors.xml<br>Material attributes defined]
        AE --> AG[AndroidManifest.xml<br>Theme applied]
        AB --> AH[Test Working<br>Uses themed context with Theme.TTSGo]
        AB --> AI[Compose UI<br>Coexists with AppUpdater]
    end

    subgraph Recommendations
        AJ[Future Improvement<br>Replace AppUpdater with In-App Updates] --> AK[Benefits<br>No Theme.AppCompat dependency<br>Better Compose integration<br>Easier testing]
        AK --> AL[Dependency<br>com.google.android.play:app-update-ktx:2.1.0]
        AK --> AM[Implementation<br>Compose: AppUpdateChecker<br>Test: ActivityScenario]
    end

    %% Flow of issues
    A --> D
    F --> I
    K --> M
    O --> T
    V --> Y
    AA --> AB
    AB --> AJ

    %% Styling
    classDef issue fill:#f9a825,stroke:#333,stroke-width:2px
    classDef cause fill:#ef5350,stroke:#333,stroke-width:2px
    classDef solution fill:#66bb6a,stroke:#333,stroke-width:2px
    classDef final fill:#42a5f5,stroke:#333,stroke-width:2px
    classDef recommendation fill:#ab47bc,stroke:#333,stroke-width:2px

    class D,I,M,T,Y issue
    class E,J,N,U,Z cause
    class F,K,O,V,AA solution
    class AB,AC,AD,AE,AF,AG,AH,AI final
    class AJ,AK,AL,AM recommendation
```