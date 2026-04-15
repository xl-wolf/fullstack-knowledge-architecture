---
name: "mobile-development-best-practice"
description: "移动端开发最佳实践。涵盖React Native、Flutter、小程序跨平台方案，以及原生iOS/Android开发要点、性能优化、热更新等核心内容。"
layer: "应用层"
---

# 移动端开发最佳实践

> 跨平台与原生移动开发完整指南
> 包含：React Native、Flutter、小程序、原生开发、性能优化、热更新

---

## 目录

1. [移动端技术选型](#一移动端技术选型)
2. [React Native 开发](#二react-native-开发)
3. [Flutter 开发](#三flutter-开发)
4. [小程序开发](#四小程序开发)
5. [原生开发要点](#五原生开发要点)
6. [性能优化](#六性能优化)
7. [热更新与发布](#七热更新与发布)

---

## 一、移动端技术选型

### 1.1 技术方案对比

| 方案 | 技术栈 | 性能 | 开发效率 | 生态 | 适用场景 |
|------|--------|------|---------|------|---------|
| **原生(iOS/Android)** | Swift/Kotlin | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | 大型应用、极致体验 |
| **React Native** | React + JS/TS | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 跨平台、快速迭代 |
| **Flutter** | Dart | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 跨平台、UI一致性 |
| **小程序** | 各平台DSL | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 轻量应用、快速上线 |
| **UniApp/Taro** | Vue/React | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | 多端统一、小程序为主 |

### 1.2 选型决策树

```
是否需要极致性能（游戏/视频编辑）？
    ├── 是 ──► 原生开发 ✅
    └── 否 ──► 需要跨平台？
              ├── 是 ──► 团队熟悉React？
              │           ├── 是 ──► React Native ✅
              │           └── 否 ──► Flutter ✅
              └── 否 ──► 需要快速上线/轻量？
                        ├── 是 ──► 小程序 ✅
                        └── 否 ──► 原生开发 ✅
```

### 1.3 企业选型建议

| 企业场景 | 推荐方案 | 理由 |
|---------|---------|------|
| **初创公司MVP** | Flutter/小程序 | 快速验证、成本可控 |
| **中大型App** | React Native/Flutter | 跨平台、团队统一 |
| **金融/银行** | 原生 + 小程序 | 安全合规、体验优先 |
| **电商/社交** | React Native | 生态成熟、社区活跃 |
| **工具类App** | Flutter | 性能优秀、UI一致 |

---

## 二、React Native 开发

### 2.1 架构演进

```
┌─────────────────────────────────────────────────────────────┐
│                React Native 架构演进                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  旧架构 (Bridge)              新架构 (Fabric + TurboModules) │
│                                                             │
│  ┌───────────┐                ┌───────────┐                │
│  │  JS层     │                │  JS层     │                │
│  │  React    │                │  React    │                │
│  └─────┬─────┘                └─────┬─────┘                │
│        │ 异步Bridge                   │ JSI同步调用          │
│        ▼                              ▼                    │
│  ┌───────────┐                ┌───────────┐                │
│  │  Bridge   │                │   JSI     │                │
│  │  序列化    │                │  直接内存  │                │
│  │  异步通信  │                │  共享     │                │
│  └─────┬─────┘                └─────┬─────┘                │
│        │                              │                    │
│        ▼                              ▼                    │
│  ┌───────────┐                ┌───────────┐                │
│  │ Native层  │                │ Native层  │                │
│  │ iOS/安卓  │                │ iOS/安卓  │                │
│  └───────────┘                └───────────┘                │
│                                                             │
│  问题：通信延迟、性能瓶颈        优势：同步调用、性能提升      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 项目结构

```
my-rn-app/
├── src/
│   ├── api/                    # API接口层
│   │   ├── client.ts
│   │   ├── user.api.ts
│   │   └── order.api.ts
│   ├── components/             # 公共组件
│   │   ├── common/            # 通用组件
│   │   │   ├── Button/
│   │   │   ├── Input/
│   │   │   └── Loading/
│   │   └── business/          # 业务组件
│   │       ├── ProductCard/
│   │       └── OrderItem/
│   ├── screens/               # 页面
│   │   ├── Home/
│   │   ├── Profile/
│   │   └── Login/
│   ├── navigation/            # 导航配置
│   │   ├── AppNavigator.tsx
│   │   ├── AuthNavigator.tsx
│   │   └── TabNavigator.tsx
│   ├── store/                 # 状态管理
│   │   ├── slices/
│   │   └── index.ts
│   ├── hooks/                 # 自定义Hooks
│   │   ├── useAuth.ts
│   │   └── useLocation.ts
│   ├── utils/                 # 工具函数
│   │   ├── storage.ts
│   │   ├── permission.ts
│   │   └── validation.ts
│   ├── constants/             # 常量
│   └── types/                 # TypeScript类型
├── ios/                       # iOS原生代码
├── android/                   # Android原生代码
├── patches/                   # 补丁文件
├── index.js                   # 入口
└── App.tsx                    # 根组件
```

### 2.3 核心开发实践

```typescript
// 导航配置 (React Navigation 6)
// navigation/AppNavigator.tsx
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';

import { useAuth } from '../hooks/useAuth';
import { RootStackParamList } from '../types/navigation';

import LoginScreen from '../screens/Login';
import HomeScreen from '../screens/Home';
import ProfileScreen from '../screens/Profile';

const Stack = createNativeStackNavigator<RootStackParamList>();
const Tab = createBottomTabNavigator();

// 认证栈
function AuthStack() {
  return (
    <Stack.Navigator screenOptions={{ headerShown: false }}>
      <Stack.Screen name="Login" component={LoginScreen} />
      <Stack.Screen name="Register" component={RegisterScreen} />
    </Stack.Navigator>
  );
}

// 主Tab导航
function MainTabs() {
  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        tabBarIcon: ({ focused, color, size }) => {
          let iconName;
          if (route.name === 'Home') {
            iconName = focused ? 'home' : 'home-outline';
          } else if (route.name === 'Profile') {
            iconName = focused ? 'person' : 'person-outline';
          }
          return <Ionicons name={iconName} size={size} color={color} />;
        },
        tabBarActiveTintColor: '#1890ff',
        tabBarInactiveTintColor: 'gray',
      })}
    >
      <Tab.Screen name="Home" component={HomeScreen} />
      <Tab.Screen name="Profile" component={ProfileScreen} />
    </Tab.Navigator>
  );
}

// 主应用栈
function AppStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen 
        name="Main" 
        component={MainTabs} 
        options={{ headerShown: false }}
      />
      <Stack.Screen 
        name="ProductDetail" 
        component={ProductDetailScreen}
        options={{ title: '商品详情' }}
      />
      <Stack.Screen 
        name="OrderConfirm" 
        component={OrderConfirmScreen}
        options={{ title: '确认订单' }}
      />
    </Stack.Navigator>
  );
}

// 根导航器
export default function AppNavigator() {
  const { isAuthenticated } = useAuth();

  return (
    <NavigationContainer>
      {isAuthenticated ? <AppStack /> : <AuthStack />}
    </NavigationContainer>
  );
}
```

```typescript
// 状态管理 (Redux Toolkit + RTK Query)
// store/slices/authSlice.ts
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { authApi } from '../../api/auth.api';

interface AuthState {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  error: string | null;
}

const initialState: AuthState = {
  user: null,
  token: null,
  isLoading: false,
  error: null,
};

// 异步登录
export const login = createAsyncThunk(
  'auth/login',
  async (credentials: LoginCredentials, { rejectWithValue }) => {
    try {
      const response = await authApi.login(credentials);
      await AsyncStorage.setItem('token', response.token);
      await AsyncStorage.setItem('user', JSON.stringify(response.user));
      return response;
    } catch (error: any) {
      return rejectWithValue(error.message);
    }
  }
);

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    logout: (state) => {
      state.user = null;
      state.token = null;
      AsyncStorage.multiRemove(['token', 'user']);
    },
    restoreToken: (state, action) => {
      state.token = action.payload.token;
      state.user = action.payload.user;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(login.pending, (state) => {
        state.isLoading = true;
        state.error = null;
      })
      .addCase(login.fulfilled, (state, action) => {
        state.isLoading = false;
        state.user = action.payload.user;
        state.token = action.payload.token;
      })
      .addCase(login.rejected, (state, action) => {
        state.isLoading = false;
        state.error = action.payload as string;
      });
  },
});

