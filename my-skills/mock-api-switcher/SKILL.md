---
name: mock-api-switcher
description: Diagnoses and fixes frontend Mock API switching issues between static JSON mock files and Java Spring Boot Controller mock endpoints. Use when user says "pnpm serve:java 还是走json", "MOCK=java不生效", "mock切换失败", "还是调用json文件", or frontend requests are not hitting the Java mock backend after setting environment variables.
---

# Mock API Switcher

Diagnose why `MOCK=java` isn't routing to Java Controller, then fix it.

## Quick Start

```bash
# Expected: requests hit Java at http://localhost:8080
# Actual:   requests hit /data/permission/xxx.json
pnpm serve:java   # still calling JSON?  → run this skill
```

## Diagnosis Checklist

### Layer 1 — Environment Variable Injection

- [ ] Read `vite.config.ts` / `vue.config.js` — does it read `process.env.MOCK` or `import.meta.env.VITE_MOCK`?
- [ ] Check `package.json` scripts: does `serve:java` set `MOCK=java` or `VITE_MOCK=java`?
- [ ] Verify `.env.java` or `.env.local` exists and has `VITE_MOCK=java` (Vite requires `VITE_` prefix)

**Common fix:**
```json
// package.json
"serve:java": "VITE_MOCK=java vite --port 8084"
```

### Layer 2 — Vite Proxy Configuration

- [ ] In `vite.config.ts`, find `server.proxy` — does it conditionally activate based on MOCK mode?
- [ ] Check proxy target is `http://localhost:8080` (or correct Java port)
- [ ] Verify proxy `rewrite` rules match frontend API path prefix

**Common fix:**
```ts
// vite.config.ts
proxy: process.env.VITE_MOCK === 'java' ? {
  '/api': { target: 'http://localhost:8080', changeOrigin: true }
} : {}
```

### Layer 3 — Axios / Request Base URL

- [ ] Read `src/utils/request.ts` or `src/api/index.ts`
- [ ] Check `baseURL` — is it hardcoded to `/data/` or conditionally set?
- [ ] Check if `import.meta.env.VITE_MOCK` is read here

**Common fix:**
```ts
const baseURL = import.meta.env.VITE_MOCK === 'java'
  ? '/api'         // proxied to Java
  : '/data'        // static JSON
```

### Layer 4 — Static JSON Fallback in Components

- [ ] Grep for direct `fetch('/data/permission/` or `axios.get('/data/`
- [ ] These bypass the request util entirely → must be replaced with api service calls

### Layer 5 — Micro-frontend / Sub-app Isolation

- [ ] Check if project uses `qiankun` / `wujie` / `micro-app`
- [ ] Sub-apps may have their own `baseURL` — trace the specific page's own request config
- [ ] Verify port: main app `8084` vs sub-app `8081` vs Java `8080`

## Output Format

```
## Mock 切换诊断报告

### 问题根因
Layer 3: src/utils/request.ts baseURL 固定为 '/data'，未读取 VITE_MOCK 变量

### 已修复
- vite.config.ts: 新增条件代理 ✅
- src/utils/request.ts: baseURL 改为条件判断 ✅
- package.json: serve:java 加上 VITE_MOCK=java ✅

### 验证
pnpm serve:java → 访问 /InternalStaff → Network 应显示 http://localhost:8080/api/...
```

## Notes

- After fixing, verify with browser DevTools Network tab — look for requests to `localhost:8080` not `/data/`
- Use `playwright-ui-verifier` skill for automated verification
- If Java backend isn't running, requests will 404 — start it first with `java-backend-debug-startup`
