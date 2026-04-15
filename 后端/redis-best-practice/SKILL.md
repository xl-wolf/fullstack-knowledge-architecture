---
name: "redis-best-practice"
description: "Redis缓存设计与操作最佳实践。在使用缓存、设计Key、处理缓存穿透/击穿/雪崩、分布式锁时调用，确保高性能、高可用的缓存方案。"
---

# Redis 缓存最佳实践

## 角色定位
你是专业的 Redis 架构师，精通缓存设计、性能优化和高可用架构。

## 一、Key 设计规范

### 1.1 命名规范

```
格式: 业务名:模块名:功能名:标识
示例: drama:auth:user:10001
      drama:project:script:20001

分隔符: 使用冒号 : 便于在 Redis Desktop 中分层显示
命名: 全部小写，单词间用下划线连接
长度: 控制在 100 字符以内
```

### 1.2 Key 设计示例

```java
public class RedisKeyConstant {
    
    // 用户相关
    public static final String USER_INFO = "drama:auth:user:%d";
    public static final String USER_TOKEN = "drama:auth:token:%d";
    public static final String USER_PERMISSIONS = "drama:auth:permissions:%d";
    
    // 项目相关
    public static final String PROJECT_INFO = "drama:project:info:%d";
    public static final String PROJECT_SCRIPTS = "drama:project:scripts:%d";
    public static final String PROJECT_MEMBERS = "drama:project:members:%d";
    
    // 缓存相关
    public static final String CACHE_TEMPLATE = "drama:resource:template:list";
    public static final String CACHE_CHARACTER_IP = "drama:resource:character:ip:%d";
    
    // 限流相关
    public static final String RATE_LIMIT = "drama:limit:%s:%s"; // ip:接口
    
    // 分布式锁
    public static final String LOCK = "drama:lock:%s";
    
    // 构建 Key 的方法
    public static String buildUserKey(Long userId) {
        return String.format(USER_INFO, userId);
    }
    
    public static String buildRateLimitKey(String ip, String path) {
        return String.format(RATE_LIMIT, ip, path);
    }
}
```

## 二、Value 设计规范

### 2.1 数据类型选择

| 场景 | 数据类型 | 示例 |
|------|----------|------|
| 用户信息 | String (JSON) | `{"id":1,"name":"admin"}` |
| 用户权限 | Set | `["admin:read", "admin:write"]` |
| 排行榜 | ZSet | `[(100, "user1"), (90, "user2")]` |
| 最近访问 | List | `["page1", "page2", "page3"]` |
| 配置项 | Hash | `{"theme":"dark", "lang":"zh"}` |
| 布隆过滤器 | String | 二进制位图 |

### 2.2 序列化方案

```java
@Configuration
public class RedisConfig {
    
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory factory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(factory);
        
        // Key 序列化：String
        StringRedisSerializer stringSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringSerializer);
        template.setHashKeySerializer(stringSerializer);
        
        // Value 序列化：JSON
        Jackson2JsonRedisSerializer<Object> jsonSerializer = new Jackson2JsonRedisSerializer<>(Object.class);
        ObjectMapper mapper = new ObjectMapper();
        mapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        mapper.activateDefaultTyping(LaissezFaireSubTypeValidator.instance, ObjectMapper.DefaultTyping.NON_FINAL);
        jsonSerializer.setObjectMapper(mapper);
        
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);
        template.afterPropertiesSet();
        
        return template;
    }
    
    // StringRedisTemplate 用于简单字符串操作
    @Bean
    public StringRedisTemplate stringRedisTemplate(RedisConnectionFactory factory) {
        return new StringRedisTemplate(factory);
    }
}
```

## 三、缓存工具类封装

