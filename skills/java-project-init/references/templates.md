# 模板

占位符：

- `{{groupId}}` 项目 groupId
- `{{artifactId}}` 项目 artifactId
- `{{package}}` 基础包名，Java 文件中直接使用，目录路径由 `.` 替换为 `/`
- `{{javaVersion}}` 目标 Java 主版本，如 `17`、`21`
- `{{springBootVersion}}` 通过 gavkit 解析出的 Spring Boot 稳定版本，最低 3.x
- `{{junitVersion}}` 通过 gavkit 解析出的 JUnit 稳定版本
- `{{surefireVersion}}` 通过 gavkit 解析出的 maven-surefire-plugin 稳定版本
- `{{shadeVersion}}` 通过 gavkit 解析出的 maven-shade-plugin 稳定版本
- `{{lombokVersion}}` 用户选择 Lombok 时通过 gavkit 解析出的 Lombok 稳定版本
- `{{compilerVersion}}` 用户选择 Lombok 时通过 gavkit 解析出的 maven-compiler-plugin 稳定版本

## 目录布局

单模块通用 Maven：

```
<项目目录>/
├── .gitignore
├── README.md
├── pom.xml
└── src/
    ├── main/java/<package path>/App.java
    └── test/java/<package path>/AppTest.java
```

单模块 Spring Boot：

```
<项目目录>/
├── .gitignore
├── README.md
├── pom.xml
└── src/
    ├── main/java/<package path>/Application.java
    ├── main/resources/application.yml
    └── test/java/<package path>/ApplicationTests.java
```

多模块（`--multi`）：

```
<项目目录>/
├── .gitignore
├── README.md
├── pom.xml
├── <artifactId>-core/
│   ├── pom.xml
│   └── src/
│       ├── main/java/<package path>/core/Greeting.java
│       └── test/java/<package path>/core/GreetingTest.java
└── <artifactId>-app/
    ├── pom.xml
    └── src/
        ├── main/java/<package path>/app/App.java        # 通用
        ├── main/java/<package path>/Application.java    # Spring Boot
        ├── main/resources/application.yml               # Spring Boot
        └── test/java/<package path>/ApplicationTests.java  # Spring Boot
```

多模块 Boot 中 `-core` 放在 `<基础包>.core`，`-app` 主类放在基础包根下，组件扫描覆盖核心模块。

## 公共文件

`.gitignore`：

```gitignore
target/
.idea/
*.iml
.vscode/
.classpath
.project
.settings/
.DS_Store
*.log
.env
```

`README.md`：

~~~markdown
# {{artifactId}}

## 环境

- JDK {{javaVersion}}
- Maven 3.6+

## 构建

```bash
mvn -B -ntp test
mvn -B -ntp package
```
~~~

Boot 项目在 README 的构建命令后追加：

```bash
mvn -B -ntp spring-boot:run
```

多模块 Boot 为 `mvn -B -ntp -pl {{artifactId}}-app spring-boot:run`。

## 通用 Maven 单模块

`pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>{{groupId}}</groupId>
    <artifactId>{{artifactId}}</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>jar</packaging>

    <properties>
        <java.version>{{javaVersion}}</java.version>
        <maven.compiler.release>{{javaVersion}}</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <junit.version>{{junitVersion}}</junit.version>
        <surefire.version>{{surefireVersion}}</surefire.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>${surefire.version}</version>
            </plugin>
        </plugins>
    </build>
</project>
```

`src/main/java/<package path>/App.java`：

```java
package {{package}};

public class App {
    public static void main(String[] args) {
        System.out.println(greeting());
    }

    static String greeting() {
        return "Hello, {{artifactId}}";
    }
}
```

`src/test/java/<package path>/AppTest.java`：

```java
package {{package}};

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class AppTest {
    @Test
    void greetingReturnsProjectName() {
        assertEquals("Hello, {{artifactId}}", App.greeting());
    }
}
```

## 单模块 Spring Boot

`pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>{{springBootVersion}}</version>
        <relativePath/>
    </parent>

    <groupId>{{groupId}}</groupId>
    <artifactId>{{artifactId}}</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>{{javaVersion}}</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

`src/main/java/<package path>/Application.java`：

```java
package {{package}};

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

`src/main/resources/application.yml`：

```yaml
spring:
  application:
    name: {{artifactId}}
```

`src/test/java/<package path>/ApplicationTests.java`：

```java
package {{package}};

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ApplicationTests {
    @Test
    void contextLoads() {
    }
}
```

## 通用 Maven 多模块

父 `pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>{{groupId}}</groupId>
    <artifactId>{{artifactId}}</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>{{artifactId}}-core</module>
        <module>{{artifactId}}-app</module>
    </modules>

    <properties>
        <java.version>{{javaVersion}}</java.version>
        <maven.compiler.release>{{javaVersion}}</maven.compiler.release>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
        <junit.version>{{junitVersion}}</junit.version>
        <surefire.version>{{surefireVersion}}</surefire.version>
        <shade.version>{{shadeVersion}}</shade.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>${project.groupId}</groupId>
                <artifactId>{{artifactId}}-core</artifactId>
                <version>${project.version}</version>
            </dependency>
            <dependency>
                <groupId>org.junit.jupiter</groupId>
                <artifactId>junit-jupiter</artifactId>
                <version>${junit.version}</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>${surefire.version}</version>
            </plugin>
        </plugins>
    </build>
</project>
```

`<artifactId>-core/pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>{{groupId}}</groupId>
        <artifactId>{{artifactId}}</artifactId>
        <version>0.0.1-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>{{artifactId}}-core</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

`<artifactId>-app/pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>{{groupId}}</groupId>
        <artifactId>{{artifactId}}</artifactId>
        <version>0.0.1-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>{{artifactId}}-app</artifactId>

    <dependencies>
        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>{{artifactId}}-core</artifactId>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <version>${shade.version}</version>
                <executions>
                    <execution>
                        <phase>package</phase>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <configuration>
                            <transformers>
                                <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                                    <mainClass>{{package}}.app.App</mainClass>
                                </transformer>
                            </transformers>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</project>
```

`<artifactId>-core/src/main/java/<package path>/core/Greeting.java`：

```java
package {{package}}.core;

public final class Greeting {
    private Greeting() {
    }

    public static String message(String name) {
        return "Hello, " + name;
    }
}
```

`<artifactId>-core/src/test/java/<package path>/core/GreetingTest.java`：

```java
package {{package}}.core;

import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertEquals;

class GreetingTest {
    @Test
    void messageIncludesName() {
        assertEquals("Hello, demo", Greeting.message("demo"));
    }
}
```

`<artifactId>-app/src/main/java/<package path>/app/App.java`：

```java
package {{package}}.app;

import {{package}}.core.Greeting;

public class App {
    public static void main(String[] args) {
        System.out.println(Greeting.message("{{artifactId}}"));
    }
}
```

## 多模块 Spring Boot

父 `pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>{{springBootVersion}}</version>
        <relativePath/>
    </parent>

    <groupId>{{groupId}}</groupId>
    <artifactId>{{artifactId}}</artifactId>
    <version>0.0.1-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>{{artifactId}}-core</module>
        <module>{{artifactId}}-app</module>
    </modules>

    <properties>
        <java.version>{{javaVersion}}</java.version>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <project.reporting.outputEncoding>UTF-8</project.reporting.outputEncoding>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>${project.groupId}</groupId>
                <artifactId>{{artifactId}}-core</artifactId>
                <version>${project.version}</version>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

`<artifactId>-core/pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>{{groupId}}</groupId>
        <artifactId>{{artifactId}}</artifactId>
        <version>0.0.1-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>{{artifactId}}-core</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

`<artifactId>-app/pom.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>{{groupId}}</groupId>
        <artifactId>{{artifactId}}</artifactId>
        <version>0.0.1-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>{{artifactId}}-app</artifactId>

    <dependencies>
        <dependency>
            <groupId>${project.groupId}</groupId>
            <artifactId>{{artifactId}}-core</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

