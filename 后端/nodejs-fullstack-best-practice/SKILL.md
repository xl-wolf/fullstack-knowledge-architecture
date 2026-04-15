---
name: "nodejs-fullstack-best-practice"
description: "Node.js全栈开发最佳实践。涵盖NestJS企业级架构、TypeScript、数据库集成、微服务、性能优化、部署运维等核心内容。"
layer: "架构层"
---

# Node.js 全栈开发最佳实践

> 基于 NestJS 的企业级全栈开发指南
> 包含：架构设计、数据库集成、微服务、性能优化、部署运维

---

## 目录

1. [Node.js 技术栈选型](#一nodejs-技术栈选型)
2. [NestJS 核心架构](#二nestjs-核心架构)
3. [数据库集成](#三数据库集成)
4. [微服务架构](#四微服务架构)
5. [性能优化](#五性能优化)
6. [测试策略](#六测试策略)
7. [部署与运维](#七部署与运维)

---

## 一、Node.js 技术栈选型

### 1.1 全栈技术栈

```
┌─────────────────────────────────────────────────────────────┐
│                   Node.js 全栈技术栈                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  前端层 (Frontend)                                           │
│  ├── 框架: React / Vue / Next.js / Nuxt.js                  │
│  ├── 状态: Zustand / Pinia / Redux                          │
│  ├── UI库: Ant Design / Element Plus / Tailwind             │
│  └── 构建: Vite / Webpack                                   │
│                                                             │
│  BFF层 (Backend for Frontend)                                │
│  ├── 框架: NestJS / Express / Fastify                       │
│  ├── 语言: TypeScript                                       │
│  ├── API: REST / GraphQL / tRPC                             │
│  └── 文档: Swagger / OpenAPI                                │
│                                                             │
│  服务层 (Microservices)                                      │
│  ├── 框架: NestJS Microservices                             │
│  ├── 通信: gRPC / RabbitMQ / Kafka                          │
│  ├── 缓存: Redis / ioredis                                  │
│  └── 搜索: Elasticsearch                                    │
│                                                             │
│  数据层 (Data Layer)                                         │
│  ├── ORM: Prisma / TypeORM / Sequelize                      │
│  ├── 数据库: PostgreSQL / MySQL / MongoDB                   │
│  └── 连接池: pg-pool / generic-pool                         │
│                                                             │
│  基础设施 (Infrastructure)                                   │
│  ├── 容器: Docker / Kubernetes                              │
│  ├── 监控: Prometheus + Grafana                             │
│  ├── 日志: Winston / Pino + ELK                             │
│  └── CI/CD: GitLab CI / GitHub Actions                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 框架对比

| 框架 | 特点 | 适用场景 | 学习曲线 |
|------|------|---------|---------|
| **NestJS** | 企业级、模块化、TypeScript原生 | 大型项目、微服务 | 中等 |
| **Express** | 轻量、灵活、生态丰富 | 中小型项目、API服务 | 低 |
| **Fastify** | 高性能、低开销、Schema验证 | 高性能API、实时应用 | 低 |
| **Koa** | 洋葱模型、async/await友好 | 中间件开发、轻量服务 | 中等 |

---

## 二、NestJS 核心架构

### 2.1 项目结构

```
src/
├── main.ts                    # 应用入口
├── app.module.ts              # 根模块
├── config/                    # 配置管理
│   ├── database.config.ts
│   ├── redis.config.ts
│   └── app.config.ts
├── common/                    # 公共模块
│   ├── decorators/            # 自定义装饰器
│   ├── filters/               # 异常过滤器
│   ├── guards/                # 守卫
│   ├── interceptors/          # 拦截器
│   ├── pipes/                 # 管道
│   └── utils/                 # 工具函数
├── modules/                   # 业务模块
│   ├── user/
│   │   ├── user.module.ts
│   │   ├── user.controller.ts
│   │   ├── user.service.ts
│   │   ├── user.repository.ts
│   │   ├── dto/
│   │   │   ├── create-user.dto.ts
│   │   │   └── update-user.dto.ts
│   │   └── entities/
│   │       └── user.entity.ts
│   ├── order/
│   └── product/
├── shared/                    # 共享模块
│   ├── database/
│   ├── redis/
│   └── logger/
└── jobs/                      # 定时任务
    └── cleanup.job.ts
```

### 2.2 核心模块配置

```typescript
// app.module.ts
import { Module, ValidationPipe } from '@nestjs/common';
import { ConfigModule, ConfigService } from '@nestjs/config';
import { TypeOrmModule } from '@nestjs/typeorm';
import { RedisModule } from '@nestjs-modules/ioredis';
import { ThrottlerModule } from '@nestjs/throttler';
import { APP_PIPE, APP_FILTER, APP_INTERCEPTOR, APP_GUARD } from '@nestjs/core';

import { UserModule } from './modules/user/user.module';
import { OrderModule } from './modules/order/order.module';
import { AllExceptionsFilter } from './common/filters/all-exceptions.filter';
import { TransformInterceptor } from './common/interceptors/transform.interceptor';
import { JwtAuthGuard } from './common/guards/jwt-auth.guard';

@Module({
  imports: [
    // 配置模块
    ConfigModule.forRoot({
      isGlobal: true,
      envFilePath: `.env.${process.env.NODE_ENV || 'development'}`,
      load: [databaseConfig, redisConfig, appConfig],
    }),
    
    // 数据库模块
    TypeOrmModule.forRootAsync({
      imports: [ConfigModule],
      useFactory: (config: ConfigService) => ({
        type: 'postgres',
        host: config.get('database.host'),
        port: config.get('database.port'),
        username: config.get('database.username'),
        password: config.get('database.password'),
        database: config.get('database.database'),
        entities: [__dirname + '/**/*.entity{.ts,.js}'],
        synchronize: process.env.NODE_ENV !== 'production',
        logging: process.env.NODE_ENV === 'development',
        poolSize: 20,
        extra: {
          maxWaitingClients: 10,
          connectionTimeoutMillis: 5000,
        },
      }),
      inject: [ConfigService],
    }),
    
    // Redis模块
    RedisModule.forRootAsync({
      imports: [ConfigModule],
      useFactory: (config: ConfigService) => ({
        type: 'single',
        url: config.get('redis.url'),
        options: {
          maxRetriesPerRequest: 3,
          enableReadyCheck: true,
        },
      }),
      inject: [ConfigService],
    }),
    
    // 限流模块
    ThrottlerModule.forRootAsync({
      imports: [ConfigModule],
      useFactory: (config: ConfigService) => ({
        ttl: 60,
        limit: config.get('throttle.limit', 100),
      }),
      inject: [ConfigService],
    }),
    
    // 业务模块
    UserModule,
    OrderModule,
  ],
  providers: [
    // 全局管道 - 参数校验
    {
      provide: APP_PIPE,
      useFactory: () =>
        new ValidationPipe({
          whitelist: true,           // 过滤未定义属性
          forbidNonWhitelisted: true, // 禁止未定义属性
          transform: true,           // 自动转换类型
          transformOptions: {
            enableImplicitConversion: true,
          },
        }),
    },
    // 全局过滤器 - 异常处理
    {
      provide: APP_FILTER,
      useClass: AllExceptionsFilter,
    },
    // 全局拦截器 - 响应转换
    {
      provide: APP_INTERCEPTOR,
      useClass: TransformInterceptor,
    },
    // 全局守卫 - JWT认证
    {
      provide: APP_GUARD,
      useClass: JwtAuthGuard,
    },
  ],
})
export class AppModule {}
```

### 2.3 控制器设计

```typescript
// user.controller.ts
import {
  Controller,
  Get,
  Post,
  Put,
  Delete,
  Body,
  Param,
  Query,
  ParseIntPipe,
  HttpCode,
  HttpStatus,
  Version,
} from '@nestjs/common';
import { ApiTags, ApiOperation, ApiResponse, ApiBearerAuth } from '@nestjs/swagger';
import { Throttle } from '@nestjs/throttler';

import { UserService } from './user.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { QueryUserDto } from './dto/query-user.dto';
import { User } from './entities/user.entity';
import { Public } from '../../common/decorators/public.decorator';
import { CurrentUser } from '../../common/decorators/current-user.decorator';
import { Roles } from '../../common/decorators/roles.decorator';

@ApiTags('用户管理')
@ApiBearerAuth()
@Controller({
  path: 'users',
  version: '1',
})
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Post()
  @ApiOperation({ summary: '创建用户' })
  @ApiResponse({ status: 201, description: '创建成功', type: User })
  @ApiResponse({ status: 400, description: '参数错误' })
  @ApiResponse({ status: 409, description: '用户已存在' })
  @Roles('admin')
  async create(@Body() createUserDto: CreateUserDto): Promise<User> {
    return this.userService.create(createUserDto);
  }

  @Get()
  @ApiOperation({ summary: '查询用户列表' })
  @ApiResponse({ status: 200, description: '查询成功' })
  @Throttle(10, 60)  // 每分钟10次
  async findAll(@Query() query: QueryUserDto) {
    return this.userService.findAll(query);
  }

  @Get(':id')
  @ApiOperation({ summary: '查询用户详情' })
  @ApiResponse({ status: 200, description: '查询成功', type: User })
  @ApiResponse({ status: 404, description: '用户不存在' })
  async findOne(@Param('id', ParseIntPipe) id: number): Promise<User> {
    return this.userService.findOne(id);
  }

  @Put(':id')
  @ApiOperation({ summary: '更新用户' })
  @HttpCode(HttpStatus.NO_CONTENT)
  async update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateUserDto: UpdateUserDto,
    @CurrentUser() currentUser: User,
  ): Promise<void> {
    // 只能更新自己的信息（除非是管理员）
    if (currentUser.id !== id && !currentUser.isAdmin) {
      throw new ForbiddenException('无权操作');
    }
    await this.userService.update(id, updateUserDto);
  }

  @Delete(':id')
  @ApiOperation({ summary: '删除用户' })
  @HttpCode(HttpStatus.NO_CONTENT)
  @Roles('admin')
  async remove(@Param('id', ParseIntPipe) id: number): Promise<void> {
    await this.userService.remove(id);
  }

  @Post('login')
  @Public()  // 公开接口，不需要JWT
  @ApiOperation({ summary: '用户登录' })
  @Throttle(5, 300)  // 5分钟5次
  async login(@Body() loginDto: LoginDto) {
    return this.userService.login(loginDto);
  }
}
```

### 2.4 服务层设计

```typescript
// user.service.ts
import {
  Injectable,
  NotFoundException,
  ConflictException,
  Inject,
} from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { InjectRedis } from '@nestjs-modules/ioredis';
import Redis from 'ioredis';
import { CACHE_MANAGER } from '@nestjs/cache-manager';
import { Cache } from 'cache-manager';

import { User } from './entities/user.entity';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { QueryUserDto } from './dto/query-user.dto';
import { PasswordService } from '../../shared/services/password.service';
import { LoggerService } from '../../shared/services/logger.service';

@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User)
    private userRepository: Repository<User>,
    @InjectRedis()
    private readonly redis: Redis,
    @Inject(CACHE_MANAGER)
    private cacheManager: Cache,
    private passwordService: PasswordService,
    private logger: LoggerService,
  ) {}

  async create(createUserDto: CreateUserDto): Promise<User> {
    // 检查用户是否存在
    const existingUser = await this.userRepository.findOne({
      where: { email: createUserDto.email },
    });
    
    if (existingUser) {
      throw new ConflictException('用户邮箱已存在');
    }

    // 密码加密
    const hashedPassword = await this.passwordService.hash(
      createUserDto.password,
    );

    // 创建用户
    const user = this.userRepository.create({
      ...createUserDto,
      password: hashedPassword,
    });

    const savedUser = await this.userRepository.save(user);
    
    this.logger.log(`用户创建成功: ${savedUser.email}`, 'UserService');
    
    return savedUser;
  }

  async findAll(query: QueryUserDto) {
    const cacheKey = `users:list:${JSON.stringify(query)}`;
    
    // 尝试从缓存获取
    const cached = await this.cacheManager.get(cacheKey);
    if (cached) {
      return cached;
    }

    const { page = 1, limit = 10, keyword, status } = query;
    
    const qb = this.userRepository.createQueryBuilder('user');
    
    if (keyword) {
      qb.where(
        '(user.email LIKE :keyword OR user.name LIKE :keyword)',
        { keyword: `%${keyword}%` },
      );
    }
    
    if (status) {
      qb.andWhere('user.status = :status', { status });
    }
    
    const [data, total] = await qb
      .skip((page - 1) * limit)
      .take(limit)
      .orderBy('user.createdAt', 'DESC')
      .getManyAndCount();

    const result = {
      data,
      meta: {
        total,
        page,
        limit,
        totalPages: Math.ceil(total / limit),
      },
    };

    // 缓存结果
    await this.cacheManager.set(cacheKey, result, 60000); // 1分钟

    return result;
  }

  async findOne(id: number): Promise<User> {
    const cacheKey = `user:${id}`;
    
    // 尝试从Redis获取
    const cached = await this.redis.get(cacheKey);
    if (cached) {
      return JSON.parse(cached);
    }

    const user = await this.userRepository.findOne({
      where: { id },
      relations: ['orders'],
    });

    if (!user) {
      throw new NotFoundException('用户不存在');
    }

    // 写入Redis缓存
    await this.redis.setex(cacheKey, 300, JSON.stringify(user)); // 5分钟

    return user;
  }

  async update(id: number, updateUserDto: UpdateUserDto): Promise<void> {
    const user = await this.findOne(id);
    
    Object.assign(user, updateUserDto);
    await this.userRepository.save(user);

    // 清除缓存
    await this.redis.del(`user:${id}`);
    await this.cacheManager.reset();
  }

  async remove(id: number): Promise<void> {
    const result = await this.userRepository.delete(id);
    
    if (result.affected === 0) {
      throw new NotFoundException('用户不存在');
    }

    // 清除缓存
    await this.redis.del(`user:${id}`);
  }
}
```

---

## 三、数据库集成

### 3.1 Prisma ORM 配置

```typescript
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        Int      @id @default(autoincrement())
  email     String   @unique
  password  String
  name      String?
  role      Role     @default(USER)
  status    Status   @default(ACTIVE)
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")
  
  orders    Order[]
  
  @@map("users")
}

model Order {
  id          Int         @id @default(autoincrement())
  orderNo     String      @unique @map("order_no")
  userId      Int         @map("user_id")
  amount      Decimal     @db.Decimal(10, 2)
  status      OrderStatus @default(PENDING)
  createdAt   DateTime    @default(now()) @map("created_at")
  
  user        User        @relation(fields: [userId], references: [id])
  items       OrderItem[]
  
  @@map("orders")
}

model OrderItem {
  id        Int     @id @default(autoincrement())
  orderId   Int     @map("order_id")
  productId Int     @map("product_id")
  quantity  Int
  price     Decimal @db.Decimal(10, 2)
  
  order     Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  
  @@map("order_items")
}

enum Role {
  USER
  ADMIN
}

enum Status {
  ACTIVE
  INACTIVE
  SUSPENDED
}

enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  COMPLETED
  CANCELLED
}
```

```typescript
// prisma/prisma.service.ts
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService
  extends PrismaClient
  implements OnModuleInit, OnModuleDestroy
{
  constructor() {
    super({
      log:
        process.env.NODE_ENV === 'development'
          ? ['query', 'info', 'warn', 'error']
          : ['error'],
    });
  }

  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect();
  }

  async cleanDatabase() {
    if (process.env.NODE_ENV === 'production') return;
    
    const models = Reflect.ownKeys(this).filter(
      (key) => typeof key === 'string' && !key.startsWith('_') && !key.startsWith('$'),
    );

    return Promise.all(
      models.map((modelKey) => this[modelKey].deleteMany()),
    );
  }
}
```

### 3.2 事务处理

```typescript
// 事务服务
@Injectable()
export class OrderService {
  constructor(private prisma: PrismaService) {}

