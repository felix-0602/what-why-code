# what-why-code

一个 [ZCode](https://zcode.dev) skill,帮你**复盘刚学的内容** + **刷题检验掌握度**,两者都围绕一个 c1–c6 的能力等级体系运作。

> **What-Why-Code**:讲清每个概念的 **What(是什么)**、**Why(为什么这么用)**、**Code(在具体上下文里什么意思)**。

## 它解决什么问题

AI 写代码、讲技术时,会带出很多概念。问题是:
- 全讲一遍 → 啰嗦,你早会的也被灌一遍
- 不讲 → 你卡在没懂的地方,又不好意思每句都问

wwc 用一个**能力等级档案**来切这个度:只挑**相对你当前等级偏生僻**的概念讲,既不啰嗦也不漏。

## 能力等级(c1–c6)

| 级别 | 一句话 |
|---|---|
| **C1** 入门 | 能读懂简单代码,知道基本语法 |
| **C2** 基础 | 能独立写小程序,懂常见数据结构 |
| **C3** 熟练 | 能独立完成常规工程任务,懂设计模式基础 |
| **C4** 精进 | 能做模块/系统设计,懂性能与架构权衡 |
| **C5** 精通 | 深入底层原理,能解复杂/疑难问题 |
| **C6** 专家 | 原理级掌握,能创新与定义实践 |

详细的维度锚点(语法/算法/工程/架构/底层)见 [`wwc/references/level-rubric.md`](wwc/references/level-rubric.md)。

## 用法

### `/wwc` —— 复盘刚才的内容
回顾当前会话中 AI 的输出,挑出相对你等级偏生僻的概念,用「是什么 / 为什么 / 在这个上下文里」三件套逐个讲透。

- 首次使用会先用 5–8 个递进问题做**能力测评定级**,结果存入本地档案
- 之后每次 `/wwc` 直接按你的等级挑点

### `/wwc q` —— 刷题
按你的能力等级出题,一次一题、答完立刻给反馈,检验你"该等级应该会的"掌握没。

### 其他命令

| 命令 | 行为 |
|---|---|
| `/wwc` | 自动分流:无档案→测评,有档案→复盘 |
| `/wwc init` 或 `/wwc 重测` | 强制重新测评 |
| `/wwc c3`(任意等级) | **临时**按该等级复盘(不改档案) |
| `/wwc set c3` | **永久**设定等级,写入档案 |
| `/wwc q` | 按档案等级刷题 |
| `/wwc q c4` | 按指定等级刷题(临时,不改档案) |

## 安装

### 方式一:克隆 + 软链(推荐,便于更新)

```bash
git clone https://github.com/felix-0602/what-why-code.git
# 软链到 ZCode 的 skill 发现目录之一
ln -s "$(pwd)/what-why-code/wwc" ~/.agents/skills/wwc
```

### 方式二:直接放进 skills 目录

```bash
git clone https://github.com/felix-0602/what-why-code.git
cp -r what-why-code/wwc ~/.agents/skills/wwc
```

装好后,在任意 ZCode 会话里输入 `/wwc` 即可。

> `profile.md`(你的个人能力档案)在本地生成,已被 `.gitignore` 排除,不会上传。

## 目录结构

```
what-why-code/
└── wwc/                       # skill 本体
    ├── SKILL.md               # 主入口:工作流 + 子命令
    ├── references/
    │   └── level-rubric.md    # c1~c6 详细能力表(测评+复盘+刷题共用)
    └── profile.md             # 本地生成,不入库(.gitignore)
```

## License

MIT
