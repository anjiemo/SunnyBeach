# 稳定依赖核实（2026-11-10）

版本来源：Android Studio studio_version_lookup 在线查询、Gradle 官方 current API、上游 GitHub Releases 和标签。查询覆盖版本目录所有版本与 settings 中的 Foojay 插件。

## 待升级

- Gradle 9.7.1 → 9.9.0，官方 SHA-256：0b00b0ffe07c4d4789c12d4935a44a7057d55774b7540bd4a3f76f336deb177a。
- AGP 9.4.0 → 9.5.1；Kotlin 2.4.20 → 2.4.21；KSP 2.3.12 → 2.3.13。
- Core 1.19.0 → 1.19.1；Fragment 1.9.0 → 1.9.1；Paging 3.5.1 → 3.5.3；Navigation 2.10.1 → 2.10.2；Work 2.11.2 → 2.12.0；Palette 1.0.0 → 1.1.0。
- OkHttp 5.5.0 → 5.5.1；Gson 2.14.0 → 2.15.0；Coil 3.6.2 → 3.6.3；Media3 1.11.0 → 1.11.1。
- 友盟 common 9.9.9 → 10.0.1；TitleBar 10.8 → 11.0；Toaster 15.0 → 15.2；ShapeView 11.0 → 11.3；BRVAH 4.4.1 → 4.4.2；MMKV 2.4.2 → 2.4.3；Luban 2.0.2 → 2.0.3；Bugly 4.1.9.3 → 4.1.9.7；HiddenApiBypass 6.1 → 6.2。
- SmartRefresh 保留原有 3.0.0-alpha。用户明确仅升级、不降级；当前查到的稳定版 2.1.1 更低，不作为升级目标。撤销因此添加的 Jetifier 配置。
- MPAndroidChart v3.1.0 → v4.0.1，坐标改为 com.github.PhilJay.MPAndroidChart:MPChartLib。4.x 为 Kotlin 重写，需要 Entry 泛型、布尔属性等调用迁移。

## 保持

Hilt 2.60.1、AndroidAOP 2.7.6、AppCompat 1.8.0、Activity 1.13.0、Lifecycle 2.11.0、Room 2.8.5、Compose BOM 2026.09.00、Material 1.14.0、Coroutines 1.11.0、RecyclerView 1.4.0、Retrofit 3.0.0、Glide 5.0.9；其余未列出的第三方库、调试/测试库和 Foojay 1.0.0 查询未发现更新稳定版。

ExpandableLayout 查询工具及 JitPack maven-metadata 返回陈旧 1.2，但 GitHub 官方标签确认 2.9.2，因此保留 2.9.2，不能盲目降级。

## 官方来源

- https://services.gradle.org/versions/current
- https://developer.android.com/build/releases/agp-9-5-0-release-notes
- https://api.github.com/repos/PhilJay/MPAndroidChart/releases/latest
- https://raw.githubusercontent.com/PhilJay/MPAndroidChart/v4.0.1/MIGRATION.md
- https://api.github.com/repos/cachapa/ExpandableLayout/tags

## CI Action

官方 GitHub Releases 已核实：setup-java 6.0.1 → 6.2.0、gradle/actions 6.3.0 → 6.4.1、upload-artifact 7.0.1 → 7.0.2、action-gh-release 3.0.3 → 3.0.4；checkout 7.0.1 保持。

## 验证约束

Gradle Daemon 已配置 Tencent JDK 21，终端 java 默认 17。库模块无实际单元测试；app Test.kt 是生产 API 操作脚本，禁止作为回归测试执行。先跑库模块 testDebugUnitTest 和 app 单元测试编译，再 assembleDebug、lintDebug。