export const { logout, restoreToken } = authSlice.actions;
export default authSlice.reducer;
```

```typescript
// API层 (Axios封装)
// api/client.ts
import axios from 'axios';
import AsyncStorage from '@react-native-async-storage/async-storage';

const apiClient = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 10000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// 请求拦截器
apiClient.interceptors.request.use(
  async (config) => {
    const token = await AsyncStorage.getItem('token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);

// 响应拦截器
apiClient.interceptors.response.use(
  (response) => response.data,
  async (error) => {
    const originalRequest = error.config;

    // Token过期，尝试刷新
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      try {
        const refreshToken = await AsyncStorage.getItem('refreshToken');
        const response = await axios.post('/auth/refresh', { refreshToken });
        const { token } = response.data;
        
        await AsyncStorage.setItem('token', token);
        originalRequest.headers.Authorization = `Bearer ${token}`;
        
        return apiClient(originalRequest);
      } catch (refreshError) {
        // 刷新失败，登出
        await AsyncStorage.multiRemove(['token', 'refreshToken', 'user']);
        // 跳转到登录页
        return Promise.reject(refreshError);
      }
    }

    return Promise.reject(error);
  }
);

export default apiClient;
```

### 2.4 原生模块开发

```objc
// iOS原生模块 (Objective-C)
// RCTCalendarModule.h
#import <React/RCTBridgeModule.h>

@interface RCTCalendarModule : NSObject <RCTBridgeModule>
@end

// RCTCalendarModule.m
#import "RCTCalendarModule.h"
#import <React/RCTLog.h>

@implementation RCTCalendarModule

// 导出模块
RCT_EXPORT_MODULE();

// 导出方法
RCT_EXPORT_METHOD(addEvent:(NSString *)title
                  location:(NSString *)location
                  date:(NSDate *)date
                  resolver:(RCTPromiseResolveBlock)resolve
                  rejecter:(RCTPromiseRejectBlock)reject)
{
  @try {
    // 创建日历事件
    EKEventStore *store = [[EKEventStore alloc] init];
    [store requestAccessToEntityType:EKEntityTypeEvent completion:^(BOOL granted, NSError *error) {
      if (!granted) {
        reject(@