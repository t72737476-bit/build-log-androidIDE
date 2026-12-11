2026-12-11T02:33:45.1388857Z Current runner version: '2.338.2'
2026-12-11T02:33:45.1410754Z ##[group]Runner Image Provisioner
2026-12-11T02:33:45.1411550Z Hosted Compute Agent
2026-12-11T02:33:45.1412031Z Version: 20261111.635
2026-12-11T02:33:45.1412637Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-11T02:33:45.1413248Z Build Date: 2026-11-11T01:49:01Z
2026-12-11T02:33:45.1413865Z Worker ID: {3bb81ce8-719e-4a9f-bfdc-53af3b852770}
2026-12-11T02:33:45.1414471Z Region: westus2
2026-12-11T02:33:45.1414932Z Cloud: Azure
2026-12-11T02:33:45.1415433Z ##[endgroup]
2026-12-11T02:33:45.1416599Z ##[group]Operating System
2026-12-11T02:33:45.1417214Z Ubuntu
2026-12-11T02:33:45.1417673Z 26.04.1
2026-12-11T02:33:45.1418102Z LTS
2026-12-11T02:33:45.1418914Z ##[endgroup]
2026-12-11T02:33:45.1419382Z ##[group]Runner Image
2026-12-11T02:33:45.1419898Z Image: ubuntu-26.04
2026-12-11T02:33:45.1420604Z Version: 20261129.15.1
2026-12-11T02:33:45.1421663Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-11T02:33:45.1422959Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-11T02:33:45.1423757Z ##[endgroup]
2026-12-11T02:33:45.1424745Z ##[group]GITHUB_TOKEN Permissions
2026-12-11T02:33:45.1426501Z Contents: read
2026-12-11T02:33:45.1427085Z Metadata: read
2026-12-11T02:33:45.1427594Z ##[endgroup]
2026-12-11T02:33:45.1429441Z Secret source: Actions
2026-12-11T02:33:45.1430195Z Cache mode: write
2026-12-11T02:33:45.1431033Z Prepare workflow directory
2026-12-11T02:33:45.1695838Z Prepare all required actions
2026-12-11T02:33:45.1757089Z Getting action download info
2026-12-11T02:33:45.6226007Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-11T02:33:45.8394588Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-11T02:33:46.1872698Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-11T02:33:47.1321405Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-11T02:33:47.3955052Z Complete job name: android
2026-12-11T02:33:47.4924203Z ##[group]Run actions/checkout@v4
2026-12-11T02:33:47.4925331Z with:
2026-12-11T02:33:47.4926055Z   repository: t72737476-bit/androidIDE
2026-12-11T02:33:47.4933106Z   token: ***
2026-12-11T02:33:47.4933815Z   ssh-strict: true
2026-12-11T02:33:47.4934535Z   ssh-user: git
2026-12-11T02:33:47.4935256Z   persist-credentials: true
2026-12-11T02:33:47.4936042Z   clean: true
2026-12-11T02:33:47.4936773Z   sparse-checkout-cone-mode: true
2026-12-11T02:33:47.4937610Z   fetch-depth: 1
2026-12-11T02:33:47.4938317Z   fetch-tags: false
2026-12-11T02:33:47.4939033Z   show-progress: true
2026-12-11T02:33:47.4939744Z   lfs: false
2026-12-11T02:33:47.4940559Z   submodules: false
2026-12-11T02:33:47.4941320Z   set-safe-directory: true
2026-12-11T02:33:47.4942154Z   allow-unsafe-pr-checkout: false
2026-12-11T02:33:47.4943330Z ##[endgroup]
2026-12-11T02:33:47.7209679Z Syncing repository: t72737476-bit/androidIDE
2026-12-11T02:33:47.7213052Z ##[group]Getting Git version info
2026-12-11T02:33:47.7214761Z Working directory is '/home/runner/work/androidIDE/androidIDE'
2026-12-11T02:33:47.7216626Z [command]/usr/bin/git version
2026-12-11T02:33:47.7217780Z git version 2.56.1
2026-12-11T02:33:47.7224096Z ##[endgroup]
2026-12-11T02:33:47.7236617Z Temporarily overriding HOME='/home/runner/work/_temp/f721347d-bf77-4a1b-a171-4f0b35bf0494' before making global git config changes
2026-12-11T02:33:47.7239791Z Adding repository directory to the temporary git global config as a safe directory
2026-12-11T02:33:47.7242527Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/androidIDE/androidIDE
2026-12-11T02:33:47.7295878Z Deleting the contents of '/home/runner/work/androidIDE/androidIDE'
2026-12-11T02:33:47.7299491Z ##[group]Initializing the repository
2026-12-11T02:33:47.7304142Z [command]/usr/bin/git init /home/runner/work/androidIDE/androidIDE
2026-12-11T02:33:47.7380479Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-11T02:33:47.7383174Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-11T02:33:47.7385603Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-11T02:33:47.7387540Z hint: call:
2026-12-11T02:33:47.7388588Z hint:
2026-12-11T02:33:47.7391762Z hint: 	git config --global init.defaultBranch <name>
2026-12-11T02:33:47.7393565Z hint:
2026-12-11T02:33:47.7395173Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-11T02:33:47.7398139Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-11T02:33:47.7399565Z hint:
2026-12-11T02:33:47.7400619Z hint: 	git branch -m <name>
2026-12-11T02:33:47.7401919Z hint:
2026-12-11T02:33:47.7403638Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-11T02:33:47.7405949Z Initialized empty Git repository in /home/runner/work/androidIDE/androidIDE/.git/
2026-12-11T02:33:47.7408868Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/androidIDE
2026-12-11T02:33:47.7455154Z ##[endgroup]
2026-12-11T02:33:47.7456680Z ##[group]Disabling automatic garbage collection
2026-12-11T02:33:47.7458034Z [command]/usr/bin/git config --local gc.auto 0
2026-12-11T02:33:47.7500694Z ##[endgroup]
2026-12-11T02:33:47.7502401Z ##[group]Setting up auth
2026-12-11T02:33:47.7506146Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-11T02:33:47.7555984Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-11T02:33:47.8093970Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-11T02:33:47.8125640Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-11T02:33:47.8374518Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-11T02:33:47.8407733Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-11T02:33:47.8655075Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-11T02:33:47.8702735Z ##[endgroup]
2026-12-11T02:33:47.8704079Z ##[group]Fetching the repository
2026-12-11T02:33:47.8712079Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +dd30f1afe896210822a8bbee19f9a0c964b86a9a:refs/remotes/origin/main
2026-12-11T02:33:48.2386852Z From https://github.com/t72737476-bit/androidIDE
2026-12-11T02:33:48.2388260Z  * [new ref]         dd30f1afe896210822a8bbee19f9a0c964b86a9a -> origin/main
2026-12-11T02:33:48.2391656Z ##[endgroup]
2026-12-11T02:33:48.2392982Z ##[group]Determining the checkout info
2026-12-11T02:33:48.2394386Z ##[endgroup]
2026-12-11T02:33:48.2399246Z [command]/usr/bin/git sparse-checkout disable
2026-12-11T02:33:48.2609516Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-11T02:33:48.2645260Z ##[group]Checking out the ref
2026-12-11T02:33:48.2648411Z [command]/usr/bin/git checkout --progress --force -B main refs/remotes/origin/main
2026-12-11T02:33:48.2729527Z Switched to a new branch 'main'
2026-12-11T02:33:48.2733299Z branch 'main' set up to track 'origin/main'.
2026-12-11T02:33:48.2740715Z ##[endgroup]
2026-12-11T02:33:48.2781644Z [command]/usr/bin/git log -1 --format=%H
2026-12-11T02:33:48.2805455Z dd30f1afe896210822a8bbee19f9a0c964b86a9a
2026-12-11T02:33:48.3036405Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-11T02:33:48.3038058Z # A project created on the phone can carry the device's ARM64
2026-12-11T02:33:48.3039678Z # aapt2 and local SDK paths in gradle.properties /
2026-12-11T02:33:48.3041226Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-11T02:33:48.3042687Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-11T02:33:48.3043942Z if [ -f gradle.properties ]; then
2026-12-11T02:33:48.3045409Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-11T02:33:48.3046918Z fi
2026-12-11T02:33:48.3047674Z if [ -f local.properties ]; then
2026-12-11T02:33:48.3048919Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-11T02:33:48.3050181Z fi
2026-12-11T02:33:48.3086269Z shell: /usr/bin/bash -e {0}
2026-12-11T02:33:48.3087142Z ##[endgroup]
2026-12-11T02:33:48.3367436Z ##[group]Run actions/setup-java@v4
2026-12-11T02:33:48.3368319Z with:
2026-12-11T02:33:48.3369028Z   distribution: temurin
2026-12-11T02:33:48.3369774Z   java-version: 17
2026-12-11T02:33:48.3370655Z   java-package: jdk
2026-12-11T02:33:48.3371382Z   check-latest: false
2026-12-11T02:33:48.3372102Z   server-id: github
2026-12-11T02:33:48.3372825Z   server-username: GITHUB_ACTOR
2026-12-11T02:33:48.3373665Z   server-password: GITHUB_TOKEN
2026-12-11T02:33:48.3374493Z   overwrite-settings: true
2026-12-11T02:33:48.3375280Z   job-status: success
2026-12-11T02:33:48.3381792Z   token: ***
2026-12-11T02:33:48.3382464Z ##[endgroup]
2026-12-11T02:33:48.4889725Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-11T02:33:48.4898900Z ##[group]Installed distributions
2026-12-11T02:33:48.4916055Z Resolved Java 17.0.21+2 from tool-cache
2026-12-11T02:33:48.4917019Z Setting Java 17.0.21+2 as the default
2026-12-11T02:33:48.4926642Z (node:2196) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-11T02:33:48.4929748Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-11T02:33:48.4931909Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-11T02:33:48.4985249Z Writing to /home/runner/.m2/toolchains.xml
2026-12-11T02:33:48.4986303Z 
2026-12-11T02:33:48.4986773Z Java configuration:
2026-12-11T02:33:48.4987888Z   Distribution: temurin
2026-12-11T02:33:48.4989043Z   Version: 17.0.21+2
2026-12-11T02:33:48.4990607Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:48.4991778Z 
2026-12-11T02:33:48.4992921Z ##[endgroup]
2026-12-11T02:33:48.5010044Z Creating settings.xml with server-id: github
2026-12-11T02:33:48.5032668Z Writing to /home/runner/.m2/settings.xml
2026-12-11T02:33:48.5543936Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-11T02:33:48.5544879Z with:
2026-12-11T02:33:48.5545542Z   cache-disabled: false
2026-12-11T02:33:48.5546292Z   cache-read-only: false
2026-12-11T02:33:48.5547086Z   cache-write-only: false
2026-12-11T02:33:48.5547899Z   cache-overwrite-existing: false
2026-12-11T02:33:48.5548735Z   cache-cleanup: on-success
2026-12-11T02:33:48.5549632Z   gradle-home-cache-includes: caches
notifications

