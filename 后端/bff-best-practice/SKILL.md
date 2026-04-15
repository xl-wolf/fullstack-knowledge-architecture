---
name: "bff-best-practice"
description: "BFF(Backend for Frontend)层设计与实践最佳实践。涵盖BFF架构模式、GraphQL、API聚合、数据裁剪、缓存策略等核心内容。"
layer: "架构层"
---

# BFF (Backend for Frontend) 设计与实践

> 面向前端的后端架构完整指南
> 包含：BFF架构模式、GraphQL、API聚合、数据裁剪、缓存策略

---

## 目录

1. [BFF 概述](#一bff-概述)
2. [BFF 架构模式](#二bff-架构模式)
3. [API 聚合与裁剪](#三api-聚合与裁剪)
4. [GraphQL BFF](#四graphql-bff)
5. [REST BFF](#五rest-bff)
6. [缓存与性能优化](#六缓存与性能优化)
7. [完整实战案例](#七完整实战案例)

---

## 一、BFF 概述

### 1.1 什么是 BFF

BFF（Backend for Frontend）是一种**面向特定前端应用**的后端服务模式。它为每个客户端（Web、iOS、Android、小程序等）提供定制化的API，解决以下问题：

```
┌─────────────────────────────────────────────────────────────┐
│                   传统架构 vs BFF架构                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  传统架构（问题）                                            │
│  ┌─────────┐      ┌─────────────┐      ┌─────────────┐     │
│  │ Web App │─────►│             │      │  用户服务    │     │
│  │ iOS App │─────►│   通用API    │─────►│  订单服务    │     │
│  │Android  │─────►│  (臃肿/冗余) │      │  商品服务    │     │
│  │ 小程序  │─────►│             │      │  库存服务    │     │
│  └─────────┘      └─────────────┘      └─────────────┘     │
│                                                             │
│  问题：                                                      │
│  • 一个API要满足所有端的需求，字段冗余                        │
│  • 移动端需要多次请求组装数据                                 │
│  • 后端改动影响所有前端                                      │
│  • 协议不统一（Web用REST，App用gRPC）                        │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  BFF架构（解决方案）                                         │
│                                                             │
│  ┌─────────┐      ┌─────────┐      ┌─────────────────────┐ │
│  │ Web App │─────►│ Web BFF │      │                     │ │
│  └─────────┘      │(Next.js)│      │   微服务集群         │ │
│                   └────┬────┘      │   • 用户服务         │ │
│  ┌─────────┐      ┌────┴────┐      │   • 订单服务         │ │
│  │ iOS App │─────►│Mobile   │◄────►│   • 商品服务         │ │
│  │Android  │─────►│  BFF    │      │   • 库存服务         │ │
│  └─────────┘      │(Node.js)│      │   • 营销服务         │ │
│                   └────┬────┘      │                     │ │
│  ┌─────────┐      ┌────┴────┐      └─────────────────────┘ │
│  │  小程序  │─────►│小程序BFF │                              │
│  └─────────┘      │(Node.js)│                              │
│                   └─────────┘                              │
│                                                             │
│  优势：                                                      │
│  • 每个端有自己的专属API，按需裁剪                            │
│  • 一次请求获取所需所有数据                                   │
│  • 后端改动由BFF适配，前端无感知                              │
│  • 各端技术栈独立，互不干扰                                   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 BFF 核心职责

| 职责 | 说明 | 示例 |
|------|------|------|
| **API聚合** | 合并多个后端服务调用 | 订单详情 = 订单 + 商品 + 物流 |
| **数据裁剪** | 只返回前端需要的字段 | 列表页只返回id、name、price |
| **协议转换** | 适配不同协议 | REST ↔ gRPC、GraphQL ↔ REST |
| **认证处理** | 统一处理鉴权 | JWT验证、Token刷新 |
| **缓存优化** | 服务端缓存 | Redis缓存热点数据 |
| **错误处理** | 统一错误格式 | 后端错误转前端友好提示 |

---

## 二、BFF 架构模式

### 2.1 单BFF vs 多BFF

```
┌─────────────────────────────────────────────────────────────┐
│                   BFF架构模式对比                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  模式1: 单BFF（早期/小型项目）                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                    单一BFF层                         │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐             │   │
│  │  │ Web路由 │  │App路由  │  │小程序路由│             │   │
│  │  └────┬────┘  └────┬────┘  └────┬────┘             │   │
│  │       └─────────────┴─────────────┘                  │   │
│  │                   │                                  │   │
│  │              共享Service层                           │   │
│  └───────────────────┬─────────────────────────────────┘   │
│                      │                                      │
│                 微服务集群                                   │
│                                                             │
│  优点：简单、统一维护                                        │
│  缺点：代码臃肿、发布互相影响                                 │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  模式2: 多BFF（推荐/中大型项目）                              │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐                     │
│  │ Web BFF │  │Mobile   │  │小程序BFF │                     │
│  │(Next.js)│  │  BFF    │  │(Node.js)│                     │
│  │         │  │(Node.js)│  │         │                     │
│  │SSR渲染  │  │API聚合  │  │轻量接口  │                     │
│  └────┬────┘  └────┬────┘  └────┬────┘                     │
│       │            │            │                           │
│       └────────────┼────────────┘                           │
│                    │                                        │
│               微服务集群                                     │
│                                                             │
│  优点：独立部署、技术栈灵活、团队自治                          │
│  缺点：运维复杂度增加                                         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 BFF 与微服务的关系

```
┌─────────────────────────────────────────────────────────────┐
│                   BFF在架构中的位置                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  客户端层                                                    │
│  ├── Web (React/Vue)                                        │
│  ├── iOS (SwiftUI)                                          │
│  ├── Android (Jetpack Compose)                              │
│  └── 小程序 (UniApp)                                         │
│                                                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                                             │
│  BFF层（面向前端的后端）                                      │
│  ├── Web BFF: Next.js / Nuxt.js (SSR + API)                 │
│  ├── Mobile BFF: Node.js / Go (API聚合)                      │
│  └── Admin BFF: Node.js (管理后台接口)                       │
│                                                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                                             │
│  聚合服务层（可选）                                           │
│  └── 通用聚合服务 (Java/Go)                                   │
│                                                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                                             │
│  核心微服务层                                                 │
│  ├── 用户服务 (User Service)                                  │
│  ├── 订单服务 (Order Service)                                 │
│  ├── 商品服务 (Product Service)                               │
│  ├── 库存服务 (Inventory Service)                             │
│  └── 营销服务 (Marketing Service)                             │
│                                                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│                                                             │
│  基础设施层                                                   │
│  ├── 数据库 (MySQL/PostgreSQL/MongoDB)                        │
│  ├── 缓存 (Redis)                                             │
│  └── 消息队列 (Kafka/RabbitMQ)                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 三、API 聚合与裁剪

### 3.1 聚合模式

```typescript
// BFF层API聚合示例
// 场景：订单详情页需要展示订单、商品、物流、用户信息

// ❌ 不使用BFF：前端需要发4个请求
// GET /api/orders/123
// GET /api/products/456
// GET /api/logistics/789
// GET /api/users/100

// ✅ 使用BFF：前端只需发1个请求
// GET /bff/mobile/orders/123

// BFF实现
@Controller('bff/mobile/orders')
export class OrderBffController {
  constructor(
    private orderService: OrderService,
    private productService: ProductService,
    private logisticsService: LogisticsService,
    private userService: UserService,
  ) {}

  @Get(':id')
  async getOrderDetail(@Param('id') orderId: string) {
    // 并行调用多个服务
    const [order, logistics] = await Promise.all([
      this.orderService.getOrder(orderId),
      this.logisticsService.getLogistics(orderId),
    ]);

    // 根据订单中的商品ID获取商品信息
    const productIds = order.items.map(item => item.productId);
    const products = await this.productService.getProducts(productIds);

    // 获取用户信息
    const user = await this.userService.getUser(order.userId);

    // 组装前端需要的数据结构
    return {
      order: {
        id: order.id,
        orderNo: order.orderNo,
        status: order.status,
        totalAmount: order.totalAmount,
        createdAt: order.createdAt,
      },
      items: order.items.map(item => {
        const product = products.find(p => p.id === item.productId);
        return {
          productId: item.productId,
          productName: product?.name,
          productImage: product?.mainImage,
          price: item.price,
          quantity: item.quantity,
          subtotal: item.price * item.quantity,
        };
      }),
      logistics: logistics ? {
        company: logistics.company,
        trackingNo: logistics.trackingNo,
        status: logistics.status,
        latestUpdate: logistics.updates[0],
      } : null,
      user: {
        name: user.name,
        phone: this.maskPhone(user.phone),
        address: user.defaultAddress,
      },
    };
  }

  private maskPhone(phone: string): string {
    return phone.replace(/(\d{3})\d{4}(\d{4})/, '$1****$2');
  }
}
```

### 3.2 数据裁剪

```typescript
// 不同端的数据裁剪策略

// Web端：需要完整数据
@Get('web/orders/:id')
async getOrderForWeb(@Param('id') orderId: string) {
  const order = await this.getOrderDetail(orderId);
  
  // Web端需要完整信息
  return {
    ...order,
    // 额外的Web端字段
    printable: true,
    canCancel: order.status === 'PENDING',
    canRefund: ['PAID', 'SHIPPED'].includes(order.status),
    timeline: this.buildTimeline(order),
  };
}

// 移动端：精简数据，减少传输
@Get('mobile/orders/:id')
async getOrderForMobile(@Param('id') orderId: string) {
  const order = await this.getOrderDetail(orderId);
  
  // 移动端只保留必要字段
  return {
    id: order.id,
    orderNo: order.orderNo,
    status: order.status,
    statusText: this.getStatusText(order.status),
    totalAmount: order.totalAmount,
    itemCount: order.items.length,
    mainImage: order.items[0]?.productImage, // 只取第一张图
    logisticsBrief: order.logistics?.latestUpdate,
    // 省略Web端特有的复杂字段
  };
}

// 小程序端：极简数据
@Get('mini/orders/:id')
async getOrderForMini(@Param('id') orderId: string) {
  const order = await this.getOrderDetail(orderId);
  
  // 小程序包大小敏感，数据极度精简
  return {
    id: order.id,
    no: order.orderNo,  // 字段名也缩短
    st: order.status,   // 用缩写
    amt: order.totalAmount,
    img: order.items[0]?.productImage,
  };
}
```

### 3.3 批量聚合

```typescript
// 列表页批量聚合优化
// 场景：订单列表需要展示订单+商品图片+用户信息

@Get('mobile/orders')
async getOrderList(
  @Query() query: OrderListQuery,
  @CurrentUser() user: User,
) {
  // 1. 获取订单列表
  const { list: orders, total } = await this.orderService.getOrders({
    userId: user.id,
    page: query.page,
    size: query.size,
    status: query.status,
  });

  // 2. 收集所有需要查询的ID
  const productIds = [...new Set(
    orders.flatMap(o => o.items.map(i => i.productId))
  )];
  const merchantIds = [...new Set(orders.map(o => o.merchantId))];

  // 3. 批量查询（避免N+1问题）
  const [products, merchants] = await Promise.all([
    this.productService.getProducts(productIds),
    this.merchantService.getMerchants(merchantIds),
  ]);

  // 4. 组装数据
  return {
    list: orders.map(order => ({
      id: order.id,
      orderNo: order.orderNo,
      status: order.status,
      totalAmount: order.totalAmount,
      itemCount: order.items.length,
      // 首图
      mainImage: products.find(
        p => p.id === order.items[0]?.productId
      )?.mainImage,
      // 商家信息
      merchant: merchants.find(m => m.id === order.merchantId)?.name,
      createdAt: order.createdAt,
    })),
    pagination: {
      page: query.page,
      size: query.size,
      total,
    },
  };
}
```

---

## 四、GraphQL BFF

### 4.1 GraphQL 优势

```
┌─────────────────────────────────────────────────────────────┐
│                   GraphQL vs REST                            │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  REST API 问题                                               │
│  GET /api/users/1                                           │
│  Response: { id, name, email, phone, address, orders... }   │
│  问题：前端只需要name和email，但返回了所有字段                │
│                                                             │
│  GET /api/users/1/orders                                    │
│  GET /api/orders/123/products                               │
│  问题：需要多次请求才能获取完整数据                           │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  GraphQL 解决方案                                            │
│  Query:                                                      │
│  {                                                           │
│    user(id: 1) {                                             │
│      name                                                    │
│      email                                                   │
│      orders {                                                │
│        id                                                    │
│        total                                                 │
│        products {                                            │
│          name                                                │
│          price                                               │
│        }                                                     │
│      }                                                       │
│    }                                                         │
│  }                                                           │
│                                                             │
│  优势：                                                      │
│  • 前端决定需要什么数据                                       │
│  • 一次请求获取所有关联数据                                   │
│  • 强类型Schema                                              │
│  • 自动生成文档                                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 NestJS GraphQL 实现

```typescript
// GraphQL Schema定义
// src/graphql/schema.gql (自动生成)

type User {
  id: ID!
  name: String!
  email: String!
  phone: String
  orders: [Order!]!
}

type Order {
  id: ID!
  orderNo: String!
  status: OrderStatus!
  totalAmount: Float!
  user: User!
  items: [OrderItem!]!
  logistics: Logistics
}

type OrderItem {
  id: ID!
  product: Product!
  quantity: Int!
  price: Float!
}

type Product {
  id: ID!
  name: String!
  description: String
  price: Float!
  mainImage: String
}

type Logistics {
  id: ID!
  company: String!
  trackingNo: String!
  status: String!
  updates: [LogisticsUpdate!]!
}

enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  COMPLETED
  CANCELLED
}

type Query {
  user(id: ID!): User
  users(page: Int, size: Int): UserConnection!
  order(id: ID!): Order
  orders(userId: ID, status: OrderStatus): [Order!]!
}

type Mutation {
  createOrder(input: CreateOrderInput!): Order!
  cancelOrder(id: ID!): Order!
}

input CreateOrderInput {
  userId: ID!
  items: [OrderItemInput!]!
  addressId: ID!
}

input OrderItemInput {
  productId: ID!
  quantity: Int!
}
```

```typescript
// Resolver实现
// src/graphql/resolvers/order.resolver.ts

import { Resolver, Query, Mutation, Args, Parent, ResolveField } from '@nestjs/graphql';
import { Order } from '../models/order.model';
import { OrderService } from '../../services/order.service';
import { ProductService } from '../../services/product.service';
import { LogisticsService } from '../../services/logistics.service';

@Resolver(() => Order)
export class OrderResolver {
  constructor(
    private orderService: OrderService,
    private productService: ProductService,
    private logisticsService: LogisticsService,
  ) {}

  @Query(() => Order)
  async order(@Args('id') id: string): Promise<Order> {
    return this.orderService.findById(id);
  }

  @Query(() => [Order])
  async orders(
    @Args('userId', { nullable: true }) userId?: string,
    @Args('status', { nullable: true }) status?: string,
  ): Promise<Order[]> {
    return this.orderService.findAll({ userId, status });
  }

  @Mutation(() => Order)
  async createOrder(
    @Args('input') input: CreateOrderInput,
  ): Promise<Order> {
    return this.orderService.create(input);
  }

  // 解析关联字段 - 按需加载
  @ResolveField()
  async items(@Parent() order: Order) {
    // 只有前端查询items字段时才会执行
    return this.orderService.getOrderItems(order.id);
  }

  @ResolveField()
  async logistics(@Parent() order: Order) {
    // 懒加载物流信息
    return this.logisticsService.findByOrderId(order.id);
  }

  @ResolveField()
  async user(@Parent() order: Order) {
    return { __typename: 'User', id: order.userId };
  }
}

// 数据加载器（解决N+1问题）
// src/graphql/dataloaders/product.loader.ts

import * as DataLoader from 'dataloader';
import { Injectable, Scope } from '@nestjs/common';

@Injectable({ scope: Scope.REQUEST })
export class ProductLoader {
  constructor(private productService: ProductService) {}

  createLoader() {
    return new DataLoader<string, Product>(async (productIds: string[]) => {
      // 批量查询
      const products = await this.productService.findByIds(productIds);
      
      // 按id映射返回
      const productMap = new Map(products.map(p => [p.id, p]));
      return productIds.map(id => productMap.get(id));
    });
  }
}
```

```typescript
// GraphQL Module配置
// src/graphql/graphql.module.ts

import { Module } from '@nestjs/common';
import { GraphQLModule } from '@nestjs/graphql';
import { ApolloDriver, ApolloDriverConfig } from '@nestjs/apollo';
import { join } from 'path';

import { OrderResolver } from './resolvers/order.resolver';
import { UserResolver } from './resolvers/user.resolver';
import { ProductLoader } from './dataloaders/product.loader';

@Module({
  imports: [
    GraphQLModule.forRoot<ApolloDriverConfig>({
      driver: ApolloDriver,
      autoSchemaFile: join(process.cwd(), 'src/graphql/schema.gql'),
      sortSchema: true,
      playground: process.env.NODE_ENV !== 'production',
      introspection: process.env.NODE_ENV !== 'production',
      context: ({ req, res }) => {
        return {
          req,
          res,
          // 注入数据加载器
          productLoader: new ProductLoader().createLoader(),
        };
      },
    }),
  ],
  providers: [
    OrderResolver,
    UserResolver,
    ProductResolver,
    ProductLoader,
  ],
})
export class GraphqlModule {}
```

### 4.3 GraphQL 客户端调用

```typescript
// 前端使用Apollo Client
// lib/apollo-client.ts

import { ApolloClient, InMemoryCache, createHttpLink } from '@apollo/client';
import { setContext } from '@apollo/client/link/context';

const httpLink = createHttpLink({
  uri: '/graphql',
});

const authLink = setContext((_, { headers }) => {
  const token = localStorage.getItem('token');
  return {
    headers: {
      ...headers,
      authorization: token ? `Bearer ${token}` : '',
    },
  };
});

export const apolloClient = new ApolloClient({
  link: authLink.concat(httpLink),
  cache: new InMemoryCache(),
});

// 组件中使用
// components/OrderDetail.tsx

import { useQuery, gql } from '@apollo/client';

const GET_ORDER = gql`
  query GetOrder($id: ID!) {
    order(id: $id) {
      id
      orderNo
      status
      totalAmount
      items {
        product {
          name
          mainImage
        }
        quantity
        price
      }
      logistics {
        company
        trackingNo
        status
      }
    }
  }
`;

function OrderDetail({ orderId }: { orderId: string }) {
  const { loading, error, data } = useQuery(GET_ORDER, {
    variables: { id: orderId },
  });

  if (loading) return <Skeleton />;
  if (error) return <Error message={error.message} />;

  return (
    <div>
      <h1>订单 {data.order.orderNo}</h1>
      <OrderStatus status={data.order.status} />
      {data.order.items.map(item => (
        <OrderItem key={item.id} item={item} />
      ))}
      {data.order.logistics && (
        <LogisticsInfo logistics={data.order.logistics} />
      )}
    </div>
  );
}
```

---

## 五、REST BFF

### 5.1 标准 REST BFF

```typescript
// RESTful BFF 实现
// 采用标准的RESTful API设计，但在BFF层做聚合

@Controller('api/v1')
export class BffController {
  constructor(
    private readonly httpService: HttpService,
    private readonly cacheService: CacheService,
  ) {}

  // 用户相关
  @Get('users/me')
  async getCurrentUser(@Req() req: Request) {
    const userId = req.user.id;
    
    // 从缓存获取
    const cached = await this.cacheService.get(`user:${userId}`);
    if (cached) return cached;

    // 聚合用户数据
    const [user, stats] = await Promise.all([
      this.httpService.get(`/users/${userId}`).toPromise(),
      this.httpService.get(`/users/${userId}/stats`).toPromise(),
    ]);

    const result = {
      ...user.data,
      stats: stats.data,
    };

    // 缓存结果
    await this.cacheService.set(`user:${userId}`, result, 300);
    
    return result;
  }

  // 订单相关
  @Get('orders/:id')
  async getOrderDetail(
    @Param('id') orderId: string,
    @Req() req: Request,
  ) {
    const cacheKey = `order:${orderId}`;
    
    // 尝试缓存
    const cached = await this.cacheService.get(cacheKey);
    if (cached) return cached;

    // 并行获取订单相关数据
    const [order, logistics] = await Promise.allSettled([
      this.httpService.get(`/orders/${orderId}`).toPromise(),
      this.httpService.get(`/logistics/order/${orderId}`).toPromise(),
    ]);

    if (order.status === 'rejected') {
      throw new NotFoundException('订单不存在');
    }

    const result = {
      ...order.value.data,
      logistics: logistics.status === 'fulfilled' 
        ? logistics.value.data 
        : null,
    };

    // 缓存（短时间，因为订单状态会变）
    await this.cacheService.set(cacheKey, result, 60);

    return result;
  }

  // 批量操作
  @Post('batch/orders/cancel')
  async batchCancelOrders(
    @Body() body: { orderIds: string[] },
    @Req() req: Request,
  ) {
    const { orderIds } = body;

    // 并行取消多个订单
    const results = await Promise.allSettled(
      orderIds.map(id =>
        this.httpService
          .post(`/orders/${id}/cancel`, { userId: req.user.id })
          .toPromise(),
      ),
    );

    return {
      success: results.filter(r => r.status === 'fulfilled').length,
      failed: results.filter(r => r.status === 'rejected').length,
      details: results.map((r, i) => ({
        orderId: orderIds[i],
        success: r.status === 'fulfilled',
        error: r.status === 'rejected' ? r.reason.message : null,
      })),
    };
  }
}
```

### 5.2 错误处理与转换

```typescript
// 统一错误处理
@Catch()
export class BffExceptionFilter implements ExceptionFilter {
  catch(exception: any, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    let status = HttpStatus.INTERNAL_SERVER_ERROR;
    let message = '服务器内部错误';
    let code = 'INTERNAL_ERROR';

    if (exception instanceof HttpException) {
      status = exception.getStatus();
      const errorResponse = exception.getResponse();
      
      // 转换后端错误为前端友好格式
      switch (status) {
        case 400:
          code = 'BAD_REQUEST';
          message = '请求参数错误';
          break;
        case 401:
          code = 'UNAUTHORIZED';
          message = '请先登录';
          break;
        case 403:
          code = 'FORBIDDEN';
          message = '无权访问';
          break;
        case 404:
          code = 'NOT_FOUND';
          message = '资源不存在';
          break;
        case 429:
          code = 'RATE_LIMITED';
          message = '请求过于频繁，请稍后再试';
          break;
        case 503:
          code = 'SERVICE_UNAVAILABLE';
          message = '服务暂时不可用';
          break;
        default:
          code = 'UNKNOWN_ERROR';
          message = '操作失败，请稍后重试';
      }
    }

    // 记录错误日志
    console.error({
      timestamp: new Date().toISOString(),
      path: request.url,
      method: request.method,
      status,
      code,
      message: exception.message,
      stack: exception.stack,
    });

    response.status(status).json({
      success: false,
      code,
      message,
      timestamp: new Date().toISOString(),
      path: request.url,
      // 开发环境返回详细信息
      ...(process.env.NODE_ENV === 'development' && {
        detail: exception.message,
        stack: exception.stack,
      }),
    });
  }
}
```

---

## 六、缓存与性能优化

### 6.1 多级缓存策略

```typescript
// BFF多级缓存实现
@Injectable()
export class BffCacheService {
  constructor(
    @Inject(CACHE_MANAGER) private cacheManager: Cache,
    @InjectRedis() private redis: Redis,
  ) {}

  // L1: 内存缓存（Node Cache）
  private memoryCache = new NodeCache({
    stdTTL: 60,  // 1分钟
    checkperiod: 120,
    maxKeys: 1000,
  });

  async get<T>(key: string): Promise<T | null> {
    // 1. 尝试内存缓存
    const memoryValue = this.memoryCache.get<T>(key);
    if (memoryValue) {
      return memoryValue;
    }

    // 2. 尝试Redis
    const redisValue = await this.redis.get(key);
    if (redisValue) {
      const parsed = JSON.parse(redisValue);
      // 回填内存缓存
      this.memoryCache.set(key, parsed);
      return parsed;
    }

    return null;
  }

  async set(
    key: string,
    value: any,
    ttl: number = 300,
  ): Promise<void> {
    // 写入内存缓存（短TTL）
    this.memoryCache.set(key, value, 60);
    
    // 写入Redis
    await this.redis.setex(key, ttl, JSON.stringify(value));
  }

  async del(key: string): Promise<void> {
    this.memoryCache.del(key);
    await this.redis.del(key);
  }

  // 缓存模式：Cache Aside
  async getOrSet<T>(
    key: string,
    factory: () => Promise<T>,
    ttl: number = 300,
  ): Promise<T> {
    const cached = await this.get<T>(key);
    if (cached) {
      return cached;
    }

    const value = await factory();
    await this.set(key, value, ttl);
    return value;
  }
}
```

### 6.2 请求去重

```typescript
// 请求去重（防止缓存击穿）
@Injectable()
export class RequestDedupService {
  private pendingRequests = new Map<string, Promise<any>>();

  async dedupe<T>(key: string, factory: () => Promise<T>): Promise<T> {
    // 如果有进行中的相同请求，直接返回
    if (this.pendingRequests.has(key)) {
      return this.pendingRequests.get(key) as Promise<T>;
    }

    // 创建新请求
    const promise = factory().finally(() => {
      this.pendingRequests.delete(key);
    });

    this.pendingRequests.set(key, promise);
    return promise;
  }
}

// 使用示例
@Controller('api/v1')
export class BffController {
  constructor(
    private cacheService: BffCacheService,
    private dedupService: RequestDedupService,
    private productService: ProductService,
  ) {}

  @Get('products/:id')
  async getProduct(@Param('id') id: string) {
    const cacheKey = `product:${id}`;

    // 先去重（防止缓存击穿）
    return this.dedupService.dedupe(cacheKey, async () => {
      // 再查缓存
      return this.cacheService.getOrSet(
        cacheKey,
        () => this.productService.getById(id),
        300,
      );
    });
  }
}
```

---

## 七、完整实战案例

### 7.1 电商首页BFF

```typescript
// 电商首页BFF - 聚合多个服务的数据
@Controller('api/v1/home')
export class HomeBffController {
  constructor(
    private bannerService: BannerService,
    private categoryService: CategoryService,
    private productService: ProductService,
    private promotionService: PromotionService,
    private cacheService: BffCacheService,
  ) {}

  @Get()
  async getHomeData(@Req() req: Request) {
    const cacheKey = `home:${req.headers['x-platform'] || 'web'}`;

    return this.cacheService.getOrSet(
      cacheKey,
      async () => {
        // 并行获取首页所有数据
        const [
          banners,
          categories,
          hotProducts,
          newProducts,
          flashSale,
        ] = await Promise.all([
          this.bannerService.getActiveBanners(),
          this.categoryService.getTree(),
          this.productService.getHotProducts(10),
          this.productService.getNewProducts(10),
          this.promotionService.getFlashSale(),
        ]);

        // 组装前端需要的结构
        return {
          banners: banners.map(b => ({
            id: b.id,
            image: b.imageUrl,
            link: b.linkUrl,
            title: b.title,
          })),
          
          categories: categories.map(c => ({
            id: c.id,
            name: c.name,
            icon: c.iconUrl,
            children: c.children?.map(child => ({
              id: child.id,
              name: child.name,
            })),
          })),
          
          sections: [
            {
              type: 'flash_sale',
              title: '限时秒杀',
              data: flashSale ? {
                endTime: flashSale.endTime,
                products: flashSale.products.map(p => ({
                  id: p.id,
                  name: p.name,
                  image: p.mainImage,
                  price: p.flashPrice,
                  originalPrice: p.originalPrice,
                })),
              } : null,
            },
            {
              type: 'hot_products',
              title: '热销推荐',
              data: hotProducts.map(p => ({
                id: p.id,
                name: p.name,
                image: p.mainImage,
                price: p.price,
                sales: p.salesCount,
              })),
            },
            {
              type: 'new_products',
              title: '新品上市',
              data: newProducts.map(p => ({
                id: p.id,
                name: p.name,
                image: p.mainImage,
                price: p.price,
                isNew: true,
              })),
            },
          ],
        };
      },
      60,  // 首页数据缓存1分钟
    );
  }
}
```

### 7.2 BFF 部署架构

```yaml
# BFF K8s部署配置
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mobile-bff
  namespace: bff
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mobile-bff
  template:
    metadata:
      labels:
        app: mobile-bff
    spec:
      containers:
        - name: bff
          image: mobile-bff:latest
          ports:
            - containerPort: 3000
          env:
            - name: NODE_ENV
              value: "production"
            - name: REDIS_URL
              valueFrom:
                secretKeyRef:
                  name: bff-secrets
                  key: redis-url
            - name: USER_SERVICE_URL
              value: "http://user-service:8080"
            - name: ORDER_SERVICE_URL
              value: "http://order-service:8080"
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
---
apiVersion: v1
kind: Service
metadata:
  name: mobile-bff
  namespace: bff
spec:
  selector:
    app: mobile-bff
  ports:
    - port: 80
      targetPort: 3000
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bff-ingress
  namespace: bff
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "1000"
spec:
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /bff/mobile
            pathType: Prefix
            backend:
              service:
                name: mobile-bff
                port:
                  number: 80
          - path: /bff/web
            pathType: Prefix
            backend:
              service:
                name: web-bff
                port:
                  number: 80
```

---

**文档结束**
