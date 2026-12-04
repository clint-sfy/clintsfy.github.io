---
title: Maven、JUnit 与日志工程
date: 2026-09-22T00:00:00.000Z
category: Java基础快速入门
tags:
  - Java
  - Maven
  - JUnit
  - 日志
description: 用 Maven 管理依赖与生命周期，使用 JUnit 和日志建立可验证的工程闭环。
---

# Maven、JUnit 与日志工程

## 学习目标

- 读写 pom.xml、坐标、依赖范围、生命周期和多模块构建。
- 用 JUnit 5 编写单元、参数化、异常和集成测试。
- 通过 SLF4J 门面、结构化字段和日志级别建立可观测性。

## 核心知识点

Maven 坐标由 groupId、artifactId、version 组成，依赖树和 dependencyManagement 用来治理版本；生命周期阶段通常经历 validate、compile、test、package、verify、install。测试应隔离时间、网络和数据库，优先验证公开行为。JUnit 5 的 `@Test`、`@ParameterizedTest`、`assertThrows` 和扩展机制覆盖主要场景。日志用 SLF4J API，避免字符串拼接和敏感信息，使用请求 ID、级别与结构化参数。

## 动手准备：建立最小测试项目

安装 JDK 17 和 Maven 3.8.6 或更高版本，在一个新目录中保存下面的 `pom.xml`，再创建 `src/test/java` 目录。这里固定依赖与插件版本，便于复现；其他项目应按照自己的版本管理策略升级。

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>example</groupId>
  <artifactId>java-notes-demo</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
  <dependencies>
    <dependency>
      <groupId>org.junit.jupiter</groupId><artifactId>junit-jupiter</artifactId>
      <version>5.10.2</version><scope>test</scope>
    </dependency>
  </dependencies>
  <build><plugins>
    <plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-compiler-plugin</artifactId><version>3.13.0</version></plugin>
    <plugin><groupId>org.apache.maven.plugins</groupId><artifactId>maven-surefire-plugin</artifactId><version>3.2.5</version></plugin>
  </plugins></build>
</project>
```

把下面的 `PriceTest` 和 `ParseTest` 分别保存为同名 `.java` 文件，放入 `src/test/java`，在 `pom.xml` 所在目录执行 `mvn test`。预期两项测试通过，末尾显示 `BUILD SUCCESS`。后文 SLF4J 与 Jakarta 注解片段需要额外依赖及相应运行环境，不能直接由这个最小配置运行。

## 常用用法

### Maven 生命周期：运行测试与工程校验

在项目根目录先运行测试，再执行包含集成检查的验证阶段。

```shell
mvn test
mvn verify
# 输出：构建成功时显示 BUILD SUCCESS；失败时返回非零退出码。
```

`verify` 会依次执行它之前的生命周期阶段，包括 `test`；单独运行 `test` 便于先检查单元测试。集成测试只有在配置相应插件和测试后才会执行，`verify` 本身不会自动创建集成检查。成功时 Maven 输出 `BUILD SUCCESS`，失败时返回非零退出码。

### `@Test`：声明单元测试

用 `@Test` 标记可由 JUnit 5 独立执行的测试方法。

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

class PriceTest {
    @Test
    void totalsTwoItems() {
        assertEquals(30, 10 + 20);
    }
}
// 输出：断言成立，测试通过。
```

### `assertThrows`：验证异常路径

用 `assertThrows` 同时验证异常类型并取得异常对象供后续断言。

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import org.junit.jupiter.api.Test;

class ParseTest {
    @Test
    void rejectsNonNumericInput() {
        NumberFormatException error = assertThrows(NumberFormatException.class,
                () -> Integer.parseInt("x"));
        assertEquals("For input string: \"x\"", error.getMessage());
        // 结果：异常类型和消息均符合预期，测试通过。
    }
}
```

将测试类保存到 Maven 项目的 `src/test/java` 下，并配置 JUnit 5；`mvn test` 会运行它。

### SLF4J 参数化日志：记录结构化上下文

用占位符记录业务字段，避免不必要的字符串拼接并保留日志上下文。

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

class OrderService {
    private static final Logger logger = LoggerFactory.getLogger(OrderService.class);

    void accept(long orderId) {
        logger.info("order accepted, orderId={}", orderId);
        // 输出：配置了日志实现且 INFO 启用时，日志包含 order accepted, orderId=42。
    }
}
```

