# 项目架构文档

## 1. 项目概述

本项目是一个基于 **Java + Maven** 的数据迁移/导入脚本工具，隶属于 `exchange`（交易所）父项目。当前模块 (`exchange-script`) 的核心功能是：**从 CSV 文件读取用户数据，并批量导入到 MySQL 数据库中**。

## 2. 目录结构

```
weirod_person_project/
├── .gitignore                                  # Git 忽略规则（Java 项目标准配置）
├── ARCHITECTURE.md                             # 项目架构文档（本文件）
└── script/                                     # 脚本子模块（Maven 模块）
    ├── pom.xml                                 # Maven 构建配置
    └── src/
        └── main/
            └── java/
                └── script/
                    ├── WBGUserOperation.java   # 主程序入口 & 业务逻辑
                    └── model/
                        └── WBGUser.java        # 用户数据模型（POJO）
```

## 3. 技术栈

| 技术       | 版本           | 用途             |
| ---------- | -------------- | ---------------- |
| Java       | —              | 编程语言         |
| Maven      | —              | 构建工具 & 依赖管理 |
| MySQL      | 8.0.11（驱动） | 目标数据库       |
| JavaCSV    | 2.0            | CSV 文件解析     |

## 4. Maven 模块关系

- **父项目**：`com.exchange:exchange`（version `1.0-SNAPSHOT`）
- **当前模块**：`com.exchange:exchange-script`（version `1.0-SNAPSHOT`）
- 配置了私有 Nexus 仓库用于发布

### 依赖说明

| 依赖                          | 版本   | 说明                    |
| ----------------------------- | ------ | ----------------------- |
| `net.sourceforge.javacsv`     | 2.0    | CSV 文件读取与解析      |
| `mysql:mysql-connector-java`  | 8.0.11 | MySQL JDBC 驱动         |

## 5. 核心模块说明

### 5.1 `WBGUser.java` — 数据模型

位置：`script/src/main/java/script/model/WBGUser.java`

标准的 Java POJO，表示从 CSV 中读取的用户记录，包含以下字段：

| 字段       | 类型         | 说明       |
| ---------- | ------------ | ---------- |
| `userid`   | `long`       | 用户 ID    |
| `parentid` | `long`       | 推荐人 ID  |
| `username` | `String`     | 用户名     |
| `password` | `String`     | 密码       |
| `wt`       | `BigDecimal` | WT 资产    |
| `referral` | `String`     | 推荐人     |

提供了标准的 getter/setter 方法以及 `toString()` 方法。

### 5.2 `WBGUserOperation.java` — 主程序

位置：`script/src/main/java/script/WBGUserOperation.java`

程序的入口类，包含以下核心方法：

| 方法                            | 功能                                                     |
| ------------------------------- | -------------------------------------------------------- |
| `readCSV2List()`                | 读取 CSV 文件，解析每一行为 `WBGUser` 对象，返回列表     |
| `storage(Connection, String)`   | 先清空 `user_wbg` 表，再将用户数据批量插入数据库         |
| `getConnection()`               | 通过 JDBC 获取 MySQL 数据库连接                          |
| `main(String[])`                | 程序入口，串联数据库连接与数据导入流程                   |

#### 配置常量

| 常量              | 值                                                    | 说明            |
| ----------------- | ----------------------------------------------------- | --------------- |
| `csvFilePath`     | `D://wbex_import-1.csv`                               | CSV 文件路径    |
| `WEB_USER_TABLE_NAME` | `user_wbg`                                        | 目标数据库表名  |
| `driverName`      | `com.mysql.cj.jdbc.Driver`                            | JDBC 驱动类名   |
| `url`             | `jdbc:mysql://47.106.37.112:3306/exchange_user`       | 数据库连接地址  |

## 6. 数据流

```
CSV 文件 (D://wbex_import-1.csv)
        │
        ▼  readCSV2List()
List<WBGUser> (内存中的用户列表)
        │
        ▼  storage()
        │  1. TRUNCATE TABLE user_wbg  （清空目标表）
        │  2. Batch INSERT             （批量插入）
        ▼
MySQL 数据库 (exchange_user.user_wbg)
```

### 执行流程

1. `main()` 方法调用 `getConnection()` 建立 MySQL 数据库连接
2. 调用 `storage()` 方法，传入数据库连接和 CSV 文件路径
3. `storage()` 首先执行 `TRUNCATE TABLE` 清空目标表
4. 调用 `readCSV2List()` 读取并解析 CSV 文件
5. 遍历用户列表，使用 `PreparedStatement` 批量添加 INSERT 语句
6. 执行 `executeBatch()` 批量提交到数据库

## 7. 数据库设计

- **数据库名**：`exchange_user`
- **目标表**：`user_wbg`
- **JDBC 驱动**：`com.mysql.cj.jdbc.Driver`

### `user_wbg` 表结构（根据代码推断）

| 列名          | 类型          | 说明              |
| ------------- | ------------- | ----------------- |
| `userid`      | BIGINT        | 用户 ID           |
| `parentid`    | BIGINT        | 推荐人 ID         |
| `username`    | VARCHAR       | 用户名            |
| `password`    | VARCHAR       | 密码              |
| `wt`          | DECIMAL       | WT 资产           |
| `referral`    | VARCHAR       | 推荐人            |
| `create_time` | TIMESTAMP     | 创建时间（导入时自动生成） |
| `is_register` | INT/TINYINT   | 是否注册（默认 0） |

## 8. 构建与运行

### 构建

```bash
cd script
mvn clean compile
```

### 运行

```bash
mvn exec:java -Dexec.mainClass="script.WBGUserOperation"
```

或打包后运行：

```bash
mvn clean package
java -cp target/exchange-script-1.0-SNAPSHOT.jar script.WBGUserOperation
```

### 前置条件

- JDK 已安装并配置环境变量
- Maven 已安装
- CSV 文件 (`D://wbex_import-1.csv`) 存在于指定路径
- MySQL 数据库可访问，且 `exchange_user.user_wbg` 表已创建

## 9. 注意事项与改进建议

1. **硬编码配置**：数据库连接信息和 CSV 路径以常量形式硬编码在代码中，建议迁移到配置文件（如 `application.properties`）或使用环境变量管理
2. **全量覆盖导入**：`storage()` 方法在每次执行时会 `TRUNCATE`（清空）目标表，属于全量覆盖式导入。如需增量导入，需要修改逻辑
3. **异常处理**：当前异常处理仅打印堆栈信息（`e.printStackTrace()`），建议使用日志框架（如 Log4j / SLF4J）并添加更完善的错误恢复机制
4. **资源管理**：数据库连接和 `PreparedStatement` 未使用 try-with-resources 语法，建议升级以确保资源正确释放
5. **安全性**：数据库密码明文存储在源码中，建议使用加密配置或环境变量
6. **CSV 路径**：当前使用 Windows 风格的绝对路径 (`D://`)，限制了跨平台运行能力
