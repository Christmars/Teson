# 性能测试详细指南

## 1. 性能测试概述

性能测试评估系统在不同负载条件下的响应性、稳定性、可扩展性和资源利用率，确保系统满足性能指标（SLA）并能在生产环境中稳定运行。

## 2. 性能测试类型

### 2.1 负载测试（Load Testing）

**目标**：模拟预期用户负载，验证系统在正常工作负载下的性能表现。

**关键指标**：
- 平均响应时间
- 吞吐率（RPS/TPS）
- 错误率
- 资源利用率（CPU/内存/磁盘/网络）

**示例场景**：
- 电商网站日常访问量：1000并发用户
- API网关日常流量：500 RPS
- 数据库日常查询负载：1000 QPS

### 2.2 压力测试（Stress Testing）

**目标**：逐渐增加负载直到系统崩溃，找出系统极限和瓶颈。

**关键问题**：
- 系统能承受的最大并发用户数？
- 系统在什么负载下开始拒绝请求？
- 系统崩溃后能否自动恢复？

**示例场景**：
- 逐步增加并发用户从1000到10000
- 持续增加API请求直到错误率>5%
- 模拟突发流量（Spike Testing）

### 2.3 稳定性测试（Soak Testing / Endurance Testing）

**目标**：长时间运行系统，检测内存泄漏、资源耗尽、性能衰减等问题。

**持续时间**：通常24小时、48小时或7天。

**检测问题**：
- 内存泄漏（Memory Leak）
- 数据库连接池耗尽
- 磁盘空间耗尽
- 缓存失效导致性能下降

### 2.4 峰值测试（Spike Testing）

**目标**：模拟突发流量，评估系统的弹性和恢复能力。

**示例场景**：
- 电商秒杀活动
- 热点新闻爆发访问
- 社交媒体病毒式传播

### 2.5 可扩展性测试（Scalability Testing）

**目标**：评估系统通过增加资源（横向/纵向扩展）提升性能的能力。

**测试维度**：
- **横向扩展**：增加服务器节点
- **纵向扩展**：增加服务器配置（CPU/内存）
- **数据库扩展**：读写分离、分库分表

## 3. 性能测试指标

### 3.1 响应时间指标

| 指标 | 说明 | 示例值 |
|------|------|----------|
| 平均响应时间（Avg Response Time） | 所有请求的平均响应时间 | 200ms |
| 中位数响应时间（Median） | 50%请求的响应时间 | 180ms |
| 90%响应时间（90th Percentile） | 90%请求的响应时间低于此值 | 350ms |
| 95%响应时间（95th Percentile） | 95%请求的响应时间低于此值 | 450ms |
| 99%响应时间（99th Percentile） | 99%请求的响应时间低于此值 | 800ms |
| 最小响应时间（Min） | 最快请求的响应时间 | 50ms |
| 最大响应时间（Max） | 最慢请求的响应时间 | 2000ms |

**SLA示例**：
```
API响应时间要求：
- 平均响应时间 < 200ms
- 90%响应时间 < 500ms
- 99%响应时间 < 1000ms
- 最大响应时间 < 2000ms
```

### 3.2 吞吐量指标

| 指标 | 说明 | 示例值 |
|------|------|----------|
| 每秒请求数（RPS/QPS） | 每秒处理的请求数 | 1000 RPS |
| 每秒事务数（TPS） | 每秒处理的事务数 | 500 TPS |
| 并发用户数（Concurrent Users） | 同时发送请求的用户数 | 5000用户 |
| 带宽利用率（Bandwidth Utilization） | 网络带宽使用率 | 80% |

**SLA示例**：
```
系统吞吐量要求：
- 支持10000并发用户
- 平均吞吐量 ≥ 1000 RPS
- 峰值吞吐量 ≥ 5000 RPS
```

### 3.3 资源利用率指标

| 指标 | 说明 | 警告阈值 | 严重阈值 |
|------|------|----------|----------|
| CPU利用率 | CPU使用百分比 | 70% | 85% |
| 内存利用率 | 内存使用百分比 | 75% | 90% |
| 磁盘IOPS | 磁盘每秒读写次数 | 根据磁盘类型 | 根据磁盘类型 |
| 磁盘使用率 | 磁盘空间使用百分比 | 80% | 90% |
| 网络带宽 | 网络吞吐量 | 70% | 85% |
| 数据库连接数 | 活跃数据库连接数 | 连接池的80% | 连接池的95% |

### 3.4 错误率指标

