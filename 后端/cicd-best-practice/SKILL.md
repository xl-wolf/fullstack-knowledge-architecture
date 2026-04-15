---
name: "cicd-best-practice"
description: "CI/CD持续集成与持续部署最佳实践。涵盖Jenkins、GitLab CI、GitOps、流水线设计、自动化测试、灰度发布等核心内容。"
layer: "架构层"
---

# CI/CD 持续集成与持续部署

> 企业级 DevOps 流水线完整指南
> 包含：Jenkins、GitLab CI、GitOps、自动化测试、灰度发布

---

## 目录

1. [CI/CD 概述](#一cicd-概述)
2. [Jenkins 实践](#二jenkins-实践)
3. [GitLab CI 实践](#三gitlab-ci-实践)
4. [GitOps 实践](#四gitops-实践)
5. [自动化测试](#五自动化测试)
6. [部署策略](#六部署策略)
7. [完整流水线案例](#七完整流水线案例)

---

## 一、CI/CD 概述

### 1.1 CI/CD 流程

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         CI/CD 完整流程                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  开发阶段                    集成阶段                    部署阶段        │
│                                                                         │
│  ┌─────────┐              ┌─────────┐              ┌─────────┐         │
│  │ 代码提交 │─────────────►│ 自动构建 │─────────────►│ 自动部署 │         │
│  │ (Git)   │   trigger    │ (Build) │              │ (Deploy)│         │
│  └─────────┘              └────┬────┘              └────┬────┘         │
│                                │                        │              │
│                                ▼                        ▼              │
│                         ┌─────────────┐          ┌─────────────┐       │
│                         │  代码扫描    │          │  蓝绿部署    │       │
│                         │  单元测试    │          │  金丝雀发布  │       │
│                         │  安全检测    │          │  滚动更新    │       │
│                         └─────────────┘          └─────────────┘       │
│                                                                         │
│  持续集成 (CI)              持续交付 (CD)              持续部署 (CD)     │
│  ─────────────────────────────────────────────────────────────────      │
│  • 代码合并                  • 制品生成                • 自动上线        │
│  • 自动构建                  • 环境部署                • 灰度发布        │
│  • 自动测试                  • 集成测试                • 回滚机制        │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1.2 CI/CD 工具对比

| 工具 | 类型 | 适用场景 | 优点 | 缺点 |
|------|------|---------|------|------|
| **Jenkins** | 开源/自托管 | 企业级复杂流水线 | 插件丰富、灵活 | 维护成本高 |
| **GitLab CI** | 集成在GitLab | GitLab用户 | 配置简单、一体化 | 功能相对简单 |
| **GitHub Actions** | 云原生 | GitHub项目 | 生态丰富、易用 | 依赖GitHub |
| **ArgoCD** | GitOps | K8s环境 | 声明式、可视化 | 仅K8s |
| **Tekton** | K8s原生 | 云原生CI/CD | 灵活、可组合 | 学习曲线陡 |

---

## 二、Jenkins 实践

### 2.1 Jenkins 架构

```
┌─────────────────────────────────────────────────────────────┐
│                   Jenkins 主从架构                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Jenkins Master (主节点)                  │   │
│  │                                                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  │   │
│  │  │  Web UI     │  │  Job调度    │  │  插件管理    │  │   │
│  │  │  配置管理    │  │  构建队列    │  │  权限控制    │  │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘  │   │
│  │                                                     │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │ 分配任务                        │
│           ┌───────────────┼───────────────┐                │
│           │               │               │                │
│           ▼               ▼               ▼                │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │ Agent-1     │  │ Agent-2     │  │ Agent-3     │        │
│  │ (构建节点)   │  │ (测试节点)   │  │ (部署节点)   │        │
│  │             │  │             │  │             │        │
│  │ • Maven     │  │ • JUnit     │  │ • Kubectl   │        │
│  │ • Node.js   │  │ • Selenium  │  │ • Helm      │        │
│  │ • Docker    │  │ • SonarQube │  │ • Ansible   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 2.2 Jenkins Pipeline

```groovy
// Jenkinsfile - 声明式流水线
pipeline {
    agent any
    
    environment {
        DOCKER_REGISTRY = 'registry.example.com'
        IMAGE_NAME = 'myapp'
        IMAGE_TAG = "${BUILD_NUMBER}"
        KUBE_NAMESPACE = 'production'
    }
    
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git rev-parse HEAD > commit-id.txt'
                script {
                    env.GIT_COMMIT = readFile('commit-id.txt').trim()
                }
            }
        }
        
        stage('Build') {
            parallel {
                stage('Backend Build') {
                    steps {
                        dir('backend') {
                            sh 'mvn clean package -DskipTests'
                            stash includes: 'target/*.jar', name: 'backend-jar'
                        }
                    }
                }
                stage('Frontend Build') {
                    steps {
                        dir('frontend') {
                            sh 'npm ci'
                            sh 'npm run build'
                            stash includes: 'dist/**', name: 'frontend-dist'
                        }
                    }
                }
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Test') {
                    steps {
                        dir('backend') {
                            sh 'mvn test'
                        }
                    }
                    post {
                        always {
                            junit 'backend/target/surefire-reports/*.xml'
                        }
                    }
                }
                stage('Integration Test') {
                    steps {
                        dir('backend') {
                            sh 'mvn verify -P integration-test'
                        }
                    }
                }
                stage('Code Quality') {
                    steps {
                        withSonarQubeEnv('SonarQube') {
                            dir('backend') {
                                sh 'mvn sonar:sonar'
                            }
                        }
                    }
                }
            }
        }
        
        stage('Security Scan') {
            steps {
                // 依赖漏洞扫描
                dependencyCheck additionalArguments: '''
                    -o ./
                    -s ./
                    -f XML
                ''', odcInstallation: 'OWASP-DC'
                
                dependencyCheckPublisher pattern: 'dependency-check-report.xml'
                
                // Docker镜像扫描
                sh '''
                    trivy image --exit-code 0 --severity HIGH,CRITICAL \
                        ${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}
                '''
            }
        }
        
        stage('Build Image') {
            steps {
                script {
                    def image = docker.build("${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG}")
                    
                    docker.withRegistry("https://${DOCKER_REGISTRY}", 'docker-registry-credentials') {
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }
        
        stage('Deploy to Dev') {
            when {
                branch 'develop'
            }
            steps {
                sh '''
                    kubectl set image deployment/myapp \
                        myapp=${DOCKER_REGISTRY}/${IMAGE_NAME}:${IMAGE_TAG} \
                        -n dev --record
                    kubectl rollout status deployment/myapp -n dev
                '''
            }
        }
        
        stage('Deploy to Staging') {
            when {
                branch 'release/*'
            }
            steps {
                sh '''
                    helm upgrade --install myapp ./helm-chart \
                        --namespace staging \
                        --set image.tag=${IMAGE_TAG} \
                        --wait --timeout 5m
                '''
            }
        }
        
        stage('Deploy to Production') {
            when {
                branch 'main'
            }
            steps {
                // 人工审批
                input message: '确认部署到生产环境？', ok: '部署'
                
                sh '''
                    helm upgrade --install myapp ./helm-chart \
                        --namespace ${KUBE_NAMESPACE} \
                        --set image.tag=${IMAGE_TAG} \
                        --values values-production.yaml \
                        --wait --timeout 10m
                '''
            }
        }
    }
    
    post {
        success {
            dingtalk(
                robot: 'jenkins-robot',
                type: 'MARKDOWN',
                text: """
                ## ✅ 构建成功
                
                - 项目: ${env.JOB_NAME}
                - 构建号: ${env.BUILD_NUMBER}
                - 分支: ${env.BRANCH_NAME}
                - 提交: ${env.GIT_COMMIT}
                - 持续时间: ${currentBuild.durationString}
                """
            )
        }
        failure {
            dingtalk(
                robot: 'jenkins-robot',
                type: 'MARKDOWN',
                text: """
                ## ❌ 构建失败
                
                - 项目: ${env.JOB_NAME}
                - 构建号: ${env.BUILD_NUMBER}
                - 分支: ${env.BRANCH_NAME}
                - 查看日志: ${env.BUILD_URL}console
                """
            )
        }
        always {
            cleanWs()
        }
    }
}
```

### 2.3 Jenkins K8s 部署

```yaml
# jenkins-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: jenkins
  namespace: devops
spec:
  replicas: 1
  selector:
    matchLabels:
      app: jenkins
  template:
    metadata:
      labels:
        app: jenkins
    spec:
      serviceAccountName: jenkins
      containers:
        - name: jenkins
          image: jenkins/jenkins:lts
          ports:
            - containerPort: 8080
            - containerPort: 50000
          env:
            - name: JAVA_OPTS
              value: "-Djenkins.install.runSetupWizard=false"
          volumeMounts:
            - name: jenkins-home
              mountPath: /var/jenkins_home
            - name: docker-sock
              mountPath: /var/run/docker.sock
            - name: maven-cache
              mountPath: /root/.m2
      volumes:
        - name: jenkins-home
          persistentVolumeClaim:
            claimName: jenkins-pvc
        - name: docker-sock
          hostPath:
            path: /var/run/docker.sock
        - name: maven-cache
          persistentVolumeClaim:
            claimName: maven-cache-pvc
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: jenkins
  namespace: devops
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: jenkins-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
  - kind: ServiceAccount
    name: jenkins
    namespace: devops
```

---

## 三、GitLab CI 实践

### 3.1 GitLab CI 配置

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - security
  - package
  - deploy

variables:
  DOCKER_REGISTRY: "registry.example.com"
  IMAGE_NAME: "${DOCKER_REGISTRY}/${CI_PROJECT_NAME}"
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository"
  GRADLE_OPTS: "-Dorg.gradle.daemon=false"

# 缓存配置
cache:
  key: ${CI_COMMIT_REF_SLUG}
  paths:
    - .m2/repository/
    - node_modules/
    - .gradle/

# 构建阶段
build-backend:
  stage: build
  image: maven:3.8-openjdk-17
  script:
    - cd backend
    - mvn compile -DskipTests
  artifacts:
    paths:
      - backend/target/classes
    expire_in: 1 hour

build-frontend:
  stage: build
  image: node:18-alpine
  script:
    - cd frontend
    - npm ci --cache .npm --prefer-offline
    - npm run build
  artifacts:
    paths:
      - frontend/dist
    expire_in: 1 hour

# 测试阶段
unit-test:
  stage: test
  image: maven:3.8-openjdk-17
  script:
    - cd backend
    - mvn test
  artifacts:
    reports:
      junit: backend/target/surefire-reports/TEST-*.xml
    paths:
      - backend/target/site/jacoco
  coverage: '/Total.*?([0-9]{1,3})%/'

integration-test:
  stage: test
  image: maven:3.8-openjdk-17
  services:
    - name: mysql:8.0
      alias: mysql
    - name: redis:7-alpine
      alias: redis
  variables:
    MYSQL_ROOT_PASSWORD: test
    MYSQL_DATABASE: testdb
    SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/testdb
    SPRING_REDIS_HOST: redis
  script:
    - cd backend
    - mvn verify -P integration-test

# 安全扫描
sonarqube:
  stage: security
  image: sonarsource/sonar-scanner-cli:latest
  script:
    - sonar-scanner
      -Dsonar.projectKey=${CI_PROJECT_NAME}
      -Dsonar.sources=.
      -Dsonar.host.url=${SONAR_HOST}
      -Dsonar.login=${SONAR_TOKEN}
      -Dsonar.gitlab.project_id=${CI_PROJECT_ID}
      -Dsonar.gitlab.commit_sha=${CI_COMMIT_SHA}

dependency-scan:
  stage: security
  image: owasp/dependency-check:latest
  script:
    - /usr/share/dependency-check/bin/dependency-check.sh
      --project "${CI_PROJECT_NAME}"
      --scan .
      --format XML
      --format HTML
  artifacts:
    paths:
      - dependency-check-report.html
    expire_in: 1 week

# 打包阶段
docker-build:
  stage: package
  image: docker:24-dind
  services:
    - docker:24-dind
  before_script:
    - docker login -u ${CI_REGISTRY_USER} -p ${CI_REGISTRY_PASSWORD} ${DOCKER_REGISTRY}
  script:
    - docker build -t ${IMAGE_NAME}:${CI_COMMIT_SHA} .
    - docker tag ${IMAGE_NAME}:${CI_COMMIT_SHA} ${IMAGE_NAME}:latest
    - docker push ${IMAGE_NAME}:${CI_COMMIT_SHA}
    - docker push ${IMAGE_NAME}:latest
  only:
    - main
    - develop

# 部署阶段
deploy-dev:
  stage: deploy
  image: bitnami/kubectl:latest
  environment:
    name: development
    url: https://dev.example.com
  script:
    - kubectl config use-context dev
    - kubectl set image deployment/app app=${IMAGE_NAME}:${CI_COMMIT_SHA} -n dev
    - kubectl rollout status deployment/app -n dev
  only:
    - develop

deploy-staging:
  stage: deploy
  image: dtzar/helm-kubectl:latest
  environment:
    name: staging
    url: https://staging.example.com
  script:
    - helm upgrade --install app ./helm-chart
      --namespace staging
      --set image.tag=${CI_COMMIT_SHA}
      --wait
  only:
    - main

deploy-production:
  stage: deploy
  image: dtzar/helm-kubectl:latest
  environment:
    name: production
    url: https://example.com
  when: manual
  script:
    - helm upgrade --install app ./helm-chart
      --namespace production
      --set image.tag=${CI_COMMIT_SHA}
      --values values-production.yaml
      --wait
  only:
    - tags
```

### 3.2 GitLab CI 高级特性

```yaml
# 矩阵构建
test:matrix:
  parallel:
    matrix:
      - PROVIDER: [aws, gcp, azure]
        STACK: [monitoring, app1, app2]
  script:
    - echo "Testing ${STACK} on ${PROVIDER}"

# 父子流水线
trigger-child:
  stage: deploy
  trigger:
    include: .gitlab/deploy.yml
    strategy: depend

# 动态子流水线
generate-config:
  stage: build
  script:
    - ./generate-ci-config.sh > generated-config.yml
  artifacts:
    paths:
      - generated-config.yml
trigger-dynamic:
  stage: deploy
  trigger:
    include:
      - artifact: generated-config.yml
        job: generate-config
```

---

## 四、GitOps 实践

### 4.1 GitOps 架构

```
┌─────────────────────────────────────────────────────────────┐
│                   GitOps 架构                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────┐              ┌─────────────┐              │
│  │   Git 仓库   │              │  镜像仓库    │              │
│  │             │              │             │              │
│  │ ┌─────────┐ │              │ ┌─────────┐ │              │
│  │ │App Code │ │   CI构建      │ │v1.2.3   │ │              │
│  │ │(Source) │ │─────────────►│ │(Image)  │ │              │
│  │ └─────────┘ │              │ └─────────┘ │              │
│  │             │              │             │              │
│  │ ┌─────────┐ │              │             │              │
│  │ │Manifests│ │              │             │              │
│  │ │(K8s YAML│ │              │             │              │
│  │ │ Helm)   │ │              │             │              │
│  │ └────┬────┘ │              │             │              │
│  └──────┼──────┘              └─────────────┘              │
│         │                                                   │
│         │ 监控并同步                                          │
│         ▼                                                   │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  ArgoCD / Flux                       │   │
│  │                                                     │   │
│  │  1. 监听Git仓库变更                                    │   │
│  │  2. 对比期望状态与实际状态                              │   │
│  │  3. 自动同步到K8s集群                                  │   │
│  │                                                     │   │
│  └────────────────────────┬────────────────────────────┘   │
│                           │                                │
│                           ▼                                │
│  ┌─────────────────────────────────────────────────────┐   │
│  │              Kubernetes 集群                         │   │
│  │                                                     │   │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐             │   │
│  │  │ App v1  │  │ App v2  │  │ App v3  │             │   │
│  │  │(Running)│  │(Running)│  │(Running)│             │   │
│  │  └─────────┘  └─────────┘  └─────────┘             │   │
│  │                                                     │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  原则：Git是唯一的真实来源 (Single Source of Truth)          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 4.2 ArgoCD 配置

```yaml
# ArgoCD Application 配置
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/example/gitops-repo.git
    targetRevision: main
    path: apps/myapp/overlays/production
    helm:
      valueFiles:
        - values-production.yaml
      parameters:
        - name: image.tag
          value: v1.2.3
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true        # 自动删除多余资源
      selfHeal: true     # 自动修复漂移
      allowEmpty: false
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  revisionHistoryLimit: 10
```

### 4.3 ArgoCD 应用集

```yaml
# ApplicationSet - 多环境管理
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: myapp
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - cluster: dev
            url: https://dev-k8s.example.com
            namespace: dev
            replicas: 1
          - cluster: staging
            url: https://staging-k8s.example.com
            namespace: staging
            replicas: 2
          - cluster: production
            url: https://prod-k8s.example.com
            namespace: production
            replicas: 3
  template:
    metadata:
      name: '{{cluster}}-myapp'
    spec:
      project: default
      source:
        repoURL: https://github.com/example/gitops-repo.git
        targetRevision: main
        path: apps/myapp
        helm:
          parameters:
            - name: replicaCount
              value: '{{replicas}}'
      destination:
        server: '{{url}}'
        namespace: '{{namespace}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

### 4.4 Argo Rollouts 灰度发布

```yaml
# Argo Rollout 金丝雀发布
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: myapp
  namespace: production
spec:
  replicas: 10
  strategy:
    canary:
      canaryService: myapp-canary
      stableService: myapp-stable
      trafficRouting:
        nginx:
          stableIngress: myapp-ingress
          annotationPrefix: nginx.ingress.kubernetes.io
      steps:
        # 第1步：发布10%流量到金丝雀
        - setWeight: 10
        - pause: {duration: 10m}  # 观察10分钟
        
        # 第2步：发布30%流量
        - setWeight: 30
        - pause: {duration: 10m}
        
        # 第3步：发布60%流量
        - setWeight: 60
        - pause: {duration: 10m}
        
        # 第4步：发布100%流量
        - setWeight: 100
        
      analysis:
        templates:
          - templateName: success-rate
        args:
          - name: service-name
            value: myapp
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myapp:v1.2.3
          ports:
            - containerPort: 8080
---
# 分析模板
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: success-rate
spec:
  metrics:
    - name: success-rate
      interval: 1m
      count: 5
      successCondition: result[0] >= 0.95
      provider:
        prometheus:
          address: http://prometheus:9090
          query: |
            sum(rate(http_requests_total{service="{{args.service-name}}",status=~"2.."}[1m]))
            /
            sum(rate(http_requests_total{service="{{args.service-name}}"}[1m]))
```

---

## 五、自动化测试

### 5.1 测试金字塔

```
┌─────────────────────────────────────────────────────────────┐
│                    测试金字塔                                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│                         /\
                        /  \
                       / E2E\      ← 端到端测试 (10%)
                      / 测试  \        用户场景、Selenium
                     /──────────\
                    /            \
                   /   集成测试    \   ← 集成测试 (30%)
                  /   API测试      \      服务间调用
                 /──────────────────\
                /                    \
               /      单元测试         \  ← 单元测试 (60%)
              /    函数/方法测试         \     核心业务逻辑
             /──────────────────────────\
│                                                             │
│  原则：底层测试快速、便宜、稳定                                    │
│       顶层测试慢速、昂贵、脆弱                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 5.2 单元测试

```java
// JUnit 5 + Mockito 单元测试
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {
    
    @Mock
    private OrderRepository orderRepository;
    
    @Mock
    private InventoryService inventoryService;
    
    @InjectMocks
    private OrderService orderService;
    
    @Test
    @DisplayName("创建订单成功")
    void createOrder_Success() {
        // Given
        CreateOrderRequest request = new CreateOrderRequest();
        request.setUserId(1L);
        request.setSkuId(100L);
        request.setQuantity(2);
        
        when(inventoryService.checkStock(100L, 2)).thenReturn(true);
        when(orderRepository.save(any(Order.class))).thenAnswer(i -> i.getArgument(0));
        
        // When
        Order order = orderService.createOrder(request);
        
        // Then
        assertNotNull(order);
        assertEquals(1L, order.getUserId());
        assertEquals(OrderStatus.PENDING_PAY, order.getStatus());
        
        verify(inventoryService).checkStock(100L, 2);
        verify(inventoryService).deductStock(100L, 2);
        verify(orderRepository).save(any(Order.class));
    }
    
    @Test
    @DisplayName("库存不足时创建订单失败")
    void createOrder_InsufficientStock() {
        // Given
        CreateOrderRequest request = new CreateOrderRequest();
        request.setSkuId(100L);
        request.setQuantity(10);
        
        when(inventoryService.checkStock(100L, 10)).thenReturn(false);
        
        // When & Then
        assertThrows(InsufficientStockException.class, () -> {
            orderService.createOrder(request);
        });
        
        verify(inventoryService).checkStock(100L, 10);
        verify(inventoryService, never()).deductStock(anyLong(), anyInt());
        verify(orderRepository, never()).save(any());
    }
}
```

### 5.3 集成测试

```java
// Spring Boot 集成测试
@SpringBootTest
@AutoConfigureMockMvc
@Testcontainers
class OrderControllerIntegrationTest {
    
    @Container
    static MySQLContainer<?> mysql = new MySQLContainer<>("mysql:8.0")
        .withDatabaseName("testdb")
        .withUsername("test")
        .withPassword("test");
    
    @Container
    static GenericContainer<?> redis = new GenericContainer<>("redis:7-alpine")
        .withExposedPorts(6379);
    
    @Autowired
    private MockMvc mockMvc;
    
    @Autowired
    private ObjectMapper objectMapper;
    
    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", mysql::getJdbcUrl);
        registry.add("spring.datasource.username", mysql::getUsername);
        registry.add("spring.datasource.password", mysql::getPassword);
        registry.add("spring.redis.host", redis::getHost);
        registry.add("spring.redis.port", redis::getFirstMappedPort);
    }
    
    @Test
    @DisplayName("创建订单接口集成测试")
    void createOrder_Integration() throws Exception {
        // Given
        CreateOrderRequest request = new CreateOrderRequest();
        request.setUserId(1L);
        request.setSkuId(100L);
        request.setQuantity(1);
        
        // When & Then
        mockMvc.perform(post("/api/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content(objectMapper.writeValueAsString(request))
                .header("Authorization", "Bearer " + getTestToken()))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.id").isNotEmpty())
            .andExpect(jsonPath("$.status").value("PENDING_PAY"))
            .andDo(print());
    }
}
```

### 5.4 E2E 测试

```javascript
// Cypress E2E 测试
describe('订单流程', () => {
  beforeEach(() => {
    cy.login('test@example.com', 'password');
  });

  it('完整下单流程', () => {
    // 浏览商品
    cy.visit('/products');
    cy.get('[data-testid="product-100"]').click();
    
    // 加入购物车
    cy.get('[data-testid="add-to-cart"]').click();
    cy.get('[data-testid="cart-count"]').should('contain', '1');
    
    // 结算
    cy.get('[data-testid="checkout"]').click();
    cy.url().should('include', '/checkout');
    
    // 填写地址
    cy.get('[data-testid="address-input"]').type('测试地址');
    cy.get('[data-testid="phone-input"]').type('13800138000');
    
    // 提交订单
    cy.get('[data-testid="submit-order"]').click();
    
    // 验证订单创建成功
    cy.url().should('include', '/order-success');
    cy.get('[data-testid="order-id"]').should('be.visible');
    
    // 验证订单详情
    cy.get('[data-testid="order-id"]').invoke('text').then((orderId) => {
      cy.visit(`/orders/${orderId}`);
      cy.get('[data-testid="order-status"]').should('contain', '待支付');
    });
  });

  it('库存不足时下单失败', () => {
    cy.visit('/products/999');  // 库存为0的商品
    cy.get('[data-testid="add-to-cart"]').should('be.disabled');
    cy.get('[data-testid="stock-warning"]').should('contain', '暂时缺货');
  });
});
```

---

## 六、部署策略

### 6.1 部署策略对比

| 策略 | 描述 | 优点 | 缺点 | 适用场景 |
|------|------|------|------|---------|
| **滚动更新** | 逐个替换实例 | 简单、资源占用少 | 回滚慢 | 通用场景 |
| **蓝绿部署** | 两套环境切换 | 零停机、快速回滚 | 资源翻倍 | 关键业务 |
| **金丝雀** | 小流量验证 | 风险可控、可监控 | 复杂 | 大版本更新 |
| **A/B测试** | 按用户分流 | 数据驱动决策 | 复杂 | 产品验证 |

### 6.2 蓝绿部署

```yaml
# 蓝绿部署配置
apiVersion: v1
kind: Service
metadata:
  name: myapp
  namespace: production
spec:
  selector:
    app: myapp
    version: blue  # 切换到 green 完成发布
  ports:
    - port: 80
      targetPort: 8080
---
# 蓝色版本 (当前运行)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-blue
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: blue
  template:
    metadata:
      labels:
        app: myapp
        version: blue
    spec:
      containers:
        - name: myapp
          image: myapp:v1.0.0
---
# 绿色版本 (新版本)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp-green
  namespace: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
      version: green
  template:
    metadata:
      labels:
        app: myapp
        version: green
    spec:
      containers:
        - name: myapp
          image: myapp:v2.0.0
```

### 6.3 金丝雀发布脚本

```bash
#!/bin/bash
# canary-deploy.sh

APP_NAME="myapp"
NAMESPACE="production"
NEW_VERSION="$1"
CANARY_PERCENTAGE="$2"

if [ -z "$NEW_VERSION" ] || [ -z "$CANARY_PERCENTAGE" ]; then
    echo "Usage: $0 <version> <percentage>"
    exit 1
fi

echo "开始金丝雀发布: $NEW_VERSION ($CANARY_PERCENTAGE%)"

# 1. 部署金丝雀版本
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ${APP_NAME}-canary
  namespace: ${NAMESPACE}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: ${APP_NAME}
      version: canary
  template:
    metadata:
      labels:
        app: ${APP_NAME}
        version: canary
    spec:
      containers:
        - name: ${APP_NAME}
          image: ${APP_NAME}:${NEW_VERSION}
EOF

# 2. 配置流量分发
cat <<EOF | kubectl apply -f -
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: ${APP_NAME}
  namespace: ${NAMESPACE}
spec:
  hosts:
    - ${APP_NAME}
  http:
    - match:
        - headers:
            canary:
              exact: "true"
      route:
        - destination:
            host: ${APP_NAME}
            subset: canary
    - route:
        - destination:
            host: ${APP_NAME}
            subset: stable
          weight: $((100 - CANARY_PERCENTAGE))
        - destination:
            host: ${APP_NAME}
            subset: canary
          weight: ${CANARY_PERCENTAGE}
EOF

echo "金丝雀部署完成，正在监控..."

# 3. 监控指标
sleep 60
ERROR_RATE=$(curl -s "http://prometheus:9090/api/v1/query?query=..." | jq '.data.result[0].value[1]')

echo "当前错误率: ${ERROR_RATE}"

if (( $(echo "$ERROR_RATE > 0.01" | bc -l) )); then
    echo "错误率过高，开始回滚..."
    kubectl delete deployment ${APP_NAME}-canary -n ${NAMESPACE}
    exit 1
fi

echo "金丝雀发布成功！"
```

---

## 七、完整流水线案例

### 7.1 微服务完整流水线

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    微服务 CI/CD 完整流水线                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  代码提交                                                                │
│     │                                                                   │
│     ▼                                                                   │
│  ┌─────────────┐                                                        │
│  │ 代码扫描     │──► SonarQube 质量门禁                                  │
│  │ • 代码规范   │                                                        │
│  │ • 漏洞检测   │                                                        │
│  └──────┬──────┘                                                        │
│         │ 通过                                                          │
│         ▼                                                               │
│  ┌─────────────┐                                                        │
│  │ 单元测试     │──► 覆盖率 > 80%                                        │
│  │ • JUnit     │                                                        │
│  │ • Mockito   │                                                        │
│  └──────┬──────┘                                                        │
│         │ 通过                                                          │
│         ▼                                                               │
│  ┌─────────────┐                                                        │
│  │ 构建镜像     │──► Docker Build                                        │
│  │ • 多阶段构建 │                                                        │
│  │ • 镜像扫描   │──► Trivy 安全扫描                                       │
│  └──────┬──────┘                                                        │
│         │ 通过                                                          │
│         ▼                                                               │
│  ┌─────────────┐                                                        │
│  │ 集成测试     │──► Testcontainers                                       │
│  │ • API测试   │                                                        │
│  │ • 契约测试   │                                                        │
│  └──────┬──────┘                                                        │
│         │ 通过                                                          │
│         ▼                                                               │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐               │
│  │ 部署到开发   │────►│ 部署到测试   │────►│ 部署到生产   │               │
│  │ • 自动部署   │     │ • 自动部署   │     │ • 人工审批   │               │
│  │ • 冒烟测试   │     │ • E2E测试   │     │ • 金丝雀发布 │               │
│  └─────────────┘     └─────────────┘     └─────────────┘               │
│                                                 │                       │
│                                                 ▼                       │
│                                          ┌─────────────┐               │
│                                          │ 监控验证     │               │
│                                          │ • 错误率     │               │
│                                          │ • 响应时间   │               │
│                                          │ • 业务指标   │               │
│                                          └──────┬──────┘               │
│                                                 │                       │
│                                         ┌───────┴───────┐              │
│                                         ▼               ▼              │
│                                   ┌─────────┐     ┌─────────┐          │
│                                   │ 发布成功 │     │ 自动回滚 │          │
│                                   └─────────┘     └─────────┘          │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 7.2 环境管理

```yaml
# 环境配置管理
# values-dev.yaml (开发环境)
replicaCount: 1

resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 256Mi

autoscaling:
  enabled: false

ingress:
  host: dev-api.example.com

config:
  logLevel: DEBUG
  dbPoolSize: 5

---
# values-production.yaml (生产环境)
replicaCount: 3

resources:
  limits:
    cpu: 2000m
    memory: 2Gi
  requests:
    cpu: 500m
    memory: 1Gi

autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

ingress:
  host: api.example.com
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "100"

config:
  logLevel: WARN
  dbPoolSize: 20
  
podDisruptionBudget:
  enabled: true
  minAvailable: 2
```

---

**文档结束**