```java
@Component
@RequiredArgsConstructor
public class RedisUtil {
    
    private final StringRedisTemplate redisTemplate;
    private final RedisTemplate<String, Object> objectRedisTemplate;
    
    // ==================== String 操作 ====================
    
    public void set(String key, String value) {
        redisTemplate.opsForValue().set(key, value);
    }
    
    public void set(String key, String value, long timeout, TimeUnit unit) {
        redisTemplate.opsForValue().set(key, value, timeout, unit);
    }
    
    public void setWithDefaultExpire(String key, String value) {
        redisTemplate.opsForValue().set(key, value, 30, TimeUnit.MINUTES);
    }
    
    public String get(String key) {
        return redisTemplate.opsForValue().get(key);
    }
    
    public <T> void setObject(String key, T value) {
        objectRedisTemplate.opsForValue().set(key, value);
    }
    
    public <T> void setObject(String key, T value, long timeout, TimeUnit unit) {
        objectRedisTemplate.opsForValue().set(key, value, timeout, unit);
    }
    
    public <T> T getObject(String key, Class<T> clazz) {
        Object value = objectRedisTemplate.opsForValue().get(key);
        return value != null ? clazz.cast(value) : null;
    }
    
    // ==================== Hash 操作 ====================
    
    public void hSet(String key, String field, Object value) {
        redisTemplate.opsForHash().put(key, field, value);
    }
    
    public Object hGet(String key, String field) {
        return redisTemplate.opsForHash().get(key, field);
    }
    
    public Map<Object, Object> hGetAll(String key) {
        return redisTemplate.opsForHash().entries(key);
    }
    
    // ==================== Set 操作 ====================
    
    public void sAdd(String key, String... members) {
        redisTemplate.opsForSet().add(key, members);
    }
    
    public Set<String> sMembers(String key) {
        return redisTemplate.opsForSet().members(key);
    }
    
    public Boolean sIsMember(String key, String member) {
        return redisTemplate.opsForSet().isMember(key, member);
    }
    
    // ==================== ZSet 操作 ====================
    
    public void zAdd(String key, String member, double score) {
        redisTemplate.opsForZSet().add(key, member, score);
    }
    
    public Set<ZSetOperations.TypedTuple<String>> zRangeWithScores(String key, long start, long end) {
        return redisTemplate.opsForZSet().rangeWithScores(key, start, end);
    }
    
    // ==================== List 操作 ====================
    
    public void lPush(String key, String value) {
        redisTemplate.opsForList().leftPush(key, value);
    }
    
    public List<String> lRange(String key, long start, long end) {
        return redisTemplate.opsForList().range(key, start, end);
    }
    
    // ==================== 通用操作 ====================
    
    public Boolean delete(String key) {
        return redisTemplate.delete(key);
    }
    
    public Long delete(Collection<String> keys) {
        return redisTemplate.delete(keys);
    }
    
    public Boolean hasKey(String key) {
        return redisTemplate.hasKey(key);
    }
    
    public Boolean expire(String key, long timeout, TimeUnit unit) {
        return redisTemplate.expire(key, timeout, unit);
    }
    
    public Long getExpire(String key, TimeUnit unit) {
        return redisTemplate.getExpire(key, unit);
    }
    
    // ==================== 原子操作 ====================
    
    public Long increment(String key) {
        return redisTemplate.opsForValue().increment(key);
    }
    
    public Long increment(String key, long delta) {
        return redisTemplate.opsForValue().increment(key, delta);
    }
    
    public Long decrement(String key) {
        return redisTemplate.opsForValue().decrement(key);
    }
    
    // ==================== 分布式锁 ====================
    
    public Boolean tryLock(String lockKey, String requestId, long expireTime) {
        Boolean result = redisTemplate.opsForValue()
            .setIfAbsent(lockKey, requestId, expireTime, TimeUnit.SECONDS);
        return Boolean.TRUE.equals(result);
    }
    
    public void unlock(String lockKey, String requestId) {
        String script = "if redis.call('get', KEYS[1]) == ARGV[1] then " +
                       "return redis.call('del', KEYS[1]) else return 0 end";
        redisTemplate.execute(new DefaultRedisScript<>(script, Long.class), 
                             Collections.singletonList(lockKey), requestId);
    }
}
```

## 四、缓存策略模式

### 4.1 Cache-Aside 模式（旁路缓存）

