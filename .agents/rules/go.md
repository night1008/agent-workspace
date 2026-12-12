# Go 规范

适用于 `repos/` 下所有 Go 仓库。

## 规则

1. **日志与错误文案**：`log.Msg()`、`errors.New()`、`fmt.Errorf()` 一律使用英文；中文仅限面向用户的 HTTP/UI 边界响应文案。
2. **并发测试**：并发时序用 `-race` 与同步屏障；测试分层见 `.agents/rules/tests.md`。

## 检查

改动后立即执行，禁止攒批：

```bash
gofmt -w <改动文件>
go build ./...
go test -race ./...
```
