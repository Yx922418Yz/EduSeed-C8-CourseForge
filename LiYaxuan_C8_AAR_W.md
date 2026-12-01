# C8 真实项目落地 —— AAR_W 周度复盘

- 提交人：李亚轩（2025105150164）
- 挑战：C8 真实项目落地（ch-20260717031544-7vw0rn）
- 项目：Project C —— 课程生产体系（CourseForge）

## 一、Expected（这周打算做成什么）

把一个真实工作流做成**能跑的**最小原型，而不是用 PPT 讲方案。判定标准三条：

1. 脚本在本机能跑通：`python courseforge.py`，退出码 0；
2. 只依赖 Python 标准库，任何机器可复现，无第三方安装；
3. `samples/` 里的样例 JSON 必须由脚本真实生成，不允许手写编造。

## 二、Actual（实际做成什么）

**选型**：在 A / B / C 三个候选真实项目里定 Project C，依据是本人已有的真实产出（本地记忆 Agent、4 个开源技能），不是拍脑袋。

**实际交付**：

| 交付物 | 路径 | 规模 |
|---|---|---|
| Proposal | `LiYaxuan_C8_proposal.md` | 5,088 字符，含 3 个真实来源的 adopted / removed / improved 三栏分析 |
| 原型脚本 | `src/courseforge.py` | 10,496 B，仅标准库 |
| 真实生成的样例 | `samples/course_content_framework.json` / `samples/ilt_tasks.json` | 4,318 B / 13,876 B |
| 输入样例 | `samples/syllabus.md` | 2,352 B |
| 说明 | `README.md` | 1,637 B |

**流水线真实可用**：

```
syllabus.md  →  course_content_framework.json  →  ilt_tasks.json
运行：python courseforge.py ../samples/syllabus.md --outdir ../samples
结果：本机 exit 0，两份 JSON 由脚本产出
```

## 三、Gap（和预期差在哪）

1. **两段未实现**：ILT 部署、课程作品集归档。README 里写的是"计划"，不是"已完成"。
2. **解析范围受限**：只识别 `## Week N:` 这一种标题结构；周末交付物通过规则表映射，不是真实语义抽取。
3. **零真实用户验证**：方案要求 1–2 名早期试用者，实际 **0 人**。这是最大的未验证假设。

## 四、Why（为什么差在这里）

- 单周容量优先保证"输入 → 输出"这条主链路真的跑通、真的可复现，而不是把功能铺开但每段都半成品。
- 语义抽取需要 NLP 依赖或模型调用，和"零依赖、随处可复现"的约束直接冲突，所以主动用规则表换确定性。

## 五、Next（下周怎么改）

| 优先级 | 动作 | 完成判据 |
|---|---|---|
| 1 | 找 1–2 名真实试用者跑一次真实 syllabus | 拿到具体反馈并写入 AI 日志 |
| 2 | 周末交付物从规则表升级为按周目标生成 | 产物与每周主题强相关，不再通用套话 |
| 3 | 补 ILT 部署段 | 脚本产出可直接粘贴使用的任务卡文件 |
| 4 | 补作品集归档段 | 索引文件自动生成 |

## 六、诚实声明

- `samples/` 两个 JSON 是脚本本机真实运行生成的，不是手写样例。
- 未完成的段落一律标注为"计划"，没有在 README / Proposal 里包装成已完成。AI 曾想把后两段"写"进 README 假装做完，我删掉了。