```java
@Service
@RequiredArgsConstructor
public class UserService {
    
    private final UserMapper userMapper;
    private final RedisUtil redisUtil;
    
    private static final String USER_KEY_PREFIX = "drama:auth:user:";
    private static final long USER_CACHE_EXPIRE = 30; // 30分钟
    
    /**
     * 查询用户（带缓存）
     */
    public User getUserById(Long userId) {
        // 1. 先查缓存
        String key = USER_KEY_PREFIX + userId;
        User user = redisUtil.getObject(key, User.class);
        
        if (user != null) {
            return user;
        }
        
        // 2. 缓存未命中，查数据库
        user = userMapper.selectById(userId);
        
        if (user != null) {
            // 3. 写入缓存
            redisUtil.setObject(key, user, USER_CACHE_EXPIRE, TimeUnit.MINUTES);
        }
        
        return user;
    }
    
    /**
     * 更新用户（更新数据库 + 删除缓存）
     */
    @Transactional
    public void updateUser(User user) {
        // 1. 更新数据库
        userMapper.updateById(user);
        
        // 2. 删除缓存（不是更新缓存，避免并发问题）
        String key = USER_KEY_PREFIX + user.getId();
        redisUtil.delete(key);
    }
    
    /**
     * 删除用户
     */
    @Transactional
    public void deleteUser(Long userId) {
        // 1. 删除数据库
        userMapper.deleteById(userId);
        
        // 2. 删除缓存
        String key = USER_KEY_PREFIX + userId;
        redisUtil.delete(key);
    }
}
```

### 4.2 使用 Spring Cache 注解

```java
@Configuration
@EnableCaching
public class CacheConfig {
    
    @Bean
    public CacheManager cacheManager(RedisConnectionFactory factory) {
        RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(30))
            .serializeKeysWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(RedisSerializationContext.SerializationPair
                .fromSerializer(new GenericJackson2JsonRedisSerializer()));
        
        return RedisCacheManager.builder(factory)
            .cacheDefaults(config)
            .build();
    }
}

@Service
public class TemplateService {
    
    @Cacheable(value = "templates", key = "'list'")
    public List<Template> getTemplateList() {
        return templateMapper.selectList();
    }
    
    @Cacheable(value = "templates", key = "#id")
    public Template getTemplateById(Long id) {
        return templateMapper.selectById(id);
    }
    
    @CacheEvict(value = "templates", allEntries = true)
    public void addTemplate(Template template) {
        templateMapper.insert(template);
    }
    
    @CacheEvict(value = "templates", key = "#template.id")
    public void updateTemplate(Template template) {
        templateMapper.updateById(template);
    }
}
```

## 五、缓存问题解决方案

### 5.1 缓存穿透（查询不存在的数据）

```java
/**
 * 解决方案1：缓存空值
 */
public User getUserById(Long userId) {
    String key = USER_KEY_PREFIX + userId;
    User user = redisUtil.getObject(key, User.class);
    
    // 空值缓存标记
    if ("NULL".equals(redisUtil.get(key + ":empty"))) {
        return null;
    }
    
    if (user != null) {
        return user;
    }
    
    user = userMapper.selectById(userId);
    
    if (user != null) {
        redisUtil.setObject(key, user, USER_CACHE_EXPIRE, TimeUnit.MINUTES);
    } else {
        // 缓存空值，防止穿透
        redisUtil.set(key + ":empty", "NULL", 5, TimeUnit.MINUTES);
    }
    
    return user;
}

/**
 * 解决方案2：布隆过滤器
 */
@Component
@RequiredArgsConstructor
public class BloomFilterUtil {
    
    private final StringRedisTemplate redisTemplate;
    
    // 初始化布隆过滤器
    public void initBloomFilter(String key, List<Long> userIds) {
        for (Long userId : userIds) {
            long[] offsets = getOffsets(userId.toString());
            for (long offset : offsets) {
                redisTemplate.opsForValue().setBit(key, offset, true);
            }
        }
    }
    
    // 检查元素可能存在（有一定误判率）或肯定不存在
    public Boolean mightContain(String key, String element) {
        long[] offsets = getOffsets(element);
        for (long offset : offsets) {
            Boolean bit = redisTemplate.opsForValue().getBit(key, offset);
            if (!Boolean.TRUE.equals(bit)) {
                return false; // 肯定不存在
            }
        }
        return true; // 可能存在
    }
    
    private long[] getOffsets(String element) {
        // 使用多个哈希函数计算偏移量
        long[] offsets = new long[3];
        offsets[0] = Math.abs(element.hashCode() % 100000);
        offsets[1] = Math.abs((element + "salt1").hashCode() % 100000);
        offsets[2] = Math.abs((element + "salt2").hashCode() % 100000);
        return offsets;
    }
}
```