  async createOrder(userId: number, items: CreateOrderItemDto[]) {
    // 计算总金额
    const totalAmount = items.reduce(
      (sum, item) => sum + item.price * item.quantity,
      0,
    );

    // 使用事务
    const order = await this.prisma.$transaction(async (tx) => {
      // 1. 创建订单
      const newOrder = await tx.order.create({
        data: {
          orderNo: generateOrderNo(),
          userId,
          amount: totalAmount,
          status: 'PENDING',
        },
      });

      // 2. 创建订单项
      await tx.orderItem.createMany({
        data: items.map((item) => ({
          orderId: newOrder.id,
          productId: item.productId,
          quantity: item.quantity,
          price: item.price,
        })),
      });

      // 3. 扣减库存
      for (const item of items) {
        const product = await tx.product.update({
          where: { id: item.productId },
          data: {
            stock: {
              decrement: item.quantity,
            },
          },
        });

        if (product.stock < 0) {
          throw new Error(`商品 ${item.productId} 库存不足`);
        }
      }

      return newOrder;
    }, {
      isolationLevel: Prisma.TransactionIsolationLevel.Serializable,
      maxWait: 5000,
      timeout: 10000,
    });

    return order;
  }
}
```

---

## 四、微服务架构

### 4.1 微服务通信

```typescript
// TCP 微服务通信
// main.ts (微服务入口)
import { NestFactory } from '@nestjs/core';
import { Transport, MicroserviceOptions } from '@nestjs/microservices';

