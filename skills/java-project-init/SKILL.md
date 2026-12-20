---
name: java-project-init
description: |
  通用 Java Maven 项目初始化，根据用户描述确定项目形态、框架与依赖，支持单模块与多模块、Spring Boot 3+ 及其他框架，可选 Lombok。
  用于新建 Java 项目、生成 Maven 骨架、初始化 Spring Boot 工程、拆分多模块 Maven 项目。
  自动检测本机 JDK 与 Maven，通过 gavkit 解析最新稳定版本，生成源码、配置与测试并执行构建验证。
argument-hint: "[project-name] [--multi] [--java <version>] [--group <group-id>] [--package <base-package>] [--dir <path>]"
---

# Java Maven 项目初始化

## 约束

- 只使用 Maven，不引入 Gradle 或混合构建
- Java 版本优先级：用户明确指定 > 本机默认 JDK，不得静默替换
- Spring Boot 只使用 3.x 及以上版本，禁止使用 2.x
- 不覆盖已有文件；目标目录非空时停止并说明
- 安装 JDK、Maven、gavkit 前须征得用户同意；不修改全局 Maven settings 或镜像配置
- 仅在用户要求时执行 Maven Wrapper 生成、`git init` 或提交
- 生成的源码注释只说明意图或约束，短句直陈，句末不加标点

## 参考文件

- `references/templates.md`：目录布局、全部文件模板、占位符清单、Lombok 可选配置

## Step 1: 收集参数

| 参数 | 默认值 |
|------|--------|
| 项目名 / artifactId | 命令行位置参数；缺失时询问 |
| 项目目录 | `./<artifactId>`；用户要求就地初始化时用 `--dir .` |
| groupId | `com.example`，支持 `--group` |
| 基础包名 | `<groupId>.<artifactId 去掉连字符>`，支持 `--package` |
| 框架与项目形态 | 由用户描述决定；未指定框架时使用通用 Maven 骨架 |
| 模块结构 | 单模块；用户描述涉及多模块或指定 `--multi` 时拆分 |
| 依赖 | 根据用户描述确定；未指定时仅保留基础测试依赖；只按需追加 |
| Lombok | 必须询问用户「是否使用 Lombok 简化开发？」，明确回答前不生成相关配置 |

- artifactId 只使用小写字母、数字和连字符
- 项目形态以用户描述为准，不预设纯 Java 与 Spring Boot 二选一：提到 Spring Boot 使用 Boot 3+ 模板，提到其他框架按其官方规范，未提及框架使用通用 Maven 骨架，不强行加入 Spring Boot
- 用户描述包含多个组件时（如 Spring Boot + MyBatis + Redis），将对应依赖与配置一并纳入
- 用户已在命令行或自然语言中说明 Lombok 意向时不再重复询问
- 确认目标目录不存在或为空，否则停止

## Step 2: 检查环境

```bash
java -version 2>&1
mvn -version 2>&1
echo "${JAVA_HOME:-}"
ls -1 /usr/lib/jvm 2>/dev/null
ls -1 ~/.sdkman/candidates/java 2>/dev/null
ls -1 ~/.asdf/installs/java 2>/dev/null
```

记录已安装的 JDK 列表与 Maven 运行时使用的 JDK（`mvn -version` 的 Java version 行），确定目标 Java 版本：

- 用户通过 `--java N` 或自然语言指定版本时，确认本机存在 JDK N；不存在则列出已安装版本并询问，不自行下载
- 用户未指定时，使用 Maven 运行时使用的 JDK；Maven 未安装时使用 `java -version` 的版本
- 项目使用 Spring Boot 且目标 JDK 低于 17 时，不得降级到 Boot 2.x：说明 Boot 3.x 要求 JDK 17+，询问用户安装 JDK 17+（如 `sudo apt install -y openjdk-21-jdk`）或调整技术方案
- 缺少 Maven 时提供安装方式（`sudo apt install -y maven` 或 `sdk install maven`）；缺少 JDK 时提供 `sudo apt install -y openjdk-<N>-jdk`
- 用户拒绝安装时仍可生成文件，但须说明无法执行构建验证

## Step 3: 解析版本（gavkit）

依赖与插件版本通过 gavkit 查询 Maven Central 最新版本，不凭记忆填写。先运行 `command -v gavkit`，未安装时征得用户同意后执行：

```bash
curl -fsSL https://raw.githubusercontent.com/SeptSnow/gavkit/refs/heads/master/install.sh | sh
```

用法见 https://github.com/SeptSnow/gavkit 。按需查询以下坐标，输出按版本降序排列：

