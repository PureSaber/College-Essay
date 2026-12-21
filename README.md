# College Essay · 港新本科与研究生申请文书案例库

面向香港、新加坡五校申请的**文书要求、公开录取案例与写作拆解库**，重点覆盖：

- 香港大学（HKU）
- 香港科技大学（HKUST）
- 香港中文大学（CUHK）
- 新加坡国立大学（NUS）
- 南洋理工大学（NTU）

当前收录 **79 条结构化记录**（最后核验：**2026-12-21**）：

- **本科：** 17 条记录（含 9 个重点案例）
- **研究生：** 62 条记录（含 26 条重点记录、7 条公开录取案例）

## 研究生部分覆盖范围

按材料分工拆解，不混为一谈：

- 授课型硕士 SOP / Personal Statement
- MPhil / PhD Research Proposal、Research Plan、Research-Interest Statement
- Academic / Professional Writing Sample
- MBA Compulsory Essays 与奖学金附加文书
- 明确免交或可选文书的项目例外

### 重点录取案例与官方框架

| 学校 | 记录 | 核心看点 | 参考度 |
|---|---|---|---:|
| NTU | [MSBA 录取者的两问式 SOP](docs/graduate-case-notes.md#ntu-msba-admitted-sop-two-questions-2020) | 经历切入 + 为什么读该项目与选择 NTU | 96 |
| HKU | [研究型申请的 proposal / research-interest 分工](docs/graduate-case-notes.md#hku-rpg-proposal-or-research-interest) | 研究背景、目标、方法与 HKU 动机的最低框架 | 99 |
| HKUST | [研究计划 + 既往研究经历](docs/graduate-case-notes.md#hkust-rpg-research-plan-and-experience) | 把过去证据与未来课题连成连续研究路径 | 99 |
| CUHK | [中文系 PhD：proposal、PS、writing sample、硕士论文](docs/graduate-case-notes.md#cuhk-chinese-phd-proposal-ps-writing-sample) | 展示研究型材料组合及各自分工 | 99 |
| NUS | [Geography PhD 1,900 词组合式 SOP](docs/graduate-case-notes.md#nus-geography-phd-combined-sop-proposal) | 400 词背景动机 + 1,500 词研究计划 | 99 |
| NTU | [NBS PhD proposal + Statement of Objectives](docs/graduate-case-notes.md#ntu-nbs-phd-proposal-objectives) | 区分研究设计、研究动机和个人准备 | 99 |

## 本科重点案例

| 学校 | 案例 | 结果 | 参考度 |
|---|---|---|---:|
| NUS | [Real Estate 第一志愿直接录取短答](docs/case-notes.md#nus-real-estate-direct-offer-2023) | 直接录取 | 97 |
| HKUST | [二次申请重写主线 + BAAS](docs/case-notes.md#hkust-russia-full-tuition-baas) | 全额学费 + HKD 50,000 BAAS | 96 |
| HKU | [“家”与建筑作品集联动](docs/case-notes.md#hku-architecture-full-tuition-2025) | 建筑录取 + 全额学费 | 94 |
| HKUST | [Personal / Impact Statement 分工](docs/case-notes.md#hkust-nigeria-full-ride-impact-statement) | 学费、住宿、生活费全奖 | 94 |
| NUS | [计算机科学与社会影响目标](docs/case-notes.md#nus-cs-goals-social-impact) | 录取 | 91 |
| NTU | [生物学重申请证据链](docs/case-notes.md#ntu-biology-structural-biology-reapplication-2026) | Biology + Structural Biology 录取 | 90 |

## 阅读顺序

- **研究生申请：** [`docs/graduate-school-requirements.md`](docs/graduate-school-requirements.md)（查要求）→ [`docs/graduate-writing-framework.md`](docs/graduate-writing-framework.md)（搭框架）→ [`docs/graduate-case-notes.md`](docs/graduate-case-notes.md)（看案例）
- **本科申请：** [`docs/school-requirements.md`](docs/school-requirements.md)（查要求）→ [`docs/case-notes.md`](docs/case-notes.md)（看案例）

## 目录结构

```text
.
├── data/
│   ├── catalog.json                  # 本科唯一事实源
│   └── graduate-catalog.json         # 研究生唯一事实源
├── docs/
│   ├── case-notes.md                 # 自动生成：本科案例索引
│   ├── school-requirements.md        # 本科五校要求
│   ├── graduate-case-notes.md        # 自动生成：研究生要求与案例索引
│   ├── graduate-school-requirements.md
│   ├── graduate-writing-framework.md
│   └── methodology.md                # 收录标准、证据分级与版权规则
├── schema/
│   ├── catalog.schema.json
│   └── graduate-catalog.schema.json
├── scripts/
│   ├── build_index.py
│   ├── validate.py
│   ├── build_graduate_index.py
│   └── validate_graduate.py
└── CONTRIBUTING.md
```

## 本地维护

修改 `data/*.json` 后重新生成索引并跑校验：

```bash
# 本科
python scripts/validate.py
python scripts/build_index.py

# 研究生
python scripts/validate_graduate.py
python scripts/build_graduate_index.py
```

---

**说明：** 第三方案例默认只保留原链接、元数据与中文拆解，不搬运未授权全文；表中“参考度”表示策展优先级（非官方评分），各项目当年题目、字数与截止时间请以申请门户为准。完整收录标准与贡献方式见 [`docs/methodology.md`](docs/methodology.md) 和 [`CONTRIBUTING.md`](CONTRIBUTING.md)。
