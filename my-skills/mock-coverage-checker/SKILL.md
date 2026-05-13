---
name: mock-coverage-checker
description: Audits mock API coverage by scanning all frontend pages for required API calls, then comparing against existing Java Controller mock endpoints and frontend JSON mock files. Outputs a gap report with missing endpoints. Use when user asks "检查mock覆盖", "mock API覆盖全了吗", "哪些接口缺少mock", or wants to verify frontend-backend mock alignment before testing.
---

# Mock Coverage Checker

Scan frontend pages → list required APIs → diff against Java Controller mocks → report gaps.

## Quick Start

```
检查 mock API 覆盖情况:
前端: @fronted/permission-management-platform/
后端: @back/intern-perm-center/
```

## Workflow

### Step 1 — Collect Frontend API Calls

- [ ] Glob all `.vue`, `.ts` files under `src/views/` and `src/api/`
- [ ] Grep for: `axios.get|post|put|delete`, `request(`, `useRequest(`, `/data/permission/`
- [ ] List each unique URL path found, grouped by page/feature

### Step 2 — Collect JSON Mock Files

- [ ] Glob `public/data/**/*.json` or `mock/**/*.json`
- [ ] List each file path → derive URL it serves (e.g. `/data/permission/region.json`)

### Step 3 — Collect Java Controller Mock Endpoints

- [ ] Glob `**/controller/mock/**/*.java` or `**/*MockController.java`
- [ ] Extract `@RequestMapping`, `@GetMapping`, `@PostMapping` values
- [ ] Build list of Java-served paths

### Step 4 — Diff & Report

For each frontend API call, classify as:
- ✅ **Java Mock** — endpoint exists in Java Controller
- 📄 **JSON Mock** — served from static JSON file
- ❌ **Missing** — not found in either

## Output Format

```
## Mock 覆盖报告

### ✅ Java Controller Mock (n个)
- GET  /api/permission/region/list    → MockRegionController.java:32
- POST /api/permission/region/save    → MockRegionController.java:45

### 📄 JSON 静态文件 Mock (n个)
- GET  /data/permission/regionRules.json  → public/data/permission/regionRules.json

### ❌ 缺失 Mock (n个) — 需补充
- GET  /api/permission/staff/roles     → 前端: src/views/InternalStaff/index.vue:87
- POST /api/permission/post/batch      → 前端: src/api/post.ts:23

### 建议
1. 为缺失接口生成 MockXxxController.java
2. 将 JSON mock 迁移为 Java mock（若目标是 MOCK=java 模式）
```

## Notes

- Use Agent Teams to parallelize Step 1-3 across large codebases
- Focus on pages listed in router config (`src/router/`) to avoid scanning dead code
- If project uses OpenAPI/Swagger, cross-reference generated spec for accuracy