```bash
gavkit -n 10 org.springframework.boot:spring-boot-starter-parent
gavkit -n 10 org.junit.jupiter:junit-jupiter
gavkit -n 10 org.apache.maven.plugins:maven-surefire-plugin
gavkit -n 10 org.apache.maven.plugins:maven-shade-plugin
gavkit -n 10 org.projectlombok:lombok
gavkit -n 10 org.apache.maven.plugins:maven-compiler-plugin
```

规则：

- 取第一个正式版本，跳过带 `SNAPSHOT`、`M`、`RC`、`alpha`、`beta` 等后缀的预发布版本
- Spring Boot 项目取 3.x 及以上最新稳定版；最新稳定版与目标 JDK 不兼容时，取满足要求的最高稳定版
- 通用项目：JDK 17+ 取最新稳定版 JUnit，JDK 低于 17 取最新 JUnit 5.x
- shade 插件仅多模块通用项目需要
- 启用 Lombok 时解析 Lombok 与 maven-compiler-plugin
- 用户描述中的其他依赖（如数据库驱动、ORM、连接池、缓存、Web 框架）逐一查询其 `groupId:artifactId` 并取最新稳定版；不确定坐标时先确认
- 查询失败（网络错误、429 等）可重试一两次或调整代理；仍失败则询问用户提供版本，不得回退到 Spring Boot 2.x
- 未安装 gavkit 且用户拒绝安装时，用 `curl -fsSL 'https://search.maven.org/solrsearch/select?q=g:%22org.springframework.boot%22+AND+a:%22spring-boot-starter-parent%22&core=gav&rows=30&wt=json'` 兜底查询并同样过滤预发布版本

除以下情况外直接推进：缺少项目名、目标目录非空、指定 JDK 未安装、框架或依赖不明确、Boot 版本解析失败。

## Step 4: 生成文件

读取 `references/templates.md`，按用户描述选择骨架与模板：

- 将 `{{package}}` 转为目录路径（`.` 替换为 `/`），替换全部 `{{...}}` 占位符，不保留占位符
- `properties` 中显式声明 `java.version`、`project.build.sourceEncoding`、`project.reporting.outputEncoding`（均为 UTF-8）
- 依赖与插件版本通过属性引用（`junit.version`、`surefire.version`、`shade.version`、`lombok.version`、`compiler.version`）；Spring Boot 项目由父 pom 管理依赖版本，启用 Lombok 或添加自定义依赖时仍显式声明对应版本属性
- 未指定框架：通用 Maven 单模块（`pom.xml`、`App.java`、`AppTest.java`）或带 `--multi` 的多模块（父 `pom.xml` 与 `<artifactId>-core`、`<artifactId>-app`）
- 用户描述 Spring Boot：使用 Spring Boot 单模块或多模块模板（`Application.java`、`application.yml`、`ApplicationTests.java`），Boot 插件只放进 `-app`；多模块中 `-app` 主类位于基础包根下，`-core` 位于 `<基础包>.core`
- 用户描述其他框架：参照该框架官方 Maven 结构生成，沿用本 skill 的版本属性、编码与验证约定，不套用 Spring Boot 模板
- 按用户描述追加依赖时，在 `properties` 中声明 `<name>.version` 并在 `<dependency>` 中引用
- 启用 Lombok 时按模板的 Lombok 章节添加依赖、属性与 `annotationProcessorPaths`，Boot 项目在 `spring-boot-maven-plugin` 中排除 Lombok
- 项目根目录生成 `.gitignore` 与 `README.md`；空目录放 `.gitkeep`

## Step 5: 构建验证

在项目根目录执行：

```bash
mvn -B -ntp test
```

测试全部通过才视为完成。失败时根据输出定位原因（依赖下载、JDK 版本、插件版本等），修复后重跑；不得跳过测试或打包来伪装成功。网络不可用时如实报告，不声称构建通过。

## Step 6: 汇报

输出以下内容：

- 项目路径与目录树
- 使用的 JDK、Maven 版本，框架及版本（若有），是否启用 Lombok，按用户描述添加的依赖
- 构建验证结果
- 常用命令：
  - 通用项目：`mvn test`、`mvn package`
  - Spring Boot：`mvn spring-boot:run`；多模块在根目录执行 `mvn -pl <artifactId>-app spring-boot:run`
  - 可执行 jar：`java -jar target/<artifactId>-0.0.1-SNAPSHOT.jar`
  - 多模块构建：`mvn test`、`mvn package`
