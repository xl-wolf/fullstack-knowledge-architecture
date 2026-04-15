---
name: "restapi-best-practice"
description: "RESTful API design and implementation best practices for Spring Boot. Invoke when designing API endpoints, handling pagination, response formatting, or implementing CRUD operations."
---

# REST API 最佳实践

## 概述

本规范提供 RESTful API 设计与实现的最佳实践，确保 API 的一致性、可维护性和易用性。

## 何时调用

- 设计新的 API 接口
- 实现分页功能
- 定义请求/响应数据结构
- 处理异常和错误返回
- 实现 CRUD 操作

## 1. URL 设计规范

### 1.1 基本规则

```
# ✅ 正确
GET    /users              # 获取用户列表
GET    /users/{id}         # 获取单个用户
POST   /users              # 创建用户
PUT    /users/{id}         # 全量更新用户
PATCH  /users/{id}         # 部分更新用户
DELETE /users/{id}         # 删除用户

# ❌ 错误
GET    /getUsers           # 不需要动词
GET    /user/list          # 不需要动作
POST   /users/create       # 不需要动作
```

### 1.2 资源层级关系

```
# 使用路径表示层级关系
GET /users/{userId}/orders           # 获取用户的订单
GET /users/{userId}/orders/{orderId} # 获取用户的特定订单
POST /users/{userId}/orders          # 为用户创建订单
```

### 1.3 查询参数规范

```
# 分页参数
?page=1&size=10

# 排序参数
?sort=createdAt,desc
?sort=price,asc&sort=name,desc

# 过滤参数
?status=active&type=premium
?createdAtFrom=2024-01-01&createdAtTo=2024-12-31

# 搜索参数
?keyword=searchTerm
?search=field:value
```

## 2. HTTP 方法使用

| 方法 | 用途 | 幂等性 | 安全性 |
|------|------|--------|--------|
| GET | 获取资源 | ✅ | ✅ |
| POST | 创建资源 | ❌ | ❌ |
| PUT | 全量更新 | ✅ | ❌ |
| PATCH | 部分更新 | ❌ | ❌ |
| DELETE | 删除资源 | ✅ | ❌ |

## 3. 响应格式规范

### 3.1 统一响应结构

```json
{
  "code": 200,
  "message": "操作成功",
  "data": {},
  "timestamp": 1704067200000
}
```

### 3.2 分页响应结构

```json
{
  "code": 200,
  "message": "查询成功",
  "data": {
    "list": [],
    "total": 100,
    "page": 1,
    "size": 10,
    "totalPages": 10,
    "hasNext": true,
    "hasPrevious": false
  }
}
```

### 3.3 错误响应结构

```json
{
  "code": 400,
  "message": "参数校验失败",
  "data": null,
  "timestamp": 1704067200000
}
```

## 4. HTTP 状态码使用

### 4.1 成功状态码

| 状态码 | 使用场景 |
|--------|----------|
| 200 OK | GET、PUT、PATCH、DELETE 成功 |
| 201 Created | POST 创建资源成功 |
| 204 No Content | DELETE 成功且无返回内容 |

### 4.2 客户端错误状态码

| 状态码 | 使用场景 |
|--------|----------|
| 400 Bad Request | 请求参数错误 |
| 401 Unauthorized | 未认证/Token 无效 |
| 403 Forbidden | 无权限访问 |
| 404 Not Found | 资源不存在 |
| 409 Conflict | 资源冲突（如重复创建） |
| 422 Unprocessable Entity | 语义错误 |

### 4.3 服务端错误状态码

| 状态码 | 使用场景 |
|--------|----------|
| 500 Internal Server Error | 服务器内部错误 |
| 502 Bad Gateway | 网关错误 |
| 503 Service Unavailable | 服务不可用 |

## 5. Spring Boot 实现示例

### 5.1 Controller 层

```java
@RestController
@RequestMapping("/users")
@RequiredArgsConstructor
public class UserController {

    private final UserService userService;

    @GetMapping
    public ApiResponse<PageResult<UserVO>> getUsers(PageDTO pageDTO) {
        PageResult<UserVO> result = userService.listUsers(pageDTO);
        return ApiResponse.success(result);
    }

    @GetMapping("/{id}")
    public ApiResponse<UserVO> getUser(@PathVariable Long id) {
        UserVO user = userService.getUserById(id);
        return ApiResponse.success(user);
    }

    @PostMapping
    public ApiResponse<Long> createUser(@RequestBody @Valid CreateUserDTO dto) {
        Long userId = userService.createUser(dto);
        return ApiResponse.success(userId);
    }

    @PutMapping("/{id}")
    public ApiResponse<Void> updateUser(
            @PathVariable Long id,
            @RequestBody @Valid UpdateUserDTO dto) {
        userService.updateUser(id, dto);
        return ApiResponse.success();
    }

    @DeleteMapping("/{id}")
    public ApiResponse<Void> deleteUser(@PathVariable Long id) {
        userService.deleteUser(id);
        return ApiResponse.success();
    }
}
```

### 5.2 Service 层分页实现

