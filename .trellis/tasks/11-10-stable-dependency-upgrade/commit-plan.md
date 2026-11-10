# 提交计划

## chore(deps): 升级项目稳定依赖并适配新版 API

- .github/workflows/build.yml
- .github/workflows/check.yml
- .trellis/spec/backend/quality-guidelines.md
- app/src/main/java/cn/cqautotest/sunnybeach/action/TitleBarAction.kt
- app/src/main/java/cn/cqautotest/sunnybeach/app/AppActivity.kt
- app/src/main/java/cn/cqautotest/sunnybeach/ui/activity/CollectionDetailListActivity.kt
- app/src/main/java/cn/cqautotest/sunnybeach/ui/activity/ModifyUserInfoActivity.kt
- app/src/main/java/cn/cqautotest/sunnybeach/ui/activity/ReportActivity.kt
- app/src/main/java/cn/cqautotest/sunnybeach/ui/activity/SobIEDetailActivity.kt
- app/src/main/java/cn/cqautotest/sunnybeach/util/toast/AppToastLogInterceptor.kt
- gradle/libs.versions.toml
- gradle/wrapper/gradle-wrapper.jar
- gradle/wrapper/gradle-wrapper.properties
- gradlew
- gradlew.bat
- settings.gradle.kts
- .trellis/tasks/11-10-stable-dependency-upgrade/ 内的本次任务记录（prd.md、task.json、research/*.md、commit-plan.md）

## 排除原有文件

mapFile、modify_config.json、other/ 为任务开始前存在的未跟踪文件，本次未修改，不纳入提交。

## 验证

恢复 SmartRefresh 原有 3.0.0-alpha，撤销 Jetifier，未新增任何降级。库模块单元测试、应用主源码及测试源码编译、assembleDebug、lintDebug 均通过；lint 0 错误、399 警告。腾讯镜像重新完整下载成功，Wrapper 按官方 SHA-256 校验。IDE 同步返回成功但附带 Suppressed sync exceptions。

用户在后续轮次更新过 gradlew.bat、task.json，本轮保留这些修改。

待用户一次确认后执行提交，不推送。
