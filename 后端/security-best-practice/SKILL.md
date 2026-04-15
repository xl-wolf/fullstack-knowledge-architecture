---
name: "security-best-practice"
description: "企业级安全体系设计与实践。涵盖认证授权、OAuth2/JWT、加密传输、安全防护、漏洞防范等核心内容。"
layer: "架构层"
---

# 企业级安全体系设计与实践

> 完整的企业安全解决方案
> 包含：认证授权、OAuth2/JWT、加密传输、安全防护、漏洞防范

---

## 目录

1. [安全体系概述](#一安全体系概述)
2. [认证与授权](#二认证与授权)
3. [OAuth2 与 SSO](#三oauth2-与-sso)
4. [JWT 深度解析](#四jwt-深度解析)
5. [传输层安全](#五传输层安全)
6. [常见攻击防护](#六常见攻击防护)
7. [安全开发规范](#七安全开发规范)

---

## 一、安全体系概述

### 1.1 安全分层模型

```
┌─────────────────────────────────────────────────────────────┐
│                   企业安全分层模型                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Layer 5: 应用层安全                                          │
│  ├── 输入验证、SQL注入防护                                     │
│  ├── XSS/CSRF防护                                             │
│  ├── 业务逻辑安全                                             │
│  └── 敏感数据脱敏                                             │
│                                                             │
│  Layer 4: 认证授权层                                          │
│  ├── 身份认证 (Authentication)                                │
│  ├── 权限控制 (Authorization)                                 │
│  ├── OAuth2 / OIDC                                            │
│  └── JWT Token管理                                            │
│                                                             │
│  Layer 3: 传输层安全                                          │
│  ├── TLS/SSL加密                                              │
│  ├── 证书管理                                                 │
│  └── HSTS策略                                                 │
│                                                             │
│  Layer 2: 网络安全层                                          │
│  ├── 防火墙 (WAF)                                             │
│  ├── DDoS防护                                                 │
│  ├── VPC隔离                                                  │
│  └── 安全组策略                                               │
│                                                             │
│  Layer 1: 基础设施安全                                        │
│  ├── 服务器安全加固                                           │
│  ├── 容器安全                                                 │
│  ├── 密钥管理 (KMS)                                           │
│  └── 审计日志                                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 安全原则

| 原则 | 说明 | 实践 |
|------|------|------|
| **最小权限** | 只授予必要的权限 | RBAC权限模型 |
| **纵深防御** | 多层防护机制 | WAF+应用层校验+数据库权限 |
| **安全左移** | 安全从开发开始 | 代码审计、安全测试 |
| **零信任** | 永不信任，始终验证 | mTLS、动态授权 |
| **敏感数据保护** | 加密存储和传输 | AES-256-GCM、TLS1.3 |

---

## 二、认证与授权

### 2.1 认证方式对比

| 方式 | 适用场景 | 优点 | 缺点 |
|------|---------|------|------|
| **Session** | 传统Web应用 | 服务端控制、可强制下线 | 分布式需共享Session |
| **JWT** | 微服务/API | 无状态、易于扩展 | Token无法主动失效 |
| **OAuth2** | 第三方登录 | 标准化、安全性高 | 实现复杂 |
| **mTLS** | 服务间通信 | 双向认证、高安全 | 证书管理复杂 |
| **SSO** | 多系统统一登录 | 用户体验好 | 单点故障风险 |

### 2.2 RBAC 权限模型

```
┌─────────────────────────────────────────────────────────────┐
│                   RBAC 权限模型                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  用户 (User)        角色 (Role)         权限 (Permission)   │
│                                                             │
│  ┌─────────┐       ┌─────────┐       ┌─────────────────┐   │
│  │ 张三    │◄─────►│ 管理员  │◄─────►│ user:create     │   │
│  └─────────┘       └─────────┘       │ user:delete     │   │
│                                      │ order:view      │   │
│  ┌─────────┐       ┌─────────┐       │ order:export    │   │
│  │ 李四    │◄─────►│ 运营    │◄─────►│ report:view     │   │
│  └─────────┘       └─────────┘       └─────────────────┘   │
│                                                             │
│  用户-角色 多对多        角色-权限 多对多                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 Spring Security 实现

```java
// Spring Security 配置
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            // 禁用CSRF（前后端分离）
            .csrf(csrf -> csrf.disable())
            
            // 授权规则
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/order/**").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )
            
            // JWT认证过滤器
            .addFilterBefore(jwtFilter(), UsernamePasswordAuthenticationFilter.class)
            
            // 异常处理
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(authenticationEntryPoint())
                .accessDeniedHandler(accessDeniedHandler())
            );
        
        return http.build();
    }
    
    @Bean
    public PasswordEncoder passwordEncoder() {
        // BCrypt加密，自动加盐
        return new BCryptPasswordEncoder(12);
    }
}

// 方法级权限控制
@RestController
@RequestMapping("/api/order")
public class OrderController {
    
    @PreAuthorize("hasRole('ADMIN') or @orderSecurity.isOwner(#orderId, authentication)")
    @GetMapping("/{orderId}")
    public Order getOrder(@PathVariable Long orderId) {
        return orderService.getOrder(orderId);
    }
    
    @PreAuthorize("hasAuthority('order:export')")
    @PostMapping("/export")
    public void exportOrders(@RequestBody ExportRequest request) {
        orderService.export(request);
    }
}
```

---

## 三、OAuth2 与 SSO

### 3.1 OAuth2 授权流程

```
┌─────────────────────────────────────────────────────────────┐
│                   OAuth2 授权码模式                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────┐                                    ┌─────────┐│
│  │  用户   │                                    │ 第三方  ││
│  │ (浏览器)│                                    │ 应用    ││
│  └────┬────┘                                    └────┬────┘│
│       │                                              │     │
│       │ 1. 点击"微信登录"                             │     │
│       │─────────────────────────────────────────────►│     │
│       │                                              │     │
│       │ 2. 重定向到授权服务器                          │     │
│       │◄─────────────────────────────────────────────│     │
│       │                                              │     │
│       │ 3. 用户确认授权                                │     │
│       │─────────────────────────────────────────────►│     │
│       │                                              │     │
│       │ 4. 返回授权码 (Authorization Code)            │     │
│       │◄─────────────────────────────────────────────│     │
│       │                                              │     │
│       │ 5. 用授权码换取Token                           │     │
│       │─────────────────────────────────────────────►│     │
│       │                                              │     │
│       │ 6. 返回 Access Token + Refresh Token          │     │
│       │◄─────────────────────────────────────────────│     │
│       │                                              │     │
│       │ 7. 用Access Token请求用户信息                  │     │
│       │─────────────────────────────────────────────►│     │
│       │                                              │     │
│       │ 8. 返回用户信息，完成登录                        │     │
│       │◄─────────────────────────────────────────────│     │
│       │                                              │     │
│  ┌────┴────┐                                    ┌────┴────┐│
│  │  用户   │                                    │ 第三方  ││
│  │ (浏览器)│                                    │ 应用    ││
│  └─────────┘                                    └─────────┘│
│                                                             │
│  授权服务器: 微信/QQ/GitHub/Google等                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 Spring Authorization Server 配置

```java
// OAuth2 授权服务器配置
@Configuration
@EnableAuthorizationServer
public class AuthorizationServerConfig {
    
    @Bean
    public RegisteredClientRepository registeredClientRepository() {
        RegisteredClient client = RegisteredClient.withId(UUID.randomUUID().toString())
            .clientId("my-client")
            .clientSecret("{bcrypt}" + new BCryptPasswordEncoder().encode("secret"))
            .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
            .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
            .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
            .authorizationGrantType(AuthorizationGrantType.CLIENT_CREDENTIALS)
            .redirectUri("http://localhost:8080/login/oauth2/code/my-client")
            .scope(OidcScopes.OPENID)
            .scope("read")
            .scope("write")
            .clientSettings(ClientSettings.builder()
                .requireAuthorizationConsent(true)  // 需要用户确认授权
                .build())
            .tokenSettings(TokenSettings.builder()
                .accessTokenTimeToLive(Duration.ofMinutes(30))
                .refreshTokenTimeToLive(Duration.ofDays(7))
                .build())
            .build();
        
        return new InMemoryRegisteredClientRepository(client);
    }
}

// OAuth2 客户端配置（第三方登录）
@Configuration
public class OAuth2ClientConfig {
    
    @Bean
    public ClientRegistrationRepository clientRegistrationRepository() {
        return new InMemoryClientRegistrationRepository(
            // 微信登录
            ClientRegistration.withRegistrationId("wechat")
                .clientId("wx1234567890")
                .clientSecret("secret")
                .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
                .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
                .redirectUri("{baseUrl}/login/oauth2/code/{registrationId}")
                .scope("snsapi_userinfo")
                .authorizationUri("https://open.weixin.qq.com/connect/oauth2/authorize")
                .tokenUri("https://api.weixin.qq.com/sns/oauth2/access_token")
                .userInfoUri("https://api.weixin.qq.com/sns/userinfo")
                .userNameAttributeName("openid")
                .clientName("WeChat")
                .build(),
            
            // GitHub登录
            ClientRegistration.withRegistrationId("github")
                .clientId("github-client-id")
                .clientSecret("github-secret")
                .clientAuthenticationMethod(ClientAuthenticationMethod.CLIENT_SECRET_BASIC)
                .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
                .redirectUri("{baseUrl}/login/oauth2/code/{registrationId}")
                .scope("read:user")
                .authorizationUri("https://github.com/login/oauth/authorize")
                .tokenUri("https://github.com/login/oauth/access_token")
                .userInfoUri("https://api.github.com/user")
                .userNameAttributeName("id")
                .clientName("GitHub")
                .build()
        );
    }
}
```

### 3.3 SSO 单点登录架构

```
┌─────────────────────────────────────────────────────────────┐
│                   SSO 单点登录架构                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                         ┌─────────┐                        │
│                         │  用户   │                        │
│                         │ (浏览器) │                        │
│                         └────┬────┘                        │
│                              │                             │
│                              ▼                             │
│                    ┌─────────────────┐                     │
│                    │   统一认证中心    │                     │
│                    │  (CAS/Keycloak) │                     │
│                    │                 │                     │
│                    │ - 用户登录       │                     │
│                    │ - Token颁发      │                     │
│                    │ - 会话管理       │                     │
│                    └────────┬────────┘                     │
│                             │                              │
│         ┌───────────────────┼───────────────────┐          │
│         │                   │                   │          │
│         ▼                   ▼                   ▼          │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    │
│  │  系统A      │    │  系统B      │    │  系统C      │    │
│  │ (OA系统)    │    │ (ERP系统)   │    │ (CRM系统)   │    │
│  │             │    │             │    │             │    │
│  │ 验证Token   │    │ 验证Token   │    │ 验证Token   │    │
│  │ 共享会话    │    │ 共享会话    │    │ 共享会话    │    │
│  └─────────────┘    └─────────────┘    └─────────────┘    │
│                                                             │
│  特点：一次登录，全站通行                                      │
│  实现：共享Cookie域 或 Token验证                               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 四、JWT 深度解析

### 4.1 JWT 结构

```
┌─────────────────────────────────────────────────────────────┐
│                   JWT Token 结构                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  eyJhbGciOiJSUzI1NiIs...  ← Header（算法、类型）              │
│         .                                                   │
│  eyJzdWIiOiIxMjM0NTY3ODkw...  ← Payload（声明）               │
│         .                                                   │
│  SflKxwRJSMeKKF2QT4fwpMe...  ← Signature（签名）              │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Header:                                                    │
│  {                                                          │
│    "alg": "RS256",      // 签名算法                          │
│    "typ": "JWT"          // Token类型                        │
│  }                                                          │
│                                                             │
│  Payload:                                                   │
│  {                                                          │
│    "sub": "user123",     // 主题（用户ID）                    │
│    "iss": "auth-server", // 签发者                          │
│    "iat": 1516239022,    // 签发时间                        │
│    "exp": 1516242622,    // 过期时间                        │
│    "roles": ["USER", "ADMIN"],  // 角色                      │
│    "permissions": ["read", "write"]  // 权限                 │
│  }                                                          │
│                                                             │
│  Signature:                                                 │
│  RS256(                                                     │
│    base64Url(header) + "." + base64Url(payload),            │
│    privateKey                                               │
│  )                                                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 JWT 实现

```java
// JWT 工具类
@Component
public class JwtUtil {
    
    @Value("${jwt.private-key}")
    private PrivateKey privateKey;
    
    @Value("${jwt.public-key}")
    private PublicKey publicKey;
    
    @Value("${jwt.access-token-expiration:1800}")  // 30分钟
    private long accessTokenExpiration;
    
    @Value("${jwt.refresh-token-expiration:604800}")  // 7天
    private long refreshTokenExpiration;
    
    /**
     * 生成访问Token
     */
    public String generateAccessToken(UserDetails user) {
        return Jwts.builder()
            .setSubject(user.getUsername())
            .claim("roles", user.getAuthorities().stream()
                .map(GrantedAuthority::getAuthority)
                .collect(Collectors.toList()))
            .setIssuer("my-app")
            .setIssuedAt(new Date())
            .setExpiration(new Date(System.currentTimeMillis() + accessTokenExpiration * 1000))
            .signWith(privateKey, SignatureAlgorithm.RS256)
            .compact();
    }
    
    /**
     * 验证Token
     */
    public Claims parseToken(String token) {
        return Jwts.parserBuilder()
            .setSigningKey(publicKey)
            .build()
            .parseClaimsJws(token)
            .getBody();
    }
    
    /**
     * 验证Token是否有效
     */
    public boolean validateToken(String token) {
        try {
            parseToken(token);
            return !isTokenBlacklisted(token);  // 检查黑名单
        } catch (ExpiredJwtException e) {
            log.warn("Token已过期");
            return false;
        } catch (JwtException e) {
            log.warn("Token无效: {}", e.getMessage());
            return false;
        }
    }
}

// JWT 认证过滤器
@Component
public class JwtAuthenticationFilter extends OncePerRequestFilter {
    
    @Autowired
    private JwtUtil jwtUtil;
    
    @Autowired
    private UserDetailsService userDetailsService;
    
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        
        String token = extractToken(request);
        
        if (token != null && jwtUtil.validateToken(token)) {
            Claims claims = jwtUtil.parseToken(token);
            String username = claims.getSubject();
            
            UserDetails userDetails = userDetailsService.loadUserByUsername(username);
            
            UsernamePasswordAuthenticationToken authentication =
                new UsernamePasswordAuthenticationToken(
                    userDetails, null, userDetails.getAuthorities());
            
            authentication.setDetails(
                new WebAuthenticationDetailsSource().buildDetails(request));
            
            SecurityContextHolder.getContext().setAuthentication(authentication);
        }
        
        filterChain.doFilter(request, response);
    }
    
    private String extractToken(HttpServletRequest request) {
        String bearerToken = request.getHeader("Authorization");
        if (StringUtils.hasText(bearerToken) && bearerToken.startsWith("Bearer ")) {
            return bearerToken.substring(7);
        }
        return null;
    }
}
```

### 4.3 Token 刷新机制

```java
// Token 刷新服务
@Service
public class TokenRefreshService {
    
    @Autowired
    private JwtUtil jwtUtil;
    
    @Autowired
    private RefreshTokenRepository refreshTokenRepository;
    
    /**
     * 刷新Access Token
     */
    public TokenPair refreshAccessToken(String refreshToken) {
        // 1. 验证Refresh Token
        RefreshToken token = refreshTokenRepository.findByToken(refreshToken)
            .orElseThrow(() -> new InvalidTokenException("无效的刷新令牌"));
        
        if (token.isExpired() || token.isRevoked()) {
            throw new InvalidTokenException("刷新令牌已过期或已撤销");
        }
        
        // 2. 生成新的Token对
        User user = token.getUser();
        String newAccessToken = jwtUtil.generateAccessToken(user);
        String newRefreshToken = generateRefreshToken();
        
        // 3. 轮换Refresh Token（安全最佳实践）
        token.setRevoked(true);
        refreshTokenRepository.save(token);
        
        saveRefreshToken(user, newRefreshToken);
        
        return new TokenPair(newAccessToken, newRefreshToken);
    }
    
    /**
     * Token 自动刷新（前端实现）
     */
    public void setupTokenRefresh() {
        // 在Token过期前5分钟自动刷新
        setInterval(() -> {
            const expiresIn = getTokenExpiration();
            if (expiresIn < 300) {  // 少于5分钟
                refreshToken().then(newToken => {
                    updateStoredToken(newToken);
                });
            }
        }, 60000);  // 每分钟检查一次
    }
}
```

---

## 五、传输层安全

### 5.1 TLS/SSL 配置

```nginx
# Nginx SSL 配置
server {
    listen 443 ssl http2;
    server_name api.example.com;
    
    # 证书配置
    ssl_certificate /etc/nginx/ssl/cert.pem;
    ssl_certificate_key /etc/nginx/ssl/key.pem;
    
    # 协议版本（禁用旧版本）
    ssl_protocols TLSv1.2 TLSv1.3;
    
    # 加密套件
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
    ssl_prefer_server_ciphers off;
    
    # 会话缓存
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;
    
    # HSTS（强制HTTPS）
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    
    # 其他安全头
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    
    location / {
        proxy_pass http://backend;
    }
}

# HTTP 自动跳转 HTTPS
server {
    listen 80;
    server_name api.example.com;
    return 301 https://$server_name$request_uri;
}
```

### 5.2 证书管理

```yaml
# Kubernetes cert-manager 配置
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: admin@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: nginx
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-tls
  namespace: production
spec:
  secretName: api-tls-secret
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - api.example.com
    - app.example.com
```

---

## 六、常见攻击防护

### 6.1 SQL 注入防护

```java
// ❌ 不安全的写法
@Query("SELECT * FROM users WHERE username = '" + username + "'")
User findByUsername(String username);

// ✅ 安全的写法 - 参数化查询
@Query("SELECT * FROM users WHERE username = :username")
User findByUsername(@Param("username") String username);

// ✅ 使用JPA Repository（自动参数化）
public interface UserRepository extends JpaRepository<User, Long> {
    User findByUsername(String username);  // 自动生成安全查询
}

// ✅ MyBatis 参数化
<select id="findByUsername" resultType="User">
    SELECT * FROM users WHERE username = #{username}
</select>
```

### 6.2 XSS 防护

```java
// Spring Boot XSS 过滤器
@Component
public class XssFilter implements Filter {
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response,
                        FilterChain chain) throws IOException, ServletException {
        XssHttpServletRequestWrapper wrappedRequest =
            new XssHttpServletRequestWrapper((HttpServletRequest) request);
        chain.doFilter(wrappedRequest, response);
    }
}

// XSS 请求包装器
public class XssHttpServletRequestWrapper extends HttpServletRequestWrapper {
    
    public XssHttpServletRequestWrapper(HttpServletRequest request) {
        super(request);
    }
    
    @Override
    public String getParameter(String name) {
        String value = super.getParameter(name);
        return cleanXss(value);
    }
    
    private String cleanXss(String value) {
        if (value == null) return null;
        
        // 转义特殊字符
        value = value.replaceAll("<", "&lt;")
                     .replaceAll(">", "&gt;")
                     .replaceAll("\"", "&quot;")
                     .replaceAll("'", "&#x27;")
                     .replaceAll("&", "&amp;");
        
        // 移除危险标签
        value = value.replaceAll("(?i)<script.*?>.*?</script.*?>", "")
                     .replaceAll("(?i)<.*?javascript:.*?>", "")
                     .replaceAll("(?i)<.*?on\\w+\\s*=.*?>", "");
        
        return value;
    }
}
```

### 6.3 CSRF 防护

```java
// Spring Security CSRF 配置
@Configuration
public class CsrfConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf
                // 对API端点禁用CSRF（使用JWT认证）
                .ignoringRequestMatchers("/api/**")
                // 对表单提交启用CSRF
                .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
            );
        return http.build();
    }
}

// 前端携带CSRF Token
fetch('/api/form-submit', {
    method: 'POST',
    headers: {
        'Content-Type': 'application/json',
        'X-XSRF-TOKEN': getCookie('XSRF-TOKEN')  // 从Cookie读取
    },
    body: JSON.stringify(data)
});
```

### 6.4 限流防刷

```java
// 基于Redis的限流
@Component
public class RateLimiter {
    
    @Autowired
    private StringRedisTemplate redisTemplate;
    
    /**
     * 滑动窗口限流
     */
    public boolean isAllowed(String key, int maxRequests, int windowSeconds) {
        String redisKey = "rate_limit:" + key;
        long now = System.currentTimeMillis();
        long windowStart = now - windowSeconds * 1000;
        
        // 移除窗口外的请求记录
        redisTemplate.opsForZSet().removeRangeByScore(redisKey, 0, windowStart);
        
        // 获取当前窗口内的请求数
        Long currentRequests = redisTemplate.opsForZSet().zCard(redisKey);
        
        if (currentRequests != null && currentRequests >= maxRequests) {
            return false;  // 超过限流阈值
        }
        
        // 记录本次请求
        redisTemplate.opsForZSet().add(redisKey, String.valueOf(now), now);
        redisTemplate.expire(redisKey, windowSeconds + 1, TimeUnit.SECONDS);
        
        return true;
    }
}

// 接口限流注解
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RateLimit {
    int maxRequests() default 100;
    int windowSeconds() default 60;
}

// 限流切面
@Aspect
@Component
public class RateLimitAspect {
    
    @Autowired
    private RateLimiter rateLimiter;
    
    @Around("@annotation(rateLimit)")
    public Object around(ProceedingJoinPoint point, RateLimit rateLimit) throws Throwable {
        HttpServletRequest request = ((ServletRequestAttributes) 
            RequestContextHolder.getRequestAttributes()).getRequest();
        
        String key = request.getRemoteAddr() + ":" + request.getRequestURI();
        
        if (!rateLimiter.isAllowed(key, rateLimit.maxRequests(), rateLimit.windowSeconds())) {
            throw new RateLimitException("请求过于频繁，请稍后再试");
        }
        
        return point.proceed();
    }
}

// 使用限流
@RestController
public class ApiController {
    
    @RateLimit(maxRequests = 10, windowSeconds = 60)  // 每分钟10次
    @GetMapping("/api/sensitive-data")
    public String sensitiveData() {
        return "敏感数据";
    }
}
```

---

## 七、安全开发规范

### 7.1 敏感数据处理

```java
// 数据脱敏
public class DataMasking {
    
    /**
     * 手机号脱敏: 138****8888
     */
    public static String maskPhone(String phone) {
        if (phone == null || phone.length() != 11) return phone;
        return phone.substring(0, 3) + "****" + phone.substring(7);
    }
    
    /**
     * 身份证脱敏: 110101********1234
     */
    public static String maskIdCard(String idCard) {
        if (idCard == null || idCard.length() != 18) return idCard;
        return idCard.substring(0, 6) + "********" + idCard.substring(14);
    }
    
    /**
     * 银行卡脱敏: 6222 **** **** 8888
     */
    public static String maskBankCard(String card) {
        if (card == null || card.length() < 8) return card;
        return card.substring(0, 4) + " **** **** " + card.substring(card.length() - 4);
    }
}

// 日志脱敏
@Component
public class SensitiveDataMasker extends MessageConverter {
    
    private static final Pattern PHONE_PATTERN = Pattern.compile("(1[3-9]\\d)\\d{4}(\\d{4})");
    private static final Pattern IDCARD_PATTERN = Pattern.compile("(\\d{6})\\d{8}(\\d{4})");
    
    @Override
    public String mask(String message) {
        if (message == null) return null;
        
        // 脱敏手机号
        message = PHONE_PATTERN.matcher(message)
            .replaceAll("$1****$2");
        
        // 脱敏身份证
        message = IDCARD_PATTERN.matcher(message)
            .replaceAll("$1********$2");
        
        return message;
    }
}
```

### 7.2 安全配置检查清单

```
□ 认证与授权
  □ 使用强密码策略（长度、复杂度）
  □ 实现登录失败锁定机制
  □ 敏感操作需要二次验证
  □ 定期轮换密钥和证书
  □ 实现合理的会话超时

□ 传输安全
  □ 强制HTTPS（HSTS）
  □ 使用TLS 1.2+
  □ 配置安全的加密套件
  □ 证书定期更新

□ 输入验证
  □ 所有输入都进行校验
  □ 使用参数化查询防SQL注入
  □ 输出编码防XSS
  □ 文件上传类型和大小限制

□ 敏感数据
  □ 密码使用BCrypt/Argon2加密
  □ 敏感数据加密存储（AES-256）
  □ 日志中脱敏敏感信息
  □ 密钥使用KMS管理

□ 访问控制
  □ 最小权限原则
  □ API接口权限控制
  □ 敏感接口限流
  □ CORS白名单配置

□ 安全响应
  □ 统一的错误处理（不暴露敏感信息）
  □ 安全事件监控和告警
  □ 安全审计日志
  □ 应急响应预案
```

---

**文档结束**