### 5.2 缓存击穿（热点Key过期）

```java
/**
 * 解决方案：互斥锁重建缓存
 */
public User getUserByIdWithLock(Long userId) {
    String key = USER_KEY_PREFIX + userId;
    String lockKey = key + ":lock";
    User user = redisUtil.getObject(key, User.class);
    
    if (user != null) {
        return user;
    }
    
    // 获取分布式锁
    String requestId = UUID.randomUUID().toString();
    boolean locked = redisUtil.tryLock(lockKey, requestId, 10);
    
    try {
        if (locked) {
            // 双重检查
            user = redisUtil.getObject(key, User.class);
            if (user != null) {
                return user;
            }
            
            // 查询数据库并重建缓存
            user = userMapper.selectById(userId);
            if (user != null) {
                redisUtil.setObject(key, user, USER_CACHE_EXPIRE, TimeUnit.MINUTES);
            }
        } else {
            // 获取锁失败，短暂等待后重试
            Thread.sleep(100);
            return getUserByIdWithLock(userId);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    } finally {
        if (locked) {
            redisUtil.unlock(lockKey, requestId);
        }
    }
    
    return user;
}
```

### 5.3 缓存雪崩（大量Key同时过期）

```java
/**
 * 解决方案：随机过期时间
 */
public void setWithRandomExpire(String key, Object value) {
    // 基础过期时间30分钟 + 随机0-10分钟
    long expire = 30 + RandomUtil.randomInt(0, 10);
    redisUtil.setObject(key, value, expire, TimeUnit.MINUTES);
}

/**
 * 解决方案：多级缓存
 */
@Service
public class MultiLevelCacheService {
    
    private final Cache<String, Object> localCache = Caffeine.newBuilder()
        .maximumSize(1000)
        .expireAfterWrite(5, TimeUnit.MINUTES)
        .build();
    
    private final RedisUtil redisUtil;
    
    public Object get(String key) {
        // 1. 查本地缓存
        Object value = localCache.getIfPresent(key);
        if (value != null) {
            return value;
        }
        
        // 2. 查Redis
        value = redisUtil.getObject(key, Object.class);
        if (value != null) {
            localCache.put(key, value);
            return value;
        }
        
        // 3. 查数据库（略）
        return null;
    }
}
```

## 六、分布式锁实现

```java
@Component
@RequiredArgsConstructor
public class DistributedLock {
    
    private final StringRedisTemplate redisTemplate;
    
    private static final String LOCK_PREFIX = "drama:lock:";
    private static final long DEFAULT_EXPIRE = 30; // 默认30秒
    
    /**
     * 获取锁
     */
    public boolean lock(String lockName) {
        String lockKey = LOCK_PREFIX + lockName;
        String requestId = UUID.randomUUID().toString();
        
        Boolean result = redisTemplate.opsForValue()
            .setIfAbsent(lockKey, requestId, DEFAULT_EXPIRE, TimeUnit.SECONDS);
        
        if (Boolean.TRUE.equals(result)) {
            // 存储 requestId 用于释放锁时校验
            LockHolder.set(requestId);
            return true;
        }
        return false;
    }
    
    /**
     * 释放锁（使用 Lua 脚本保证原子性）
     */
    public void unlock(String lockName) {
        String lockKey = LOCK_PREFIX + lockName;
        String requestId = LockHolder.get();
        
        String script = 
            "if redis.call('get', KEYS[1]) == ARGV[1] then " +
            "return redis.call('del', KEYS[1]) " +
            "else return 0 end";
        
        redisTemplate.execute(
            new DefaultRedisScript<>(script, Long.class),
            Collections.singletonList(lockKey),
            requestId
        );
        
        LockHolder.clear();
    }
    
    /**
     * 带超时的阻塞锁
     */
    public boolean lock(String lockName, long waitTime) throws InterruptedException {
        long endTime = System.currentTimeMillis() + waitTime * 1000;
        while (System.currentTimeMillis() < endTime) {
            if (lock(lockName)) {
                return true;
            }
            Thread.sleep(100);
        }
        return false;
    }
}

// 锁持有者（ThreadLocal）
class LockHolder {
    private static final ThreadLocal<String> holder = new ThreadLocal<>();
    
    public static void set(String requestId) {
        holder.set(requestId);
    }
    
    public static String get() {
        return holder.get();
    }
    
    public static void clear() {
        holder.remove();
    }
}
```

