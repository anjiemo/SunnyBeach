# 升级项目依赖到最新稳定版

## 目标

截至 2026-11-10，核实并升级项目直接依赖、构建插件和 Gradle Wrapper 到可验证的最新稳定版本。

## 要求

- 统一维护 gradle/libs.versions.toml，运行库与处理器同步。
- 仅升级，不降级。新升级目标排除 alpha、beta、RC、snapshot；现有预览版若没有更高稳定版则保留。
- 保留腾讯 Wrapper 镜像，并重试下载、校验官方 SHA-256。
- 检查目录外插件和 build-logic，处理必要兼容性变更。
- Wrapper 同步官方 SHA-256，核验镜像文件。
- 保持原有文件末尾换行状态，保留已有用户文件。

## 验收

- 版本核实结果记录于 research/stable-versions.md。
- 执行安全的本地单元测试与模块编译，再构建 app 并执行 lint。
- 现有 app Test.kt 会访问生产 API，不执行该脚本。
- 无法验证或升级的依赖明确记录原因。

## 范围

不改业务行为、不新增预览版、不降级现有依赖、不运行生产接口脚本。

## 已知环境

AGP 9.4.0、Kotlin 2.4.20、Gradle 9.7.1，JDK 21+；Codex 默认 inline 工作模式。
用户原有未跟踪文件：mapFile、modify_config.json、other/。