| 指标 | 说明 | SLA要求 |
|------|------|----------|
| 错误率（Error Rate） | 失败请求占总请求的百分比 | < 0.1% |
| 超时率（Timeout Rate） | 超时请求占总请求的百分比 | < 0.05% |
| HTTP 4xx错误率 | 客户端错误占比 | < 0.1% |
| HTTP 5xx错误率 | 服务端错误占比 | < 0.01% |

## 4. 性能测试工具

### 4.1 JMeter

**优势**：
- 开源免费
- GUI友好，易上手
- 插件丰富（Plugins Manager）
- 支持多协议（HTTP/HTTPS、JDBC、JMS、FTP等）
- 支持分布式测试

**劣势**：
- 资源消耗大（Java堆内存）
- GUI模式不适合大型测试
- 脚本维护成本较高

**典型使用场景**：
- Web应用负载测试
- API性能测试
- 数据库性能测试

**示例（JMeter测试计划）**：
```
Test Plan
├── Thread Group (100线程，10秒ramp-up，循环10次)
│   ├── HTTP Request Defaults (默认服务器：api.example.com)
│   ├── HTTP Cookie Manager
│   ├── Login Request (POST /api/login)
│   │   └── JSON Extractor (提取token)
│   ├── Get User Request (GET /api/users/${userId})
│   │   └── HTTP Header Manager (Authorization: Bearer ${token})
│   ├── View Results Tree (调试用，生产测试需禁用)
│   ├── Summary Report
│   └── Response Time Graph
```

**示例（JMeter命令行执行）**：
```bash
# 非GUI模式运行测试
jmeter -n -t test_plan.jmx -l results.jtl -e -o dashboard

# 参数说明：
# -n: 非GUI模式
# -t: 测试计划文件
# -l: 结果文件
# -e: 生成HTML报告
# -o: 报告输出目录
```

### 4.2 Gatling

**优势**：
- 基于Scala，高性能（单机上百万并发）
- DSL简洁易读
- 实时HTML报告美观
- 资源消耗低

**劣势**：
- 学习曲线较陡（需了解Scala或Kotlin）
- 插件生态不如JMeter丰富

**典型使用场景**：
- 高并发性能测试
- 需要精美实时报告
- 开发人员主导的性能测试

**示例（Gatling Scala脚本）**：
```scala
import io.gatling.core.Predef._
import io.gatling.http.Predef._
import scala.concurrent.duration._

class UserSimulation extends Simulation {
  
  val httpProtocol = http
    .baseUrl("https://api.example.com")
    .acceptHeader("application/json")
    .contentTypeHeader("application/json")
  
  val login = exec(
    http("Login")
      .post("/api/login")
      .body(StringBody("""{"username": "${username}", "password": "password123"}"""))
      .check(jsonPath("$.token").saveAs("token"))
  )
  
  val getUsers = exec(
    http("Get Users")
      .get("/api/users")
      .header("Authorization", "Bearer ${token}")
      .check(status.is(200))
  )
  
  val scn = scenario("User Scenario")
    .feed(csv("users.csv").circular)
    .exec(login)
    .pause(1)
    .exec(getUsers)
  
  setUp(
    scn.inject(
      rampUsers(1000).during(60.seconds),
      constantUsersPerSec(50).during(5.minutes)
    ).protocols(httpProtocol)
  )
}
```

### 4.3 Locust

**优势**：
- 基于Python，易学易用
- 分布式架构，支持大规模测试
- 代码定义测试场景，灵活可维护
- 实时Web UI监控

**劣势**：
- 性能不如Gatling（Python GIL限制）
- 默认不支持复杂的断言和检查

**典型使用场景**：
- Python技术栈的性能测试
- 快速原型验证
- 需要灵活定制测试逻辑

**示例（Locust Python脚本）**：
```python
# locustfile.py
from locust import HttpUser, task, between
import random

class UserBehavior(HttpUser):
    wait_time = between(1, 3)
    
    def on_start(self):
        """登录获取token"""
        response = self.client.post("/api/login", json={
            "username": "testuser",
            "password": "password123"
        })
        self.token = response.json()["token"]
    
    @task(3)  # 权重3，执行频率更高
    def get_users(self):
        self.client.get("/api/users", headers={
            "Authorization": f"Bearer {self.token}"
        })
    
    @task(1)  # 权重1，执行频率较低
    def get_user_by_id(self):
        user_id = random.randint(1, 1000)
        self.client.get(f"/api/users/{user_id}", headers={
            "Authorization": f"Bearer {self.token}"
        })
    
    @task(1)
    def create_user(self):
        self.client.post("/api/users", json={
            "username": f"user{random.randint(1, 10000)}",
            "email": f"user{random.randint(1, 10000)}@example.com",
            "password": "password123"
        }, headers={
            "Authorization": f"Bearer {self.token}"
        })

# 运行Locust
# 命令行：locust -f locustfile.py --users 1000 --spawn-rate 10 --host https://api.example.com
# 或访问Web UI：http://localhost:8089
```

