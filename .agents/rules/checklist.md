# 检查清单与裁决

适用：写规格或票据、派工给子 agent、或做验收裁决时读。微小改动（typo、单行修复）不走清单。

## 规则

1. **格式规范**：`- [ ] C<n> <可观察断言>｜证据：<命令>｜owner: dev|reviewer`。断言必须为可验证的客观结果，禁止主观定性描述。
2. **存放位置**：写入票据正文，工作区副本落 `.scratch/<repo>/<feature>/checklist.md`（或 `checklist-<task>.md`），禁止写入业务仓库。
3. **命令来源**：证据命令优先取自 `repos/<repo>/` 工程配置或文档（如 `AGENTS.md`、`Makefile`、`docs/standards/`），其次取自 `.agents/repos/<repo>/AGENTS.md` 中声明的验收口径。
4. **裁决格式与效力**：见 `.agents/rules/review.md` 规则 4、5；裁决编号必须与清单严格一致。
5. **审查分流**：清单为闭合项逐条确认，禁止直接改判。`code-review` 新发现仅「本期范围内的正确性、安全或数据错误」追加为新清单项；其余记入 `.scratch/<repo>/<feature>/followups.md`，不影响裁决。
6. **修改权限**：清单由规格起草者制定；dev 禁止删项或改断言，reviewer 禁止直接私自加项。
7. **决策可测**：plan 中每条关键边界规则（错误码映射、状态判定、过滤条件）至少对应一个 C 项，证据为具体测试用例名或命令。

## 检查

```bash
REPO=<repo>
F=<feature>

# 1) 清单与裁决编号一致性（差集为空即通过）
diff <(grep -o 'C[0-9]\+' .scratch/$REPO/$F/checklist*.md | sort -u) \
     <(grep -o 'C[0-9]\+' .scratch/$REPO/$F/verdicts/*.md | sort -u)

# 2) FAIL 项裁决一致性校验
grep -q 'FAIL' .scratch/$REPO/$F/verdicts/*.md && grep -q '## Verdict: FAIL' .scratch/$REPO/$F/verdicts/*.md
```
