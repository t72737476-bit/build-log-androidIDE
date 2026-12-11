2026-12-11T02:40:11.9182222Z Current runner version: '2.338.2'
2026-12-11T02:40:11.9206635Z ##[group]Runner Image Provisioner
2026-12-11T02:40:11.9207803Z Hosted Compute Agent
2026-12-11T02:40:11.9208456Z Version: 20261111.635
2026-12-11T02:40:11.9209080Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-11T02:40:11.9209902Z Build Date: 2026-11-11T01:49:01Z
2026-12-11T02:40:11.9210629Z Worker ID: {06fc2519-413c-4bdf-997b-9a1ec8d08f97}
2026-12-11T02:40:11.9211396Z Region: westcentralus
2026-12-11T02:40:11.9212025Z Cloud: Azure
2026-12-11T02:40:11.9212549Z ##[endgroup]
2026-12-11T02:40:11.9214112Z ##[group]Operating System
2026-12-11T02:40:11.9214750Z Ubuntu
2026-12-11T02:40:11.9215335Z 26.04.1
2026-12-11T02:40:11.9215896Z LTS
2026-12-11T02:40:11.9216404Z ##[endgroup]
2026-12-11T02:40:11.9217370Z ##[group]Runner Image
2026-12-11T02:40:11.9218202Z Image: ubuntu-26.04
2026-12-11T02:40:11.9218809Z Version: 20261129.15.1
2026-12-11T02:40:11.9220116Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-11T02:40:11.9221733Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-11T02:40:11.9222711Z ##[endgroup]
2026-12-11T02:40:11.9223875Z ##[group]GITHUB_TOKEN Permissions
2026-12-11T02:40:11.9225991Z Contents: read
2026-12-11T02:40:11.9226667Z Metadata: read
2026-12-11T02:40:11.9227248Z ##[endgroup]
2026-12-11T02:40:11.9229647Z Secret source: Actions
2026-12-11T02:40:11.9230755Z Cache mode: write
2026-12-11T02:40:11.9231438Z Prepare workflow directory
2026-12-11T02:40:11.9609060Z Prepare all required actions
2026-12-11T02:40:11.9677788Z Getting action download info
2026-12-11T02:40:12.3888950Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-11T02:40:12.4782368Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-11T02:40:13.0167588Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-11T02:40:13.8544121Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-11T02:40:14.1106381Z Complete job name: android
2026-12-11T02:40:14.2238384Z ##[group]Run actions/checkout@v4
2026-12-11T02:40:14.2239828Z with:
2026-12-11T02:40:14.2240705Z   repository: t72737476-bit/androidIDE
2026-12-11T02:40:14.2249593Z   token: ***
2026-12-11T02:40:14.2250447Z   ssh-strict: true
2026-12-11T02:40:14.2251310Z   ssh-user: git
2026-12-11T02:40:14.2252187Z   persist-credentials: true
2026-12-11T02:40:14.2253150Z   clean: true
2026-12-11T02:40:14.2254045Z   sparse-checkout-cone-mode: true
2026-12-11T02:40:14.2255094Z   fetch-depth: 1
2026-12-11T02:40:14.2255963Z   fetch-tags: false
2026-12-11T02:40:14.2256829Z   show-progress: true
2026-12-11T02:40:14.2257986Z   lfs: false
2026-12-11T02:40:14.2258830Z   submodules: false
2026-12-11T02:40:14.2259736Z   set-safe-directory: true
2026-12-11T02:40:14.2260745Z   allow-unsafe-pr-checkout: false
2026-12-11T02:40:14.2262113Z ##[endgroup]
2026-12-11T02:40:14.4781654Z Syncing repository: t72737476-bit/androidIDE
2026-12-11T02:40:14.4784361Z ##[group]Getting Git version info
2026-12-11T02:40:14.4785860Z Working directory is '/home/runner/work/androidIDE/androidIDE'
2026-12-11T02:40:14.4788163Z [command]/usr/bin/git version
2026-12-11T02:40:14.4789245Z git version 2.56.1
2026-12-11T02:40:14.4806155Z ##[endgroup]
2026-12-11T02:40:14.4821812Z Temporarily overriding HOME='/home/runner/work/_temp/421a227d-268f-4859-8fc9-740dffb7e588' before making global git config changes
2026-12-11T02:40:14.4826564Z Adding repository directory to the temporary git global config as a safe directory
2026-12-11T02:40:14.4831071Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/androidIDE/androidIDE
2026-12-11T02:40:14.4894938Z Deleting the contents of '/home/runner/work/androidIDE/androidIDE'
2026-12-11T02:40:14.4905705Z ##[group]Initializing the repository
2026-12-11T02:40:14.4914297Z [command]/usr/bin/git init /home/runner/work/androidIDE/androidIDE
2026-12-11T02:40:14.5006142Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-11T02:40:14.5010079Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-11T02:40:14.5013814Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-11T02:40:14.5016421Z hint: call:
2026-12-11T02:40:14.5017596Z hint:
2026-12-11T02:40:14.5019475Z hint: 	git config --global init.defaultBranch <name>
2026-12-11T02:40:14.5021321Z hint:
2026-12-11T02:40:14.5023548Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-11T02:40:14.5026295Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-11T02:40:14.5028693Z hint:
2026-12-11T02:40:14.5030302Z hint: 	git branch -m <name>
2026-12-11T02:40:14.5032296Z hint:
2026-12-11T02:40:14.5034873Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-11T02:40:14.5039154Z Initialized empty Git repository in /home/runner/work/androidIDE/androidIDE/.git/
2026-12-11T02:40:14.5044844Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/androidIDE
2026-12-11T02:40:14.5092705Z ##[endgroup]
2026-12-11T02:40:14.5095808Z ##[group]Disabling automatic garbage collection
2026-12-11T02:40:14.5098312Z [command]/usr/bin/git config --local gc.auto 0
2026-12-11T02:40:14.5133927Z ##[endgroup]
2026-12-11T02:40:14.5136754Z ##[group]Setting up auth
2026-12-11T02:40:14.5141527Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-11T02:40:14.5186471Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-11T02:40:14.5673520Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-11T02:40:14.5716573Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-11T02:40:14.6024168Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-11T02:40:14.6061543Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-11T02:40:14.6327354Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-11T02:40:14.6366071Z ##[endgroup]
2026-12-11T02:40:14.6369164Z ##[group]Fetching the repository
2026-12-11T02:40:14.6379380Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +176d3273c41f10d8e314e779958bb7ae8c2b194d:refs/remotes/origin/main
2026-12-11T02:40:14.9818852Z From https://github.com/t72737476-bit/androidIDE
2026-12-11T02:40:14.9821202Z  * [new ref]         176d3273c41f10d8e314e779958bb7ae8c2b194d -> origin/main
2026-12-11T02:40:14.9827956Z ##[endgroup]
2026-12-11T02:40:14.9830577Z ##[group]Determining the checkout info
2026-12-11T02:40:14.9833301Z ##[endgroup]
2026-12-11T02:40:14.9838061Z [command]/usr/bin/git sparse-checkout disable
2026-12-11T02:40:14.9894548Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-11T02:40:14.9926911Z ##[group]Checking out the ref
2026-12-11T02:40:14.9932132Z [command]/usr/bin/git checkout --progress --force -B main refs/remotes/origin/main
2026-12-11T02:40:15.0023169Z Switched to a new branch 'main'
2026-12-11T02:40:15.0036318Z branch 'main' set up to track 'origin/main'.
2026-12-11T02:40:15.0041730Z ##[endgroup]
2026-12-11T02:40:15.0086636Z [command]/usr/bin/git log -1 --format=%H
2026-12-11T02:40:15.0113129Z 176d3273c41f10d8e314e779958bb7ae8c2b194d
2026-12-11T02:40:15.0363845Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-11T02:40:15.0365511Z # A project created on the phone can carry the device's ARM64
2026-12-11T02:40:15.0367153Z # aapt2 and local SDK paths in gradle.properties /
2026-12-11T02:40:15.0368874Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-11T02:40:15.0370363Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-11T02:40:15.0371652Z if [ -f gradle.properties ]; then
2026-12-11T02:40:15.0373200Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-11T02:40:15.0374692Z fi
2026-12-11T02:40:15.0375487Z if [ -f local.properties ]; then
2026-12-11T02:40:15.0376788Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-11T02:40:15.0378253Z fi
2026-12-11T02:40:15.0416963Z shell: /usr/bin/bash -e {0}
2026-12-11T02:40:15.0418135Z ##[endgroup]
2026-12-11T02:40:15.0721188Z ##[group]Run actions/setup-java@v4
2026-12-11T02:40:15.0722130Z with:
2026-12-11T02:40:15.0722837Z   distribution: temurin
2026-12-11T02:40:15.0723631Z   java-version: 17
2026-12-11T02:40:15.0724382Z   java-package: jdk
2026-12-11T02:40:15.0725160Z   check-latest: false
2026-12-11T02:40:15.0725927Z   server-id: github
2026-12-11T02:40:15.0726702Z   server-username: GITHUB_ACTOR
2026-12-11T02:40:15.0727593Z   server-password: GITHUB_TOKEN
2026-12-11T02:40:15.0728719Z   overwrite-settings: true
2026-12-11T02:40:15.0729552Z   job-status: success
2026-12-11T02:40:15.0736776Z   token: ***
2026-12-11T02:40:15.0737482Z ##[endgroup]
2026-12-11T02:40:15.2531496Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-11T02:40:15.2546188Z ##[group]Installed distributions
2026-12-11T02:40:15.2576772Z Resolved Java 17.0.21+2 from tool-cache
2026-12-11T02:40:15.2578099Z Setting Java 17.0.21+2 as the default
2026-12-11T02:40:15.2587785Z (node:2503) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-11T02:40:15.2590867Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-11T02:40:15.2592348Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-11T02:40:15.2665458Z Writing to /home/runner/.m2/toolchains.xml
2026-12-11T02:40:15.2666510Z 
2026-12-11T02:40:15.2666937Z Java configuration:
2026-12-11T02:40:15.2668090Z   Distribution: temurin
2026-12-11T02:40:15.2668899Z   Version: 17.0.21+2
2026-12-11T02:40:15.2670098Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:15.2671127Z 
2026-12-11T02:40:15.2672258Z ##[endgroup]
2026-12-11T02:40:15.2688297Z Creating settings.xml with server-id: github
2026-12-11T02:40:15.2728741Z Writing to /home/runner/.m2/settings.xml
2026-12-11T02:40:15.3353347Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-11T02:40:15.3354693Z with:
2026-12-11T02:40:15.3355660Z   cache-disabled: false
2026-12-11T02:40:15.3356766Z   cache-read-only: false
2026-12-11T02:40:15.3358057Z   cache-write-only: false
2026-12-11T02:40:15.3359260Z   cache-overwrite-existing: false
2026-12-11T02:40:15.3360512Z   cache-cleanup: on-success
2026-12-11T02:40:15.3361838Z   gradle-home-cache-includes: caches
notifications