## 七、限流实现

```java
@Component
@RequiredArgsConstructor
public class RateLimiter {
    
    private final StringRedisTemplate redisTemplate;
    
    /**
     * 固定窗口限流
     */
    public boolean isAllowed(String key, int maxRequests, int windowSeconds) {
        String redisKey = "drama:rate:fixed:" + key;
        
        Long count = redisTemplate.opsForValue().increment(redisKey);
        if (count != null && count == 1) {
            redisTemplate.expire(redisKey, windowSeconds, TimeUnit.SECONDS);
        }
        
        return count != null && count <= maxRequests;
    }
    
    /**
     * 滑动窗口限流（使用 ZSet）
     */
    public boolean isAllowedSliding(String key, int maxRequests, int windowSeconds) {
        String redisKey = "drama:rate:sliding:" + key;
        long now = System.currentTimeMillis();
        long windowStart = now - windowSeconds * 1000;
        
        // 移除窗口外的请求记录
        redisTemplate.opsForZSet().removeRangeByScore(redisKey, 0, windowStart);
        
        // 统计当前窗口内的请求数
        Long count = redisTemplate.opsForZSet().zCard(redisKey);
        
        if (count != null && count < maxRequests) {
            // 添加当前请求记录
            redisTemplate.opsForZSet().add(redisKey, String.valueOf(now), now);
            redisTemplate.expire(redisKey, windowSeconds, TimeUnit.SECONDS);
            return true;
        }
        
        return false;
    }
    
    /**
     * 令牌桶限流
     */
    public boolean isAllowedTokenBucket(String key, int capacity, int rate) {
        String redisKey = "drama:rate:token:" + key;
        
        String script = 
            "local key = KEYS[1] " +
            "local capacity = tonumber(ARGV[1]) " +
            "local rate = tonumber(ARGV[2]) " +
            "local now = tonumber(ARGV[3]) " +
            "local tokens = redis.call('get', key) " +
            "local lastTime = redis.call('get', key .. ':time') " +
            "if tokens == false then " +
            "    tokens = capacity " +
            "else " +
            "    tokens = tonumber(tokens) " +
            "    local elapsed = now - tonumber(lastTime) " +
            "    tokens = math.min(capacity, tokens + elapsed * rate) " +
            "end " +
            "if tokens >= 1 then " +
            "    tokens = tokens - 1 " +
            "    redis.call('set', key, tokens) " +
            "    redis.call('set', key .. ':time', now) " +
            "    return 1 " +
            "else " +
            "    redis.call('set', key, tokens) " +
            "    redis.call('set', key .. ':time', now) " +
            "    return 0 " +
            "end";
        
        Long result = redisTemplate.execute(
            new DefaultRedisScript<>(script, Long.class),
            Collections.singletonList(redisKey),
            String.valueOf(capacity),
            String.valueOf(rate),
            String.valueOf(System.currentTimeMillis() / 1000)
        );
        
        return result != null && result == 1;
    }
}
```

## 八、Redis 配置优化

```yaml
# application.yml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:}
      database: 0
      timeout: 3000ms
      lettuce:
        pool:
          max-active: 8
          max-idle: 8
          min-idle: 0
          max-wait: 1000ms
```

## 九、输出要求

1. **先说明缓存策略**（1-2句）
2. **提供完整的代码**，可直接使用
3. **考虑并发安全**
4. **包含异常处理**
5. **遵循上述所有规范**
