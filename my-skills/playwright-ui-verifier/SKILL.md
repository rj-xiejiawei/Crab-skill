---
name: playwright-ui-verifier
description: Uses Playwright to automate browser verification of frontend pages, checking network requests, page load status, and API routing. Use when user wants to verify "页面是否正常", "请求走的是json还是java", "用playwright检查一下", "UI验证", or needs to confirm mock API routing is working correctly in a running frontend app.
---

# Playwright UI Verifier

Launch browser via Playwright, navigate to pages, inspect network requests, report findings.

## Quick Start

```bash
# Install if not present
npm install --no-save playwright @playwright/test

# Run verification
npx playwright test --reporter=list
# or use inline script below
```

## Workflow

### Step 1 — Setup

- [ ] Check `package.json` for existing playwright config
- [ ] If missing: `npm install --no-save playwright`
- [ ] Identify target URL: usually `http://localhost:8084` or `http://127.0.0.1:8084`
- [ ] Ensure frontend is running (`pnpm serve:java` or `pnpm dev`)

### Step 2 — Write Verification Script

Create a one-off script (don't add to project permanently):

```js
// /tmp/verify-ui.js
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage();
  
  // Collect all network requests
  const requests = [];
  page.on('request', req => {
    if (req.resourceType() === 'fetch' || req.resourceType() === 'xhr') {
      requests.push({ url: req.url(), method: req.method() });
    }
  });

  // Navigate to target page
  await page.goto('http://localhost:8084/_/views/PermissionManage/InternalStaff/index');
  await page.waitForLoadState('networkidle');

  // Report
  console.log('\n=== Network Requests ===');
  requests.forEach(r => {
    const type = r.url.includes('/data/') ? '📄 JSON' 
               : r.url.includes(':8080') ? '✅ Java'
               : '❓ Other';
    console.log(`${type} ${r.method} ${r.url}`);
  });

  // Check page for error messages
  const errorText = await page.locator('text=功能无法正常运行').count();
  if (errorText > 0) {
    console.log('\n⚠️  Page shows error: "功能无法正常运行"');
    console.log(await page.content());
  }

  await browser.close();
})();
```

### Step 3 — Run & Interpret

```bash
node /tmp/verify-ui.js
```

**Interpret results:**
- `✅ Java` requests → mock switching is working
- `📄 JSON` requests → still using static files → trigger `mock-api-switcher` skill
- `⚠️ Page error` → route/component issue → check router config

### Step 4 — Multi-page Sweep

For checking multiple pages in one pass:

```js
const pages = [
  '/_/views/PermissionManage/InternalStaff/index',
  '/_/views/PermissionManage/ExternalStaff/index',
  '/_/views/PermissionManage/Region/index',
];
// Loop through pages array, collect per-page request summary
```

## Output Format

```
=== UI 验证报告 ===

页面: /PermissionManage/InternalStaff
  ✅ Java  GET  http://localhost:8080/api/permission/staff/list
  ✅ Java  POST http://localhost:8080/api/permission/staff/save
  
页面: /PermissionManage/Region  
  📄 JSON  GET  http://localhost:8084/data/permission/regionRules.json  ← 问题!

结论: Region 页面仍使用 JSON mock，需修复 → mock-api-switcher
```

## Notes

- Reference: [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) for advanced patterns
- `waitForLoadState('networkidle')` waits for all requests to finish — good for SPA pages
- For pages behind login, add auth steps before navigation
- Use `page.screenshot()` to capture visual state alongside network logs
