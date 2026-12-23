# LFExp-Node (CI only)

这个仓库只放 CI：源码在私有仓 `LFExp-private`，构建产物发布到本仓库的 Release。

- 触发：推送 `node-v*` 标签，或手动 `workflow_dispatch`（填版本号与私有仓 ref）。
- 产物：`lfexp-node-linux-amd64` / `lfexp-node-linux-arm64`（musl 静态）、各自 `.sha256`、`manifest.json`（给节点升级器用）。
- 需要的 secret：`PRIVATE_REPO_TOKEN`（fine-grained PAT，仅 `LFExp-private` 的 `Contents: Read`）。
