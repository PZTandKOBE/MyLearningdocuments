# redis  基础 

#### **`StringRedisTemplate`**

操作字符串 

```java
@Autowired
private StringRedisTemplate stringRedisTemplate;

@Test
public void testStringRedisTemplate() {
    // 设置字符串值
    stringRedisTemplate.opsForValue().set("key", "value");
    // 获取字符串值
    String value = stringRedisTemplate.opsForValue().get("key");
    System.out.println("获取的值为：" + value);

    // 设置字符串值并指定过期时间
    stringRedisTemplate.opsForValue().set("key1", "value1", 10, TimeUnit.SECONDS);
    // 获取并删除字符串值
    String value1 = stringRedisTemplate.opsForValue().getAndDelete("key1");
    System.out.println("获取并删除的值为：" + value1);
}
```

#### **`RedisTemplate`**

操作对象

```java
@Autowired
private RedisTemplate<String, Object> redisTemplate;
@Test
public void testRedisTemplate() {
    // 设置对象值
    User user = new User("张三", 25);
    redisTemplate.opsForValue().set("user", user);
    // 获取对象值
    User user1 = (User) redisTemplate.opsForValue().get("user");
    System.out.println("获取的用户信息：" + user1.getName() + ", " + user1.getAge());

    // 操作哈希结构
    User user2 = new User("李四", 30);
    redisTemplate.opsForHash().put("userHash", "user2", user2);
    User user3 = (User) redisTemplate.opsForHash().get("userHash", "user2");
    System.out.println("获取的哈希结构用户信息：" + user3.getName() + ", " + user3.getAge());
}
```

### 统一 redis 操作   ( 上面两个 可以不用了  直接用下面封装的 这个 )

```java

@Component  // 用来封装为Bean 然后可以在其他类中 @Autowired 注解的自动注入使用 
public class RedisUtil {
    @Autowired
    private RedisTemplate<String, Object> redisTemplate;
    // 设置值
    public void set(String key, Object value) {
        redisTemplate.opsForValue().set(key, value);
    }
    // 获取值
    public Object get(String key) {
        return redisTemplate.opsForValue().get(key);
    }
    // 删除值
    public void delete(String key) {
        redisTemplate.delete(key);
    }
    // 设置值并指定过期时间
    public void setWithExpire(String key, Object value, long timeout, TimeUnit unit) {
        redisTemplate.opsForValue().set(key, value, timeout, unit);
    }
    // 操作哈希结构
    public void putHash(String key, String hashKey, Object value) {
        redisTemplate.opsForHash().put(key, hashKey, value);
    }
    public Object getHash(String key, String hashKey) {
        return redisTemplate.opsForHash().get(key, hashKey);
    }
}
```



#### 缓存的实际使用

springboot 中管理 缓存的所有注释 

#### @Cacheable    会先在 缓存中 找   找不到 就将方法体中的 返回值 存入缓存

```java
@Cacheable(value = "userCache", key = "#id")  //缓存的名称 还有 缓存的值  通过 id 找缓存的
public User getUserById(String id) {    // 模拟从数据库查询用户信息    
System.out.println("从数据库查询用户信息，用户ID：" + id);    
return new User("张三", 25); 
}
```

#### @CachePut   更新缓存

```java
@CachePut(value = "userCache", key = "#user.id")  //方法的返回值都会进缓存，更新对应的数据
```

#### @CacheEvict

```java
@CacheEvict(value = "userCache", key = "#id")   // 清除缓存
```



### 记得要更新pom 配置 缓存开启的依赖  spring-boot-starter-cache



分布式锁  多进程时可能会同时访问共享资源 ， 避免冲突 ，使用分布式锁（redis提供）



示例

