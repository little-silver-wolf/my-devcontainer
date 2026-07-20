# Devcontainer 初始化模板

将本目录中的 `.devcontainer` 复制到新项目根目录：

```bash
cp -a ~/devcontainer-template/.devcontainer /path/to/project/
```

宿主机需要准备以下目录：

```bash
mkdir -p ~/.cc-switch ~/frp
```

模板会安装：

- Claude Code
- Codex CLI
- cc-switch CLI
- zsh 和 Oh My Zsh

Claude 和 Codex 配置使用 Docker 命名卷，在重建容器后保留。cc-switch 会在创建容器时从宿主机 `~/.cc-switch` 复制到容器，`~/frp` 会在每次容器启动时复制到容器的 `/home/node/frp`。

如果项目使用 frpc 从宿主机访问容器内的 Web 服务，需要在项目的 Compose `app` 服务中增加端口映射，例如：

```yaml
ports:
  - "127.0.0.1:3000:3000"
```