2026-12-11T02:33:48.5550835Z   add-job-summary: always
2026-12-11T02:33:48.5551654Z   add-job-summary-as-pr-comment: never
2026-12-11T02:33:48.5552543Z   dependency-graph: disabled
2026-12-11T02:33:48.5553487Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-11T02:33:48.5554577Z   dependency-graph-continue-on-failure: true
2026-12-11T02:33:48.5555523Z   build-scan-publish: false
2026-12-11T02:33:48.5556314Z   validate-wrappers: true
2026-12-11T02:33:48.5557113Z   allow-snapshot-wrappers: false
2026-12-11T02:33:48.5558017Z   gradle-home-cache-strict-match: false
2026-12-11T02:33:48.5558908Z   workflow-job-context: null
2026-12-11T02:33:48.5565618Z   github-token: ***
2026-12-11T02:33:48.5566319Z env:
2026-12-11T02:33:48.5567241Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:48.5568913Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:48.5570082Z ##[endgroup]
2026-12-11T02:33:48.9602802Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-11T02:33:48.9603739Z Preparing cache for cleanup.
2026-12-11T02:33:48.9604754Z ##[group]Restore Gradle state from cache
2026-12-11T02:33:49.2358223Z Gradle User Home cache not found. Will initialize empty.
2026-12-11T02:33:49.2358716Z ##[endgroup]
2026-12-11T02:33:49.2404407Z ##[group]All Gradle Wrapper jars are valid
2026-12-11T02:33:49.2411387Z 
2026-12-11T02:33:49.2411788Z ##[endgroup]
2026-12-11T02:33:49.2551036Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-11T02:33:49.2551558Z # The release keystore is never committed. It is stored once as
2026-12-11T02:33:49.2551917Z # a repository secret and rebuilt on this runner only. Missing
2026-12-11T02:33:49.2552283Z # secrets keep the old debug-signing fallback so a project
2026-12-11T02:33:49.2552622Z # without a keystore can still produce an installable build.
2026-12-11T02:33:49.2552982Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-11T02:33:49.2553286Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-11T02:33:49.2553651Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-11T02:33:49.2554182Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-11T02:33:49.2554625Z     exit 1
2026-12-11T02:33:49.2554800Z   fi
2026-12-11T02:33:49.2555052Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-11T02:33:49.2555350Z   chmod 600 "$KEYSTORE_FILE"
2026-12-11T02:33:49.2555583Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-11T02:33:49.2555921Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-11T02:33:49.2556220Z       KEYSTORE_TYPE="JKS"
2026-12-11T02:33:49.2556428Z     else
2026-12-11T02:33:49.2556610Z       KEYSTORE_TYPE="PKCS12"
2026-12-11T02:33:49.2556819Z     fi
2026-12-11T02:33:49.2556977Z   fi
2026-12-11T02:33:49.2557133Z   {
2026-12-11T02:33:49.2557329Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-11T02:33:49.2557626Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-11T02:33:49.2557908Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-11T02:33:49.2558179Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-11T02:33:49.2558451Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-11T02:33:49.2558705Z   } >> "$GITHUB_ENV"
2026-12-11T02:33:49.2558908Z else
2026-12-11T02:33:49.2559358Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-11T02:33:49.2559848Z fi
2026-12-11T02:33:49.2560007Z 
2026-12-11T02:33:49.2560240Z # Inject the signing config into every Android application
2026-12-11T02:33:49.2560696Z # module, including Flutter's nested android/app module,
2026-12-11T02:33:49.2561024Z # without editing the project's build.gradle.
2026-12-11T02:33:49.2561330Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-11T02:33:49.2561622Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-11T02:33:49.2561962Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-11T02:33:49.2562286Z allprojects { p ->
2026-12-11T02:33:49.2562502Z     p.afterEvaluate {
2026-12-11T02:33:49.2562793Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-11T02:33:49.2563321Z         def android = p.extensions.findByName('android')
2026-12-11T02:33:49.2563667Z         def release = android?.buildTypes?.findByName('release')
2026-12-11T02:33:49.2563994Z         if (android == null || release == null) return
2026-12-11T02:33:49.2564239Z 
2026-12-11T02:33:49.2564462Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-11T02:33:49.2564802Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-11T02:33:49.2565162Z             def signing = android.signingConfigs.findByName('release')
2026-12-11T02:33:49.2565606Z             if (signing == null) {
2026-12-11T02:33:49.2565899Z                 signing = android.signingConfigs.create('release')
2026-12-11T02:33:49.2566192Z             }
2026-12-11T02:33:49.2566437Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-11T02:33:49.2566776Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-11T02:33:49.2567098Z                 signing.storeType = storeType.trim()
2026-12-11T02:33:49.2567351Z             }
2026-12-11T02:33:49.2567571Z             signing.storeFile = new File(storePath)
2026-12-11T02:33:49.2567921Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-11T02:33:49.2568303Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-11T02:33:49.2568665Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-11T02:33:49.2568990Z             release.signingConfig = signing
2026-12-11T02:33:49.2569367Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-11T02:33:49.2569720Z         } else {
2026-12-11T02:33:49.2570087Z             def debug = android.signingConfigs.findByName('debug')
2026-12-11T02:33:49.2570477Z             if (debug != null) {
2026-12-11T02:33:49.2570721Z                 release.signingConfig = debug
2026-12-11T02:33:49.2571118Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-11T02:33:49.2571493Z             }
2026-12-11T02:33:49.2571668Z         }
2026-12-11T02:33:49.2571834Z     }
2026-12-11T02:33:49.2571995Z }
2026-12-11T02:33:49.2572153Z GRADLE
2026-12-11T02:33:49.2601215Z shell: /usr/bin/bash -e {0}
2026-12-11T02:33:49.2601457Z env:
2026-12-11T02:33:49.2601737Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:49.2602139Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:49.2602482Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-11T02:33:49.2602743Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-11T02:33:49.2603020Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-11T02:33:49.2603273Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-11T02:33:49.2603631Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-11T02:33:49.2604015Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-11T02:33:49.2604279Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-11T02:33:49.2604504Z   KEYSTORE_BASE64: 
2026-12-11T02:33:49.2604680Z   KEYSTORE_PASSWORD: 
2026-12-11T02:33:49.2604858Z   KEY_ALIAS: 
2026-12-11T02:33:49.2605019Z   KEY_PASSWORD: 
2026-12-11T02:33:49.2605198Z   KEYSTORE_TYPE: 
2026-12-11T02:33:49.2605373Z ##[endgroup]
2026-12-11T02:33:49.2658396Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-11T02:33:49.2745747Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-11T02:33:49.2746208Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-11T02:33:49.2746890Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-11T02:33:49.2747335Z   exit 1
2026-12-11T02:33:49.2747512Z fi
2026-12-11T02:33:49.2776452Z shell: /usr/bin/bash -e {0}
2026-12-11T02:33:49.2776678Z env:
2026-12-11T02:33:49.2776931Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:49.2777343Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:49.2777694Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-11T02:33:49.2777955Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-11T02:33:49.2778207Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-11T02:33:49.2778508Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-11T02:33:49.2778862Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-11T02:33:49.2779243Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-11T02:33:49.2779519Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-11T02:33:49.2779746Z ##[endgroup]
2026-12-11T02:33:49.2862131Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-11T02:33:49.2862467Z chmod +x gradlew 2>/dev/null || true
2026-12-11T02:33:49.2862903Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-11T02:33:49.2891422Z shell: /usr/bin/bash -e {0}
2026-12-11T02:33:49.2891645Z env:
2026-12-11T02:33:49.2891901Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:49.2892310Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:33:49.2892649Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-11T02:33:49.2892909Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-11T02:33:49.2893157Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-11T02:33:49.2893413Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-11T02:33:49.2893787Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-11T02:33:49.2894222Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-11T02:33:49.2894490Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-11T02:33:49.2894712Z ##[endgroup]
2026-12-11T02:33:53.7234867Z 
2026-12-11T02:33:53.7235644Z Welcome to Gradle 9.9.3!
2026-12-11T02:33:53.7235864Z 
2026-12-11T02:33:53.7236453Z Here are the highlights of this release:
2026-12-11T02:33:53.7238064Z  - Performance improvements for Kotlin DSL compilation
2026-12-11T02:33:53.7239212Z  - Test filtering for non-method JUnit Platform tests
2026-12-11T02:33:53.7240096Z  - Wrapper settings preserved on upgrade
2026-12-11T02:33:53.7241289Z  - Predefined groups in the Problems API
2026-12-11T02:33:53.7244116Z 
2026-12-11T02:33:53.7244409Z For more details see https://docs.gradle.org/9.9.3/release-notes.html
2026-12-11T02:33:53.7244774Z 
2026-12-11T02:33:54.0898757Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-11T02:34:56.7913345Z w: file:///home/runner/work/androidIDE/androidIDE/app/build.gradle.kts:33:5: 'fun BaseAppModuleExtension.kotlinOptions(configure: Action<KotlinJvmOptions>): Unit' is deprecated. The kotlinOptions types are deprecated, please migrate to the compilerOptions types. More details are here: https://kotl.in/u1r8ln.
2026-12-11T02:34:56.8902291Z 
2026-12-11T02:34:56.8902987Z > Configure project :app
2026-12-11T02:34:56.8904806Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-11T02:34:58.7891965Z WARNING: We recommend using a newer Android Gradle plugin to use compileSdk = 35
2026-12-11T02:34:58.7900158Z 
2026-12-11T02:34:58.7961540Z This Android Gradle plugin (8.5.2) was tested up to compileSdk = 34.
2026-12-11T02:34:58.7961996Z 
2026-12-11T02:34:58.7962248Z You are strongly encouraged to update your project to use a newer
2026-12-11T02:34:58.7962821Z Android Gradle plugin that has been tested with compileSdk = 35.
2026-12-11T02:34:58.7963661Z 
2026-12-11T02:34:58.7963917Z If you are already using the latest version of the Android Gradle plugin,
2026-12-11T02:34:58.7964600Z you may need to wait until a newer version with support for compileSdk = 35 is available.
2026-12-11T02:34:58.7965015Z 
2026-12-11T02:34:58.7965256Z For more information refer to the compatibility table:
2026-12-11T02:34:58.7965746Z https://d.android.com/r/tools/api-level-support
2026-12-11T02:34:58.7966051Z 
2026-12-11T02:34:58.7966207Z To suppress this warning, add/update
2026-12-11T02:34:58.7966635Z     android.suppressUnsupportedCompileSdk=35
2026-12-11T02:34:58.7967036Z to this project's gradle.properties.
2026-12-11T02:34:59.0888025Z 
2026-12-11T02:34:59.0891310Z > Task :app:preBuild UP-TO-DATE
2026-12-11T02:34:59.0892001Z > Task :app:preDebugBuild UP-TO-DATE
2026-12-11T02:34:59.2922677Z > Task :app:mergeDebugNativeDebugMetadata NO-SOURCE
2026-12-11T02:34:59.2959828Z > Task :app:checkKotlinGradlePluginConfigurationErrors SKIPPED
2026-12-11T02:35:04.2898293Z > Task :app:generateDebugResValues
2026-12-11T02:35:04.2911662Z > Task :app:checkDebugAarMetadata FAILED
2026-12-11T02:35:04.3881838Z > Task :app:mapDebugSourceSetPaths
2026-12-11T02:35:04.3904347Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796956443462.json
2026-12-11T02:35:04.4891272Z 
2026-12-11T02:35:04.4891302Z 
2026-12-11T02:35:04.4906184Z FAILURE: Build failed with an exception.
2026-12-11T02:35:04.4930991Z 
2026-12-11T02:35:04.4931639Z [Incubating] Problems report is available at: file:///home/runner/work/androidIDE/androidIDE/build/reports/problems/problems-report.html
2026-12-11T02:35:04.4932778Z * What went wrong:
2026-12-11T02:35:04.4933575Z Execution failed for task ':app:checkDebugAarMetadata' (registered by plugin 'com.android.internal.application').
2026-12-11T02:35:04.4934696Z > A failure occurred while executing com.android.build.gradle.internal.tasks.CheckAarMetadataWorkAction
2026-12-11T02:35:04.4935564Z    > An issue was found when checking AAR metadata:
2026-12-11T02:35:04.4936073Z      
2026-12-11T02:35:04.4936803Z        1.  Dependency 'io.github.Rosemoe.sora-editor:language-textmate:0.23.4' requires core library desugaring to be enabled
2026-12-11T02:35:04.4937562Z            for :app.
2026-12-11T02:35:04.4937920Z      
2026-12-11T02:35:04.4938465Z            See https://developer.android.com/studio/write/java8-support.html for more
2026-12-11T02:35:04.4939074Z            details.
2026-12-11T02:35:04.4939356Z 
2026-12-11T02:35:04.4939592Z * Try:
2026-12-11T02:35:04.4940028Z > Run with --info or --debug option to get more log output.
2026-12-11T02:35:04.4940833Z > Run with --scan to get full insights from a Build Scan (powered by Develocity).
2026-12-11T02:35:04.4941451Z > Get more help at https://help.gradle.org.
2026-12-11T02:35:04.4941875Z 
2026-12-11T02:35:04.4942117Z * Exception is:
2026-12-11T02:35:04.4942960Z org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':app:checkDebugAarMetadata' (registered by plugin 'com.android.internal.application').
2026-12-11T02:35:04.4944293Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.lambda$doExecute$1(DefaultTaskNodeExecutor.java:367)
2026-12-11T02:35:04.4945237Z 	at org.gradle.internal.Try$Failure.ifSuccessfulOrElse(Try.java:288)
2026-12-11T02:35:04.4946129Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.doExecute(DefaultTaskNodeExecutor.java:365)
2026-12-11T02:35:04.4947477Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeTrackingTaskIdentity(DefaultTaskNodeExecutor.java:332)
2026-12-11T02:35:04.4948952Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeFinalizingProperties(DefaultTaskNodeExecutor.java:318)
2026-12-11T02:35:04.4950305Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeSkippingWithNoActions(DefaultTaskNodeExecutor.java:289)
2026-12-11T02:35:04.4951779Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeSkippingOnlyIf(DefaultTaskNodeExecutor.java:272)
2026-12-11T02:35:04.4953542Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeCatchingFailures(DefaultTaskNodeExecutor.java:228)
2026-12-11T02:35:04.4954875Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeWithFallbackOperationId(DefaultTaskNodeExecutor.java:197)
2026-12-11T02:35:04.4956199Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeWithLifecycle(DefaultTaskNodeExecutor.java:171)
2026-12-11T02:35:04.4957370Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.access$000(DefaultTaskNodeExecutor.java:67)
2026-12-11T02:35:04.4958454Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor$1.run(DefaultTaskNodeExecutor.java:136)
2026-12-11T02:35:04.4959532Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:30)
2026-12-11T02:35:04.4961057Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:27)
2026-12-11T02:35:04.4962331Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:35:04.4963428Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.4964504Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:35:04.4965581Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.4966731Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:48)
2026-12-11T02:35:04.4967812Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.execute(DefaultTaskNodeExecutor.java:133)
2026-12-11T02:35:04.4968724Z 	at org.gradle.execution.plan.LocalTaskNode.execute(LocalTaskNode.java:229)
2026-12-11T02:35:04.4969602Z 	at org.gradle.execution.DefaultBuildWorkExecutor.lambda$executePlan$0(DefaultBuildWorkExecutor.java:153)
2026-12-11T02:35:04.4970806Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.lambda$execute$0(DefaultPlanExecutor.java:476)
2026-12-11T02:35:04.5012868Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:85)
2026-12-11T02:35:04.5031449Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:475)
2026-12-11T02:35:04.5070964Z 
2026-12-11T02:35:04.5072193Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:392)
2026-12-11T02:35:04.5082060Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:65)
2026-12-11T02:35:04.5131598Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-11T02:35:04.5132410Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.
2026-12-11T02:35:04.5135983Z Caused by: org.gradle.workers.internal.DefaultWorkerExecutor$WorkExecutionException: A failure occurred while executing com.android.build.gradle.internal.tasks.CheckAarMetadataWorkAction
2026-12-11T02:35:04.5152690Z 	at org.gradle.workers.internal.DefaultWorkerExecutor$WorkItemExecution.waitForCompletion(DefaultWorkerExecutor.java:273)
2026-12-11T02:35:04.5153285Z 
2026-12-11T02:35:04.5171642Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.lambda$waitForItemsAndGatherFailures$2(DefaultAsyncWorkTracker.java:132)
2026-12-11T02:35:04.5172729Z 	at org.gradle.internal.Factories$1.create(Factories.java:30)
2026-12-11T02:35:04.5173760Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.lambda$withoutLocksBlocking$0(DefaultWorkerLeaseService.java:401)
2026-12-11T02:35:04.5174953Z 	at org.gradle.internal.work.ResourceLockStatistics$1.measure(ResourceLockStatistics.java:43)
2026-12-11T02:35:04.5176135Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withoutLocksBlocking(DefaultWorkerLeaseService.java:396)
2026-12-11T02:35:04.5177748Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.blocking(DefaultWorkerLeaseService.java:256)
2026-12-11T02:35:04.5178837Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.blocking(DefaultWorkerLeaseService.java:238)
2026-12-11T02:35:04.5180054Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.lambda$waitForItemsAndGatherFailures$1(DefaultAsyncWorkTracker.java:128)
2026-12-11T02:35:04.5181372Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-11T02:35:04.5182369Z 	at org.gradle.internal.Factories$1.create(Factories.java:30)
2026-12-11T02:35:04.5183318Z 	at org.gradle.internal.resources.MultiLockRegistry.whileDisallowingLockChanges(MultiLockRegistry.java:83)
2026-12-11T02:35:04.5184665Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.whileDisallowingProjectLockChanges(DefaultWorkerLeaseService.java:261)
2026-12-11T02:35:04.5186051Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForItemsAndGatherFailures(DefaultAsyncWorkTracker.java:127)
2026-12-11T02:35:04.5187541Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForItemsAndGatherFailures(DefaultAsyncWorkTracker.java:93)
2026-12-11T02:35:04.5188750Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForAll(DefaultAsyncWorkTracker.java:79)
2026-12-11T02:35:04.5189855Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForCompletion(DefaultAsyncWorkTracker.java:67)
2026-12-11T02:35:04.5190964Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$3.run(TaskExecution.java:282)
2026-12-11T02:35:04.5191976Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:30)
2026-12-11T02:35:04.5193114Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:27)
2026-12-11T02:35:04.5194280Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:35:04.5195496Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.5196675Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:35:04.5197912Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.5199133Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:48)
2026-12-11T02:35:04.5200274Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeAction(TaskExecution.java:259)
2026-12-11T02:35:04.5201537Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeActions(TaskExecution.java:242)
2026-12-11T02:35:04.5202722Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeWithPreviousOutputFiles(TaskExecution.java:225)
2026-12-11T02:35:04.5203763Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.execute(TaskExecution.java:191)
2026-12-11T02:35:04.5204631Z 	at org.gradle.internal.execution.steps.ExecuteStep.executeInternal(ExecuteStep.java:167)
2026-12-11T02:35:04.5205492Z 	at org.gradle.internal.execution.steps.ExecuteStep.access$000(ExecuteStep.java:47)
2026-12-11T02:35:04.5206357Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:137)
2026-12-11T02:35:04.5207165Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:134)
2026-12-11T02:35:04.5208310Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:210)
2026-12-11T02:35:04.5209839Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:205)
2026-12-11T02:35:04.5211511Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:35:04.5213018Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.5214256Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:35:04.5215489Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.5216680Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:54)
2026-12-11T02:35:04.5217693Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:134)
2026-12-11T02:35:04.5218603Z 	at org.gradle.internal.execution.steps.ExecuteStep$Mutable.execute(ExecuteStep.java:80)
2026-12-11T02:35:04.5219812Z 	at org.gradle.internal.execution.steps.CancelExecutionStep.execute(CancelExecutionStep.java:42)
2026-12-11T02:35:04.5221015Z 	at org.gradle.internal.execution.steps.TimeoutStep.executeWithoutTimeout(TimeoutStep.java:75)
2026-12-11T02:35:04.5221991Z 	at org.gradle.internal.execution.steps.TimeoutStep.execute(TimeoutStep.java:55)
2026-12-11T02:35:04.5223259Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:51)
2026-12-11T02:35:04.5224498Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:29)
2026-12-11T02:35:04.5225775Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.executeMutable(RemovePreviousOutputsStep.java:67)
2026-12-11T02:35:04.5227063Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.executeMutable(RemovePreviousOutputsStep.java:39)
2026-12-11T02:35:04.5228143Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5229222Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:42)
2026-12-11T02:35:04.5229882Z 
2026-12-11T02:35:04.5230652Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:24)
2026-12-11T02:35:04.5255739Z For more on this, please refer to https://docs.gradle.org/9.9.3/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-11T02:35:04.5281381Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:69)
2026-12-11T02:35:04.5282214Z 3 actionable tasks: 3 executed
2026-12-11T02:35:04.5283166Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:46)
2026-12-11T02:35:04.5322572Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.executeMutable(ResolveInputChangesStep.java:39)
2026-12-11T02:35:04.5326842Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.executeMutable(ResolveInputChangesStep.java:28)
2026-12-11T02:35:04.5361733Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5362814Z 	at org.gradle.internal.execution.steps.BuildCacheStep.executeWithoutCache(BuildCacheStep.java:189)
2026-12-11T02:35:04.5363772Z 	at org.gradle.internal.execution.steps.BuildCacheStep.lambda$execute$1(BuildCacheStep.java:76)
2026-12-11T02:35:04.5364461Z 	at org.gradle.internal.Either$Right.fold(Either.java:176)
2026-12-11T02:35:04.5365066Z 	at org.gradle.internal.execution.caching.CachingState.fold(CachingState.java:62)
2026-12-11T02:35:04.5365810Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:74)
2026-12-11T02:35:04.5366313Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:49)
2026-12-11T02:35:04.5366871Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.executeMutable(StoreExecutionStateStep.java:46)
2026-12-11T02:35:04.5367517Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.executeMutable(StoreExecutionStateStep.java:35)
2026-12-11T02:35:04.5368080Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5368936Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.executeBecause(SkipUpToDateStep.java:75)
2026-12-11T02:35:04.5369495Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.lambda$execute$2(SkipUpToDateStep.java:53)
2026-12-11T02:35:04.5370200Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:53)
2026-12-11T02:35:04.5371135Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:35)
2026-12-11T02:35:04.5372239Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:37)
2026-12-11T02:35:04.5373487Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:27)
2026-12-11T02:35:04.5374670Z 	at org.gradle.internal.execution.steps.ResolveMutableCachingStateStep.executeDelegate(ResolveMutableCachingStateStep.java:70)
2026-12-11T02:35:04.5376128Z 	at org.gradle.internal.execution.steps.ResolveMutableCachingStateStep.executeDelegate(ResolveMutableCachingStateStep.java:32)
2026-12-11T02:35:04.5377332Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:69)
2026-12-11T02:35:04.5378503Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:37)
2026-12-11T02:35:04.5379633Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.executeMutable(ResolveChangesStep.java:63)
2026-12-11T02:35:04.5380870Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.executeMutable(ResolveChangesStep.java:34)
2026-12-11T02:35:04.5381813Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5382657Z 	at org.gradle.internal.execution.steps.ValidateStep$Mutable.executeDelegate(ValidateStep.java:78)
2026-12-11T02:35:04.5383576Z 	at org.gradle.internal.execution.steps.ValidateStep$Mutable.executeDelegate(ValidateStep.java:64)
2026-12-11T02:35:04.5384423Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:104)
2026-12-11T02:35:04.5385197Z 	at org.gradle.internal.execution.steps.ValidateStep$Mutable.execute(ValidateStep.java:64)
2026-12-11T02:35:04.5386380Z 	at org.gradle.internal.execution.steps.CaptureMutableStateBeforeExecutionStep.executeMutable(CaptureMutableStateBeforeExecutionStep.java:86)
2026-12-11T02:35:04.5387812Z 	at org.gradle.internal.execution.steps.CaptureMutableStateBeforeExecutionStep.execute(CaptureMutableStateBeforeExecutionStep.java:65)
2026-12-11T02:35:04.5389034Z 	at org.gradle.internal.execution.steps.CaptureMutableStateBeforeExecutionStep.execute(CaptureMutableStateBeforeExecutionStep.java:45)
2026-12-11T02:35:04.5390275Z 	at org.gradle.internal.execution.steps.SkipEmptyMutableWorkStep.executeWithNonEmptySources(SkipEmptyMutableWorkStep.java:210)
2026-12-11T02:35:04.5396071Z 	at org.gradle.internal.execution.steps.SkipEmptyMutableWorkStep.executeMutable(SkipEmptyMutableWorkStep.java:85)
2026-12-11T02:35:04.5397232Z 	at org.gradle.internal.execution.steps.SkipEmptyMutableWorkStep.executeMutable(SkipEmptyMutableWorkStep.java:53)
2026-12-11T02:35:04.5398149Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5399186Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsStartedStep.execute(MarkSnapshottingInputsStartedStep.java:38)
2026-12-11T02:35:04.5413283Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.executeMutable(LoadPreviousExecutionStateStep.java:36)
2026-12-11T02:35:04.5414641Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.executeMutable(LoadPreviousExecutionStateStep.java:23)
2026-12-11T02:35:04.5415636Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5416526Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.executeMutable(HandleStaleOutputsStep.java:77)
2026-12-11T02:35:04.5417839Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.executeMutable(HandleStaleOutputsStep.java:43)
2026-12-11T02:35:04.5418716Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5419707Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.lambda$executeMutable$0(AssignMutableWorkspaceStep.java:34)
2026-12-11T02:35:04.5420921Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$4.withWorkspace(TaskExecution.java:320)
2026-12-11T02:35:04.5421944Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.executeMutable(AssignMutableWorkspaceStep.java:30)
2026-12-11T02:35:04.5423070Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.executeMutable(AssignMutableWorkspaceStep.java:21)
2026-12-11T02:35:04.5424016Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:35:04.5424841Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:40)
2026-12-11T02:35:04.5425954Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:23)
2026-12-11T02:35:04.5427112Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.lambda$execute$2(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-11T02:35:04.5428484Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-11T02:35:04.5429821Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:39)
2026-12-11T02:35:04.5458924Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:46)
2026-12-11T02:35:04.5459855Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:34)
2026-12-11T02:35:04.5460919Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:56)
2026-12-11T02:35:04.5461694Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:38)
2026-12-11T02:35:04.5462524Z 	at org.gradle.internal.execution.impl.DefaultExecutionEngine$1.execute(DefaultExecutionEngine.java:68)
2026-12-11T02:35:04.5463549Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.doExecute(DefaultTaskNodeExecutor.java:364)
2026-12-11T02:35:04.5464250Z 	... 25 more
2026-12-11T02:35:04.5464713Z Caused by: java.lang.RuntimeException: An issue was found when checking AAR metadata:
2026-12-11T02:35:04.5465143Z 
2026-12-11T02:35:04.5480349Z   1.  Dependency 'io.github.Rosemoe.sora-editor:language-textmate:0.23.4' requires core library desugaring to be enabled
2026-12-11T02:35:04.5527928Z       for :app.
2026-12-11T02:35:04.5528095Z 
2026-12-11T02:35:04.5528404Z       See https://developer.android.com/studio/write/java8-support.html for more
2026-12-11T02:35:04.5528911Z       details.
2026-12-11T02:35:04.5529541Z 	at com.android.build.gradle.internal.tasks.CheckAarMetadataWorkAction.execute(CheckAarMetadataTask.kt:281)
2026-12-11T02:35:04.5530774Z 	at org.gradle.workers.internal.DefaultWorkerServer.execute(DefaultWorkerServer.java:68)
2026-12-11T02:35:04.5531692Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1$1.create(NoIsolationWorkerFactory.java:64)
2026-12-11T02:35:04.5532692Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1$1.create(NoIsolationWorkerFactory.java:61)
2026-12-11T02:35:04.5533541Z 	at org.gradle.internal.classloader.ClassLoaderUtils.executeInClassloader(ClassLoaderUtils.java:103)
2026-12-11T02:35:04.5534453Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1.lambda$execute$0(NoIsolationWorkerFactory.java:61)
2026-12-11T02:35:04.5535231Z 	at org.gradle.workers.internal.AbstractWorker$1.call(AbstractWorker.java:44)
2026-12-11T02:35:04.5535841Z 	at org.gradle.workers.internal.AbstractWorker$1.call(AbstractWorker.java:41)
2026-12-11T02:35:04.5536784Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:210)
2026-12-11T02:35:04.5538606Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:205)
2026-12-11T02:35:04.5539881Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:35:04.5541141Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.5542250Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:35:04.5543352Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:35:04.5544448Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:54)
2026-12-11T02:35:04.5545510Z 	at org.gradle.workers.internal.AbstractWorker.executeWrappedInBuildOperation(AbstractWorker.java:41)
2026-12-11T02:35:04.5546763Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1.execute(NoIsolationWorkerFactory.java:58)
2026-12-11T02:35:04.5547775Z 	at org.gradle.workers.internal.DefaultWorkerExecutor.lambda$submitWork$1(DefaultWorkerExecutor.java:169)
2026-12-11T02:35:04.5548958Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.runExecution(DefaultConditionalExecutionQueue.java:191)
2026-12-11T02:35:04.5550283Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.access$600(DefaultConditionalExecutionQueue.java:112)
2026-12-11T02:35:04.5564635Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner$1.run(DefaultConditionalExecutionQueue.java:168)
2026-12-11T02:35:04.5565542Z 	at org.gradle.internal.Factories$1.create(Factories.java:30)
2026-12-11T02:35:04.5566380Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.lambda$runAndReleaseLocks$0(DefaultWorkerLeaseService.java:291)
2026-12-11T02:35:04.5567390Z 	at org.gradle.internal.work.ResourceLockStatistics$1.measure(ResourceLockStatistics.java:43)
2026-12-11T02:35:04.5568389Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAndReleaseLocks(DefaultWorkerLeaseService.java:289)
2026-12-11T02:35:04.5569507Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocksAcquired(DefaultWorkerLeaseService.java:285)
2026-12-11T02:35:04.5570757Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:277)
2026-12-11T02:35:04.5571778Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-11T02:35:04.5572860Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:134)
2026-12-11T02:35:04.5573979Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.runBatch(DefaultConditionalExecutionQueue.java:163)
2026-12-11T02:35:04.5575207Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.run(DefaultConditionalExecutionQueue.java:125)
2026-12-11T02:35:04.5575994Z 	... 2 more
2026-12-11T02:35:04.5576141Z 
2026-12-11T02:35:04.5576147Z 
2026-12-11T02:35:04.5576268Z BUILD FAILED in 1m 15s
2026-12-11T02:35:04.9140721Z ##[error]Process completed with exit code 1.
2026-12-11T02:35:04.9295491Z Post job cleanup.
2026-12-11T02:35:05.1542084Z In post-action step
2026-12-11T02:35:05.1551403Z ##[group]Stopping Gradle daemons
2026-12-11T02:35:05.1552043Z Stopping Gradle daemons for /usr/share/gradle-9.9.3
2026-12-11T02:35:05.1564946Z [command]/usr/share/gradle-9.9.3/bin/gradle --stop
2026-12-11T02:35:05.7591666Z Stopping Daemon(s)
2026-12-11T02:35:05.7593589Z 1 Daemon stopped
2026-12-11T02:35:05.8806914Z ##[endgroup]
2026-12-11T02:35:05.8811006Z Not performing cache-cleanup due to build failure
2026-12-11T02:35:05.8811665Z ##[group]Caching Gradle state
2026-12-11T02:35:06.1192482Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:35:06.1472988Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:35:06.1566176Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:35:06.4216258Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:35:06.6568533Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:35:06.7723995Z Sent 92124 of 92124 (100.0%), 0.2 MBs/sec
2026-12-11T02:35:06.7818336Z Sent 63451 of 63451 (100.0%), 0.1 MBs/sec
2026-12-11T02:35:06.7851159Z Sent 97075 of 97075 (100.0%), 0.2 MBs/sec
2026-12-11T02:35:07.0486613Z Saved cache entry with key gradle-groovy-dsl-v1-218e3f30159252588a39b32211b875e8 from /home/runner/.gradle/caches/*/groovy-dsl/*/ in 921ms
2026-12-11T02:35:07.1141599Z Saved cache entry with key gradle-instrumented-jars-v1-2a225e4179ad60eda179e717a998c34f from /home/runner/.gradle/caches/jars-*/*/ in 1011ms
2026-12-11T02:35:07.1373307Z Saved cache entry with key gradle-kotlin-dsl-v1-4de78fa12c9594617dd3d59d52552512 from /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 1026ms
2026-12-11T02:35:08.2029626Z Sent 0 of 189778539 (0.0%), 0.0 MBs/sec
2026-12-11T02:35:08.8849839Z Sent 19529728 of 125021768 (15.6%), 18.6 MBs/sec
2026-12-11T02:35:09.2040794Z Sent 122669675 of 189778539 (64.6%), 58.5 MBs/sec
2026-12-11T02:35:09.3996587Z Sent 189778539 of 189778539 (100.0%), 82.4 MBs/sec
2026-12-11T02:35:09.6507681Z Saved cache entry with key gradle-dependencies-v1-00b220933cb41ff5199a40867b8d0f1a from /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 3560ms
2026-12-11T02:35:09.8858271Z Sent 65601536 of 125021768 (52.5%), 31.3 MBs/sec
2026-12-11T02:35:10.8868775Z Sent 121438208 of 125021768 (97.1%), 38.6 MBs/sec
2026-12-11T02:35:11.2462158Z Sent 125021768 of 125021768 (100.0%), 35.5 MBs/sec
2026-12-11T02:35:11.4959225Z Saved cache entry with key gradle-transforms-v1-ed5c9f0efad375e6bcdecc52b601260e from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 5158ms
2026-12-11T02:35:11.9942050Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:35:13.2346203Z Sent 3902313 of 3902313 (100.0%), 4.1 MBs/sec
2026-12-11T02:35:13.4712443Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-dd30f1afe896210822a8bbee19f9a0c964b86a9a from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 1489ms
2026-12-11T02:35:13.4713702Z ##[endgroup]
2026-12-11T02:35:13.4719365Z Generating Job Summary
2026-12-11T02:35:13.4730759Z Completed post-action step
2026-12-11T02:35:13.4982689Z Post job cleanup.
2026-12-11T02:35:13.6138063Z (node:2590) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-11T02:35:13.6138980Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-11T02:35:13.6369752Z Post job cleanup.
2026-12-11T02:35:13.7321483Z [command]/usr/bin/git version
2026-12-11T02:35:13.7381766Z git version 2.56.1
2026-12-11T02:35:13.7421431Z Temporarily overriding HOME='/home/runner/work/_temp/cc2d3d07-83e8-401c-a9b5-bc5b60e742a4' before making global git config changes
2026-12-11T02:35:13.7461641Z Adding repository directory to the temporary git global config as a safe directory
2026-12-11T02:35:13.7462582Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/androidIDE/androidIDE
2026-12-11T02:35:13.7482608Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-11T02:35:13.7523181Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-11T02:35:13.7884546Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-11T02:35:13.7920980Z http.https://github.com/.extraheader
2026-12-11T02:35:13.7943860Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-11T02:35:13.7993343Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-11T02:35:13.8329529Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-11T02:35:13.8361656Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-11T02:35:13.8736473Z Cleaning up orphan processes
2026-12-11T02:35:13.9045032Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