### 4.4 k6

**优势**：
- 基于Go，高性能
- JavaScript/TypeScript编写测试脚本
- 与CI/CD集成友好
- 支持阈值（Thresholds）和趋势（Trends）
- 云原生设计

**劣势**：
- 相对较新，社区规模较小
- 不支持录制回放（需手写脚本）

**典型使用场景**：
- 云原生应用性能测试
- CI/CD集成
- 开发者驱动的性能测试

**示例（k6 JavaScript脚本）**：
```javascript
// load_test.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';

const errorRate = new Rate('errors');
const responseTime = new Trend('response_time');

export let options = {
  stages: [
    { duration: '2m', target: 100 },  //  ramp-up到100用户
    { duration: '5m', target: 100 },  // 保持100用户5分钟
    { duration: '2m', target: 0 },    //  ramp-down到0用户
  ],
  thresholds: {
    'http_req_duration': ['p(95)<500'],  // 95%请求响应时间<500ms
    'errors': ['rate<0.1'],               // 错误率<10%
  },
};

export default function () {
  // 登录
  let loginRes = http.post('https://api.example.com/api/login', JSON.stringify({
    username: 'testuser',
    password: 'password123'
  }), {
    headers: { 'Content-Type': 'application/json' }
  });
  
  check(loginRes, {
    'login successful': (r) => r.status === 200,
  }) || errorRate.add(1);
  
  let token = JSON.parse(loginRes.body).token;
  
  sleep(1);
  
  // 获取用户列表
  let getUsersRes = http.get('https://api.example.com/api/users', {
    headers: {
      'Authorization': `Bearer ${token}`,
      'Content-Type': 'application/json'
    }
  });
  
  check(getUsersRes, {
    'get users status is 200': (r) => r.status === 200,
    'get users response time < 500ms': (r) => r.timings.duration < 500,
  }) || errorRate.add(1);
  
  responseTime.add(getUsersRes.timings.duration);
  
  sleep(1);
}

// 运行k6
// k6 run load_test.js
// 或输出HTML报告：k6 run --out html=report.html load_test.js
```

### 4.5 WRK

**优势**：
- 超轻量级，性能极高
- 命令行使用，简单快捷
- 支持Lua脚本定制请求

**劣势**：
- 仅支持HTTP协议
- 不支持复杂的测试场景
- 无GUI，结果需自行解析

**典型使用场景**：
- 快速HTTP基准测试
- 微服务性能验证
- 开发人员快速验证

**示例（WRK命令）**：
```bash
# 基础基准测试：10并发，10秒，2线程
wrk -t2 -c10 -d10s https://api.example.com/api/users

# 使用Lua脚本定制请求
wrk -t4 -c100 -d30s -s post.lua https://api.example.com/api/users

# post.lua示例
#wrk.method = "POST"
#wrk.body   = '{"username":"testuser","password":"password123"}'
#wrk.headers["Content-Type"] = "application/json"
```

## 5. 性能测试最佳实践

### 5.1 测试环境准备

**环境一致性**：
- 测试环境应与生产环境尽可能一致（硬件、软件、配置、数据量）
- 使用容器化（Docker/Kubernetes）快速搭建环境
- 使用基础设施即代码（Terraform/Ansible）自动化环境配置

**数据准备**：
- 使用生产数据脱敏（脱敏工具：Tonic/DataMasker）
- 使用数据生成工具生成模拟数据（Faker/Mockaroo）
- 确保数据量接近生产环境

**网络模拟**：
- 使用网络模拟工具模拟真实网络条件（TC-NetEm/Traffic Control）
- 模拟弱网、高延迟、丢包等场景

### 5.2 测试场景设计

**基于真实用户行为**：
- 分析生产日志，提取真实用户行为模式
- 使用APDEX（Application Performance Index）定义用户满意度
- 设计典型用户旅程（User Journey）

**考虑业务峰值**：
- 识别业务峰值时段（如电商秒杀、演唱会抢票）
- 设计峰值测试场景（Spike Testing）
- 评估系统弹性和自动扩展能力

**覆盖关键业务流程**：
- 优先测试核心业务功能（如下单、支付）
- 覆盖关键API端点
- 考虑读写比例（如80%读、20%写）

