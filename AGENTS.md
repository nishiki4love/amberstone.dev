<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# amberstone.dev 协作指南

## 项目概览

这是一个基于 Next.js 16 App Router 和 Fumadocs MDX 的文档站点。

- 页面使用 `app/[lang]` locale 路由，当前支持 `en` 和 `cn`。
- 文档内容位于 `content/docs`，使用 Fumadocs 的点号命名约定；例如默认文档为 `page.mdx`，中文版本为 `page.cn.mdx`。
- `lib/source.ts` 负责 Fumadocs 内容源、页面树、OG 图片 URL 和 LLM Markdown 内容。
- `proxy.ts` 负责 locale 重定向和文档 HTML/Markdown 内容协商。
- `app/api/search/route.ts` 是 Fumadocs 文档搜索 API；LLM 与 OG 路由位于 `app/[lang]` 下。

## 常用命令

```bash
bun run dev
bun run build
bun run start
bun run types:check
bun run lint
bun run format
```

## 开发约定

- 修改文档时，默认语言文件必须存在；其他语言使用相同 slug 的 `.<locale>.mdx` 文件。
- 新增或修改 locale 页面时，使用 `source.getPage(slug, lang)`、`source.getPageTree(lang)` 和 `source.getPages(lang)` 获取对应语言内容。
- 页面内部链接需要保留当前 locale 前缀；不要绕过 `proxy.ts` 自行实现第二套语言路由。
- 保留 MDX 组件、代码块、URL 和代码标识符；只在确实需要时修改文档正文。
- `.next`、`.source` 和 `node_modules` 是生成或依赖目录，不要手动修改。

## 验证要求

如果全仓 `bun run lint` 因既有文件失败，需要区分基线问题与本次改动，并至少对本次修改文件执行定向检查。