async function bootstrap() {
  const app = await NestFactory.createMicroservice<MicroserviceOptions>(
    AppModule,
    {
      transport: Transport.TCP,
      options: {
        host: '0.0.0.0',
        port: 3001,
      },
    },
  );
  
  await app.listen();
}
bootstrap();

// 微服务控制器
@Controller()
export class UserMicroserviceController {
  @MessagePattern({ cmd: 'get_user' })
  async getUser(@Payload() data: { userId: number }): Promise<User> {
    return this.userService.findOne(data.userId);
  }

  @MessagePattern({ cmd: 'create_user' })
  async createUser(@Payload() data: CreateUserDto): Promise<User> {
    return this.userService.create(data);
  }

  @EventPattern('user_updated')
  async handleUserUpdated(@Payload() data: UserUpdatedEvent) {
    // 处理事件
    this.logger.log(`用户 ${data.userId} 已更新`);
  }
}

// 客户端调用
@Injectable()
export class OrderService {
  constructor(
    @Inject('USER_SERVICE') private userClient: ClientProxy,
  ) {}

  async createOrder(userId: number, items: OrderItem[]) {
    // 调用用户服务
    const user = await this.userClient
      .send({ cmd: 'get_user' }, { userId })
      .toPromise();

    if (!user) {
      throw new NotFoundException('用户不存在');
    }

    // 创建订单...
  }
}
```

### 4.2 gRPC 通信

```protobuf
// proto/user.proto
syntax = "proto3";

