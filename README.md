# pairwise-daterange-picker

## 领域

应用开发

## 主题

日期区间选择器

## 说明

区间按起止约束、同日按合法区间、面板按选区联动、快捷按含当天、方向按自动纠正、
提交按校验提示。

## 目录

- `web/__init__.py`
- `web/daterange.py`：15 个入口的完整实现（纯标准库、确定性、可 JSON 序列化、
  脏输入不抛异常），内含一套日期区间选择器引擎：
  - 日期原语：`parse_day`（兼容 `YYYY-MM-DD` / `YYYY/MM/DD` / `YYYYMMDD` /
    带时间字符串）、`parse_month`、`add_months`（月末 clamp）、`month_start`、
    `inclusive_day_count`（闭区间自然日天数）
  - 区间规则：`validate_range` / `validate_submission_payload`（必填、格式、
    `end_before_start`、跨度上限，字段级中文错误码）、`make_range(auto_correct=)`、
    `normalize_click_pair`（点击顺序无关的方向归一）
  - 面板与渲染：`build_month_panel`（周一起始 6×7 网格，每格带
    `range-start / range-end / same_day / in_range / today / out-month` 状态类）、
    `linked_panel_months`（双月面板由选区端点派生）、`render_calendar_view`、
    `render_picker_html`（确定性 HTML 片段 + 内联样式 + 快捷按钮）
  - 快捷预设：`quick_range`（今天/昨天/最近 7/30 天/本周/上周/本月/上月），
    「最近 N 天」统一为含当天的 `[today-(N-1), today]` 自然日闭区间
  - 会话：`DateRangePicker`（`free` 两次点击自动纠正模式与 `guard` 开始槽位
    约束模式；点击状态机、面板联动、快捷应用、提交闸门、计数与回放记录）
  - 旧实现对照：`LegacyRangePicker` 与 `legacy_highlight_band`、
    `legacy_quick_last_seven`、`simulate_backend_submit`，逐条复刻六个缺陷
  - 规范数据：`CANONICAL_TODAY = 2026-12-05`、`CANONICAL_NOW = 2026-12-05 23:00`、
    六个场景常量、15 步 `CANONICAL_EVENTS` 回放脚本、10 条提交探针
- `tests/test_daterange.py`：仓库自带 15 个契约用例（`fn(1) is not None`），
  内容原样保留、未修改
- `conftest.py`：把仓库根目录加入 `sys.path`
- `../daterange_selfcheck/behavior_check.py`：仓库外的行为回归脚本
  （317 项断言，不依赖 pytest）

## 六个修复与函数对应

| 缺陷（简报场景） | 修复手段 | 入口 / 引擎函数 |
| --- | --- | --- |
| 选好开始后，结束早于开始也能选中，提交被后端报错 | 区间按起止约束：守卫模式下更早的结束点击当场拦截（`end_before_start` + 中文内联提示，锚点保留、弹层不关）；提交前校验兜底，非法载荷不发请求 | `drg_order_constraint` / `DateRangePicker.begin_guard`、`click`、`validate_range` |
| 第二次点同一天想把结束改成当天，控件直接关闭、区间退化成单日 | 同日按合法区间：`[d, d]` 是完整区间（`same_day=True`、`day_count=1`），正常提交；格子同时挂起止样式 | `drg_same_day` / `make_range`、`day_tile_state` |
| 跨月选择时右侧月份面板不切换，用户以为只能选当前月 | 面板按选区联动：左右面板月份由选区两端派生，跨月时左=起始月、右=结束月；打开已有值与点击流都会同步 | `drg_panel_follow` / `linked_panel_months`、`render_calendar_view` |
| 「最近七天」按自然日算，晚上十一点选出的区间少了当天 | 快捷按含当天：最近七天 = 今天及前 6 个自然日 `[2026-11-29, 2026-12-05]`，恰 7 天，与时分秒无关；旧算法 `[11-28,12-04]` 作为对照 | `drg_quick_inclusive` / `quick_range`、`legacy_quick_last_seven` |
| 先选结束再选开始，高亮方向错误、区间反了 | 方向按自动纠正：任意点击顺序归一为 `min/max`，`direction_corrected` 标记，起止高亮落在正确日期，中间带完整 | `drg_direction_fix` / `normalize_click_pair`、`legacy_highlight_band` |
| 非法区间提交后才看到后端报错 | 提交按校验提示：字段级校验（required/invalid_date/end_before_start/range_too_long）+ 中文文案，合法才调用后端 | `drg_submit_validate` / `validate_submission_payload`、`DateRangePicker.submit`、`simulate_backend_submit` |

九个生命周期入口复用同一套原语：`load_daterange` 装载内置规范包 / JSON 字符串 /
字典 / 事件列表 / 文件路径（缺路径返回结构化错误）；`build_daterange` 跑通
15 步规范回放并汇总 6 份场景证据；`render_daterange` 输出双月视图模型与 HTML；
`validate_daterange` 跑 8 项检查与 7 个坏探针；`metrics_daterange` 汇总拦截/纠正/
同日/联动/提交等计数；`audit_daterange` 审计 9 个阶段与 6 种旧缺陷模式；
`fallback_daterange` 对 15 入口 × 20 脏输入及 14 个原语探针共 314 项安全扫描；
`determinism_daterange` 三次构建哈希一致（64 位 sha256）；`replay_daterange`
回放 15 个规范事件并核验六项需求，也支持自定义事件列表与垃圾事件隔离。

## 运行

```bash
python -m pytest -q
# 15 passed

python3 /home/zhangfeng/feedback/daterange_selfcheck/behavior_check.py
# checks=317 failures=0 / ALL PASS（退出码 0）
```

初始状态：15 个用例全部失败（函数均抛 `NotImplementedError`）；当前状态：
契约测试 15/15 通过，行为自检 317/317 通过。