```java

public class RedisDistributedLock {
    private static final long LOCK_EXPIRE_TIME = 3000; // 锁的过期时间，单位为毫秒

    @Autowired
    private StringRedisTemplate stringRedisTemplate;

    // 获取锁
    public boolean acquireLock(String lockKey, String requestId) {   
        Boolean result = stringRedisTemplate.opsForValue().setIfAbsent(lockKey, requestId, LOCK_EXPIRE_TIME, TimeUnit.MILLISECONDS);    
        return result != null && result;
    }
    
    // setIfAbsent 设置锁的键值对  键不存在则设置返回true 键存在则设置返回 false  locktime 是锁的过期时间 防止锁被长期占用 

    // 释放锁
    public void releaseLock(String lockKey, String requestId) {
        String script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end";
        stringRedisTemplate.execute(script.getBytes(), List.of(lockKey.getBytes()), requestId.getBytes());
    }
}
   // 只有 当前持有锁的客户端才能进行释放 
```



具体 分布式锁的 实际应用

```java

@Autowired
private RedisDistributedLock redisDistributedLock;

public void doSomething() {
    String lockKey = "your_lock_key";
    String requestId = UUID.randomUUID().toString();

    if (redisDistributedLock.acquireLock(lockKey, requestId)) {     //
        try {
            // 执行需要加锁的业务逻辑
            System.out.println("执行业务逻辑...");
        } finally {
            redisDistributedLock.releaseLock(lockKey, requestId);  //  两个要一样 确保 加锁还有释放锁的两个是同一个人
        }
    } else {
        System.out.println("获取锁失败，无法执行业务逻辑...");
    }
}

```



消息队列 （以后再了解吧）  具体使用 ： 就是 订阅了一个 up主  up更新了  你那边会收到 消息 



#### 总结

#### 具体场景：



商品详情页 ：

缓存应用

 经常被看到 ， 页面数据缓存 到 redis  先找 redis 找不到 再找数据库  

分布式锁应用

购买之后 需要进行  商品库存 的 修改   可能会有 同时 更改数据的时候 所以就是 锁上 自己先处理完  别人才能继续用 



### 商品页 数据缓存到 redis 

```java

@Cacheable(value = "productCache", key = "#productId")
public Product getProductById(String productId) {
  // 模拟从数据库查询商品详情
  System.out.println("从数据库查询商品详情，商品ID：" + productId);
  return new Product("商品名称", 100.0);
}

```

### 配置缓存管理器， 告诉 springboot  我要用 redis 作为 缓存管理

```java

@Configuration
@EnableCaching
public class CacheConfig {
  @Bean
  public RedisCacheManager cacheManager(RedisConnectionFactory redisConnectionFactory) {
      RedisCacheManager.RedisCacheManagerBuilder builder = RedisCacheManager.builder(redisConnectionFactory);
      return builder.build();
  }
}

```



### 封装获取锁 还有释放锁的 类

```java

public class RedisDistributedLock {
  private static final long LOCK_EXPIRE_TIME = 3000; // 锁的过期时间，单位为毫秒

  @Autowired
  private StringRedisTemplate stringRedisTemplate;

  // 获取锁
  public boolean acquireLock(String lockKey, String requestId) {
      Boolean result = stringRedisTemplate.opsForValue().setIfAbsent(lockKey, requestId, LOCK_EXPIRE_TIME, TimeUnit.MILLISECONDS);
      return result != null && result;
  }

  // 释放锁
  public void releaseLock(String lockKey, String requestId) {
      String script = "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) else return 0 end";
      stringRedisTemplate.execute(script.getBytes(), List.of(lockKey.getBytes()), requestId.getBytes());
  }
}

```



### 在修改商品库存方法中使用 分布式锁

```java

@Autowired
private RedisDistributedLock redisDistributedLock;

public void updateProductStock(String productId, int stock) {
  String lockKey = "productStockLock:" + productId;
  String requestId = UUID.randomUUID().toString();

  if (redisDistributedLock.acquireLock(lockKey, requestId)) {
      try {
          // 模拟修改商品库存
          System.out.println("修改商品库存，商品ID：" + productId + "，库存：" + stock);
      } finally {
          redisDistributedLock.releaseLock(lockKey, requestId);
      }
  } else {
      System.out.println("获取锁失败，无法修改商品库存...");
  }
}

```









































