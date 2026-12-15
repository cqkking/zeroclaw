# WeChat `text_format` 增强

本分支基于 ZeroClaw 官方 `v0.9.1`（基线 commit `3dfe4a2932fcca1ba14b29137ecfdab5639ba048`），为个人微信 iLink Bot 增加出站文本格式选项。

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
4. `cargo build --locked -p zeroclaw --bin zeroclaw --features channel-wechat`
5. 运行 `target/debug/zeroclaw --version` 并上传 Linux x86_64 测试包。

x86_64 测试包仅用于 GitHub runner 的构建验收，不能装到 N60。模拟 iLink 测试验证发送内容，不验证微信客户端是否渲染 Markdown。

`kane/**` 分支通过上述检查后，额外构建 `aarch64-unknown-linux-musl` 版本。该任务检查 AArch64 ELF 不依赖动态加载器和共享库，用 QEMU 执行 `--version`，再上传 `zeroclaw-wechat-n60-aarch64-musl` 候选包，附 `SHA256SUMS` 和 `SOURCE_COMMIT`。

候选包不是 OpenWrt 固件，也不会自动部署。上线前，先对照本次 Actions 的提交 SHA 和压缩包 SHA-256，再在 N60 上用候选二进制验证 `--version`，不替换现有二进制、不启动第二个 daemon。正式切换需单独安排维护窗口，并备好当前二进制和配置用于回滚；切换后通过真实微信账号验证收发和文本显示。

本分支只包含源码、文档和 CI 配置，不包含微信账号状态、Token、Cookie、运行时数据库或个人聊天记录。