`<artifactId>-core` 的 `Greeting.java` 与 `GreetingTest.java` 复用通用 Maven 多模块的模板。

`<artifactId>-app/src/main/java/<package path>/Application.java`：

```java
package {{package}};

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

`<artifactId>-app/src/main/resources/application.yml`：

```yaml
spring:
  application:
    name: {{artifactId}}
```

`<artifactId>-app/src/test/java/<package path>/ApplicationTests.java`：

```java
package {{package}};

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class ApplicationTests {
    @Test
    void contextLoads() {
    }
}
```

## 按用户描述追加依赖

用户描述中提到的组件（如 MyBatis、JPA、Redis、MySQL 驱动等）在对应模块的 `pom.xml` 中添加，版本统一通过 `properties` 属性引用：

```xml
    <properties>
        <!-- 其他属性 -->
        <mybatis.version>{{mybatisVersion}}</mybatis.version>
    </properties>

    <dependencies>
        <!-- 其他依赖 -->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>${mybatis.version}</version>
        </dependency>
    </dependencies>
```

- 版本通过 gavkit 解析，取最新稳定版
- 属性名采用 `<artifactId>.version` 或通用短名，如 `mybatis.version`、`mysql.version`
- Spring Boot 父 pom 已托管的依赖可直接省略版本；用户要求锁定版本或父 pom 未托管时按上述方式声明属性
- 测试依赖加 `<scope>test</scope>`，编译期或容器提供的依赖按框架要求设置 scope
- 用户描述涉及的配置（如数据源、Redis 连接）写入 `application.yml`（Spring Boot）或 `src/main/resources` 下的对应配置文件；敏感信息使用环境变量占位

## 其他框架

用户指定 Spring Boot 以外的框架（如 Quarkus、Micronaut，或使用 Javalin、Vert.x 等库）时，不套用上述模板，按框架官方 Maven 结构生成，并保持：

- `java.version`、`project.build.sourceEncoding`、`project.reporting.outputEncoding` 属性
- 依赖与插件版本通过 `properties` 属性声明，版本由 gavkit 解析
- 生成后执行 `mvn -B -ntp test` 验证

## Lombok（仅用户确认后添加）

未选择 Lombok 时不生成以下任何内容。

### 属性

所有项目在根 `pom.xml` 的 `<properties>` 中追加：

```xml
        <lombok.version>{{lombokVersion}}</lombok.version>
```

通用 Maven 项目再追加：

```xml
        <compiler.version>{{compilerVersion}}</compiler.version>
```

### 依赖

通用 Maven 项目在单模块 `pom.xml` 或多模块 `-core`、`-app` 各自的 `<dependencies>` 中追加：

```xml
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>${lombok.version}</version>
            <scope>provided</scope>
        </dependency>
```

Spring Boot 项目在单模块 `pom.xml` 或多模块 `-core`、`-app` 各自的 `<dependencies>` 中追加：

```xml
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>${lombok.version}</version>
            <optional>true</optional>
        </dependency>
```

### 编译插件

通用 Maven 单模块加到 `pom.xml` 的 `<build><plugins>`，多模块加到父 `pom.xml` 的 `<build><plugins>`（子模块继承）：

```xml
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>${compiler.version}</version>
                <configuration>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                            <version>${lombok.version}</version>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
```

Spring Boot 单模块加到 `pom.xml` 的 `<build><plugins>`，多模块加到父 `pom.xml` 的 `<build><plugins>`（子模块继承），版本由 Spring Boot 父 pom 管理：

```xml
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                            <version>${lombok.version}</version>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
```

### Spring Boot 打包排除

Spring Boot 项目在 `spring-boot-maven-plugin` 内增加配置：单模块改 `pom.xml`，多模块改 `-app/pom.xml`。

```xml
                <configuration>
                    <excludes>
                        <exclude>
                            <groupId>org.projectlombok</groupId>
                            <artifactId>lombok</artifactId>
                        </exclude>
                    </excludes>
                </configuration>
```
