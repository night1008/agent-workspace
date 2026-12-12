# TypeScript 与前端规范

适用：修改 `repos/` 下 TypeScript / 前端代码（React、Next、Vite 等）时读。

## 规则

1. **既有范式优先**：严格沿用目标仓库现有的组件风格、样式方案（Tailwind / CSS Modules / UI 库）、状态库与路径别名，禁止引入第二套范式。
2. **文案语言**：用户可见文案使用中文且集中存放在常量或 i18n 配置中；内部日志与错误一律使用英文。
3. **禁止快照测试**：其余测试要求见 `.agents/rules/tests.md`。

## 检查

```bash
BASE=${BASE:-origin/main}

# 1) 类型检查
npx tsc --noEmit

# 2) Lint 与测试
npm run lint --if-present
npm run test --if-present

# 3) 检查新增的类型逃逸与快照
git diff "$BASE"...HEAD -U0 -- '*.ts' '*.tsx' \
  | grep -E '^\+' | grep -E '\bany\b|@ts-ignore|toMatchSnapshot' || echo '(无新增)'
```

判定：1、2 必须通过；若 3 存在新增项，任一无合规理由即判 FAIL。
