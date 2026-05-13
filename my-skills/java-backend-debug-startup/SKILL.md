---
name: java-backend-debug-startup
description: Iteratively starts a Java Spring Boot backend project, analyzes startup logs to find errors, fixes configuration issues (Redis, database, port conflicts, missing beans), and repeats until the service starts successfully. Use when user says "启动后端", "编译运行后端", "启动失败分析", "ralph启动java", or a Spring Boot app fails to start and needs diagnosis.
---

# Java Backend Debug Startup

Ralph-loop: compile → start → analyze logs → fix → repeat until green.

## Quick Start

```bash
# Maven
cd back/intern-perm-center && mvn spring-boot:run -Dspring-boot.run.profiles=test

# Gradle  
./gradlew bootRun --args='--spring.profiles.active=test'
```

## Workflow

### Step 1 — Compile First

```bash
mvn compile -q 2>&1 | tail -30
# or
./gradlew compileJava 2>&1 | tail -30
```

Fix any compile errors before attempting to start.

### Step 2 — Start with Profile

```bash
# Run in background, capture logs
mvn spring-boot:run -Dspring-boot.run.profiles=test > /tmp/startup.log 2>&1 &
sleep 15
cat /tmp/startup.log | tail -60
```

### Step 3 — Log Triage

Look for these patterns:

| Pattern | Cause | Fix |
|---|---|---|
| `Connection refused` + Redis host | Redis unreachable | Update `application-test.yml` redis host/port/password |
| `Communications link failure` | DB unreachable | Check datasource URL, credentials |
| `Port 8080 already in use` | Port conflict | Kill existing process: `lsof -ti:8080 | xargs kill` |
| `No qualifying bean of type` | Missing bean/config | Check `@Component`/`@Service` scan paths |
| `Could not resolve placeholder` | Missing env var | Add to `application-test.yml` |
| `Caused by: java.lang.ClassNotFoundException` | Missing dependency | `mvn dependency:resolve` |

### Step 4 — Common Fixes

**Redis connection:**
```yaml
# application-test.yml
spring:
  redis:
    host: k8s-bj-test-nodeports.ruijie.com.cn
    port: 32172
    password: a0f0895ed2374408a5b1b712e2ac696f
```

**Disable auto-config if service not available:**
```yaml
spring:
  autoconfigure:
    exclude:
      - org.springframework.boot.autoconfigure.data.redis.RedisAutoConfiguration
```

**Check startup success:**
```bash
grep -E "Started|ERROR|WARN" /tmp/startup.log | tail -20
curl -s http://localhost:8080/actuator/health 2>/dev/null || echo "not ready"
```

### Step 5 — Verify Endpoints Reachable

```bash
# Test a mock endpoint
curl -s http://localhost:8080/api/permission/region/list | head -100
```

## Ralph Loop

Run up to 3 iterations:
1. Start → capture logs → identify error
2. Fix config/code → restart
3. If still failing after 3 iterations → escalate with full log to user

## Output Format

```
## Java 后端启动报告

### 迭代 1
错误: Redis Connection refused (host: localhost:6379)
修复: application-test.yml redis.host 改为 k8s-bj-test-nodeports.ruijie.com.cn:32172

### 迭代 2  
错误: Port 8080 already in use
修复: kill PID 12345

### 迭代 3
✅ 启动成功
Started InternPermCenterApplication in 8.3 seconds
健康检查: http://localhost:8080/actuator/health → {"status":"UP"}
```

## Notes

- Always use `env=test` / `profile=test` for local dev
- Reference working configs from sibling projects (e.g. `back/partners-center-admin`)
- If compilation fails due to Lombok/MapStruct, ensure annotation processor is configured in IDE
