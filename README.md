[README.md](https://github.com/user-attachments/files/26558351/README.md)
# 人生路径推演引擎 (Life Path Simulator)

## 核心原则

> **人性驱动 ↔ 数据驱动 | 人的因素 ↔ 环境因素**

一个多维度的人生路径推演系统，支持个人发展预测、角色命运分析、职业规划建议。

---

## 四大推演领域

| 领域 | 推演对象 | 人性驱动 | 数据驱动 |
|-----|---------|---------|---------|
| **人类推演** | 个人/角色 | 性格、动机、价值观 | 能力、资源、环境 |
| **动物推演** | 物种/种群 | 本能、适应策略 | 生态数据、生存率 |
| **公司推演** | 企业/组织 | 团队基因、创始心智 | 市场数据、财务指标 |
| **经济推演** | 区域/行业 | 需求心理、行为聚合 | 宏观指标、政策数据 |

---

## 核心特性

### 🎯 双驱动并列推演
- **人性驱动**：基于性格分析、动机探测、价值观念
- **数据驱动**：基于能力评估、环境分析、概率计算
- 两者并列整合，确保推演全面准确

### 📊 多维度分析
- MBTI 性格类型深度分析
- 大五人格五维评估
- 深层动机探测
- 价值观念排序

### 🔮 多路径情景模拟
- 保守型路径
- 平衡型路径
- 进取型路径
- 创新型路径

### 📈 置信度评估
- 双因素置信度模型
- 人性置信度 + 数据置信度
- 不确定性来源标注

---

## 快速开始

### Web UI 界面

打开 `web/index.html` 即可使用可视化界面。

### CLI 命令行

```bash
python cli/simulate.py --personality INTJ --age 28 --career "程序员"
```

### 交互式推演

```
你是：[你的信息]
→ 我是INTJ，28岁，程序员，在大厂工作5年，年薪60万。感觉行业卷不动了。

→ 请分析我的未来发展方向
```

---

## 项目结构

```
life-path-simulator/
├── SKILL.md                      # 核心推演逻辑
├── README.md                     # 本文件
├── web/
│   └── index.html               # Web UI 界面
├── cli/
│   └── simulate.py              # CLI 命令行工具
├── core/
│   └── web_data_fetcher.py     # 联网数据获取
├── references/                  # 参考文档
│   ├── mbti_reference.md       # MBTI 性格分析
│   ├── big_five_reference.md   # 大五人格分析
│   ├── life_stage_reference.md # 人生阶段理论
│   ├── global_path_reference.md # 全球化路径
│   ├── historical_cases_reference.md # 历史案例
│   ├── confidence_evaluation_reference.md # 置信度评估
│   ├── decision_methodology_reference.md # 决策方法论
│   ├── industry_trends_reference.md # 行业趋势
│   ├── animal_simulation_reference.md # 动物推演
│   ├── company_simulation_reference.md # 公司推演
│   └── economy_simulation_reference.md # 经济推演
├── assets/                       # 模板和示例
│   ├── input_template.md       # 输入模板
│   ├── human_output_template.md # 人类输出模板
│   ├── animal_output_template.md # 动物输出模板
│   ├── company_output_template.md # 公司输出模板
│   └── economy_output_template.md # 经济输出模板
└── scripts/
    ├── simulation_generator.py  # 推演生成器
    └── package_skill.py         # 打包脚本
```

---

## 推演示例

### 示例：INTJ 程序员的未来

**用户输入**：
```
我是 INTJ，28岁，程序员，在大厂工作5年，年薪60万。
感觉行业卷不动了，想了解未来发展方向。
```

**人性驱动分析**：
- 性格：INTJ — 追求智慧与成就
- 动机：渴望战略影响，厌倦执行层
- 价值：效率 > 关系，成长 > 稳定

**数据驱动分析**：
- 能力：架构能力强，管理经验有限
- 资源：年薪60万，人脉在大厂圈
- 环境：互联网卷，AI赛道热，出海机会多

**路径推演**：

| 路径 | 描述 | 置信度 |
|-----|------|-------|
| 技术专家 | 深耕AI架构，成为技术VP | 65% |
| 创业 | 带技术人脉出来创业 | 45% |
| 出海 | 去海外寻求更大舞台 | 70% |
| 转型管理 | 转技术管理/产品 | 55% |

**建议**：出海路线（置信度最高，与INTJ性格最匹配）

---

## 版本历史

### v2.2 (2026-04-08)
- **核心更新**：人性驱动 ↔ 数据驱动并列
- 人的因素 ↔ 环境因素并列
- 双维度置信度评估模型
- 优化路径生成公式

### v2.1 (2026-04-08)
- 强化 MBTI 深度分析
- 增加性格-命运关系表
- 增加高风险陷阱分析

### v2.0 (2026-04-07)
- 全领域推演系统
- 人类/动物/公司/经济四大领域
- 置信度评估体系

---

## 技术栈

- **核心逻辑**：SKILL.md (Markdown 配置)
- **前端**：HTML5 + CSS3 + JavaScript
- **后端**：Python 3.12+
- **联网模块**：requests + BeautifulSoup

---

## 联系方式

- GitHub：https://github.com/daqing123123/life-path-simulator
- 问题反馈：欢迎提交 Issue

---

## 免责声明

本推演工具仅供参考娱乐。推演结果基于性格分析和数据模型，不能预测未来确定性。请结合自身判断做出人生决策。

---

*最后更新：2026-04-08 (v2.2 双驱动并列版)*
