# WeChat `text_format` 增强

本分支基于 ZeroClaw 官方 `v0.9.0`（基线 commit `6c78ba59bce6a3d5079cf0c0310488770e264ad4`），为个人微信 iLink Bot 增加出站文本格式选项。

## 行为

```toml
[channels.wechat.default]
enabled = true
text_format = "native"
```

- `plain`：默认值，保持历史行为，发送前移除 Markdown 标记。
- `native`：将原始 Markdown 文本放入 iLink 文本消息；最终是否渲染由微信客户端/API 决定。

保持 `plain` 默认值是为了兼容已有配置和旧客户端。

## 验证

GitHub Actions 工作流 `.github/workflows/wechat-enhanced.yml` 执行：

1. `cargo fmt --all -- --check`
2. `cargo check --locked -p zeroclaw-channels --features channel-wechat`
3. `cargo test --locked -p zeroclaw-channels --features channel-wechat wechat`
4. `cargo check --locked --features channel-wechat`

本分支只包含源码、文档和 CI 配置，不包含微信账号状态、Token、Cookie、运行时数据库或个人聊天记录。