例如调用 `new OrderService().accept(42)`；配置了日志实现且启用 INFO 时，日志包含 `order accepted, orderId=42`。占位符是参数化日志；是否输出为结构化字段取决于日志实现和配置。

### `@PreDestroy`：在容器销毁前释放资源

容器管理的 Bean 可用它声明关闭回调；不要依赖它处理必须立即提交的业务数据。

```java
import jakarta.annotation.PreDestroy;
class Worker {
    private boolean closed;
    @PreDestroy void close() { closed = true; }
    boolean isClosed() { return closed; }
}
// 结果：Spring/Jakarta 容器销毁 Worker 前调用 close()
```

### `@Resource`：按名称或类型注入依赖

它是 Jakarta 标准注解；显式指定 `name` 可把注入点与 Bean 名称对齐。

```java
import jakarta.annotation.Resource;
class ReportService {
    @Resource(name = "auditClock")
    java.time.Clock clock;
    long now() { return clock.millis(); }
}
// 结果：容器把名为 auditClock 的 Bean 注入 clock
```

以下字符集、随机数和 UUID 片段可逐行输入 JShell；也可把导入语句放在 Java 文件顶部，其余语句放入 `main` 方法。

### `Charset.forName`：按规范名称查找字符集

名称来自外部配置时可能抛出不支持异常；固定 UTF-8 优先使用 `StandardCharsets.UTF_8`。

```java
import java.nio.charset.Charset;
Charset utf8 = Charset.forName("UTF-8");
System.out.println(utf8.name());
// 输出：UTF-8
System.out.println(utf8.equals(Charset.forName("utf8")));
// 输出：true
System.out.println(utf8.newEncoder().canEncode('中'));
// 输出：true（第2次输出）
```

### `Charset.defaultCharset`：读取平台默认字符集

默认值由运行环境决定，协议与持久化格式不应依赖它。

```java
import java.nio.charset.Charset;
Charset current = Charset.defaultCharset();
System.out.println(current != null);
// 输出：true
System.out.println(current.name().isBlank());
// 输出：false
System.out.println(Charset.isSupported(current.name()));
// 输出：true（第2次输出）
```

### `Random.nextInt`：生成有上界的伪随机整数

`nextInt(bound)` 返回 `[0, bound)`；它不适合密码、令牌等安全用途。

```java
import java.util.Random;
var random = new Random(42);
int value = random.nextInt(10);
System.out.println(value >= 0);
// 输出：true
System.out.println(value < 10);
// 输出：true（第2次输出）
System.out.println(value);
// 输出：0
```

### `UUID.randomUUID`：生成随机 UUID

它适合非连续标识符；文本形式固定为带连字符的 36 个字符。

```java
import java.util.UUID;
UUID id = UUID.randomUUID();
System.out.println(id.version());
// 输出：版本 4
System.out.println(id.toString().length());
// 输出：长度 36
System.out.println(UUID.fromString(id.toString()).equals(id));
// 输出：true
```

把一个 Java 程序改成 Maven 项目：配置编译版本、测试插件和 Checkstyle；为核心服务补单元测试、参数化测试和一个集成测试，加入带请求 ID 的日志，并用 `mvn test`、`mvn verify` 验证。

## 易错点

- 依赖版本漂移或把运行时依赖误设为 test scope。
- 测试共享静态状态、真实网络和系统时间，导致偶发失败。
- 捕获异常后只打印 message，丢失堆栈与上下文。
- 在日志中输出密码、令牌、个人信息和完整请求体。

## 复习清单

- [ ] 能通过 dependency:tree 定位依赖冲突。
- [ ] 能为正常、边界、异常和集成路径分层测试。
- [ ] 能制定日志级别、字段、脱敏和采样规则。

