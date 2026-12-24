# Postly

## 家族入口

- 使用 `{skills_root}/tlai-product/SKILL.md` 定位当前任务规则。产品方向与商业化资格查 `{products_root}/turlamai.github.io/PORTFOLIO.md`。本文件只放指针和不变式。

## 这是什么

把 Markdown 或 Obsidian 笔记构建成纯静态博客的命令行工具：`raco postly build` 出站，`raco postly serve` 本机预览。零运行时 JavaScript。配套的 Obsidian 插件在 `turlamai-labs/obsidian-postly`。

## 平台与入口

| 入口 | 技术栈 | 目录 | 状态 |
| --- | --- | --- | --- |
| CLI（即产品） | Racket | `main.rkt` | 可用 |
| agent 入口 | Racket | 同上，CLI 就是 agent 入口 | 可用 |

## 结构

- `main.rkt` — `raco postly` 命令入口：build / serve。
- `build.rkt`、`content.rkt` — Markdown 读取、路由、HTML 生成。
- `config.rkt` — 站点配置，只认内容根的 `postly.rkt`。
- `rss.rkt`、`serve.rkt` — RSS 与本机预览服务。
- `theme/` — 站点样式与模板。
- `example/` — 示例站；`example/demo` 是官网演示的源。
- `docs/` — 官网，其中 `docs/demo` 必须与 `example/demo` 的新鲜构建一致。

## 完成门禁

```sh
raco pkg install --auto --link "$PWD"
raco setup --check-pkg-deps postly
raco test test
```

改了 `example/demo` 后，用 `raco postly build example/demo --out <新目录>` 重建并整体替换 `docs/demo`；CI 会比对两者。

## 本仓不变式

- 内容是纯 Markdown：不用 YAML 配置，不依赖 frontmatter，站点配置只在 `postly.rkt`。
- 输出零运行时 JavaScript，不引入 CDN。
- 预览服务只绑定本机。
- 每次部署输出到全新目录并整体替换旧输出，撤下的文章不能残留在站上。

## 当前决策与发版

- 当前决策：免费本地工具，无收费计划。
- 发版：CI 为 `.github/workflows/ci.yml`；安装入口是 Racket 包目录的 `postly`。
- 公共文档英文默认，`README.zh-CN.md` 对等。
