# Shell 脚本规范

适用于 `repos/` 下所有包含 `.sh` 的仓库。

## 规则

1. **执行边界**：在目标仓库根目录仅检查当前变更的 `.sh` 文件，禁止全局静默屏蔽警告；确需抑制某行警告时，须在目标行上方附带原因说明：
   ```bash
   BASE=${BASE:-$(git rev-parse --abbrev-ref origin/HEAD 2>/dev/null || echo origin/main)}
   shellcheck -x $(git diff --name-only "$BASE"...HEAD -- <改动目录> | grep '\.sh$')
   ```

## 检查

```bash
shellcheck -x $(git diff --name-only origin/master...HEAD -- <改动目录> | grep '\.sh$')
# 或针对单个文件：
shellcheck -x <变更的 .sh>   # 退出码 0 为通过
```