2026-12-11T02:40:15.3363311Z   add-job-summary: always
2026-12-11T02:40:15.3364512Z   add-job-summary-as-pr-comment: never
2026-12-11T02:40:15.3365835Z   dependency-graph: disabled
2026-12-11T02:40:15.3367235Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-11T02:40:15.3368968Z   dependency-graph-continue-on-failure: true
2026-12-11T02:40:15.3370383Z   build-scan-publish: false
2026-12-11T02:40:15.3371559Z   validate-wrappers: true
2026-12-11T02:40:15.3372763Z   allow-snapshot-wrappers: false
2026-12-11T02:40:15.3374107Z   gradle-home-cache-strict-match: false
2026-12-11T02:40:15.3375444Z   workflow-job-context: null
2026-12-11T02:40:15.3386329Z   github-token: ***
2026-12-11T02:40:15.3387353Z env:
2026-12-11T02:40:15.3388780Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:15.3391093Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:15.3392787Z ##[endgroup]
2026-12-11T02:40:15.7803348Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-11T02:40:15.7805342Z Preparing cache for cleanup.
2026-12-11T02:40:15.7811032Z ##[group]Restore Gradle state from cache
2026-12-11T02:40:15.9665713Z Cache hit for restore-key: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-dd30f1afe896210822a8bbee19f9a0c964b86a9a
2026-12-11T02:40:16.9659061Z Received 3902313 of 3902313 (100.0%), 4.7 MBs/sec
2026-12-11T02:40:16.9661622Z Cache Size: ~4 MB (3902313 B)
2026-12-11T02:40:16.9693928Z [command]/usr/bin/tar -xf /home/runner/work/_temp/ac1fd1da-a1d8-4957-9f88-4a0408911c27/cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --use-compress-program unzstd
2026-12-11T02:40:17.1039861Z Cache restored successfully
2026-12-11T02:40:17.1047555Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-176d3273c41f10d8e314e779958bb7ae8c2b194d to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 1322ms
2026-12-11T02:40:17.2817505Z Cache hit for: gradle-transforms-v1-ed5c9f0efad375e6bcdecc52b601260e
2026-12-11T02:40:17.2920939Z Cache hit for: gradle-kotlin-dsl-v1-4de78fa12c9594617dd3d59d52552512
2026-12-11T02:40:17.2942751Z Cache hit for: gradle-groovy-dsl-v1-218e3f30159252588a39b32211b875e8
2026-12-11T02:40:17.2961607Z Cache hit for: gradle-instrumented-jars-v1-2a225e4179ad60eda179e717a998c34f
2026-12-11T02:40:17.3170136Z Cache hit for: gradle-dependencies-v1-00b220933cb41ff5199a40867b8d0f1a
2026-12-11T02:40:17.6128146Z Received 97075 of 97075 (100.0%), 0.7 MBs/sec
2026-12-11T02:40:17.6128716Z Cache Size: ~0 MB (97075 B)
2026-12-11T02:40:17.6146128Z [command]/usr/bin/tar -xf /home/runner/work/_temp/ce18ff5f-13ba-4fa7-b2b7-f45b149a10c4/cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --use-compress-program unzstd
2026-12-11T02:40:17.6351335Z Cache restored successfully
2026-12-11T02:40:17.6353879Z Restored cache entry with key gradle-groovy-dsl-v1-218e3f30159252588a39b32211b875e8 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 529ms
2026-12-11T02:40:17.7414536Z Received 92124 of 92124 (100.0%), 0.3 MBs/sec
2026-12-11T02:40:17.7415331Z Cache Size: ~0 MB (92124 B)
2026-12-11T02:40:17.7434289Z [command]/usr/bin/tar -xf /home/runner/work/_temp/2a43cc79-55a5-4b23-aac6-9e9f26665098/cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --use-compress-program unzstd
2026-12-11T02:40:17.7593049Z Cache restored successfully
2026-12-11T02:40:17.7595523Z Restored cache entry with key gradle-kotlin-dsl-v1-4de78fa12c9594617dd3d59d52552512 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 653ms
2026-12-11T02:40:17.7754587Z Received 63451 of 63451 (100.0%), 0.2 MBs/sec
2026-12-11T02:40:17.7755326Z Cache Size: ~0 MB (63451 B)
2026-12-11T02:40:17.7773413Z [command]/usr/bin/tar -xf /home/runner/work/_temp/5d14d9c5-896f-45f8-9558-f66cc7df3b06/cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --use-compress-program unzstd
2026-12-11T02:40:17.7863074Z Cache restored successfully
2026-12-11T02:40:17.7879284Z Restored cache entry with key gradle-instrumented-jars-v1-2a225e4179ad60eda179e717a998c34f to /home/runner/.gradle/caches/jars-*/*/ in 681ms
2026-12-11T02:40:18.4853903Z Received 71303168 of 189778539 (37.6%), 67.9 MBs/sec
2026-12-11T02:40:18.5060704Z Received 46137344 of 125021768 (36.9%), 44.0 MBs/sec
2026-12-11T02:40:18.9996516Z Received 125021768 of 125021768 (100.0%), 79.9 MBs/sec
2026-12-11T02:40:18.9999492Z Cache Size: ~119 MB (125021768 B)
2026-12-11T02:40:19.0060908Z [command]/usr/bin/tar -xf /home/runner/work/_temp/d7613f6b-3993-482c-aa52-5a01b28e76d6/cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --use-compress-program unzstd
2026-12-11T02:40:19.4858232Z Received 189778539 of 189778539 (100.0%), 90.4 MBs/sec
2026-12-11T02:40:19.4860067Z Cache Size: ~181 MB (189778539 B)
2026-12-11T02:40:19.5030738Z [command]/usr/bin/tar -xf /home/runner/work/_temp/ac6df05e-f2a9-4d8e-91d2-a48756f25fc5/cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --use-compress-program unzstd
2026-12-11T02:40:19.9611455Z Cache restored successfully
2026-12-11T02:40:19.9715978Z Restored cache entry with key gradle-dependencies-v1-00b220933cb41ff5199a40867b8d0f1a to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 2866ms
2026-12-11T02:40:20.0889199Z Cache restored successfully
2026-12-11T02:40:20.0942422Z Restored cache entry with key gradle-transforms-v1-ed5c9f0efad375e6bcdecc52b601260e to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 2988ms
2026-12-11T02:40:20.1009375Z ##[endgroup]
2026-12-11T02:40:20.1076330Z ##[group]All Gradle Wrapper jars are valid
2026-12-11T02:40:20.1077033Z 
2026-12-11T02:40:20.1077464Z ##[endgroup]
2026-12-11T02:40:20.1288451Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-11T02:40:20.1289155Z # The release keystore is never committed. It is stored once as
2026-12-11T02:40:20.1289674Z # a repository secret and rebuilt on this runner only. Missing
2026-12-11T02:40:20.1290180Z # secrets keep the old debug-signing fallback so a project
2026-12-11T02:40:20.1290661Z # without a keystore can still produce an installable build.
2026-12-11T02:40:20.1291122Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-11T02:40:20.1291515Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-11T02:40:20.1292004Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-11T02:40:20.1292736Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-11T02:40:20.1293335Z     exit 1
2026-12-11T02:40:20.1293575Z   fi
2026-12-11T02:40:20.1293926Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-11T02:40:20.1294340Z   chmod 600 "$KEYSTORE_FILE"
2026-12-11T02:40:20.1294664Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-11T02:40:20.1295109Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-11T02:40:20.1295526Z       KEYSTORE_TYPE="JKS"
2026-12-11T02:40:20.1295801Z     else
2026-12-11T02:40:20.1296050Z       KEYSTORE_TYPE="PKCS12"
2026-12-11T02:40:20.1296341Z     fi
2026-12-11T02:40:20.1296573Z   fi
2026-12-11T02:40:20.1296798Z   {
2026-12-11T02:40:20.1297094Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-11T02:40:20.1297509Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-11T02:40:20.1298123Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-11T02:40:20.1298510Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-11T02:40:20.1298899Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-11T02:40:20.1299236Z   } >> "$GITHUB_ENV"
2026-12-11T02:40:20.1299511Z else
2026-12-11T02:40:20.1300124Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-11T02:40:20.1300780Z fi
2026-12-11T02:40:20.1300995Z 
2026-12-11T02:40:20.1301299Z # Inject the signing config into every Android application
2026-12-11T02:40:20.1301761Z # module, including Flutter's nested android/app module,
2026-12-11T02:40:20.1302194Z # without editing the project's build.gradle.
2026-12-11T02:40:20.1302609Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-11T02:40:20.1303001Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-11T02:40:20.1303445Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-11T02:40:20.1304073Z allprojects { p ->
2026-12-11T02:40:20.1304352Z     p.afterEvaluate {
2026-12-11T02:40:20.1304739Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-11T02:40:20.1305196Z         def android = p.extensions.findByName('android')
2026-12-11T02:40:20.1305645Z         def release = android?.buildTypes?.findByName('release')
2026-12-11T02:40:20.1306083Z         if (android == null || release == null) return
2026-12-11T02:40:20.1306416Z 
2026-12-11T02:40:20.1306716Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-11T02:40:20.1307168Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-11T02:40:20.1307858Z             def signing = android.signingConfigs.findByName('release')
2026-12-11T02:40:20.1308453Z             if (signing == null) {
2026-12-11T02:40:20.1308846Z                 signing = android.signingConfigs.create('release')
2026-12-11T02:40:20.1309240Z             }
2026-12-11T02:40:20.1309576Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-11T02:40:20.1310037Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-11T02:40:20.1310471Z                 signing.storeType = storeType.trim()
2026-12-11T02:40:20.1310807Z             }
2026-12-11T02:40:20.1311108Z             signing.storeFile = new File(storePath)
2026-12-11T02:40:20.1311582Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-11T02:40:20.1312101Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-11T02:40:20.1312590Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-11T02:40:20.1313098Z             release.signingConfig = signing
2026-12-11T02:40:20.1313634Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-11T02:40:20.1314114Z         } else {
2026-12-11T02:40:20.1314464Z             def debug = android.signingConfigs.findByName('debug')
2026-12-11T02:40:20.1314855Z             if (debug != null) {
2026-12-11T02:40:20.1315184Z                 release.signingConfig = debug
2026-12-11T02:40:20.1315727Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-11T02:40:20.1316226Z             }
2026-12-11T02:40:20.1316466Z         }
2026-12-11T02:40:20.1316696Z     }
2026-12-11T02:40:20.1316914Z }
2026-12-11T02:40:20.1317128Z GRADLE
2026-12-11T02:40:20.1349487Z shell: /usr/bin/bash -e {0}
2026-12-11T02:40:20.1349774Z env:
2026-12-11T02:40:20.1350133Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:20.1350697Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:20.1351167Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-11T02:40:20.1351533Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-11T02:40:20.1351868Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-11T02:40:20.1352204Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-11T02:40:20.1352695Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-11T02:40:20.1353218Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-11T02:40:20.1353575Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-11T02:40:20.1353884Z   KEYSTORE_BASE64: 
2026-12-11T02:40:20.1354128Z   KEYSTORE_PASSWORD: 
2026-12-11T02:40:20.1354368Z   KEY_ALIAS: 
2026-12-11T02:40:20.1354589Z   KEY_PASSWORD: 
2026-12-11T02:40:20.1354820Z   KEYSTORE_TYPE: 
2026-12-11T02:40:20.1355054Z ##[endgroup]
2026-12-11T02:40:20.1411052Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-11T02:40:20.1501127Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-11T02:40:20.1501729Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-11T02:40:20.1502471Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-11T02:40:20.1503092Z   exit 1
2026-12-11T02:40:20.1503330Z fi
2026-12-11T02:40:20.1532981Z shell: /usr/bin/bash -e {0}
2026-12-11T02:40:20.1533270Z env:
2026-12-11T02:40:20.1533622Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:20.1534173Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:20.1534642Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-11T02:40:20.1534990Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-11T02:40:20.1535332Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-11T02:40:20.1535701Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-11T02:40:20.1536183Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-11T02:40:20.1536705Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-11T02:40:20.1537058Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-11T02:40:20.1537363Z ##[endgroup]
2026-12-11T02:40:20.1624401Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-11T02:40:20.1624843Z chmod +x gradlew 2>/dev/null || true
2026-12-11T02:40:20.1625447Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-11T02:40:20.1654809Z shell: /usr/bin/bash -e {0}
2026-12-11T02:40:20.1655090Z env:
2026-12-11T02:40:20.1655433Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:20.1655977Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-11T02:40:20.1656449Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-11T02:40:20.1656800Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-11T02:40:20.1657125Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-11T02:40:20.1657460Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-11T02:40:20.1658169Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-11T02:40:20.1658721Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-11T02:40:20.1659080Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-11T02:40:20.1659377Z ##[endgroup]
2026-12-11T02:40:23.6978521Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-11T02:41:16.6991171Z w: file:///home/runner/work/androidIDE/androidIDE/app/build.gradle.kts:34:5: 'fun BaseAppModuleExtension.kotlinOptions(configure: Action<KotlinJvmOptions>): Unit' is deprecated. The kotlinOptions types are deprecated, please migrate to the compilerOptions types. More details are here: https://kotl.in/u1r8ln.
2026-12-11T02:41:17.6976642Z 
2026-12-11T02:41:17.7010086Z > Configure project :app
2026-12-11T02:41:17.7012503Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-11T02:41:19.3999351Z WARNING: We recommend using a newer Android Gradle plugin to use compileSdk = 35
2026-12-11T02:41:19.4009749Z 
2026-12-11T02:41:19.4010782Z This Android Gradle plugin (8.5.2) was tested up to compileSdk = 34.
2026-12-11T02:41:19.4011616Z 
2026-12-11T02:41:19.4012287Z You are strongly encouraged to update your project to use a newer
2026-12-11T02:41:19.4013438Z Android Gradle plugin that has been tested with compileSdk = 35.
2026-12-11T02:41:19.4014203Z 
2026-12-11T02:41:19.4014809Z If you are already using the latest version of the Android Gradle plugin,
2026-12-11T02:41:19.4016076Z you may need to wait until a newer version with support for compileSdk = 35 is available.
2026-12-11T02:41:19.4016912Z 
2026-12-11T02:41:19.4017381Z For more information refer to the compatibility table:
2026-12-11T02:41:19.4018903Z https://d.android.com/r/tools/api-level-support
2026-12-11T02:41:19.4019579Z 
2026-12-11T02:41:19.4019993Z To suppress this warning, add/update
2026-12-11T02:41:19.4020828Z     android.suppressUnsupportedCompileSdk=35
2026-12-11T02:41:19.4021672Z to this project's gradle.properties.
2026-12-11T02:41:19.7972682Z 
2026-12-11T02:41:19.7974675Z > Task :app:preBuild UP-TO-DATE
2026-12-11T02:41:19.7978171Z > Task :app:preDebugBuild UP-TO-DATE
2026-12-11T02:41:19.7979105Z > Task :app:mergeDebugNativeDebugMetadata NO-SOURCE
2026-12-11T02:41:19.7999071Z > Task :app:checkKotlinGradlePluginConfigurationErrors SKIPPED
2026-12-11T02:41:21.0998991Z > Task :app:generateDebugResValues
2026-12-11T02:41:21.1000109Z > Task :app:checkDebugAarMetadata
2026-12-11T02:41:21.1988862Z > Task :app:mapDebugSourceSetPaths
2026-12-11T02:41:21.1989754Z > Task :app:generateDebugResources
2026-12-11T02:41:22.1986799Z > Task :app:packageDebugResources
2026-12-11T02:41:22.9006100Z > Task :app:createDebugCompatibleScreenManifests
2026-12-11T02:41:22.9018489Z > Task :app:extractDeepLinksDebug
2026-12-11T02:41:22.9983004Z > Task :app:mergeDebugResources
2026-12-11T02:41:22.9984027Z > Task :app:parseDebugLocalResources
2026-12-11T02:41:23.1973798Z > Task :app:processDebugMainManifest
2026-12-11T02:41:23.2973148Z > Task :app:processDebugManifest
2026-12-11T02:41:23.2978020Z > Task :app:processDebugManifestForPackage
2026-12-11T02:41:23.2979439Z > Task :app:javaPreCompileDebug
2026-12-11T02:41:24.2026920Z > Task :app:mergeDebugShaders
2026-12-11T02:41:24.2049209Z > Task :app:compileDebugShaders NO-SOURCE
2026-12-11T02:41:24.2079093Z > Task :app:generateDebugAssets UP-TO-DATE
2026-12-11T02:41:24.2979095Z > Task :app:mergeDebugAssets
2026-12-11T02:41:24.2980031Z > Task :app:compressDebugAssets
2026-12-11T02:41:24.5002568Z > Task :app:processDebugResources
2026-12-11T02:41:28.8001398Z > Task :app:l8DexDesugarLibDebug
2026-12-11T02:41:32.8998723Z > Task :app:desugarDebugFileDependencies
2026-12-11T02:41:34.1978757Z > Task :app:mergeDebugStartupProfile
2026-12-11T02:41:34.2988627Z > Task :app:mergeDebugJniLibFolders
2026-12-11T02:41:34.2989695Z > Task :app:checkDebugDuplicateClasses
2026-12-11T02:41:34.5008494Z > Task :app:mergeDebugNativeLibs
2026-12-11T02:41:52.6009350Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/BuildScreen.kt:55:14 Unresolved reference 'ProjectMeta'.
2026-12-11T02:41:52.6010572Z 
2026-12-11T02:41:52.6069012Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/BuildScreen.kt:61:102 Unresolved reference 'id'.
2026-12-11T02:41:52.6070298Z > Task :app:compileDebugKotlin
2026-12-11T02:41:52.6071675Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/BuildScreen.kt:341:25 Unresolved reference 'Dispatchers'.
2026-12-11T02:41:52.6104896Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/EditorScreen.kt:14:47 Unresolved reference 'Save'.
2026-12-11T02:41:52.6128905Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/EditorScreen.kt:151:44 Unresolved reference 'Save'.
2026-12-11T02:41:52.6259486Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/HomeScreen.kt:16:47 Unresolved reference 'Key'.
2026-12-11T02:41:52.6289005Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/HomeScreen.kt:51:17 Unresolved reference 'rememberCoroutineScope'.
2026-12-11T02:41:52.6349067Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/HomeScreen.kt:63:44 Unresolved reference 'Key'.
2026-12-11T02:41:52.6389167Z e: file:///home/runner/work/androidIDE/androidIDE/app/src/main/java/com/androidide/ui/TokenSetupScreen.kt:38:17 Unresolved reference 'rememberCoroutineScope'.
2026-12-11T02:41:52.6988139Z 
2026-12-11T02:41:52.7048550Z > Task :app:compileDebugKotlin FAILED
2026-12-11T02:42:04.3998815Z > Task :app:mergeExtDexDebug
2026-12-11T02:42:33.3005847Z 
2026-12-11T02:42:33.3006920Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796956841311.json
2026-12-11T02:42:33.3038507Z FAILURE: Build failed with an exception.
2026-12-11T02:42:33.3038923Z 
2026-12-11T02:42:33.3039823Z [Incubating] Problems report is available at: file:///home/runner/work/androidIDE/androidIDE/build/reports/problems/problems-report.html
2026-12-11T02:42:33.3040847Z 
2026-12-11T02:42:33.3041016Z * What went wrong:
2026-12-11T02:42:33.3041860Z Execution failed for task ':app:compileDebugKotlin' (registered by plugin 'org.jetbrains.kotlin.android').
2026-12-11T02:42:33.3047339Z > A failure occurred while executing org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction
2026-12-11T02:42:33.3048941Z    > Compilation error. See log for more details
2026-12-11T02:42:33.3049370Z 
2026-12-11T02:42:33.3049533Z * Try:
2026-12-11T02:42:33.3050041Z > Run with --info or --debug option to get more log output.
2026-12-11T02:42:33.3050965Z > Run with --scan to get full insights from a Build Scan (powered by Develocity).
2026-12-11T02:42:33.3051784Z > Get more help at https://help.gradle.org.
2026-12-11T02:42:33.3052198Z 
2026-12-11T02:42:33.3052378Z * Exception is:
2026-12-11T02:42:33.4029969Z org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':app:compileDebugKotlin' (registered by plugin 'org.jetbrains.kotlin.android').
2026-12-11T02:42:33.4099019Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.lambda$doExecute$1(DefaultTaskNodeExecutor.java:367)
2026-12-11T02:42:33.4100467Z 	at org.gradle.internal.Try$Failure.ifSuccessfulOrElse(Try.java:288)
2026-12-11T02:42:33.4121444Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.doExecute(DefaultTaskNodeExecutor.java:365)
2026-12-11T02:42:33.4122387Z 
2026-12-11T02:42:33.4123821Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeTrackingTaskIdentity(DefaultTaskNodeExecutor.java:332)
2026-12-11T02:42:33.4125400Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.
2026-12-11T02:42:33.4127547Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeFinalizingProperties(DefaultTaskNodeExecutor.java:318)
2026-12-11T02:42:33.4128883Z 
2026-12-11T02:42:33.4130198Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeSkippingWithNoActions(DefaultTaskNodeExecutor.java:289)
2026-12-11T02:42:33.4132164Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-11T02:42:33.4134316Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeSkippingOnlyIf(DefaultTaskNodeExecutor.java:272)
2026-12-11T02:42:33.4135377Z 
2026-12-11T02:42:33.4136511Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeCatchingFailures(DefaultTaskNodeExecutor.java:228)
2026-12-11T02:42:33.4138673Z For more on this, please refer to https://docs.gradle.org/9.9.3/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-11T02:42:33.4149960Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeWithFallbackOperationId(DefaultTaskNodeExecutor.java:197)
2026-12-11T02:42:33.4151313Z 25 actionable tasks: 25 executed
2026-12-11T02:42:33.4152808Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.executeWithLifecycle(DefaultTaskNodeExecutor.java:171)
2026-12-11T02:42:33.4154747Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.access$000(DefaultTaskNodeExecutor.java:67)
2026-12-11T02:42:33.4156561Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor$1.run(DefaultTaskNodeExecutor.java:136)
2026-12-11T02:42:33.4158533Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:30)
2026-12-11T02:42:33.4160427Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:27)
2026-12-11T02:42:33.4162609Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:42:33.4164412Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4166202Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:42:33.4168127Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4181860Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:48)
2026-12-11T02:42:33.4184263Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.execute(DefaultTaskNodeExecutor.java:133)
2026-12-11T02:42:33.4188438Z 	at org.gradle.execution.plan.LocalTaskNode.execute(LocalTaskNode.java:229)
2026-12-11T02:42:33.4190115Z 	at org.gradle.execution.DefaultBuildWorkExecutor.lambda$executePlan$0(DefaultBuildWorkExecutor.java:153)
2026-12-11T02:42:33.4192302Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.lambda$execute$0(DefaultPlanExecutor.java:476)
2026-12-11T02:42:33.4194288Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:85)
2026-12-11T02:42:33.4196389Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:475)
2026-12-11T02:42:33.4198427Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:392)
2026-12-11T02:42:33.4200324Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:65)
2026-12-11T02:42:33.4207362Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-11T02:42:33.4210398Z Caused by: org.gradle.workers.internal.DefaultWorkerExecutor$WorkExecutionException: A failure occurred while executing org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction
2026-12-11T02:42:33.4213203Z 	at org.gradle.workers.internal.DefaultWorkerExecutor$WorkItemExecution.waitForCompletion(DefaultWorkerExecutor.java:273)
2026-12-11T02:42:33.4215283Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.lambda$waitForItemsAndGatherFailures$2(DefaultAsyncWorkTracker.java:132)
2026-12-11T02:42:33.4216920Z 	at org.gradle.internal.Factories$1.create(Factories.java:30)
2026-12-11T02:42:33.4218717Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.lambda$withoutLocksBlocking$0(DefaultWorkerLeaseService.java:401)
2026-12-11T02:42:33.4220549Z 	at org.gradle.internal.work.ResourceLockStatistics$1.measure(ResourceLockStatistics.java:43)
2026-12-11T02:42:33.4222318Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withoutLocksBlocking(DefaultWorkerLeaseService.java:396)
2026-12-11T02:42:33.4224209Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.blocking(DefaultWorkerLeaseService.java:256)
2026-12-11T02:42:33.4225954Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.blocking(DefaultWorkerLeaseService.java:238)
2026-12-11T02:42:33.4228057Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.lambda$waitForItemsAndGatherFailures$1(DefaultAsyncWorkTracker.java:128)
2026-12-11T02:42:33.4229822Z 	at org.gradle.internal.Factories$1.create(Factories.java:30)
2026-12-11T02:42:33.4231455Z 	at org.gradle.internal.resources.MultiLockRegistry.whileDisallowingLockChanges(MultiLockRegistry.java:83)
2026-12-11T02:42:33.4233528Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.whileDisallowingProjectLockChanges(DefaultWorkerLeaseService.java:261)
2026-12-11T02:42:33.4235700Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForItemsAndGatherFailures(DefaultAsyncWorkTracker.java:127)
2026-12-11T02:42:33.4238205Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForItemsAndGatherFailures(DefaultAsyncWorkTracker.java:93)
2026-12-11T02:42:33.4243760Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForAll(DefaultAsyncWorkTracker.java:79)
2026-12-11T02:42:33.4245801Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForCompletion(DefaultAsyncWorkTracker.java:67)
2026-12-11T02:42:33.4247196Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$3.run(TaskExecution.java:282)
2026-12-11T02:42:33.4248780Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:30)
2026-12-11T02:42:33.4250030Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:27)
2026-12-11T02:42:33.4250887Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:42:33.4251724Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4252561Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:42:33.4253410Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4254239Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:48)
2026-12-11T02:42:33.4255034Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeAction(TaskExecution.java:259)
2026-12-11T02:42:33.4256014Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeActions(TaskExecution.java:242)
2026-12-11T02:42:33.4256929Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeWithPreviousOutputFiles(TaskExecution.java:225)
2026-12-11T02:42:33.4258329Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.execute(TaskExecution.java:191)
2026-12-11T02:42:33.4259717Z 	at org.gradle.internal.execution.steps.ExecuteStep.executeInternal(ExecuteStep.java:167)
2026-12-11T02:42:33.4260962Z 	at org.gradle.internal.execution.steps.ExecuteStep.access$000(ExecuteStep.java:47)
2026-12-11T02:42:33.4262146Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:137)
2026-12-11T02:42:33.4263281Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:134)
2026-12-11T02:42:33.4264906Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:210)
2026-12-11T02:42:33.4267001Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:205)
2026-12-11T02:42:33.4288366Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:42:33.4290031Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4291678Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:42:33.4293315Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4294905Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:54)
2026-12-11T02:42:33.4296281Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:134)
2026-12-11T02:42:33.4297496Z 	at org.gradle.internal.execution.steps.ExecuteStep$Mutable.execute(ExecuteStep.java:80)
2026-12-11T02:42:33.4299425Z 	at org.gradle.internal.execution.steps.CancelExecutionStep.execute(CancelExecutionStep.java:42)
2026-12-11T02:42:33.4300892Z 	at org.gradle.internal.execution.steps.TimeoutStep.executeWithoutTimeout(TimeoutStep.java:75)
2026-12-11T02:42:33.4302258Z 	at org.gradle.internal.execution.steps.TimeoutStep.execute(TimeoutStep.java:55)
2026-12-11T02:42:33.4303742Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:51)
2026-12-11T02:42:33.4305492Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:29)
2026-12-11T02:42:33.4307833Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.executeMutable(RemovePreviousOutputsStep.java:67)
2026-12-11T02:42:33.4309414Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.executeMutable(RemovePreviousOutputsStep.java:39)
2026-12-11T02:42:33.4310775Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4312157Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:42)
2026-12-11T02:42:33.4313810Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:24)
2026-12-11T02:42:33.4315517Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:69)
2026-12-11T02:42:33.4317370Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:46)
2026-12-11T02:42:33.4319509Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.executeMutable(ResolveInputChangesStep.java:39)
2026-12-11T02:42:33.4321277Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.executeMutable(ResolveInputChangesStep.java:28)
2026-12-11T02:42:33.4322740Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4324835Z 	at org.gradle.internal.execution.steps.BuildCacheStep.executeWithoutCache(BuildCacheStep.java:189)
2026-12-11T02:42:33.4326363Z 	at org.gradle.internal.execution.steps.BuildCacheStep.lambda$execute$1(BuildCacheStep.java:76)
2026-12-11T02:42:33.4327517Z 	at org.gradle.internal.Either$Right.fold(Either.java:176)
2026-12-11T02:42:33.4328732Z 	at org.gradle.internal.execution.caching.CachingState.fold(CachingState.java:62)
2026-12-11T02:42:33.4329972Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:74)
2026-12-11T02:42:33.4331239Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:49)
2026-12-11T02:42:33.4332775Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.executeMutable(StoreExecutionStateStep.java:46)
2026-12-11T02:42:33.4334513Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.executeMutable(StoreExecutionStateStep.java:35)
2026-12-11T02:42:33.4336174Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4337523Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.executeBecause(SkipUpToDateStep.java:75)
2026-12-11T02:42:33.4339242Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.lambda$execute$2(SkipUpToDateStep.java:53)
2026-12-11T02:42:33.4340669Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:53)
2026-12-11T02:42:33.4342120Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:35)
2026-12-11T02:42:33.4343883Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:37)
2026-12-11T02:42:33.4345979Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:27)
2026-12-11T02:42:33.4350292Z 	at org.gradle.internal.execution.steps.ResolveMutableCachingStateStep.executeDelegate(ResolveMutableCachingStateStep.java:70)
2026-12-11T02:42:33.4352387Z 	at org.gradle.internal.execution.steps.ResolveMutableCachingStateStep.executeDelegate(ResolveMutableCachingStateStep.java:32)
2026-12-11T02:42:33.4354204Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:69)
2026-12-11T02:42:33.4356100Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:37)
2026-12-11T02:42:33.4358391Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.executeMutable(ResolveChangesStep.java:63)
2026-12-11T02:42:33.4360206Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.executeMutable(ResolveChangesStep.java:34)
2026-12-11T02:42:33.4361606Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4362942Z 	at org.gradle.internal.execution.steps.ValidateStep$Mutable.executeDelegate(ValidateStep.java:78)
2026-12-11T02:42:33.4364400Z 	at org.gradle.internal.execution.steps.ValidateStep$Mutable.executeDelegate(ValidateStep.java:64)
2026-12-11T02:42:33.4365717Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:104)
2026-12-11T02:42:33.4366893Z 	at org.gradle.internal.execution.steps.ValidateStep$Mutable.execute(ValidateStep.java:64)
2026-12-11T02:42:33.4369092Z 	at org.gradle.internal.execution.steps.CaptureMutableStateBeforeExecutionStep.executeMutable(CaptureMutableStateBeforeExecutionStep.java:86)
2026-12-11T02:42:33.4371366Z 	at org.gradle.internal.execution.steps.CaptureMutableStateBeforeExecutionStep.execute(CaptureMutableStateBeforeExecutionStep.java:65)
2026-12-11T02:42:33.4373545Z 	at org.gradle.internal.execution.steps.CaptureMutableStateBeforeExecutionStep.execute(CaptureMutableStateBeforeExecutionStep.java:45)
2026-12-11T02:42:33.4375656Z 	at org.gradle.internal.execution.steps.SkipEmptyMutableWorkStep.executeWithNonEmptySources(SkipEmptyMutableWorkStep.java:210)
2026-12-11T02:42:33.4377968Z 	at org.gradle.internal.execution.steps.SkipEmptyMutableWorkStep.executeMutable(SkipEmptyMutableWorkStep.java:90)
2026-12-11T02:42:33.4379805Z 	at org.gradle.internal.execution.steps.SkipEmptyMutableWorkStep.executeMutable(SkipEmptyMutableWorkStep.java:53)
2026-12-11T02:42:33.4381236Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4382839Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsStartedStep.execute(MarkSnapshottingInputsStartedStep.java:38)
2026-12-11T02:42:33.4385039Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.executeMutable(LoadPreviousExecutionStateStep.java:36)
2026-12-11T02:42:33.4387139Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.executeMutable(LoadPreviousExecutionStateStep.java:23)
2026-12-11T02:42:33.4388933Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4390340Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.executeMutable(HandleStaleOutputsStep.java:77)
2026-12-11T02:42:33.4392024Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.executeMutable(HandleStaleOutputsStep.java:43)
2026-12-11T02:42:33.4393463Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4394931Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.lambda$executeMutable$0(AssignMutableWorkspaceStep.java:34)
2026-12-11T02:42:33.4396570Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$4.withWorkspace(TaskExecution.java:320)
2026-12-11T02:42:33.4398613Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.executeMutable(AssignMutableWorkspaceStep.java:30)
2026-12-11T02:42:33.4400463Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.executeMutable(AssignMutableWorkspaceStep.java:21)
2026-12-11T02:42:33.4401959Z 	at org.gradle.internal.execution.steps.MutableStep.execute(MutableStep.java:26)
2026-12-11T02:42:33.4403282Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:40)
2026-12-11T02:42:33.4404712Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:23)
2026-12-11T02:42:33.4406507Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.lambda$execute$2(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-11T02:42:33.4408826Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-11T02:42:33.4411103Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:39)
2026-12-11T02:42:33.4413040Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:46)
2026-12-11T02:42:33.4414344Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:34)
2026-12-11T02:42:33.4415557Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:56)
2026-12-11T02:42:33.4416711Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:38)
2026-12-11T02:42:33.4418207Z 	at org.gradle.internal.execution.impl.DefaultExecutionEngine$1.execute(DefaultExecutionEngine.java:68)
2026-12-11T02:42:33.4419682Z 	at org.gradle.api.internal.tasks.execution.DefaultTaskNodeExecutor.doExecute(DefaultTaskNodeExecutor.java:364)
2026-12-11T02:42:33.4420725Z 	... 25 more
2026-12-11T02:42:33.4421687Z Caused by: org.jetbrains.kotlin.gradle.tasks.CompilationErrorException: Compilation error. See log for more details
2026-12-11T02:42:33.4423241Z 	at org.jetbrains.kotlin.gradle.tasks.TasksUtilsKt.throwExceptionIfCompilationFailed(tasksUtils.kt:21)
2026-12-11T02:42:33.4424696Z 	at org.jetbrains.kotlin.compilerRunner.GradleKotlinCompilerWork.run(GradleKotlinCompilerWork.kt:119)
2026-12-11T02:42:33.4426545Z 	at org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction.execute(GradleCompilerRunnerWithWorkers.kt:76)
2026-12-11T02:42:33.4428773Z 	at org.gradle.workers.internal.DefaultWorkerServer.execute(DefaultWorkerServer.java:68)
2026-12-11T02:42:33.4430176Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1$1.create(NoIsolationWorkerFactory.java:64)
2026-12-11T02:42:33.4431645Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1$1.create(NoIsolationWorkerFactory.java:61)
2026-12-11T02:42:33.4433095Z 	at org.gradle.internal.classloader.ClassLoaderUtils.executeInClassloader(ClassLoaderUtils.java:103)
2026-12-11T02:42:33.4434550Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1.lambda$execute$0(NoIsolationWorkerFactory.java:61)
2026-12-11T02:42:33.4435820Z 	at org.gradle.workers.internal.AbstractWorker$1.call(AbstractWorker.java:44)
2026-12-11T02:42:33.4436823Z 	at org.gradle.workers.internal.AbstractWorker$1.call(AbstractWorker.java:41)
2026-12-11T02:42:33.4438587Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:210)
2026-12-11T02:42:33.4440604Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:205)
2026-12-11T02:42:33.4442860Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:67)
2026-12-11T02:42:33.4444416Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4445979Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:167)
2026-12-11T02:42:33.4447549Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:60)
2026-12-11T02:42:33.4449257Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:54)
2026-12-11T02:42:33.4450739Z 	at org.gradle.workers.internal.AbstractWorker.executeWrappedInBuildOperation(AbstractWorker.java:41)
2026-12-11T02:42:33.4452154Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1.execute(NoIsolationWorkerFactory.java:58)
2026-12-11T02:42:33.4453593Z 	at org.gradle.workers.internal.DefaultWorkerExecutor.lambda$submitWork$1(DefaultWorkerExecutor.java:169)
2026-12-11T02:42:33.4455275Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.runExecution(DefaultConditionalExecutionQueue.java:191)
2026-12-11T02:42:33.4457190Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.access$600(DefaultConditionalExecutionQueue.java:112)
2026-12-11T02:42:33.4459338Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner$1.run(DefaultConditionalExecutionQueue.java:168)
2026-12-11T02:42:33.4460870Z 	at org.gradle.internal.Factories$1.create(Factories.java:30)
2026-12-11T02:42:33.4462093Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.lambda$runAndReleaseLocks$0(DefaultWorkerLeaseService.java:291)
2026-12-11T02:42:33.4463545Z 	at org.gradle.internal.work.ResourceLockStatistics$1.measure(ResourceLockStatistics.java:43)
2026-12-11T02:42:33.4464951Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAndReleaseLocks(DefaultWorkerLeaseService.java:289)
2026-12-11T02:42:33.4466537Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocksAcquired(DefaultWorkerLeaseService.java:285)
2026-12-11T02:42:33.4468263Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:277)
2026-12-11T02:42:33.4469771Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-11T02:42:33.4471342Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:134)
2026-12-11T02:42:33.4473036Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.runBatch(DefaultConditionalExecutionQueue.java:163)
2026-12-11T02:42:33.4474834Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.run(DefaultConditionalExecutionQueue.java:125)
2026-12-11T02:42:33.4476174Z 	... 2 more
2026-12-11T02:42:33.4476405Z 
2026-12-11T02:42:33.4476412Z 
2026-12-11T02:42:33.4476588Z BUILD FAILED in 2m 13s
2026-12-11T02:42:33.8768139Z ##[error]Process completed with exit code 1.
2026-12-11T02:42:33.8980331Z Post job cleanup.
2026-12-11T02:42:34.1485484Z In post-action step
2026-12-11T02:42:34.1497380Z ##[group]Stopping Gradle daemons
2026-12-11T02:42:34.1498338Z Stopping Gradle daemons for /usr/share/gradle-9.9.3
2026-12-11T02:42:34.1513515Z [command]/usr/share/gradle-9.9.3/bin/gradle --stop
2026-12-11T02:42:34.8634532Z Stopping Daemon(s)
2026-12-11T02:42:34.8635275Z 1 Daemon stopped
2026-12-11T02:42:34.8773965Z ##[endgroup]
2026-12-11T02:42:34.8775585Z Not performing cache-cleanup due to build failure
2026-12-11T02:42:34.8776582Z ##[group]Caching Gradle state
2026-12-11T02:42:35.2319364Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:42:35.6142183Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:42:35.6998971Z Sent 95082 of 95082 (100.0%), 0.3 MBs/sec
2026-12-11T02:42:35.8924877Z Saved cache entry with key gradle-kotlin-dsl-v1-944334ac98835ef1bbad802b3071ba20 from /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 701ms
2026-12-11T02:42:36.2200178Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:42:37.6338896Z Sent 8013397 of 209339989 (3.8%), 7.6 MBs/sec
2026-12-11T02:42:38.6297562Z Sent 209339989 of 209339989 (100.0%), 99.4 MBs/sec
2026-12-11T02:42:38.8254453Z Saved cache entry with key gradle-dependencies-v1-29fa7cf3e4953a87c1450ef79f144153 from /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 3663ms
2026-12-11T02:42:39.4222373Z Sent 0 of 158880013 (0.0%), 0.0 MBs/sec
2026-12-11T02:42:40.4228394Z Sent 91771149 of 158880013 (57.8%), 43.8 MBs/sec
2026-12-11T02:42:40.5110275Z Sent 158880013 of 158880013 (100.0%), 72.6 MBs/sec
2026-12-11T02:42:40.7356006Z Saved cache entry with key gradle-transforms-v1-a3e28eadf8bb2a1e29874d9644980125 from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 5019ms
2026-12-11T02:42:41.5112500Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/androidIDE/androidIDE --files-from manifest.txt --use-compress-program zstdmt
2026-12-11T02:42:42.2705978Z Sent 4009918 of 4009918 (100.0%), 8.1 MBs/sec
2026-12-11T02:42:42.4410212Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-176d3273c41f10d8e314e779958bb7ae8c2b194d from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 944ms
2026-12-11T02:42:42.4412584Z ##[endgroup]
2026-12-11T02:42:42.4419561Z Generating Job Summary
2026-12-11T02:42:42.4433384Z Completed post-action step
2026-12-11T02:42:42.4677536Z Post job cleanup.
2026-12-11T02:42:42.6043737Z (node:2923) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-11T02:42:42.6044556Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-11T02:42:42.6244472Z Post job cleanup.
2026-12-11T02:42:42.7175018Z [command]/usr/bin/git version
2026-12-11T02:42:42.7220749Z git version 2.56.1
2026-12-11T02:42:42.7260108Z Temporarily overriding HOME='/home/runner/work/_temp/2cabbaa6-300b-49dc-96a9-89c20d504b23' before making global git config changes
2026-12-11T02:42:42.7261578Z Adding repository directory to the temporary git global config as a safe directory
2026-12-11T02:42:42.7265586Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/androidIDE/androidIDE
2026-12-11T02:42:42.7306745Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-11T02:42:42.7357340Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-11T02:42:42.7686509Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-11T02:42:42.7718096Z http.https://github.com/.extraheader
2026-12-11T02:42:42.7741259Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-11T02:42:42.7769509Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-11T02:42:42.8116126Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-11T02:42:42.8143983Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-11T02:42:42.8566729Z Cleaning up orphan processes
2026-12-11T02:42:42.8914595Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