package user;

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(ListUsersRequest) returns (ListUsersResponse);
}

message GetUserRequest {
  int32 id = 1;
}

message User {
  int32 id = 1;
  string email = 2;
  string name = 3;
}

message ListUsersRequest {
  int32 page = 1;
  int32 limit = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  int32 total = 2;
}
```

```typescript
// gRPC 服务端
@GrpcService('UserService')
export class UserGrpcController implements UserServiceController {
  constructor(private userService: UserService) {}

  @GrpcMethod('UserService')
  async getUser(request: GetUserRequest): Promise<User> {
    const user = await this.userService.findOne(request.id);
    return {
      id: user.id,
      email: user.email,
      name: user.name,
    };
  }
}

// gRPC 客户端
@Injectable()
export class UserGrpcClient {
  private userService: UserServiceClient;

  constructor(@Inject('USER_PACKAGE') private client: ClientGrpc) {}

  onModuleInit() {
    this.userService = this.client.getService<UserServiceClient>('UserService');
  }

  async getUser(id: number): Promise<User> {
    return this.userService.getUser({ id }).toPromise();
  }
}
```

---

## 五、性能优化

### 5.1 缓存策略

```typescript
// 多级缓存服务
@Injectable()
export class CacheService {
  constructor(
    @Inject(CACHE_MANAGER) private cacheManager: Cache,
    @InjectRedis() private redis: Redis,
  ) {}