```java
@Service
@RequiredArgsConstructor
public class UserServiceImpl extends ServiceImpl<UserMapper, User> 
        implements UserService {

    @Override
    public PageResult<UserVO> listUsers(PageDTO pageDTO) {
        // 1. 创建分页对象
        Page<User> page = new Page<>(pageDTO.getPage(), pageDTO.getSize());

        // 2. 构建查询条件
        LambdaQueryWrapper<User> wrapper = new LambdaQueryWrapper<>();
        if (StringUtils.hasText(pageDTO.getKeyword())) {
            wrapper.like(User::getUsername, pageDTO.getKeyword());
        }
        wrapper.orderByDesc(User::getCreatedAt);

        // 3. 执行分页查询
        Page<User> result = page(page, wrapper);

        // 4. 转换数据
        List<UserVO> voList = result.getRecords().stream()
                .map(user -> BeanUtil.copyProperties(user, UserVO.class))
                .toList();

        // 5. 构建分页结果
        return PageResult.of(
            result.getTotal(), 
            (int) result.getCurrent(), 
            (int) result.getSize(), 
            voList
        );
    }
}
```

### 5.3 分页配置（重要！）

```java
@Configuration
public class MybatisPlusConfig {

    @Bean
    public MybatisPlusInterceptor mybatisPlusInterceptor() {
        MybatisPlusInterceptor interceptor = new MybatisPlusInterceptor();
        // ⚠️ 必须配置分页插件，否则 total 始终为 0
        interceptor.addInnerInterceptor(
            new PaginationInnerInterceptor(DbType.MYSQL)
        );
        return interceptor;
    }
}
```

## 6. 分页参数规范

### 6.1 请求参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| page | Integer | 1 | 当前页码，从 1 开始 |
| size | Integer | 10 | 每页条数，最大 100 |
| sort | String | - | 排序字段，格式：field,asc/desc |
| keyword | String | - | 搜索关键词 |

### 6.2 响应字段

| 字段 | 类型 | 说明 |
|------|------|------|
| list | Array | 当前页数据列表 |
| total | Long | 总记录数 |
| page | Integer | 当前页码 |
| size | Integer | 每页条数 |
| totalPages | Integer | 总页数 |
| hasNext | Boolean | 是否有下一页 |
| hasPrevious | Boolean | 是否有上一页 |

### 6.3 分页计算逻辑

```java
// 总页数计算
totalPages = (total + size - 1) / size;

// 是否有下一页
hasNext = page < totalPages;

// 是否有上一页
hasPrevious = page > 1;
```

## 7. 异常处理规范

### 7.1 全局异常处理器

```java
@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ApiResponse<Void> handleBusinessException(BusinessException e) {
        log.warn("业务异常: {}", e.getMessage());
        return ApiResponse.error(e.getCode(), e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ApiResponse<Void> handleValidationException(
            MethodArgumentNotValidException e) {
        String message = e.getBindingResult().getFieldErrors().stream()
            .map(error -> error.getField() + ": " + error.getDefaultMessage())
            .collect(Collectors.joining("; "));
        return ApiResponse.error(400, message);
    }

    @ExceptionHandler(Exception.class)
    public ApiResponse<Void> handleException(Exception e) {
        log.error("系统异常", e);
        return ApiResponse.error(500, "系统繁忙，请稍后重试");
    }
}
```

## 8. 常见错误与解决方案

### 8.1 分页 total 为 0

**问题**：分页查询返回的 total 始终为 0

**原因**：未配置 MyBatis-Plus 分页插件

**解决**：添加 `MybatisPlusConfig` 配置类

### 8.2 跨域问题

```java
@Configuration
public class CorsConfig {
    @Bean
    public CorsFilter corsFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.addAllowedOrigin("*");
        config.addAllowedHeader("*");
        config.addAllowedMethod("*");
        
        UrlBasedCorsConfigurationSource source = 
            new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);
        return new CorsFilter(source);
    }
}
```

### 8.3 日期格式化

```java
@JsonFormat(pattern = "yyyy-MM-dd HH:mm:ss", timezone = "GMT+8")
private LocalDateTime createdAt;
```

## 9. API 版本控制

```
# URL 路径版本控制（推荐）
/v1/users
/v2/users

# 请求头版本控制
Accept: application/vnd.api.v1+json
```

## 10. 安全规范

### 10.1 认证与授权

- 使用 JWT Token 进行身份认证
- Token 放在请求头：`Authorization: Bearer {token}`
- 敏感操作需要二次验证

### 10.2 接口限流

```java
@RateLimiter(name = "api", key = "#request.remoteAddr", 
             rate = 100, rateInterval = 60)
@GetMapping("/users")
public ApiResponse<PageResult<UserVO>> getUsers(...) { }
```

### 10.3 敏感数据处理

- 密码必须加密存储
- 身份证号、手机号等需要脱敏返回
- 使用 HTTPS 传输敏感数据

## 11. 文档规范

使用 Swagger/OpenAPI 自动生成文档：

```java
@Operation(summary = "获取用户列表", description = "分页查询用户列表")
@ApiResponse(responseCode = "200", description = "查询成功")
@GetMapping
public ApiResponse<PageResult<UserVO>> getUsers(...) { }
```

## 12. 测试规范

### 12.1 HTTP 测试文件示例

```http
### 获取用户列表
GET {{baseUrl}}/users?page=1&size=10
Authorization: Bearer {{token}}

### 创建用户
POST {{baseUrl}}/users
Content-Type: application/json
Authorization: Bearer {{token}}

{
    "username": "testuser",
    "email": "test@example.com"
}
```

## 总结

遵循以上规范可以确保：
1. API 设计的一致性和可预测性
2. 良好的开发者体验
3. 易于维护和扩展
4. 完善的分页和错误处理
