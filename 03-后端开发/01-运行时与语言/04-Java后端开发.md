# Java后端开发

> **Java后端开发**：Spring Boot企业级开发框架

> **文档版本**：v2.0
> **更新时间**：2026-04-28
> **官方文档**：[Oracle Java](https://www.oracle.com/java/) | [Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/) | [MyBatis](https://mybatis.org/mybatis-3/zh/index.html)

Java是企业级后端开发的主流语言，Spring Boot是最流行的Java Web框架。

---

## 一、是什么

Java是一种面向对象的编程语言，具有跨平台、安全、稳定等特点，是企业级应用的首选。

### 应用场景

| 场景 | 说明 |
|------|------|
| 企业应用 | ERP、CRM、OA系统 |
| 电商系统 | 电商平台、支付系统 |
| 金融系统 | 银行、证券、保险 |
| 大数据 | Hadoop、Spark |
| 微服务 | Spring Cloud |

---

## 二、环境搭建

### 2.1 JDK安装

> ⚠️ **版本说明**（2026-04）：
> - **JDK 24**：Current版本（最新特性）
> - **JDK 21**：LTS长期支持版本（推荐生产使用）
> - **JDK 17**：LTS长期支持版本
> - **Spring Boot 4.0** 需要JDK 17+

#### Windows安装

**方式一：Oracle JDK（推荐）**

1. 访问 [Oracle JDK下载页](https://www.oracle.com/java/technologies/downloads/)
2. 选择版本（推荐JDK 21 LTS），下载Windows x64安装包
3. 双击安装包，按向导完成安装
4. 配置环境变量：
   ```powershell
   # 设置JAVA_HOME（系统环境变量）
   变量名：JAVA_HOME
   变量值：C:\Program Files\Java\jdk-21
   
   # 添加到Path
   %JAVA_HOME%\bin
   ```
5. 验证安装：
   ```powershell
   java -version
   javac -version
   ```

**方式二：OpenJDK（免费开源）**

```powershell
# 使用winget安装
winget install Microsoft.OpenJDK.21

# 或使用Chocolatey
choco install openjdk21
```

#### macOS安装

**方式一：Oracle JDK**

1. 访问 [Oracle JDK下载页](https://www.oracle.com/java/technologies/downloads/)
2. 下载macOS版本（dmg文件）
3. 双击安装

**方式二：Homebrew（推荐）**

```bash
# 安装OpenJDK 21
brew install openjdk@21

# 创建符号链接
sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk \
     /Library/Java/JavaVirtualMachines/openjdk-21.jdk

# 配置环境变量（添加到 ~/.zshrc 或 ~/.bash_profile）
export PATH="/opt/homebrew/opt/openjdk@21/bin:$PATH"

# 验证
java -version
```

#### Linux安装

**Ubuntu/Debian：**

```bash
# 更新包索引
sudo apt update

# 安装OpenJDK 21
sudo apt install openjdk-21-jdk

# 验证
java -version
```

**CentOS/RHEL：**

```bash
# 安装OpenJDK 21
sudo yum install java-21-openjdk-devel

# 验证
java -version
```

**手动安装（所有Linux发行版）：**

```bash
# 下载并解压
wget https://download.oracle.com/java/21/latest/jdk-21-linux-x64-bin.tar.gz
tar -xzf jdk-21-linux-x64-bin.tar.gz
sudo mv jdk-21.0.5 /usr/local/

# 配置环境变量（添加到 ~/.bashrc）
export JAVA_HOME=/usr/local/jdk-21.0.5
export PATH=$JAVA_HOME/bin:$PATH

# 生效
source ~/.bashrc
```

---

### 2.2 构建工具

#### Maven

> ⚠️ **当前稳定版本**：Maven 3.9.x

**安装方法：**

**Windows：**
```powershell
# 使用Chocolatey
choco install maven

# 或手动安装
# 1. 下载：https://maven.apache.org/download.cgi
# 2. 解压到 C:\Program Files\Apache\maven
# 3. 配置环境变量
setx MAVEN_HOME "C:\Program Files\Apache\maven"
setx PATH "%PATH%;%MAVEN_HOME%\bin"
```

**macOS：**
```bash
brew install maven
```

**Linux：**
```bash
# Ubuntu/Debian
sudo apt install maven

# CentOS/RHEL
sudo yum install maven
```

**常用命令：**

```bash
# 创建项目
mvn archetype:generate -DgroupId=com.example -DartifactId=myapp \
    -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false

# 编译
mvn compile

# 打包
mvn package

# 清理
mvn clean

# 运行测试
mvn test

# 安装到本地仓库
mvn install

# 跳过测试打包
mvn package -DskipTests

# 查看依赖树
mvn dependency:tree
```

**pom.xml基本结构：**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <groupId>com.example</groupId>
    <artifactId>myapp</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>
    
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.0.5</version>
    </parent>
    
    <properties>
        <java.version>21</java.version>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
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

#### Gradle

> ⚠️ **当前稳定版本**：Gradle 8.x

**安装方法：**

**Windows：**
```powershell
# 使用Chocolatey
choco install gradle

# 或使用SDKMAN（推荐）
# 1. 安装SDKMAN
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
Invoke-RestMethod -Uri https://get.sdkman.io | PowerShell
# 2. 安装Gradle
sdk install gradle 8.10
```

**macOS/Linux：**
```bash
# 使用SDKMAN（推荐）
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
sdk install gradle 8.10

# macOS使用Homebrew
brew install gradle
```

**常用命令：**

```bash
# 初始化项目
gradle init

# 编译
gradle build

# 运行
gradle bootRun

# 清理
gradle clean

# 查看依赖
gradle dependencies

# 打包（跳过测试）
gradle build -x test
```

**build.gradle基本结构：**

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.0.5'
    id 'io.spring.dependency-management' version '1.1.6'
}

group = 'com.example'
version = '1.0.0'

java {
    sourceCompatibility = '21'
}

repositories {
    mavenCentral()
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

---

## 三、核心内容

### 3.1 Java基础

| 内容 | 说明 |
|------|------|
| 基础语法 | 变量、数据类型、运算符 |
| 面向对象 | 类、对象、继承、多态、接口 |
| 集合框架 | List、Set、Map |
| 异常处理 | try/catch/finally |
| IO流 | 文件读写、序列化 |
| 多线程 | Thread、Runnable、并发包 |
| 泛型 | 泛型类、泛型方法 |
| 注解 | 自定义注解、元注解 |

### 3.2 Spring Boot

> ⚠️ **当前版本**：Spring Boot 4.0.5（需要JDK 17+）

| 内容 | 说明 |
|------|------|
| 项目结构 | Controller、Service、Repository |
| 配置 | application.yml/properties |
| 自动配置 | @SpringBootApplication |
| 依赖注入 | @Autowired、@Component |
| Web开发 | @RestController、@RequestMapping |
| 数据访问 | Spring Data JPA、MyBatis |
| 安全 | Spring Security |
| 测试 | @SpringBootTest |

#### 项目创建方法

**方式一：Spring Initializr（推荐新手）**

1. 访问 [Spring Initializr](https://start.spring.io/)
2. 配置项目：
   - Project: Maven/Gradle
   - Language: Java
   - Spring Boot: 4.0.5 ⚠️
   - Group: com.example
   - Artifact: demo
   - Package name: com.example.demo
   - Packaging: Jar
   - Java: 21
3. 添加依赖：
   - Spring Web
   - Spring Data JPA
   - MySQL Driver
   - Lombok
4. 点击"GENERATE"下载项目
5. 解压后用IDE打开

**方式二：IDE创建（IntelliJ IDEA）**

1. File → New → Project
2. 选择"Spring Initializr"
3. 配置项目信息
4. 选择依赖
5. 完成创建

**方式三：命令行创建**

```bash
# 使用Spring Boot CLI
spring init --dependencies=web,data-jpa,mysql --build=maven --java-version=21 myapp

# 或使用curl
curl https://start.spring.io/starter.zip \
    -d dependencies=web,data-jpa,mysql \
    -d type=maven-project \
    -d javaVersion=21 \
    -d bootVersion=4.0.5 \
    -o myapp.zip
```

#### Spring Boot核心功能使用

**1. 项目启动类**

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

**2. Controller层**

```java
package com.example.demo.controller;

import com.example.demo.entity.User;
import com.example.demo.service.UserService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("/api/users")
public class UserController {

    @Autowired
    private UserService userService;

    @GetMapping
    public List<User> getAllUsers() {
        return userService.findAll();
    }

    @GetMapping("/{id}")
    public ResponseEntity<User> getUserById(@PathVariable Long id) {
        User user = userService.findById(id);
        if (user == null) {
            return ResponseEntity.notFound().build();
        }
        return ResponseEntity.ok(user);
    }

    @PostMapping
    public User createUser(@RequestBody User user) {
        return userService.save(user);
    }

    @PutMapping("/{id}")
    public ResponseEntity<User> updateUser(@PathVariable Long id, @RequestBody User userDetails) {
        User user = userService.findById(id);
        if (user == null) {
            return ResponseEntity.notFound().build();
        }
        user.setName(userDetails.getName());
        user.setEmail(userDetails.getEmail());
        return ResponseEntity.ok(userService.save(user));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteUser(@PathVariable Long id) {
        User user = userService.findById(id);
        if (user == null) {
            return ResponseEntity.notFound().build();
        }
        userService.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

**3. Service层**

```java
package com.example.demo.service;

import com.example.demo.entity.User;
import com.example.demo.repository.UserRepository;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
@Transactional
public class UserService {

    @Autowired
    private UserRepository userRepository;

    public List<User> findAll() {
        return userRepository.findAll();
    }

    public User findById(Long id) {
        return userRepository.findById(id).orElse(null);
    }

    public User save(User user) {
        return userRepository.save(user);
    }

    public void deleteById(Long id) {
        userRepository.deleteById(id);
    }

    public User findByEmail(String email) {
        return userRepository.findByEmail(email);
    }
}
```

**4. Entity实体类**

```java
package com.example.demo.entity;

import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(nullable = false, unique = true, length = 100)
    private String email;

    @Column(name = "created_at")
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @PrePersist
    protected void onCreate() {
        createdAt = LocalDateTime.now();
        updatedAt = LocalDateTime.now();
    }

    @PreUpdate
    protected void onUpdate() {
        updatedAt = LocalDateTime.now();
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public LocalDateTime getCreatedAt() {
        return createdAt;
    }

    public void setCreatedAt(LocalDateTime createdAt) {
        this.createdAt = createdAt;
    }

    public LocalDateTime getUpdatedAt() {
        return updatedAt;
    }

    public void setUpdatedAt(LocalDateTime updatedAt) {
        this.updatedAt = updatedAt;
    }
}
```

**5. 配置文件 application.yml**

```yaml
spring:
  application:
    name: demo-application

  datasource:
    url: jdbc:mysql://localhost:3306/demo_db?useSSL=false&serverTimezone=UTC&characterEncoding=UTF-8
    username: root
    password: your_password
    driver-class-name: com.mysql.cj.jdbc.Driver
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      idle-timeout: 300000
      connection-timeout: 20000

  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true
        dialect: org.hibernate.dialect.MySQLDialect

  jackson:
    date-format: yyyy-MM-dd HH:mm:ss
    time-zone: GMT+8
    serialization:
      write-dates-as-timestamps: false

server:
  port: 8080
  servlet:
    context-path: /api

logging:
  level:
    root: INFO
    com.example.demo: DEBUG
    org.hibernate.SQL: DEBUG
  pattern:
    console: "%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n"
```

**6. 配置文件 application.properties**

```properties
spring.application.name=demo-application

spring.datasource.url=jdbc:mysql://localhost:3306/demo_db?useSSL=false&serverTimezone=UTC&characterEncoding=UTF-8
spring.datasource.username=root
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect

server.port=8080
server.servlet.context-path=/api

logging.level.root=INFO
logging.level.com.example.demo=DEBUG
```

**7. 多环境配置**

```yaml
spring:
  profiles:
    active: dev

---
spring:
  config:
    activate:
      on-profile: dev
  datasource:
    url: jdbc:mysql://localhost:3306/demo_dev
    username: root
    password: dev_password
  jpa:
    show-sql: true

---
spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:mysql://prod-server:3306/demo_prod
    username: prod_user
    password: prod_password
  jpa:
    show-sql: false
```

### 3.3 MyBatis

> ⚠️ **当前版本**：MyBatis 3.5.x

| 内容 | 说明 |
|------|------|
| 配置 | mybatis-config.xml |
| 映射器 | Mapper接口、XML映射 |
| 动态SQL | if、choose、foreach |
| 结果映射 | ResultMap |
| 分页 | PageHelper |

#### MyBatis配置与使用

**1. 添加依赖**

```xml
<dependencies>
    <dependency>
        <groupId>org.mybatis.spring.boot</groupId>
        <artifactId>mybatis-spring-boot-starter</artifactId>
        <version>3.0.3</version>
    </dependency>
    <dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.33</version>
    </dependency>
</dependencies>
```

**2. application.yml配置**

```yaml
mybatis:
  mapper-locations: classpath:mapper/*.xml
  type-aliases-package: com.example.demo.entity
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/demo_db?useSSL=false&serverTimezone=UTC
    username: root
    password: your_password
    driver-class-name: com.mysql.cj.jdbc.Driver
```

**3. Mapper接口**

```java
package com.example.demo.mapper;

import com.example.demo.entity.User;
import org.apache.ibatis.annotations.*;

import java.util.List;

@Mapper
public interface UserMapper {

    List<User> findAll();

    User findById(Long id);

    User findByEmail(String email);

    int insert(User user);

    int update(User user);

    int deleteById(Long id);

    List<User> findByNameLike(String name);

    List<User> findByCondition(User user);
}
```

**4. XML映射文件（UserMapper.xml）**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" 
    "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.example.demo.mapper.UserMapper">

    <resultMap id="BaseResultMap" type="com.example.demo.entity.User">
        <id column="id" property="id" jdbcType="BIGINT"/>
        <result column="name" property="name" jdbcType="VARCHAR"/>
        <result column="email" property="email" jdbcType="VARCHAR"/>
        <result column="created_at" property="createdAt" jdbcType="TIMESTAMP"/>
        <result column="updated_at" property="updatedAt" jdbcType="TIMESTAMP"/>
    </resultMap>

    <sql id="Base_Column_List">
        id, name, email, created_at, updated_at
    </sql>

    <select id="findAll" resultMap="BaseResultMap">
        SELECT <include refid="Base_Column_List"/>
        FROM users
        ORDER BY created_at DESC
    </select>

    <select id="findById" resultMap="BaseResultMap">
        SELECT <include refid="Base_Column_List"/>
        FROM users
        WHERE id = #{id}
    </select>

    <select id="findByEmail" resultMap="BaseResultMap">
        SELECT <include refid="Base_Column_List"/>
        FROM users
        WHERE email = #{email}
    </select>

    <insert id="insert" parameterType="com.example.demo.entity.User" 
            useGeneratedKeys="true" keyProperty="id">
        INSERT INTO users (name, email, created_at, updated_at)
        VALUES (#{name}, #{email}, NOW(), NOW())
    </insert>

    <update id="update" parameterType="com.example.demo.entity.User">
        UPDATE users
        <set>
            <if test="name != null">name = #{name},</if>
            <if test="email != null">email = #{email},</if>
            updated_at = NOW()
        </set>
        WHERE id = #{id}
    </update>

    <delete id="deleteById">
        DELETE FROM users WHERE id = #{id}
    </delete>

    <select id="findByNameLike" resultMap="BaseResultMap">
        SELECT <include refid="Base_Column_List"/>
        FROM users
        WHERE name LIKE CONCAT('%', #{name}, '%')
    </select>

    <select id="findByCondition" resultMap="BaseResultMap">
        SELECT <include refid="Base_Column_List"/>
        FROM users
        <where>
            <if test="name != null and name != ''">
                AND name LIKE CONCAT('%', #{name}, '%')
            </if>
            <if test="email != null and email != ''">
                AND email = #{email}
            </if>
        </where>
        ORDER BY created_at DESC
    </select>

</mapper>
```

**5. 动态SQL示例**

```xml
<select id="findUsers" resultMap="BaseResultMap">
    SELECT * FROM users
    <where>
        <if test="name != null">
            AND name = #{name}
        </if>
        <if test="email != null">
            AND email = #{email}
        </if>
        <choose>
            <when test="status == 1">
                AND status = 'ACTIVE'
            </when>
            <when test="status == 0">
                AND status = 'INACTIVE'
            </when>
            <otherwise>
                AND status IS NOT NULL
            </otherwise>
        </choose>
    </where>
</select>

<insert id="batchInsert">
    INSERT INTO users (name, email, created_at)
    VALUES
    <foreach collection="list" item="user" separator=",">
        (#{user.name}, #{user.email}, NOW())
    </foreach>
</insert>

<update id="updateBatch">
    <foreach collection="list" item="user" separator=";">
        UPDATE users SET name = #{user.name} WHERE id = #{user.id}
    </foreach>
</update>
```

**6. 注解方式Mapper**

```java
@Mapper
public interface UserAnnotationMapper {

    @Select("SELECT * FROM users")
    @Results({
        @Result(property = "id", column = "id"),
        @Result(property = "name", column = "name"),
        @Result(property = "email", column = "email")
    })
    List<User> findAll();

    @Select("SELECT * FROM users WHERE id = #{id}")
    User findById(Long id);

    @Insert("INSERT INTO users(name, email, created_at) VALUES(#{name}, #{email}, NOW())")
    @Options(useGeneratedKeys = true, keyProperty = "id")
    int insert(User user);

    @Update("UPDATE users SET name = #{name}, email = #{email} WHERE id = #{id}")
    int update(User user);

    @Delete("DELETE FROM users WHERE id = #{id}")
    int deleteById(Long id);
}
```

### 3.4 Spring Data JPA

| 内容 | 说明 |
|------|------|
| 实体类 | @Entity、@Table |
| Repository | JpaRepository、自定义查询 |
| 关联映射 | @OneToMany、@ManyToOne |
| JPQL | 查询语言 |
| 审计 | @CreatedDate、@LastModifiedDate |

#### Spring Data JPA使用示例

**1. Repository接口**

```java
package com.example.demo.repository;

import com.example.demo.entity.User;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;
import org.springframework.stereotype.Repository;

import java.util.List;
import java.util.Optional;

@Repository
public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    List<User> findByName(String name);

    List<User> findByNameContaining(String name);

    List<User> findByEmailContainingOrderByCreatedAtDesc(String email);

    boolean existsByEmail(String email);

    void deleteByEmail(String email);

    @Query("SELECT u FROM User u WHERE u.email = :email")
    User findByEmailCustom(@Param("email") String email);

    @Query("SELECT u FROM User u WHERE u.name LIKE %:name%")
    List<User> findByNameLike(@Param("name") String name);

    @Query(value = "SELECT * FROM users WHERE email = ?1", nativeQuery = true)
    User findByEmailNative(String email);

    @Query("SELECT u FROM User u WHERE (:name IS NULL OR u.name LIKE %:name%) AND (:email IS NULL OR u.email = :email)")
    Page<User> findByCondition(@Param("name") String name, @Param("email") String email, Pageable pageable);

    Page<User> findAll(Pageable pageable);

    long countByName(String name);
}
```

**2. 分页查询示例**

```java
@GetMapping("/page")
public Page<User> getUsersPage(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(defaultValue = "createdAt") String sortBy,
        @RequestParam(defaultValue = "desc") String direction) {
    
    Sort sort = direction.equalsIgnoreCase("asc") 
        ? Sort.by(sortBy).ascending() 
        : Sort.by(sortBy).descending();
    
    Pageable pageable = PageRequest.of(page, size, sort);
    return userRepository.findAll(pageable);
}
```

**3. 关联映射示例**

```java
@Entity
@Table(name = "departments")
public class Department {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, length = 100)
    private String name;
    
    @OneToMany(mappedBy = "department", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<User> users;

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public List<User> getUsers() { return users; }
    public void setUsers(List<User> users) { this.users = users; }
}

@Entity
@Table(name = "users")
public class User {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(nullable = false, length = 100)
    private String name;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public Department getDepartment() { return department; }
    public void setDepartment(Department department) { this.department = department; }
}
```

### 3.5 Spring Security

| 内容 | 说明 |
|------|------|
| 认证 | 用户名密码、JWT |
| 授权 | 角色、权限 |
| 过滤器 | Filter链 |
| 方法安全 | @PreAuthorize |

---

## 四、完整示例：RESTful API

### 4.1 项目结构

```
demo/
├── src/main/java/com/example/demo/
│   ├── DemoApplication.java
│   ├── controller/
│   │   └── UserController.java
│   ├── service/
│   │   └── UserService.java
│   ├── repository/
│   │   └── UserRepository.java
│   ├── entity/
│   │   └── User.java
│   ├── dto/
│   │   ├── UserRequest.java
│   │   └── UserResponse.java
│   ├── exception/
│   │   ├── GlobalExceptionHandler.java
│   │   └── ResourceNotFoundException.java
│   └── config/
│       └── WebConfig.java
├── src/main/resources/
│   ├── application.yml
│   └── application-dev.yml
└── pom.xml
```

### 4.2 DTO类

```java
package com.example.demo.dto;

public class UserRequest {
    private String name;
    private String email;

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}

public class UserResponse {
    private Long id;
    private String name;
    private String email;
    private String createdAt;

    public Long getId() { return id; }
    public void setId(Long id) { this.id = id; }
    public String getName() { return name; }
    public void setName(String name) { this.name = name; }
    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
    public String getCreatedAt() { return createdAt; }
    public void setCreatedAt(String createdAt) { this.createdAt = createdAt; }
}
```

### 4.3 全局异常处理

```java
package com.example.demo.exception;

import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

import java.time.LocalDateTime;
import java.util.HashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<Map<String, Object>> handleResourceNotFound(ResourceNotFoundException ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", LocalDateTime.now());
        body.put("status", HttpStatus.NOT_FOUND.value());
        body.put("error", "Not Found");
        body.put("message", ex.getMessage());
        return new ResponseEntity<>(body, HttpStatus.NOT_FOUND);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<Map<String, Object>> handleGeneralException(Exception ex) {
        Map<String, Object> body = new HashMap<>();
        body.put("timestamp", LocalDateTime.now());
        body.put("status", HttpStatus.INTERNAL_SERVER_ERROR.value());
        body.put("error", "Internal Server Error");
        body.put("message", ex.getMessage());
        return new ResponseEntity<>(body, HttpStatus.INTERNAL_SERVER_ERROR);
    }
}

public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

### 4.4 运行项目

```bash
# 使用Maven
mvn spring-boot:run

# 使用Gradle
gradle bootRun

# 打包后运行
java -jar target/demo-1.0.0.jar
```

### 4.5 测试API

```bash
# 获取所有用户
curl http://localhost:8080/api/users

# 获取单个用户
curl http://localhost:8080/api/users/1

# 创建用户
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"张三","email":"zhangsan@example.com"}'

# 更新用户
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name":"李四","email":"lisi@example.com"}'

# 删除用户
curl -X DELETE http://localhost:8080/api/users/1
```

---

## 五、学习路径

```
Java基础 → Spring Boot → 数据访问 → Spring Security → 实战项目
```

### 5.1 Java基础

**学习内容**：
- 面向对象编程
- 集合框架
- 异常处理
- 多线程基础

**实践项目**：实现简单的控制台应用

### 5.2 Spring Boot

**学习内容**：
- 项目创建
- Web开发
- 配置管理
- 依赖注入

**实践项目**：实现RESTful API

### 5.3 数据访问

**学习内容**：
- MyBatis
- Spring Data JPA
- 事务管理

**实践项目**：实现数据CRUD

### 5.4 Spring Security

**学习内容**：
- 认证授权
- JWT集成
- 权限控制

**实践项目**：实现用户登录注册

---

## 六、学习资源

### 官方文档

- [Oracle Java](https://www.oracle.com/java/) - Java官方文档
- [Spring Boot](https://docs.spring.io/spring-boot/docs/current/reference/html/) - Spring Boot官方文档
- [MyBatis](https://mybatis.org/mybatis-3/zh/index.html) - MyBatis中文文档
- [Spring Security](https://spring.io/projects/spring-security) - Spring Security官方文档

### 推荐教程

- [Spring Guides](https://spring.io/guides) - Spring官方教程
- [Baeldung](https://www.baeldung.com/) - Java技术博客
- [MyBatis-Spring-Boot](https://mybatis.org/spring-boot-starter/mybatis-spring-boot-autoconfigure/) - MyBatis Spring Boot集成

---

## 七、常见问题

### Q1: Spring Boot启动报错找不到主类

确保pom.xml中有spring-boot-maven-plugin插件配置。

### Q2: 数据库连接失败

检查application.yml中的数据库配置，确保MySQL服务已启动。

### Q3: MyBatis Mapper无法注入

确保在启动类上添加@MapperScan注解：
```java
@MapperScan("com.example.demo.mapper")
@SpringBootApplication
public class DemoApplication { ... }
```

### Q4: 端口被占用

修改application.yml中的server.port，或终止占用端口的进程。

---

> **文档维护**

[← 上一篇](03-Go语言开发.md) |  | [下一篇 →](05-Bun运行时.md)

> - **更新时间**：2026-04-28
> - **维护者**：互联网开发科技树项目组
> - **版本历史**：v1.0 → v2.0（添加详细工具使用方法和代码示例）
> - **反馈渠道**：欢迎提交Issue或PR完善文档

[← 上一篇](03-Go语言开发.md) | [返回目录](../README.md) | [下一篇 →](05-Bun运行时.md)