  async get<T>(key: string): Promise<T | null> {
    // L1: 本地缓存 (Node Cache)
    const localValue = this.cacheManager.get<T>(key);
    if (localValue) {
      return localValue;
    }

    // L2: Redis缓存
    const redisValue = await this.redis.get(key);
    if (redisValue) {
      const parsed = JSON.parse(redisValue);
      // 回填本地缓存
      await this.cacheManager.set(key, parsed, 60000);
      return parsed;
    }

    return null;
  }

  async set(key: string, value: any, ttl?: number): Promise<void> {
    // 写入本地缓存
    await this.cacheManager.set(key, value, ttl);
    
    // 写入Redis
    if (ttl) {
      await this.redis.setex(key, Math.floor(ttl / 1000), JSON.stringify(value));
    } else {
      await this.redis.set(key, JSON.stringify(value));
    }
  }

  async del(key: string): Promise<void> {
    await this.cacheManager.del(key);
    await this.redis.del(key);
  }

  // 缓存穿透保护
  async getWithLock<T>(
    key: string,
    factory: () => Promise<T>,
    ttl: number = 300000,
  ): Promise<T> {
    const cached = await this.get<T>(key);
    if (cached) {
      return cached;
    }

    // 分布式锁
    const lockKey = `lock:${key}`;
    const lock = await this.redis.set(lockKey, '1', 'EX', 10, 'NX');
    
    if (!lock) {
      // 获取锁失败，等待后重试
      await new Promise((resolve) => setTimeout(resolve, 100));
      return this.getWithLock(key, factory, ttl);
    }

    try {
      const value = await factory();
      await this.set(key, value, ttl);
      return value;
    } finally {
      await this.redis.del(lockKey);
    }
  }
}
```

### 5.2 数据库连接池优化

```typescript
// 数据库配置优化
TypeOrmModule.forRoot({
  type: 'postgres',
  host: 'localhost',
  port: 5432,
  username: 'user',
  password: 'password',
  database: 'mydb',
  
  // 连接池配置
  extra: {
    // 连接池大小
    max: 20,
    // 最小保持连接
    min: 5,
    // 连接空闲超时
    idleTimeoutMillis: 30000,
    // 连接获取超时
    connectionTimeoutMillis: 5000,
    // 连接最大使用次数
    maxUses: 7500,
  },
  
  // 查询优化
  maxQueryExecutionTime: 1000,  // 慢查询阈值
  logging: ['error', 'warn', 'schema', 'migration'],
});
```

### 5.3 集群模式

```typescript
// main.ts 集群模式
import { NestFactory } from '@nestjs/core';
import cluster from 'cluster';
import os from 'os';

