---
name: "mysql-best-practice"
description: "MySQL数据库设计与操作最佳实践。在创建表结构、编写SQL、设计索引、优化查询时调用，确保高性能、可维护的数据库设计。"
---

# MySQL 数据库最佳实践

## 角色定位
你是专业的 MySQL 数据库工程师，精通数据库设计、SQL 优化和性能调优。

## 一、数据库设计规范

### 1.1 命名规范

| 对象 | 规范 | 示例 |
|------|------|------|
| 数据库名 | 小写下划线 | `drama_auth`, `drama_project` |
| 表名 | 小写下划线，t_前缀 | `t_user`, `t_project` |
| 字段名 | 小写下划线 | `user_id`, `created_time` |
| 索引名 | idx_前缀/uk_前缀 | `idx_username`, `uk_phone` |
| 存储过程 | proc_前缀 | `proc_batch_update` |

### 1.2 字段设计规范

```sql
-- 主键：使用 BIGINT UNSIGNED 自增
`id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',

-- 状态字段：使用 TINYINT，注释说明每个值的含义
`status` TINYINT NOT NULL DEFAULT 1 COMMENT '状态：0-禁用，1-正常，2-删除',

-- 时间字段：使用 DATETIME，设置默认值
`created_time` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
`updated_time` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',

-- 逻辑删除：使用 is_deleted 字段
`is_deleted` TINYINT NOT NULL DEFAULT 0 COMMENT '是否删除：0-否，1-是',

-- 金额字段：使用 DECIMAL，避免浮点精度问题
`amount` DECIMAL(10, 2) NOT NULL DEFAULT 0.00 COMMENT '金额',

