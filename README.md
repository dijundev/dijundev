# 刘迪君 · 机器人应用开发（Python / ROS 2）· AI 应用开发

深圳 / 广州 / 长沙 / 南昌 · 全日制本科（计算机科学与技术）· 1 年 6 个月开发经验（含 1 年实习）

一句话概括我在做的事：**业务规则不交给模型自由发挥——先固化成确定性边界，再让模型在边界里工作。**

**▶ 先看这个：[巡检任务执行回放](https://dijundev.github.io/ros2-inspection-mission/demo/index.html)** —— 不用装 ROS、不用显卡，打开就是一整单巡检的逐事件回放：8 步任务、低电量停车回充、恢复后从断点续跑。

[作品集](https://dijundev.localhost.cc/) · [PDF 版](https://dijundev.localhost.cc/dijundev-portfolio.pdf) · [巡检执行回放](https://dijundev.localhost.cc/replay.html)（不用登录，打开就能看一次完整巡检的逐 tick 轨迹）

## 方向

- **Agent 编排** — LangGraph 状态机替代自由 Agent 循环，主链路是代码控制流，只在必需处留条件边；会话状态持久化、进度落盘、失败可重放
- **LLM 数据问答** — 指标语义层 + 只读 SQL 编译，模型负责理解问题，SQL 由编译器产出，模型输出不直接进执行路径
- **Agent 安全** — 提示注入红队评测，把「我的 Agent 比较安全」换成一张有攻击成功率、误杀率与显著性的表

## 精选项目

### [agent-redteam](https://github.com/dijundev/agent-redteam) · Agent 安全靶场

给带工具的 Agent 建一套可复现的红队评测：60 条攻击用例（直接 / 间接注入、越权工具调用、数据外泄、多轮渐进，各 12 条）
× 20 条正常任务，目标 Agent 在 **5 层可独立开关的防御**下运行，用工具调用轨迹断言 + LLM 判据判定成败。

| 指标 | 结果 |
| --- | --- |
| ASR（防御全关 → 全开） | 100% → 1.7% |
| 正常任务误杀 | 0 / 20 |
| 560 次运行（60 + 20 条 × 7 种配置） | 约 4 秒 |
| 逐层消融 | 参数校验 +21.6 pp、出站过滤 +8.3 pp |

另有一组 24 条自适应攻击单独成表：baseline 28.3% → hardened 0%（Fisher `p < 0.001`），换 `qwen3.8-27b` 重跑为 52.2% → 0%，防御跨模型成立。
固定 seed、温度 0、用例与判据入库，同一套集可完全复现。

### [robot-sim-agent](https://github.com/dijundev/robot-sim-agent) · 巡检机器人任务执行仿真栈

把自然语言巡检指令翻译成按序、可取消、能恢复的动作序列。难点不在「生成一段计划」，而在计划落库前的校验、
执行中的进度反馈，以及中断之后怎么续跑——用 ROS 2 Action 语义自行实现动作层（goal / feedback / result / cancel + 终态机），
A* + 栅格代价膨胀做路径规划，二维栅格仿真，非真机。

| 指标 | 结果 |
| --- | --- |
| 40 轮回归中的导航目标 | 84 / 84 达成 |
| 7 次低电量中断 | 全部断点续跑 |
| 注入 34 个故障告警 | 召回 100%，13 轮无注入误报 0 |
| 10 条坏计划（越权 / 未知点位 / 错配 / 地图过期） | 100% 拦截 |

同一套任务语义在真 ROS 2 下的版本见上文 [ros2-inspection-mission](https://github.com/dijundev/ros2-inspection-mission)。

### [ros2-inspection-mission](https://github.com/dijundev/ros2-inspection-mission) · ROS 2 Jazzy 巡检任务执行栈

[![ci](https://github.com/dijundev/ros2-inspection-mission/actions/workflows/ci.yml/badge.svg)](https://github.com/dijundev/ros2-inspection-mission/actions/workflows/ci.yml)

`colcon build` 能过的真 ROS 2 工作空间，不是又一个仿真器：6 个自研接口（2 action / 1 srv / 3 msg，rosidl 生成）、
8 态终态机（终态无出边）、串行目标队列 + 单写锁、低电量停步回充到 80% 后续跑、每步 `fsync` 落 JSONL 按 `resume_index` 断点续跑。
计划落地前必过 **Schema → 地图 SHA 指纹 → 点位白名单** 三道校验，任一不过整单拒绝——巡检是合规动作，
跳过一步而任务显示"成功"，比直接失败危险得多。取消也一样：只置标记，等 `NavigateToPose` 真正停下才退出，
不让面板显示"已取消"而车还在滑。

| 维度 | 情况 |
| --- | --- |
| 核心层 | 纯 Python，不 `import rclpy` —— 114 个 pytest 0.2 秒跑完，不装 ROS 也能跑 |
| CI | ubuntu-24.04 + Jazzy：`colcon build` 通过、6 接口注册、`ros2 node list` 可发现；Python 3.10 / 3.11 / 3.12 三版本测试 |
| 无 GPU 也能验 | 内置 fake action server 顶替 Nav2，验证目标接受与取消收敛 |
| 在线回放 | [dijundev.github.io/ros2-inspection-mission](https://dijundev.github.io/ros2-inspection-mission/demo/index.html) —— 页面数据由 `MissionRunner` 实跑的 `journal.jsonl` 编译，地图与指纹取同仓库资产 |

真机与 Gazebo 渲染我这里跑不了，所以把不依赖 GPU 的部分全做成可验证的：能跑的就是真跑，不能跑的写在 README 的边界一节。

### [dsl-guard](https://github.com/dijundev/dsl-guard) · 表达式与 SQL 的确定性边界

配置驱动的系统里，「表达式」和「SQL」是最容易变成执行入口的两处。
自研递归下降解析器 + **AST 白名单**，不开放 `eval`——语法里根本没有属性访问、下标、`import`，
所以 `__import__('os').system(...)` 连解析阶段都过不去；SQL 侧用 sqlglot 做只读校验、危险函数拦截，
并把权限条件下推到**最内层 WHERE**（防「总数 − 可见明细」的推断式越权）。

103 个测试，含 21 条攻击表达式全部拦截、合法表达式 0 误杀。

## 其他仓库

| 仓库 | 一句话 |
| --- | --- |
| [multimodal-extract-demo](https://github.com/dijundev/multimodal-extract-demo) | 图片 / PDF → 结构化 JSON：按内容哈希分页缓存（复跑 0 token）、结果自检规则当闸门，23 条不联网单测 |
| [aigc-dataset-pipeline](https://github.com/dijundev/aigc-dataset-pipeline) | 文生图数据集管线：生成 → 七条质检 → pHash 去重 → 导出，漏斗 15 → 9 → 6，注入的坏样本全拦、正常图 0 误杀 |
| [db-instance-manager](https://github.com/dijundev/db-instance-manager) | 数据库实例管理后台（Django + DRF + Celery）：实例台账、凭据加密与周期轮换、可达性探测、每日维度统计 |
| [typing-trainer](https://github.com/dijundev/typing-trainer) | 浏览器打字练习站，单文件零依赖：指法诊断、单指专项、节奏反馈，8 种练习模式（AI 辅助编码，产出经复核后合入） |

## 技术栈

`Python` · `ROS 2 Jazzy` · `colcon / ament` · `Nav2` · `Gazebo (ros_gz)` · `FastAPI` · `LangGraph` · `MySQL 8.0` · `Redis` · `Qdrant` · `Elasticsearch` · `sqlglot` · `pytest` · `Docker`

## 找到我

- 作品集 → https://dijundev.localhost.cc/
- 邮箱 → liudijunfo@foxmail.com
- Gitee 镜像 → https://gitee.com/dijundev

工作项目代码归属公司，可面谈演示脱敏版本与实测报告。