### 5.3 监控与诊断

**系统级监控**：
- **CPU**：使用率、负载、上下文切换
- **内存**：使用率、Swap、OOM（Out of Memory）
- **磁盘**：IOPS、吞吐量、使用率
- **网络**：带宽、延迟、丢包率

**工具**：
- **Prometheus + Grafana**：监控与可视化
- **ELK Stack**（Elasticsearch + Logstash + Kibana）：日志分析
- **Jaeger/Zipkin**：分布式追踪
- **htop/iotop**：实时系统监控

**应用级监控**：
- **JVM**：GC频率、堆内存、线程数（Java应用）
- **Node.js**：Event Loop延迟、内存泄漏
- **数据库连接池**：活跃连接数、等待队列
- **缓存命中率**：Redis/Memcached命中率

**工具**：
- **New Relic**：APM（Application Performance Monitoring）
- **Datadog**：云原生监控
- **AppDynamics**：企业级APM
- **Pinpoint**：开源APM

**数据库监控**：
- **慢查询**：启用慢查询日志，分析执行计划（EXPLAIN）
- **索引使用率**：未使用索引、冗余索引
- **锁等待**：死锁、行锁等待
- **连接池**：连接泄漏、连接池耗尽

**工具**：
- **MySQL**：Performance Schema、pt-query-digest
- **PostgreSQL**：pg_stat_statements、pgBadger
- **MongoDB**：MongoDB Profiler、Ops Manager
- **Redis**：Redis MONITOR、Redis Insights

### 5.4 性能调优方法

**识别瓶颈**：
1. **监控指标**：从监控数据中识别异常指标
2. **分析日志**：从应用日志、数据库日志中定位错误
3. **线程堆栈**：分析线程堆栈，找出阻塞点
4. ** profiling**：使用profiler工具找出性能热点

**常见瓶颈与优化**：

| 瓶颈类型 | 表现 | 优化方案 |
|----------|------|----------|
| CPU瓶颈 | CPU利用率>85% | 优化算法、增加缓存、异步处理 |
| 内存瓶颈 | 内存利用率>90%、频繁GC | 优化内存使用、增加堆内存、调整GC策略 |
| 磁盘I/O瓶颈 | 磁盘IOPS高、延迟大 | 使用SSD、优化数据库查询、引入缓存 |
| 网络瓶颈 | 带宽利用率>85% | 压缩传输数据、使用CDN、优化协议 |
| 数据库瓶颈 | 慢查询、连接池耗尽 | 优化SQL、添加索引、读写分离、分库分表 |
| 锁竞争 | 线程阻塞、响应时间波动 | 减少锁粒度、使用乐观锁、异步处理 |

**迭代优化**：
```
性能测试 → 识别瓶颈 → 实施优化 → 重新测试 → 验证效果
```

## 6. 性能测试报告

### 6.1 报告结构

**1. 测试概述**：
- 测试目的
- 测试范围
- 测试环境
- 测试工具

**2. 测试结果与指标**：
- 响应时间（平均、中位数、90%、95%、99%）
- 吞吐量（RPS/TPS）
- 错误率
- 资源利用率（CPU/内存/磁盘/网络）

**3. 性能瓶颈分析**：
- 识别的瓶颈点
- 瓶颈原因分析
- 影响范围评估

**4. 优化建议**：
- 短期优化方案（快速见效）
- 长期优化方案（架构调整）
- 优先级排序

**5. 结论与建议**：
- 是否满足SLA
- 是否可以上线
- 后续性能监控建议

### 6.2 可视化图表

**响应时间分布图**：
- 横轴：响应时间区间
- 纵轴：请求数量
- 标注：平均、90%、95%、99%

**吞吐量趋势图**：
- 横轴：时间
- 纵轴：RPS/TPS
- 标注：平均吞吐量、峰值吞吐量

**资源利用率趋势图**：
- 横轴：时间
- 纵轴：资源利用率（%）
- 多条线：CPU、内存、磁盘、网络

**错误率趋势图**：
- 横轴：时间
- 纵轴：错误率（%）
- 标注：总错误率、各类错误占比

## 7. 性能测试参考资源

- [JMeter官方文档](https://jmeter.apache.org/)
- [Gatling官方文档](https://gatling.io/docs/)
- [Locust官方文档](https://docs.locust.io/)
- [k6官方文档](https://k6.io/docs/)
- [性能测试最佳实践（Martin Fowler）](https://martinfowler.com/articles/performance-testing.html)
- [Google SRE性能测试](https://sre.google/sre-book/load-balancing-frontend/)
