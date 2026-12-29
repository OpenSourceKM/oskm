![OSKM](https://img.shields.io/static/v1?label=OSKM&message=%E5%BC%80%E6%BA%90%E7%9F%A5%E8%AF%86%E5%9C%B0%E5%9B%BE&color=blue)
[![License: CC BY SA 4.0](https://img.shields.io/badge/License-CC_BY_SA_4.0-green.svg)](https://creativecommons.org/licenses/by/4.0/)
[![GH Discussions](https://img.shields.io/badge/OSKM-Discussions-green)](https://github.com/orgs/OpenSourceKM/discussions)

# OSKM 是什么？

OSKM ~ Knowledge Map of Open Source 开源知识地图，旨在通过开放协作来开发和维护一个开源领域的公共知识地图，用于指导个人及组织学习、研究、使用、参与贡献开源，以及创建自己的开源项目与社区，制定自己的开源战略，从而推动实现开源生态的可持续发展。

在大模型时代，OSKM 的定位从「开源知识导航」扩展为**开源与开放 AI 的公共知识底座**：以结构化本体、稳定 ID 与可核验的权威出处，为人和 AI Agent 提供可引用的中文知识框架。

## 1 单一数据源与多端渲染

本仓库以 [`ontology/nodes.json`](ontology/nodes.json) 为唯一可编辑数据源，由 [`scripts/build.py`](scripts/build.py) 校验并自动生成多种视图：

| 产物 | 用途 |
|---|---|
| `map/Content/oskm.md` | 思维导图（markmap）源文件，兼容原有 `map/package.json` 构建流程 |
| `ontology/outline.md` | 完整大纲视图，含稳定 ID、节点说明与权威资源 |
| `llms.txt` | 面向大语言模型与 AI Agent 的精简入口与引用规范 |
| [组织官网](https://OpenSourceKM.github.io) | 项目总入口、参与指南与 Agent 访问说明 |

```bash
python3 scripts/build.py        # 校验本体并重新生成全部视图
python3 scripts/build.py --check # 仅校验
cd map && npm install && npm run build   # 生成思维导图 HTML（map/index.html）
```

每个节点包含 `id`（稳定标识）、`zh`、`summary`、`status`（`curated` 已配权威资源 / `seed` 已列主题待补充）、`resources`（title / url / type）与 `children`。请修改 `ontology/nodes.json` 而非生成物。

## 2 我们如何开发？

- 分析与开源相关的角色 & 用例，归纳得到知识领域与知识主题；
- 结合桌面研究、专家访谈与社区讨论持续迭代，为每个主题补充权威资源；
- 大模型时代新增两条横切维度：**开放 AI 与开放模型**、**AI 时代的开源治理与生态**；
- 与配套仓库协同：
  - [开源术语表 glossary](https://github.com/OpenSourceKM/glossary)（113 条术语，统一数据源 + 权威出处）
  - [精选资源列表 list-of-list](https://github.com/OpenSourceKM/list-of-list)（118 条经核验精选资源，含开放 AI 四类清单与机器可读 JSON）

## 3 OSKM 框架

```text
OSKM Framework
|_ 元信息（稳定 ID / status / 权威出处）
|_ 角色（含模型发布者、AI 治理与合规团队等 AI 时代角色）
|_ domain 1,2,3 ...（含开放 AI、AI 治理两条横切维度）
   |_ topic 1,2,3 ...
      |_ summary + resource list
```

## 4 如何参与？

1. 认领 `seed` 状态的节点：补充一句话说明与 3～5 条经核验的权威资源，将 `status` 更新为 `curated`，修改 `ontology/nodes.json` 并提交 PR。
2. 参与已有 Issue / Discussion 讨论，或通过新 Issue 提出新主题、新资源与修订建议。
3. 向需要的人介绍本项目，帮助解决他们的问题；推荐潜在的贡献者。
4. 若本项目对你有帮助，可在项目 README 中加入 OSKM Badge：

```markdown
![OpenSourceKM/oskm](https://img.shields.io/static/v1?label=OSKM&message=%E5%BC%80%E6%BA%90%E7%9F%A5%E8%AF%86%E5%9C%B0%E5%9B%BE&color=blue)
```

## 5 加入社区

- 组织级社区阵地：[GitHub Discussions](https://github.com/orgs/OpenSourceKM/discussions)，可在此自我介绍与提出议题。
- 参与方式与治理信息见 [组织官网](https://OpenSourceKM.github.io/#contribute)。

## 6 项目支持与赞助

当前需要的支持形式：
- 参与讨论和贡献开源、开放 AI 相关的知识领域与知识主题；
- 为 `seed` 节点补充经核验的公开知识资源（书籍、文章、标准、工具等）；
- 传播本知识地图，吸引更多开源人与 OSPO 从业者参与。

当前需要的赞助形式：
- 支持组织官网与知识地图的长期托管、域名与 CI 基础设施；
- 在开源主题会议/活动上提供展位或展示传播材料；
- 支持印刷品（可用于线下传播）及周边（贴纸、文化衫等）的设计制作。

感谢以下组织及个人对于本项目给予不同类型的大力支持。

| 组织/个人 | 网站/介绍 | 说明 |
|:----|:----:|:----:|
| vivo互联网技术 | 在微信公众号及各个技术社区关注 @vivo互联网技术 | 项目发起者 |
| LFAPAC Open Source Evangelist SIG 译道师 | https://openevangel.com/<br/>https://github.com/lfapac-open-source-evangelist/ | 项目支持者 |
| 虚位以待 | 如果你或你所在的组织希望支持本项目，请通过一个新的 Issue 来提出。 | |

## 7 信息源与参考资料

* OSI: Open Source Initiative https://opensource.org/
  * Open Source AI Definition 1.0 https://opensourceorg.github.io/ai/
* Linux 基金会 https://linuxfoundation.org/
  * OpenSSF https://openssf.org/
  * CNCF https://www.cncf.io/
  * LF AI&DATA https://lfaidata.foundation/
  * TODO Group https://todogroup.org/
  * FINOS InnerSource SIG https://github.com/finos/InnerSource
  * OpenChain Project https://www.openchainproject.org/
* Apache 基金会 https://apache.org/
* GitHub: Open Source Guides https://opensource.guide/
* OSPO Alliance Good Governance Handbook https://ospo-alliance.org/ggi
* InnerSource Commons https://innersourcecommons.org/

## 8 License

CC_BY_SA_4.0 https://creativecommons.org/licenses/by-sa/4.0/
