# claude-code-sourcemap

[![linux.do](https://img.shields.io/badge/linux.do-huo0-blue?logo=linux&logoColor=white)](https://linux.do)

> [!WARNING]
> This repository is **unofficial** and is reconstructed from the public npm package and source map analysis, **for research purposes only**.
> It does **not** represent the original internal development repository structure.
>
> 本仓库为**非官方**整理版，基于公开 npm 发布包与 source map 分析还原，**仅供研究使用**。
> **不代表**官方原始内部开发仓库结构。
> 一切基于L站"飘然与我同"的情报提供

## 概述

本仓库通过 npm 发布包（`@anthropic-ai/claude-code`）内附带的 source map（`cli.js.map`）还原的 TypeScript 源码，版本为 `2.1.88`。

## 来源

- npm 包：[@anthropic-ai/claude-code](https://www.npmjs.com/package/@anthropic-ai/claude-code)
- 还原版本：`2.1.88`
- 还原文件数：**4756 个**（含 1884 个 `.ts`/`.tsx` 源文件）
- 还原方式：提取 `cli.js.map` 中的 `sourcesContent` 字段

## 目录结构

```
restored-src/src/
├── main.tsx              # CLI 入口
├── tools/                # 工具实现（Bash、FileEdit、Grep、MCP 等 30+ 个）
├── commands/             # 命令实现（commit、review、config 等 40+ 个）
├── services/             # API、MCP、分析等服务
├── utils/                # 工具函数（git、model、auth、env 等）
├── context/              # React Context
├── coordinator/          # 多 Agent 协调模式
├── assistant/            # 助手模式（KAIROS）
├── buddy/                # AI 伴侣 UI
├── remote/               # 远程会话
├── plugins/              # 插件系统
├── skills/               # 技能系统
├── voice/                # 语音交互
└── vim/                  # Vim 模式
```

## 声明

- 源码版权归 [Anthropic](https://www.anthropic.com) 所有
- 本仓库仅用于技术研究与学习，请勿用于商业用途
- 如有侵权，请联系删除

## 📊 Kod İstatistikleri

<!-- ceran-loc:start -->
> Kaynak: `ceran-loc v1.3.0` · git (.gitignore uygulandı) · 2026-11-27
> Hariç: ceran-loc

| Dosya | Kod | Yorum | Boş | Toplam |
|---:|---:|---:|---:|---:|
| 1.917 | **413.400** | 88.338 | 39.991 | 541.729 |

| Uzantı | Kod | Yorum | Boş | Dosya | Pay |
|---|---:|---:|---:|---:|---:|
| `.ts` | 275.389 | 75.022 | 32.744 | 1.337 | %66 |
| `.tsx` | 116.936 | 13.180 | 3.103 | 552 | %28 |
| `.js` | 13.292 | 134 | 3.312 | 19 | %3 |
| `.map` | 4.764 | 0 | 0 | 1 | %1 |
| `.node` | 2.884 | 0 | 797 | 2 | %0 |
| `.md` | 79 | 2 | 34 | 3 | %0 |
| `.json` | 33 | 0 | 0 | 1 | %0 |
| `.lock` | 21 | 0 | 0 | 1 | %0 |
| `(uzantısız)` | 2 | 0 | 1 | 1 | %0 |
<!-- ceran-loc:end -->
