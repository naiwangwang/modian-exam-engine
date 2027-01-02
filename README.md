# 墨点 · 刷题引擎（Modian Exam Engine）

> 一个**单文件 HTML** 的考试刷题 / 背诵 / 知识手册系统。双击即用，零安装、零依赖、离线可用。
> 把 `index.html` 发给任何一个人，他就能开始刷题。

[![在线试玩](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E8%AF%95%E7%8E%A9-%F0%9F%9A%80-blue)](https://naiwangwang.github.io/modian-exam-engine/)
[![Star History](https://img.shields.io/badge/Star-History-ffda44)](https://star-history.com/#naiwangwang/modian-exam-engine)
![size](https://img.shields.io/badge/体积-1.5MB_单文件-green)
![license](https://img.shields.io/badge/license-MIT-orange)

| 首页 | 刷题 |
|---|---|
| ![首页](docs/img/_final_home.png) | ![刷题](docs/img/_final_drill.png) |

| 家族图鉴 | 统计 |
|---|---|
| ![图鉴](docs/img/_v64_fam.png) | ![统计](docs/img/_v32_stats.png) |

## ✨ 功能

- **五种模式**：刷题记忆卡 / 考试模拟（60 分钟计时）/ 问答背诵自评 / 错题重练 / 知识点速查
- **内置知识手册阅读器**：25 篇 markdown 手册内嵌（绿盟 11 章 + 大数据总纲与 13 章），字体行距可调、书签续读
- **掌握度追踪**：按知识点统计正确率，热力图看刷题频率
- **错题本**：自动收录，支持导出、重练
- **题库即插即用**：设置页导入自定义题库 JSON（格式见下），多人题库共存切换
- **多皮肤**：纸张 / 夜墨 / 终端 / 竹青 / 暖阳，全部通过对比度审计
- **小彩蛋**：家族图鉴 + 音效动效
- **成绩单导出**：一键复制给 AI 批问答题

## 🚀 使用

**方式一（推荐）**：直接打开 [在线版](https://naiwangwang.github.io/modian-exam-engine/)，收藏即用。

**方式二**：下载 `index.html` 到本地，双击打开。数据存在浏览器 localStorage，不联网不丢。

## 📦 添加你自己的题库

1. 参照 [`docs/题库格式说明.md`](docs/题库格式说明.md) 和 [`banks/`](banks/) 里的示例写一份 JSON：
   ```json
   {
     "format": "modian-bank-v1",
     "name": "我的课程题库",
     "papers": {
       "第一章": {
         "单选":   [{ "n": 1, "q": "题干", "opts": ["A. …", "B. …", "C. …", "D. …"], "ans": "B", "exp": "解析" }],
         "不定项": [{ "n": 1, "q": "题干", "opts": ["…"], "ans": "AB", "exp": "解析" }],
         "问答":   [{ "n": 1, "q": "题干", "ref": ["参考答案要点"] }]
       }
     }
   }
   ```
2. 打开引擎 → 设置 → **导入题库**，选择 JSON 文件即可。
3. 欢迎把整理好的题库提 PR 放进 `banks/`，或开 Issue 分享。

## 🗂 目录结构

```
├── index.html        # 引擎本体（含内置题库与手册，直接打开即用）
├── banks/            # 可导入的题库示例
├── docs/             # 题库格式说明、使用说明、截图
└── README.md
```

## 🧰 相关项目

- [naiwangwang/web-src-exploit](https://github.com/naiwangwang/web-src-exploit) — Web 挖洞作战手册（判据总纲 v2 + 28 份手法索引）
- [naiwangwang/vuln-report-workflows](https://github.com/naiwangwang/vuln-report-workflows) — 各漏洞平台报告工作流技能合集（补天 ✅ / EDUSRC / NCC / CNVD 规划中）

## License

[MIT](LICENSE) · 仅供学习交流使用
