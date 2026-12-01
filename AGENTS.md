# AGENTS.md

Quick reference for agent sessions in this repo.

Media-generation application plugin package for `wdnwebui`. It provides
2 cards: `media-generator`（文生图，底座是 Qwen-Image-2.1，512×512，
RKNN3 / rk1820）与 `image-editor`（图生图 / 图编辑）。

## 仓库地址与同步策略（2026-11-10）

| 角色 | 地址 | 允许的操作 |
|---|---|---|
| **局域网主仓库** | http://10.10.10.10:8080/wardner | **pull + push** —— 唯一权威源，所有更新的第一站 |
| **GitHub** | https://github.com/rockchip-wardner | **只允许 push** —— 发布镜像，不从它 pull |
| **Gitee 国内镜像** | https://gitee.com/rockchip-wardner | **不允许任何 git 操作** —— 公开只读镜像，内容由上游自动同步 |

远端命名：`origin` = `git@10.10.10.10:wardner/wdnapps_media_generator.git`（局域网），
`github` = `git@github.com:rockchip-wardner/wdnapps_media_generator.git`（只 push）。

**提交顺序不可颠倒：先 `git push origin master`（局域网主仓库），再
`git push github master`（GitHub）。Gitee 一概不碰。** `master` 的跟踪分支指向
`origin`，裸 `git pull` / `git push` 即为对主仓库操作。拉取最新代码只走局域网
主仓库 —— 从 GitHub 拉的是「已发布出去的历史」，会让本地与主仓库分叉。

🚦 **推服务器前必须先征得用户同意（2026-11-12）。**

本地 `git commit` 不用问；**`git push` 一律先问**，用户明确点头再推：

> 「要把 wdnapps_media_generator 的这 N 个提交推到局域网主仓库（10.10.10.10）和 GitHub 吗？」

**不要顺手就推。** 理由：

* 推送是**对外**动作 —— GitHub 是公开镜像，推上去国际可见，撤不回来；
* 用户本地可能还有正在做的改动，先推会把半成品推成「最新」；
* 一次授权只覆盖当次问过的那个仓和那些提交，别顺手推广到别的仓。

顺序本身不变（先局域网、后 GitHub），只是**多了「先问」这一步**。

## 提交信息规范（2026-11-11）

**commit message 必须用英文。**

- 格式：Conventional Commits —— `type(scope): subject`，正文（若有）也用英文。
  例：`feat(media-generator): add an image-to-image card`
- 原因：本仓发布到公开的 GitHub 镜像（发布镜像 = 国际可见），提交历史是给国际读者
  看的 —— 中文提交信息让公开历史没法读。
- **只约束提交信息**：代码注释、docstring、仓内文档（AGENTS.md / README）仍按各仓
  现有的写法（中文没问题）。README 是中英双语，AGENTS.md 允许中文。


## Repo map (one-line each)

- `src/wdnapps_media_generator/cards/<card_id>/` — one directory per card: `manifest.json` + `api.py` / `service.py` + `static/`.
- The host discovers the cards through the `wdnwebui.cards` entry point group —— `manifest.json` 是宿主装载的唯一契约。
- `tests/` — unit tests.
- `src/wdnapps_media_generator/__init__.py` — the package version.

---

## ⚠️⚠️ 远端设备纪律：**不动、不用**（2026-12-01 用户定案 · 全仓适用）

> **一句话**：**不要去动远端设备的服务，也不要去用远端设备的服务。**
> 「远端设备」= LAN peer（`wdndds` 发现到的**别的板子**，在 `/api/compute`
> 里是 `_source="adopted"`）。

* ⇒ **本仓涉及**：图像编辑 / 图像生成送进模型的是**用户的图片与提示词**
  ⇒ `cards/image_editor/service.py` 与 `cards/media_generator/service.py`
  的 session 解析**必须**带 `include_remote=False`（取 session + 就绪
  探针两处都要）。
* ⇒ 本机没跑对应模型时报错，文案会直接说「本机已装 X，在**算力页**启用
  它即可」（见宿主 `registry._disabled_reason`）⇒ **不是永久不可用**。
* ⇒ **回归护栏**：宿主 `scripts/verify_local_only.py` 的 D 段用 AST 扫
  `app/` + **全部**插件仓 ⇒ 新增的 session 解析漏带开关会红。
