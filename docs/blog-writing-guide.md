# 博客写作方案

本仓库基于 Jekyll（jekyll-theme-yat）生成个人博客，文章放在 `_posts/` 目录。

## 文件命名

- 格式：`_posts/YYYY-MM-DD-<english-slug>.md`
- 示例：`2026-12-28-gout-and-uric-acid.md`
- slug 使用小写英文与连字符，不直接用中文或空格。

## Front Matter

```yaml
---
layout: post
title: 文章标题
author: eko.zhan
categories: Summary
tags: xxx
banner:
  image: ./assets/images/banners/blank.jpg
  opacity: 0.8
---
```

- `author` 统一写 `eko.zhan`。
- `categories` 沿用 `Summary`（除非有新的分类需求）。
- `tags` 用小写英文短词，如 `ffmpeg`、`windows`、`ai`、`charger`、`health`。
- `banner` 为必填项，见下方「封面图（banner）规则」。

## 封面图（banner）规则

- 所有文章（无论是否有正文图片）的 front matter 都必须包含 `banner` 配置，不得省略。
- 默认配置与 `_posts/2022-05-25-ffmpeg.md` 保持一致：

  ```yaml
  banner:
    image: ./assets/images/banners/blank.jpg
    opacity: 0.8
  ```

- 只有文章有专属封面图时，才把 `image` 换成 `assets/images/banners/` 下已存在的本地图片（如 `banner-1.jpg`），`opacity` 保持 `0.8`；不得引用外链图片或不存在的文件路径。

## 正文风格

- 使用中文写作，标题层级为 `##` / `###`，不使用「一、二、三」编号前缀（与 `_posts/2022-05-25-ffmpeg.md` 保持一致）。
- 信息尽量结构化：要点用列表，对比/参数/阶段用表格（表头 `| 参数 | 说明 |` 或类似两列表格），命令/代码用围栏代码块。
- 引用外部资料时在正文或文末「参考资料」中保留原始链接，并标注「数据来源」。
- 涉及医疗、用药等内容时，注明「详情请遵医嘱」，不添加原文以外的医疗建议。

## 图片处理

源素材中的图片应本地化到 `assets/images/posts/`，正文使用 markdown 图片语法引用本地路径，例如 `![痛风产生原理](/assets/images/posts/gout-principle.png)`。不引用源文外链图片（例如 CSDN 图片可能存在防盗链）。只有图片无法下载/迁移时，才按下方无图片文章的写法规则处理。

## 无图片文章的写法规则

触发条件：源素材没有图片，或外链图片无法迁移到本地时，一律按无图文章处理。

1. **不引用外链图片**：文章内不放 `![...](http...)`。
2. **参考 `_posts/2022-05-25-ffmpeg.md` 的写法**：
   - 不用图片表达信息，改用文字说明、表格、列表、引用块或代码块承载内容。
   - 小节直接以 `## 主题` 开头，每个小节内先给结论/说明，再用表格或列表展开细节。
   - 文末保留「## 参考资料」小节。
3. 源素材中图片承载的信息，用简洁的文字补足，不臆造原文没有的数据；源素材中留空的字段用 `——` 占位，不自行补充。
4. 宽表格按维度拆分为多个小节（如按大类分组），每个小节内用两列表格 `| 项目 | 说明 |` 承载，避免横向过宽。

## 参考文章

- 无图片风格参考：`_posts/2022-05-25-ffmpeg.md`
- 宽表格拆分 + 图片本地化示例：`_posts/2026-12-28-hypertension-medication.md`
- 有图/含表格文章参考：`_posts/2026-12-23-t2i-base-models.md`
- 有图 + 表格文章参考：`_posts/2026-12-28-ebike-voltage.md`
- 自定义样式文章参考：`_posts/2026-12-10-charging-compat.md`