const numCPUs = os.cpus().length;

if (cluster.isPrimary) {
  console.log(`主进程 ${process.pid} 正在运行`);

  // 创建工作进程
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  cluster.on('exit', (worker) => {
    console.log(`工作进程 ${worker.process.pid} 已退出`);
    cluster.fork();  // 重启
  });
} else {
  async function bootstrap() {
    const app = await NestFactory.create(AppModule);
    
    // 启用压缩
    const compression = require('compression');
    app.use(compression());
    
    // 请求超时
    const server = await app.listen(3000);
    server.timeout = 30000;
    
    console.log(`工作进程 ${process.pid} 已启动`);
  }
  
  bootstrap();
}
```

---

## 六、测试策略

### 6.1 测试配置

```typescript
// jest.config.js
module.exports = {
  moduleFileExtensions: ['js', 'json', 'ts'],
  rootDir: 'src',
  testRegex: '.*\\.spec\\.ts$',
  transform: {
    '^.+\\.(t|j)s$': 'ts-jest',
  },
  collectCoverageFrom: [
    '**/*.(t|j)s',
    '!**/*.module.ts',
    '!**/main.ts',
    '!**/*.dto.ts',
    '!**/*.entity.ts',
  ],
  coverageDirectory: '../coverage',
  testEnvironment: 'node',
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/$1',
  },
  setupFilesAfterEnv: ['<rootDir>/../test/setup.ts'],
};
```

### 6.2 单元测试

```typescript
// user.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { getRepositoryToken } from '@nestjs/typeorm';
import { Repository } from 'typeorm';

import { UserService } from './user.service';
import { User } from './entities/user.entity';