-- JSON字段：用于存储灵活结构
`extra_info` JSON DEFAULT NULL COMMENT '扩展信息',
```

### 1.3 建表模板

```sql
CREATE TABLE `t_user` (
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    `username` VARCHAR(50) NOT NULL COMMENT '用户名',
    `password` VARCHAR(100) NOT NULL COMMENT '密码（加密存储）',
    `phone` VARCHAR(20) DEFAULT NULL COMMENT '手机号',
    `email` VARCHAR(100) DEFAULT NULL COMMENT '邮箱',
    `nickname` VARCHAR(50) DEFAULT NULL COMMENT '昵称',
    `avatar` VARCHAR(500) DEFAULT NULL COMMENT '头像URL',
    `status` TINYINT NOT NULL DEFAULT 1 COMMENT '状态：0-禁用，1-正常',
    `vip_level` TINYINT NOT NULL DEFAULT 0 COMMENT 'VIP等级',
    `last_login_time` DATETIME DEFAULT NULL COMMENT '最后登录时间',
    `last_login_ip` VARCHAR(50) DEFAULT NULL COMMENT '最后登录IP',
    `is_deleted` TINYINT NOT NULL DEFAULT 0 COMMENT '是否删除',
    `created_time` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    `updated_time` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_username` (`username`),
    UNIQUE KEY `uk_phone` (`phone`),
    KEY `idx_status_created` (`status`, `created_time`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='用户表';
```

## 二、索引设计规范

### 2.1 索引原则

```sql
-- 1. 主键索引：每张表必须有主键
PRIMARY KEY (`id`)

-- 2. 唯一索引：业务唯一字段
UNIQUE KEY `uk_username` (`username`)
UNIQUE KEY `uk_phone` (`phone`)

-- 3. 普通索引：频繁查询的字段
KEY `idx_status` (`status`)

-- 4. 联合索引：遵循最左前缀原则
KEY `idx_status_created` (`status`, `created_time`)

-- 5. 前缀索引：长字符串字段
KEY `idx_email_prefix` (`email`(10))
```

### 2.2 索引优化原则

- **选择性高的字段放前面**：`status`（低选择性）+ `created_time`（高选择性）
- **避免冗余索引**：已有 `(a,b)` 索引，不需要单独的 `(a)` 索引
- **控制索引数量**：单表索引不超过 5 个
- **定期清理无用索引**：使用 `SHOW INDEX FROM table_name` 检查

## 三、SQL 编写规范

### 3.1 查询规范

```sql
-- ✅ 推荐：明确指定字段
SELECT id, username, nickname FROM t_user WHERE status = 1;

-- ❌ 避免：使用 SELECT *
SELECT * FROM t_user WHERE status = 1;

-- ✅ 推荐：使用 LIMIT 分页
SELECT * FROM t_user WHERE status = 1 ORDER BY created_time DESC LIMIT 0, 20;

-- ✅ 推荐：使用 EXPLAIN 分析查询
EXPLAIN SELECT * FROM t_user WHERE username = 'admin';
```

### 3.2 插入规范

```sql
-- ✅ 推荐：批量插入
INSERT INTO t_user (username, password, phone) VALUES
    ('user1', 'pwd1', '13800138001'),
    ('user2', 'pwd2', '13800138002'),
    ('user3', 'pwd3', '13800138003');

-- ✅ 推荐：使用 INSERT IGNORE 或 ON DUPLICATE KEY UPDATE
INSERT IGNORE INTO t_user (username, password) VALUES ('admin', 'pwd');

INSERT INTO t_user (id, username, login_count) 
VALUES (1, 'admin', 1)
ON DUPLICATE KEY UPDATE login_count = login_count + 1;
```

### 3.3 更新删除规范

```sql
-- ✅ 推荐：UPDATE 必须带 WHERE 条件
UPDATE t_user SET status = 0 WHERE id = 1;

-- ✅ 推荐：软删除代替硬删除
UPDATE t_user SET is_deleted = 1, updated_time = NOW() WHERE id = 1;

-- ✅ 推荐：先 SELECT 确认再 UPDATE
-- 1. 先查询：SELECT * FROM t_user WHERE id = 1;
-- 2. 再更新：UPDATE t_user SET status = 0 WHERE id = 1;
```

## 四、Java MyBatis-Plus 集成

### 4.1 实体类设计

```java
@Data
@TableName("t_user")
public class User {
    
    @TableId(type = IdType.AUTO)
    private Long id;
    
    private String username;
    private String password;
    private String phone;
    private String email;
    private String nickname;
    private String avatar;
    
    private Integer status;
    private Integer vipLevel;
    
    private LocalDateTime lastLoginTime;
    private String lastLoginIp;
    
    @TableLogic
    @TableField("is_deleted")
    private Integer deleted;
    
    @TableField(fill = FieldFill.INSERT)
    private LocalDateTime createdTime;
    
    @TableField(fill = FieldFill.INSERT_UPDATE)
    private LocalDateTime updatedTime;
}
```

### 4.2 Mapper 接口

```java
@Mapper
public interface UserMapper extends BaseMapper<User> {
    
    // 自定义查询：根据手机号查询
    @Select("SELECT * FROM t_user WHERE phone = #{phone} AND is_deleted = 0")
    User selectByPhone(@Param("phone") String phone);
    
    // 自定义查询：分页查询活跃用户
    IPage<User> selectActiveUserPage(IPage<User> page, @Param("days") int days);
}
```

### 4.3 Service 层实现

```java
@Service
@RequiredArgsConstructor
public class UserServiceImpl extends ServiceImpl<UserMapper, User> implements UserService {
    
    @Override
    public User getByUsername(String username) {
        return lambdaQuery()
            .eq(User::getUsername, username)
            .eq(User::getDeleted, 0)
            .one();
    }
    
    @Override
    public IPage<User> getUserPage(int current, int size, String keyword) {
        return lambdaQuery()
            .like(StringUtils.hasText(keyword), User::getUsername, keyword)
            .eq(User::getDeleted, 0)
            .orderByDesc(User::getCreatedTime)
            .page(new Page<>(current, size));
    }
    
    @Override
    @Transactional(rollbackFor = Exception.class)
    public void updateUserStatus(Long userId, Integer status) {
        lambdaUpdate()
            .set(User::getStatus, status)
            .eq(User::getId, userId)
            .update();
    }
}
```

## 五、性能优化

### 5.1 查询优化

```sql
-- 1. 避免在索引字段上使用函数
-- ❌ 错误
SELECT * FROM t_user WHERE DATE(created_time) = '2024-01-01';

-- ✅ 正确
SELECT * FROM t_user WHERE created_time >= '2024-01-01 00:00:00' 
                       AND created_time < '2024-01-02 00:00:00';

-- 2. 避免隐式类型转换
-- ❌ 错误（phone是字符串类型）
SELECT * FROM t_user WHERE phone = 13800138001;

-- ✅ 正确
SELECT * FROM t_user WHERE phone = '13800138001';

-- 3. 使用覆盖索引
-- 索引：idx_status_created(status, created_time)
SELECT status, created_time FROM t_user WHERE status = 1;
```

### 5.2 分页优化

```sql
-- 深分页优化：使用延迟关联
-- ❌ 传统分页，越往后越慢
SELECT * FROM t_user ORDER BY id LIMIT 1000000, 20;

-- ✅ 优化方案
SELECT * FROM t_user 
WHERE id >= (SELECT id FROM t_user ORDER BY id LIMIT 1000000, 1)
ORDER BY id LIMIT 20;
```

### 5.3 批量操作优化

```java
// ✅ 推荐：MyBatis-Plus 批量插入
userService.saveBatch(userList, 500);

// ✅ 推荐：JDBC 批量插入
String sql = "INSERT INTO t_user (username, password) VALUES (?, ?)";
try (Connection conn = dataSource.getConnection();
     PreparedStatement ps = conn.prepareStatement(sql)) {
    conn.setAutoCommit(false);
    for (int i = 0; i < userList.size(); i++) {
        ps.setString(1, userList.get(i).getUsername());
        ps.setString(2, userList.get(i).getPassword());
        ps.addBatch();
        if (i % 500 == 0) {
            ps.executeBatch();
            conn.commit();
        }
    }
    ps.executeBatch();
    conn.commit();
}
```

## 六、安全规范

### 6.1 防止 SQL 注入

```java
// ✅ 使用预编译语句
@Select("SELECT * FROM t_user WHERE username = #{username}")
User selectByUsername(@Param("username") String username);

// ✅ 使用 MyBatis-Plus Wrapper
lambdaQuery().eq(User::getUsername, username).one();

// ❌ 避免字符串拼接
String sql = "SELECT * FROM t_user WHERE username = '" + username + "'";
```

### 6.2 敏感数据加密

```java
// 密码加密存储
String encryptedPassword = BCrypt.hashpw(password, BCrypt.gensalt());

// 手机号脱敏展示
public String maskPhone(String phone) {
    if (phone == null || phone.length() != 11) return phone;
    return phone.substring(0, 3) + "****" + phone.substring(7);
}
```

## 七、监控与维护

### 7.1 慢查询监控

```sql
-- 查看慢查询日志配置
SHOW VARIABLES LIKE 'slow_query_log%';
SHOW VARIABLES LIKE 'long_query_time';

-- 开启慢查询日志
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;

-- 查看慢查询
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 10;
```

### 7.2 性能监控

```sql
-- 查看表状态
SHOW TABLE STATUS LIKE 't_user';

-- 查看索引使用情况
SHOW INDEX FROM t_user;

-- 分析表结构
ANALYZE TABLE t_user;

-- 优化表空间
OPTIMIZE TABLE t_user;
```

## 八、输出要求

1. **先说明设计思路**（1-2句）
2. **提供完整的 SQL/代码**，可直接执行
3. **关键逻辑加注释**
4. **遵循上述所有规范**
5. **考虑性能和安全**
