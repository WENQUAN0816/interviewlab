# InterviewLab

博士后面谈模拟训练网页，从 [ankiviva](https://github.com/WENQUAN0816/ankiviva) 的
webapp 改造而来：去掉英文答辩与 MP3 题库，改为**中文提问 + 浏览器语音朗读 + 60 秒录音**。

当前内置题库：**东南大学建筑学院 周颖 教授 面谈（2026-12-16 腾讯会议）**，27 个题组、
81 条提问（每题 1 主问 + A/B 两支追问 + 二层追问），每条都有
「提问目的 / 结论先行 / 逻辑 / 证据 / 边界」四段参考答法。

## 在线地址

<https://wenquan0816.github.io/interviewlab/>

## 本地运行

```powershell
cd webapp
python server.py
# http://127.0.0.1:8780
```

纯静态部署（GitHub Pages）时录音只存在浏览器本地，仍可导出 ZIP。
提问语音走浏览器 `speechSynthesis`（`lang = zh-CN`），不需要 Azure Speech 配置。

## 题库文件

- `webapp/data/questions.json` — 题组、追问分支
- `webapp/data/reference_answers_main.json` — 按 promptId 索引的四段参考答法
- `webapp/data/questions_extra.json` — 预留追加题组（当前为空）
- `webapp/data/prompt_translations.json` — 预留朗读文本覆盖（当前为空，直接读中文原文）

新增题目只需改前两个文件，`promptId` 规则：`<题组id>-main`、`<题组id>-A`、
`<题组id>-B`、`<题组id>-A1`、`<题组id>-B1`。

## 三种训练模式

| 模式 | 内容 |
|---|---|
| 重点复习 | 只练主问题 + `FOCUS_BRANCH_SELECTIONS` 里指定的那条追问 |
| 主题全覆盖 | 每个主问题下 A/B 两条追问链全走一遍 |
| 模拟面谈 | 每组随机（或手动）走一条追问链，最接近真实节奏 |

## 板块

开场与定位（3）· 研究方向契合（4）· 方法与成果（6）· 短板与高危（4）·
进站与安排（5）· 合作与团队（4）· 收尾（1）

标注 `danger: true` 的 8 个题组是诚信与资格类问题，答错代价最高：
Z07 读过我哪些文章、Z09 十三篇的归属、Z11 有没有国家级项目、Z12 年龄、
Z13 建筑学成果在哪、Z17 进站做什么题目、Z20 考核不达标怎么办、
Z21-A 被我否掉方案你会怎样、Z23 分工与署名、Z24 半年不合走不走、Z26 粮仓论文。

## 与 ankiviva 的差异

- 语音：Azure Speech 英文 MP3 → 浏览器 `speechSynthesis` 中文朗读，无音频文件依赖
- 录音窗口：45 秒 → 60 秒
- 界面文案：答辩 → 面谈；参考答案面板改为「60 秒答法框架」
- 主面板新增「最后要问她的六条」和「会前检查」两个固定清单
