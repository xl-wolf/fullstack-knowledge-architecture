---
name: "message-queue-best-practice"
description: "消息队列设计与实践最佳实践。涵盖Kafka、RabbitMQ、RocketMQ选型对比、使用场景、架构设计、生产问题排查等内容。"
layer: "架构层"
---

# 消息队列设计与实践

> 企业级消息队列完整指南
> 包含：选型对比、架构设计、使用场景、生产问题排查

---

## 目录

1. [消息队列概述](#一消息队列概述)
2. [主流MQ选型对比](#二主流mq选型对比)
3. [Kafka 深度解析](#三kafka-深度解析)
4. [RabbitMQ 深度解析](#四rabbitmq-深度解析)
5. [RocketMQ 深度解析](#五rocketmq-深度解析)
6. [典型应用场景](#六典型应用场景)
7. [生产问题排查](#七生产问题排查)

---

## 一、消息队列概述

### 1.1 消息队列核心作用

```
┌─────────────────────────────────────────────────────────────┐
│                   消息队列核心价值                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. 异步解耦                                                 │
│     发送方 ──► MQ ──► 接收方                                 │
│     双方无需同时在线，降低系统耦合度                          │
│                                                             │
│  2. 流量削峰                                                 │
│     突发流量 ──► MQ缓冲 ──► 平滑处理                          │
│     保护后端系统不被压垮                                     │
│                                                             │
│  3. 数据分发                                                 │
│     一份数据 ──► MQ ──► 多个消费者                            │
│     支持广播和订阅模式                                       │
│                                                             │
│  4. 最终一致性                                               │
│     本地事务 + 消息发送 = 分布式事务                          │
│     保证数据最终一致                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 消息模型

| 模型 | 说明 | 代表产品 |
|------|------|---------|
| **点对点** | 一条消息只有一个消费者 | RabbitMQ、ActiveMQ |
| **发布订阅** | 一条消息多个消费者 | Kafka、RocketMQ |
| **流式处理** | 分区有序、高吞吐 | Kafka、Pulsar |

---

## 二、主流MQ选型对比

### 2.1 产品特性对比

| 特性 | Kafka | RabbitMQ | RocketMQ | Pulsar |
|------|-------|----------|----------|--------|
| **开发语言** | Scala/Java | Erlang | Java | Java |
| **吞吐量** | 百万级/秒 | 万级/秒 | 十万级/秒 | 百万级/秒 |
| **延迟** | 毫秒级 | 微秒级 | 毫秒级 | 毫秒级 |
| **消息持久化** | ✅ | ✅ | ✅ | ✅ |
| **消息回溯** | ✅ | ❌ | ✅ | ✅ |
| **事务消息** | ❌ | ✅ | ✅ | ✅ |
| **延迟消息** | ❌ | ✅ | ✅ | ✅ |
| **死信队列** | ❌ | ✅ | ✅ | ✅ |
| **消息追踪** | 需外接 | ✅ | ✅ | ✅ |
| **社区活跃度** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐ |

### 2.2 适用场景对比

```
┌─────────────────────────────────────────────────────────────┐
│                     MQ 选型决策树                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  需要高吞吐（>10万/秒）？                                     │
│      │                                                      │
│      ├── 是 ──► 需要消息回溯？                                │
│      │           │                                           │
│      │           ├── 是 ──► Kafka ✅                         │
│      │           │                                           │
│      │           └── 否 ──► Pulsar ✅                        │
│      │                                                      │
│      └── 否 ──► 需要复杂路由？                                │
│                  │                                           │
│                  ├── 是 ──► RabbitMQ ✅                      │
│                  │                                           │
│                  └── 否 ──► 需要事务/延迟消息？                │
│                              │                               │
│                              ├── 是 ──► RocketMQ ✅          │
│                              │                               │
│                              └── 否 ──► 简单场景任意选择        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.3 企业选型建议

| 企业场景 | 推荐MQ | 理由 |
|---------|--------|------|
| **日志采集/大数据** | Kafka | 高吞吐、消息回溯 |
| **金融支付** | RabbitMQ/RocketMQ | 事务支持、低延迟 |
| **电商订单** | RocketMQ | 阿里出品、事务消息 |
| **传统企业** | RabbitMQ | 稳定、易运维 |
| **云原生** | Pulsar | 存算分离、水平扩展 |

---

## 三、Kafka 深度解析

### 3.1 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                     Kafka 架构                               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Producer 生产者                      │   │
│  │         (业务系统、日志采集、数据同步)                  │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │ Push                           │
│                           ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    Kafka Cluster                      │   │
│  │                                                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │  Broker 1   │  │  Broker 2   │  │  Broker 3   │  │   │
│  │  │             │  │             │  │             │  │   │
│  │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │  │   │
│  │  │ │Topic A  │ │  │ │Topic A  │ │  │ │Topic B  │ │  │   │
│  │  │ │- P0    │ │  │ │- P1    │ │  │ │- P0    │ │  │   │
│  │  │ │- P1    │ │  │ │- P2    │ │  │ │- P1    │ │  │   │
│  │  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │  │   │
│  │  │             │  │             │  │             │  │   │
│  │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │  │   │
│  │  │ │Topic B  │ │  │ │Topic C  │ │  │ │Topic C  │ │  │   │
│  │  │ │- P2    │ │  │ │- P0    │ │  │ │- P2    │ │  │   │
│  │  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │                                                       │   │
│  │  ZooKeeper / KRaft (元数据管理)                        │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │ Pull                           │
│                           ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Consumer 消费者                      │   │
│  │         (实时计算、数据仓库、业务处理)                  │   │
│  │                                                       │   │
│  │  Consumer Group A: [C1, C2, C3]  负载均衡消费         │   │
│  │  Consumer Group B: [C4]          独立消费             │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 核心概念

| 概念 | 说明 | 类比 |
|------|------|------|
| **Topic** | 消息主题，逻辑上的消息分类 | 数据库表 |
| **Partition** | 分区，Topic的物理分片 | 表的分区 |
| **Broker** | Kafka服务器节点 | MySQL实例 |
| **Producer** | 消息生产者 | 写入客户端 |
| **Consumer** | 消息消费者 | 读取客户端 |
| **Consumer Group** | 消费者组，组内负载均衡 | 消费集群 |
| **Offset** | 消息在分区中的位置 | 游标/指针 |
| **Replication** | 分区副本，保证高可用 | 主从复制 |

### 3.3 分区与副本机制

```
Topic: order-topic (3分区，2副本)

┌─────────────────────────────────────────────────────────────┐
│  Partition 0          Partition 1          Partition 2     │
│                                                             │
│  ┌─────────┐          ┌─────────┐          ┌─────────┐    │
│  │ Leader  │          │ Leader  │          │ Leader  │    │
│  │Broker-1 │          │Broker-2 │          │Broker-3 │    │
│  │ [0-99]  │          │ [0-99]  │          │ [0-99]  │    │
│  └────┬────┘          └────┬────┘          └────┬────┘    │
│       │                    │                    │          │
│       │ Replication        │ Replication        │          │
│       ▼                    ▼                    ▼          │
│  ┌─────────┐          ┌─────────┐          ┌─────────┐    │
│  │ Follower│          │ Follower│          │ Follower│    │
│  │Broker-2 │          │Broker-3 │          │Broker-1 │    │
│  └─────────┘          └─────────┘          └─────────┘    │
│                                                             │
│  写入：Leader接收，Follower同步                              │
│  读取：默认从Leader读，可配置从Follower读                     │
│  故障：Follower晋升Leader                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 3.4 生产者配置

```java
// Kafka Producer 配置
Properties props = new Properties();

// 基础配置
props.put("bootstrap.servers", "kafka1:9092,kafka2:9092,kafka3:9092");
props.put("key.serializer", "org.apache.kafka.common.serialization.StringSerializer");
props.put("value.serializer", "org.apache.kafka.common.serialization.StringSerializer");

// 可靠性配置
props.put("acks", "all");                    // 所有副本确认
props.put("retries", 3);                      // 发送失败重试
props.put("enable.idempotence", true);        // 幂等性，防重复

// 性能配置
props.put("batch.size", 16384);               // 批量大小16KB
props.put("linger.ms", 5);                    // 批量等待5ms
props.put("compression.type", "lz4");         // 压缩算法
props.put("buffer.memory", 33554432);         // 缓冲区32MB

// 创建生产者
KafkaProducer<String, String> producer = new KafkaProducer<>(props);

// 发送消息
ProducerRecord<String, String> record = new ProducerRecord<>(
    "order-topic",      // topic
    "order-1001",       // key (用于分区)
    "{\"orderId\":1001,\"amount\":99.99}"  // value
);

// 异步发送
producer.send(record, (metadata, exception) -> {
    if (exception == null) {
        System.out.printf("Sent to partition=%d, offset=%d%n",
            metadata.partition(), metadata.offset());
    } else {
        exception.printStackTrace();
    }
});

// 关闭生产者
producer.close();
```

### 3.5 消费者配置

```java
// Kafka Consumer 配置
Properties props = new Properties();

// 基础配置
props.put("bootstrap.servers", "kafka1:9092,kafka2:9092,kafka3:9092");
props.put("group.id", "order-consumer-group");  // 消费者组
props.put("key.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");
props.put("value.deserializer", "org.apache.kafka.common.serialization.StringDeserializer");

// 消费配置
props.put("auto.offset.reset", "earliest");     // 从头消费 / latest从最新
props.put("enable.auto.commit", "false");       // 手动提交offset
props.put("max.poll.records", 500);             // 每次拉取500条
props.put("max.poll.interval.ms", 300000);      // 消费超时5分钟

// 创建消费者
KafkaConsumer<String, String> consumer = new KafkaConsumer<>(props);

// 订阅Topic
consumer.subscribe(Arrays.asList("order-topic"));

// 消费消息
try {
    while (true) {
        ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(100));
        
        for (ConsumerRecord<String, String> record : records) {
            System.out.printf("partition=%d, offset=%d, key=%s, value=%s%n",
                record.partition(), record.offset(), record.key(), record.value());
            
            // 处理业务逻辑
            processOrder(record.value());
        }
        
        // 手动同步提交offset
        consumer.commitSync();
    }
} finally {
    consumer.close();
}
```

### 3.6 K8s 部署配置

```yaml
# Kafka StatefulSet
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: kafka
  namespace: middleware
spec:
  serviceName: kafka
  replicas: 3
  selector:
    matchLabels:
      app: kafka
  template:
    metadata:
      labels:
        app: kafka
    spec:
      containers:
        - name: kafka
          image: confluentinc/cp-kafka:7.5.0
          ports:
            - containerPort: 9092
          env:
            - name: KAFKA_BROKER_ID
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: KAFKA_ZOOKEEPER_CONNECT
              value: "zookeeper:2181"
            - name: KAFKA_ADVERTISED_LISTENERS
              value: "PLAINTEXT://$(POD_NAME).kafka.middleware.svc.cluster.local:9092"
            - name: KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR
              value: "3"
            - name: KAFKA_DEFAULT_REPLICATION_FACTOR
              value: "3"
            - name: KAFKA_MIN_INSYNC_REPLICAS
              value: "2"
          volumeMounts:
            - name: data
              mountPath: /var/lib/kafka/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        storageClassName: ceph-rbd
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 500Gi
```

---

## 四、RabbitMQ 深度解析

### 4.1 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                   RabbitMQ 架构                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Producer 生产者                      │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                │
│                           ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                 RabbitMQ Cluster                      │   │
│  │                                                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │   Node 1    │  │   Node 2    │  │   Node 3    │  │   │
│  │  │  (Disc)     │  │  (Disc)     │  │  (RAM)      │  │   │
│  │  │             │  │             │  │             │  │   │
│  │  │ ┌─────────┐ │  │ ┌─────────┐ │  │ ┌─────────┐ │  │   │
│  │  │ │Exchange │ │  │ │Exchange │ │  │ │Exchange │ │  │   │
│  │  │ │- direct │ │  │ │- topic  │ │  │ │- fanout │ │  │   │
│  │  │ │- topic  │ │  │ │- headers│ │  │ │         │ │  │   │
│  │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │  │   │
│  │  │      │      │  │      │      │  │      │      │  │   │
│  │  │ ┌────┴────┐ │  │ ┌────┴────┐ │  │ ┌────┴────┐ │  │   │
│  │  │ │ Queue   │ │  │ │ Queue   │ │  │ │ Queue   │ │  │   │
│  │  │ │(Mirror) │ │  │ │(Mirror) │ │  │ │(Mirror) │ │  │   │
│  │  │ └────┬────┘ │  │ └────┬────┘ │  │ └────┬────┘ │  │   │
│  │  │      │      │  │      │      │  │      │      │  │   │
│  │  │ ┌────┴────┐ │  │ ┌────┴────┐ │  │ ┌────┴────┐ │  │   │
│  │  │ │Consumer │ │  │ │Consumer │ │  │ │Consumer │ │  │   │
│  │  │ └─────────┘ │  │ └─────────┘ │  │ └─────────┘ │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │                                                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 Exchange 类型

| 类型 | 说明 | 使用场景 |
|------|------|---------|
| **Direct** | 精确匹配routing key | 点对点消息 |
| **Topic** | 模式匹配routing key | 发布订阅 |
| **Fanout** | 广播到所有队列 | 广播通知 |
| **Headers** | 根据header匹配 | 复杂路由 |

### 4.3 核心特性

```java
// Spring AMQP 配置
@Configuration
public class RabbitConfig {
    
    // 声明交换机
    @Bean
    public DirectExchange orderExchange() {
        return new DirectExchange("order.exchange");
    }
    
    // 声明队列
    @Bean
    public Queue orderQueue() {
        return QueueBuilder.durable("order.queue")
            .withArgument("x-dead-letter-exchange", "order.dlx.exchange")
            .withArgument("x-dead-letter-routing-key", "order.dlx.key")
            .withArgument("x-message-ttl", 60000)  // 消息TTL 60秒
            .withArgument("x-max-length", 10000)   // 队列最大长度
            .build();
    }
    
    // 绑定队列到交换机
    @Bean
    public Binding orderBinding() {
        return BindingBuilder
            .bind(orderQueue())
            .to(orderExchange())
            .with("order.create");
    }
    
    // 生产者
    @Autowired
    private RabbitTemplate rabbitTemplate;
    
    public void sendOrder(Order order) {
        rabbitTemplate.convertAndSend(
            "order.exchange",
            "order.create",
            order,
            message -> {
                message.getMessageProperties().setDeliveryMode(MessageDeliveryMode.PERSISTENT);
                message.getMessageProperties().setMessageId(UUID.randomUUID().toString());
                return message;
            }
        );
    }
    
    // 消费者
    @RabbitListener(queues = "order.queue")
    public void handleOrder(Order order, Channel channel, Message message) throws IOException {
        try {
            // 处理订单
            processOrder(order);
            
            // 手动确认
            channel.basicAck(message.getMessageProperties().getDeliveryTag(), false);
        } catch (Exception e) {
            // 拒绝消息，进入死信队列
            channel.basicNack(message.getMessageProperties().getDeliveryTag(), false, false);
        }
    }
}
```

---

## 五、RocketMQ 深度解析

### 5.1 架构设计

```
┌─────────────────────────────────────────────────────────────┐
│                   RocketMQ 架构                              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Producer 生产者                      │   │
│  │         (普通消息、顺序消息、延迟消息、事务消息)         │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                │
│                           ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              NameServer 路由中心                      │   │
│  │         (无状态集群，Broker注册与发现)                  │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                │
│                           ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                 Broker 消息存储                       │   │
│  │                                                       │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │ Master 1    │  │ Master 2    │  │ Master 3    │  │   │
│  │  │  - Topic A  │  │  - Topic B  │  │  - Topic C  │  │   │
│  │  │  - Queue 0-3│  │  - Queue 0-3│  │  - Queue 0-3│  │   │
│  │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  │   │
│  │         │ Sync           │ Sync           │ Sync    │   │
│  │         ▼                ▼                ▼         │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │ Slave 1     │  │ Slave 2     │  │ Slave 3     │  │   │
│  │  │  (同步复制)  │  │  (同步复制)  │  │  (同步复制)  │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │                                                       │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                │
│                           ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Consumer 消费者                      │   │
│  │         (集群消费、广播消费、顺序消费)                  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 核心特性

| 特性 | 说明 | 优势 |
|------|------|------|
| **事务消息** | 两阶段提交保证最终一致性 | 分布式事务 |
| **延迟消息** | 指定时间后消费 | 定时任务 |
| **顺序消息** | 全局/分区顺序 | 有序处理 |
| **消息过滤** | Tag过滤、SQL过滤 | 减少网络传输 |
| **消息轨迹** | 消息全链路追踪 | 问题排查 |
| **死信队列** | 消费失败进入DLQ | 异常处理 |

### 5.3 事务消息实现

```java
// RocketMQ 事务消息
@Service
public class OrderTransactionService {
    
    @Autowired
    private RocketMQTemplate rocketMQTemplate;
    
    @Autowired
    private OrderService orderService;
    
    /**
     * 创建订单（事务消息）
     */
    public void createOrderWithTransaction(Order order) {
        // 发送事务消息
        TransactionSendResult result = rocketMQTemplate.sendMessageInTransaction(
            "order-topic",
            MessageBuilder.withPayload(order)
                .setHeader("orderId", order.getId())
                .build(),
            order  // 本地事务参数
        );
        
        if (!result.getLocalTransactionState().equals(LocalTransactionState.COMMIT_MESSAGE)) {
            throw new BizException("订单创建失败");
        }
    }
    
    /**
     * 本地事务执行
     */
    @RocketMQTransactionListener
    class OrderTransactionListener implements RocketMQLocalTransactionListener {
        
        @Override
        public RocketMQLocalTransactionState executeLocalTransaction(Message msg, Object arg) {
            try {
                Order order = (Order) arg;
                // 执行本地事务：创建订单
                orderService.createOrder(order);
                return RocketMQLocalTransactionState.COMMIT_MESSAGE;
            } catch (Exception e) {
                return RocketMQLocalTransactionState.ROLLBACK_MESSAGE;
            }
        }
        
        @Override
        public RocketMQLocalTransactionState checkLocalTransaction(Message msg) {
            // 回查本地事务状态
            String orderId = msg.getHeaders().get("orderId", String.class);
            Order order = orderService.getOrder(orderId);
            if (order != null) {
                return RocketMQLocalTransactionState.COMMIT_MESSAGE;
            }
            return RocketMQLocalTransactionState.ROLLBACK_MESSAGE;
        }
    }
}
```

---

## 六、典型应用场景

### 6.1 场景对比表

| 场景 | 推荐MQ | 实现方案 | 关键点 |
|------|--------|---------|--------|
| **订单超时取消** | RocketMQ/RabbitMQ | 延迟消息 | 30分钟未支付自动取消 |
| **秒杀削峰** | Kafka/RocketMQ | 队列缓冲+限流 | 保护数据库 |
| **分布式事务** | RocketMQ | 事务消息 | 最终一致性 |
| **日志采集** | Kafka | 高吞吐写入 | ELK分析 |
| **实时通知** | RabbitMQ | WebSocket推送 | 低延迟 |
| **数据同步** | Kafka | Canal+Kafka | MySQL→ES |

### 6.2 订单超时取消实现

```java
// RocketMQ 延迟消息实现订单超时取消
@Service
public class OrderDelayService {
    
    @Autowired
    private RocketMQTemplate rocketMQTemplate;
    
    /**
     * 创建订单时发送延迟消息
     */
    public void createOrder(Order order) {
        // 保存订单（状态：待支付）
        orderService.save(order);
        
        // 发送延迟消息（30分钟后消费）
        SendResult result = rocketMQTemplate.syncSendDelayTimeSeconds(
            "order-cancel-topic",
            MessageBuilder.withPayload(order.getId()).build(),
            30 * 60  // 30分钟
        );
    }
    
    /**
     * 延迟消息消费
     */
    @RocketMQMessageListener(
        topic = "order-cancel-topic",
        consumerGroup = "order-cancel-consumer"
    )
    class OrderCancelConsumer implements RocketMQListener<String> {
        
        @Override
        public void onMessage(String orderId) {
            Order order = orderService.getOrder(orderId);
            
            // 检查订单状态
            if (order.getStatus() == OrderStatus.PENDING_PAY) {
                // 取消订单
                orderService.cancelOrder(orderId);
                // 恢复库存
                stockService.restore(order.getSkuId(), order.getQuantity());
                log.info("订单 {} 超时未支付，已自动取消", orderId);
            }
        }
    }
}
```

---

## 七、生产问题排查

### 7.1 常见问题速查表

| 问题 | 可能原因 | 解决方案 |
|------|---------|---------|
| **消息丢失** | 异步发送未确认、消费异常 | 同步发送/事务消息、手动ack |
| **消息重复** | 网络抖动、消费超时 | 幂等设计、唯一ID去重 |
| **消息积压** | 消费速度慢、分区不均 | 扩容消费者、增加分区 |
| **消费延迟** | 单线程消费、处理慢 | 多线程消费、异步处理 |
| **顺序错乱** | 多分区、重平衡 | 单分区或分区键 |

### 7.2 消息不丢失方案

```
┌─────────────────────────────────────────────────────────────┐
│                   消息不丢失方案                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  生产者                                                     │
│  ├── 同步发送 + 失败重试                                     │
│  ├── 开启消息持久化（deliveryMode=PERSISTENT）               │
│  └── Kafka: acks=all + enable.idempotence=true              │
│                                                             │
│  Broker                                                     │
│  ├── 多副本机制（Replication >= 2）                          │
│  ├── 刷盘策略：同步刷盘（性能换可靠）                         │
│  └── 最小同步副本：min.insync.replicas >= 2                 │
│                                                             │
│  消费者                                                     │
│  ├── 手动确认（manual ack）                                  │
│  ├── 先处理业务，再提交offset                                │
│  └── 消费失败进入死信队列，人工处理                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 7.3 消息幂等设计

```java
// 消息幂等消费
@Service
public class IdempotentConsumer {
    
    @Autowired
    private StringRedisTemplate redisTemplate;
    
    @KafkaListener(topics = "order-topic")
    public void consume(ConsumerRecord<String, String> record) {
        String messageId = record.key();  // 消息唯一ID
        
        // 1. 幂等校验
        String key = "mq:consumed:" + messageId;
        Boolean success = redisTemplate.opsForValue()
            .setIfAbsent(key, "1", 24, TimeUnit.HOURS);
        
        if (!success) {
            log.warn("消息 {} 已消费，跳过", messageId);
            return;  // 已消费，直接返回
        }
        
        try {
            // 2. 业务处理
            Order order = JSON.parseObject(record.value(), Order.class);
            processOrder(order);
            
        } catch (Exception e) {
            // 3. 消费失败，删除幂等标记，允许重试
            redisTemplate.delete(key);
            throw e;
        }
    }
}
```

---

**文档结束**
