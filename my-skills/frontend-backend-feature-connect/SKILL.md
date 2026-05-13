---
name: frontend-backend-feature-connect
description: Connects a frontend page to a Java backend mock API in three steps: analyze frontend page structure to identify required API contracts, generate Java Spring Boot Controller mock methods, then wire frontend service calls to the new endpoints. Use when user says "针对功能 [XXX]", "接入后端", "mock前端要的数据", or asks to connect a frontend module to a Java backend.
---

# Frontend-Backend Feature Connect

Three-step workflow to connect a frontend page to a Java Controller mock.

## Quick Start

```
针对功能：[区域管理]
前端路径：@fronted/permission-management-platform/
后端路径：@back/intern-perm-center/
```

## Workflow

### Step 1 — Analyze Frontend Page

- [ ] Read the target page component (`.vue` / `.tsx`)
- [ ] Identify all API calls: `axios`, `request()`, `useApi()`, service imports
- [ ] Extract: HTTP method, URL path, request params, expected response shape
- [ ] Note any mock JSON files currently used (`/data/**/*.json`)

### Step 2 — Generate Java Controller Mock

- [ ] Locate or create `MockXxxController.java` in `controller/mock/`
- [ ] Add `@RestController @RequestMapping` matching frontend URL prefix
- [ ] For each API: generate `@GetMapping`/`@PostMapping` with hardcoded mock data matching frontend's expected shape
- [ ] Ensure `@CrossOrigin` or global CORS config is present
- [ ] Compile check: `mvn compile -q` or `./gradlew compileJava`

### Step 3 — Wire Frontend to Backend

- [ ] If frontend has `MOCK=java` env mode: verify `vite.config` proxy routes to `http://localhost:8080`
- [ ] If frontend calls JSON file directly: replace with axios call to Java endpoint
- [ ] Run `pnpm serve:java` and verify network tab shows requests hitting Java API (not `/data/*.json`)

## Output Format

```
## [功能名] 接入报告
- 前端页面: src/views/XXX/index.vue
- 识别到的API:
  GET /api/xxx/list  → params: {page, size}  → 返回: {list:[], total:0}
  POST /api/xxx/save → body: {name, code}    → 返回: {id, success}
- 已生成: MockXxxController.java (2 endpoints)
- 前端接入状态: ✅ 代理配置正常 / ⚠️ 需修改 service/xxx.ts
```

## Notes

- Mock data should mirror real API shape — use realistic field names
- Avoid adding business logic to mock controllers; return static data only
- If page uses Pinia/Vuex store, trace the action → service → axios chain