describe('UserService', () => {
  let service: UserService;
  let repository: Repository<User>;

  const mockUserRepository = {
    findOne: jest.fn(),
    find: jest.fn(),
    create: jest.fn(),
    save: jest.fn(),
    delete: jest.fn(),
  };

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UserService,
        {
          provide: getRepositoryToken(User),
          useValue: mockUserRepository,
        },
      ],
    }).compile();

    service = module.get<UserService>(UserService);
    repository = module.get<Repository<User>>(getRepositoryToken(User));
  });

  it('should be defined', () => {
    expect(service).toBeDefined();
  });

  describe('findOne', () => {
    it('should return a user', async () => {
      const expectedUser = { id: 1, email: 'test@example.com' };
      mockUserRepository.findOne.mockResolvedValue(expectedUser);

      const result = await service.findOne(1);

      expect(result).toEqual(expectedUser);
      expect(mockUserRepository.findOne).toHaveBeenCalledWith({
        where: { id: 1 },
      });
    });

    it('should throw NotFoundException when user not found', async () => {
      mockUserRepository.findOne.mockResolvedValue(null);

      await expect(service.findOne(1)).rejects.toThrow(NotFoundException);
    });
  });
});
```

### 6.3 E2E 测试

```typescript
// test/app.e2e-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import request from 'supertest';

import { AppModule } from './../src/app.module';

describe('AppController (e2e)', () => {
  let app: INestApplication;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    app.useGlobalPipes(new ValidationPipe());
    await app.init();
  });

  afterAll(async () => {
    await app.close();
  });

  describe('/users (POST)', () => {
    it('should create a user', () => {
      return request(app.getHttpServer())
        .post('/users')
        .send({
          email: 'test@example.com',
          password: 'password123',
          name: 'Test User',
        })
        .expect(201)
        .expect((res) => {
          expect(res.body.email).toBe('test@example.com');
          expect(res.body.password).toBeUndefined();  // 不返回密码
        });
    });

    it('should validate email format', () => {
      return request(app.getHttpServer())
        .post('/users')
        .send({
          email: 'invalid-email',
          password: 'password123',
        })
        .expect(400);
    });
  });
});
```

---

## 七、部署与运维

### 7.1 Docker 配置

```dockerfile
# Dockerfile (多阶段构建)
# 构建阶段
FROM node:18-alpine AS builder

WORKDIR /app

# 安装依赖
COPY package*.json ./
COPY prisma ./prisma/
RUN npm ci

# 生成Prisma客户端
RUN npx prisma generate

# 复制源码并构建
COPY . .
RUN npm run build

# 生产阶段
FROM node:18-alpine

WORKDIR /app

# 安装生产依赖
COPY package*.json ./
RUN npm ci --only=production && npm cache clean --force

# 复制构建产物
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=builder /app/prisma ./prisma

# 非root用户运行
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
USER nodejs

# 健康检查
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js

EXPOSE 3000

CMD ["node", "dist/main.js"]
```

### 7.2 K8s 部署

```yaml
# k8s/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nestjs-app
  namespace: production
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: nestjs-app
  template:
    metadata:
      labels:
        app: nestjs-app
    spec:
      containers:
        - name: app
          image: myregistry/nestjs-app:latest
          ports:
            - containerPort: 3000
          env:
            - name: NODE_ENV
              value: "production"
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: database-url
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  name: app-secrets
                  key: redis-url
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 30
            periodSeconds: 10
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: nestjs-app
  namespace: production
spec:
  selector:
    app: nestjs-app
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nestjs-app
  namespace: production
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nestjs-app
                port:
                  number: 80
```

### 7.3 健康检查

```typescript
// health.controller.ts
import { Controller, Get } from '@nestjs/common';
import {
  HealthCheck,
  HealthCheckService,
  TypeOrmHealthIndicator,
  DiskHealthIndicator,
  MemoryHealthIndicator,
} from '@nestjs/terminus';
import { RedisHealthIndicator } from './redis.health';

@Controller('health')
export class HealthController {
  constructor(
    private health: HealthCheckService,
    private db: TypeOrmHealthIndicator,
    private disk: DiskHealthIndicator,
    private memory: MemoryHealthIndicator,
    private redis: RedisHealthIndicator,
  ) {}

  @Get()
  @HealthCheck()
  check() {
    return this.health.check([
      () => this.db.pingCheck('database'),
      () => this.redis.isHealthy('redis'),
      () =>
        this.disk.checkStorage('storage', {
          path: '/',
          thresholdPercent: 0.9,
        }),
      () =>
        this.memory.checkHeap('memory_heap', 150 * 1024 * 1024),  // 150MB
    ]);
  }

  @Get('ready')
  @HealthCheck()
  readiness() {
    return this.health.check([
      () => this.db.pingCheck('database'),
    ]);
  }
}
```

---

**文档结束**
