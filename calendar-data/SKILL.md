---
name: calendar-data
description: 生成指定月/周的 JSON 日历数据（公历、农历含闰月与干支生肖、二十四节气、农历与公历节日、法定节假日与调休休/班、ISO 周号、月内第几周、假期分段）。使用独立单文件脚本 calendar-data.mjs，零 npm 依赖。只要用户或某个工具需要日历数据、农历数据、假期安排 JSON、节假日表、周数计算——即使没提"日历"两个字，也无论当前在哪个项目——都用本 skill。
---

# calendar-data · 独立日历数据脚本

一个单文件 Node 脚本，输出指定月/周的完整 JSON 日历数据，**零 npm 依赖**（农历引擎与 2026–2027 法定假期数据已内嵌），可整文件拷贝到任何有 Node.js ≥18 的机器使用。

## 脚本位置

- **脚本随本 skill 分发**：`scripts/calendar-data.mjs`（本 skill 基目录下，见调用时给出的 Base directory）。在任何项目里直接 `node <skill基目录>\scripts\calendar-data.mjs …`；若目标项目要长期使用，**把脚本拷贝进目标项目**再运行。
- 内嵌内容：农历引擎（tyme4ts）+ 2026、2027 法定假期数据（2026 源自国办发明电〔2025〕7号；2027 源自国务院办公厅 2027 年部分节假日安排通知），单文件 215 KB，Node.js ≥18，零 npm 依赖。
- **正本与重建**：构建正本在 `F:\ForAI\日历卡片\calendar-data.mjs`（同内容），改逻辑在 `F:\ForAI\日历卡片` 项目内 `npm run build:data` 后，**把新产物覆盖回本 skill 的 `scripts/calendar-data.mjs`**（两处应保持一致，以项目重建为准）。

## 快速用法

```bash
node <skill基目录>\scripts\calendar-data.mjs month 2026-10          # 月数据 → stdout
node <skill基目录>\scripts\calendar-data.mjs week 2026-W41          # 周数据（支持 ISO 周号）
node <skill基目录>\scripts\calendar-data.mjs week 2026-10-05        # 周数据（锚点日所在周）
node <skill基目录>\scripts\calendar-data.mjs month 2027-10          # 2027 也已内置，无需外挂
node <skill基目录>\scripts\calendar-data.mjs month 2028-01 \
  --holidays ./2028.json --out jan.json                             # 未内置年份 → 外挂假期 + 写文件
```

选项：

| 选项 | 说明 |
|---|---|
| `--week-starts-on <0\|1>` | 周起始，默认 1=周一 |
| `--holidays <file.json>` | 追加 holiday-cn 格式假期数据（可重复使用；内置 2026–2027） |
| `--out <file>` | 写入文件（默认 stdout，可管道） |

## 输出结构（速览）

月数据的顶层：`{ type, month, weekStartsOn, meta, days }`；周数据：`{ type, anchor, weekStartsOn, isoWeek, range, days }`。

每个 `days[i]` 的字段：

| 字段 | 说明 |
|---|---|
| `date / year / month / day` | 公历日期 |
| `weekday` / `weekdayLabel` / `isWeekend` | 0=周日…6=周六；中文标签；周末布尔 |
| `isoWeek` | `{ year, week, label }`——**ISO-8601 周号**，周属于其周四所在年份（跨年正确：2026-12-28 → 2026-W53） |
| `weekOfMonth` | 月内第几周（按 weekStartsOn 对齐的网格行号，1 起）；周数据集中为 null |
| `lunar` | `isLeapMonth`、`monthName`（"八月"/"闰六月"）、`dayName`（"初一"）、`text`（初一=月名，与卡片显示一致）、`ganzhiYear`（丙午）、`zodiac`（马）、`festival`（春节/除夕/重阳…） |
| `solarTerm` | 当日节气名，非节气日为 null |
| `solarFestival` | 公历节日（国庆节/劳动节…），非节日为 null |
| `holiday` | `{ status: "off"\|"work", name, badge: "休"\|"班" }`，普通日为 null |

月数据 `meta` 额外含：`daysInMonth / firstWeekday / gridOffset / rows`（可直接搭同款网格）、`offDays / makeupDays` 统计、`holidays` 连续放假段分组（如国庆 10-01~10-07 一组）。

**完整字段说明与逐字段示例见 [references/数据格式.md](references/数据格式.md)**——给其他工具写消费代码前先读它。

## 工作流约定

1. **先跑一条命令确认数据**再写消费代码：`node <脚本> month 2026-10` 的人肉检查点是 10-01 的 `solarFestival`（国庆节）和 `holiday.badge`（休）。
2. 缺年份：内置假期只有 2026–2027。请求其他年份时 stderr 会出现 `[警告] 未内置 YYYY 年假期数据`，该年按普通周末处理——向用户确认是否提供 holiday-cn 格式的年份 JSON（https://github.com/NateScarlet/holiday-cn ，国务院每年 11 月发布次年安排）。
3. **JSON 一律 UTF-8**：在 Windows cmd 里 console 显示乱码是代码页问题，重定向到文件或管道后内容正确。
4. 该脚本与 calcard 渲染项目共享同一套数据口径（`calcard data` 子命令输出与之逐字节一致），但**使用与分发完全独立**，不要为它引入渲染项目的依赖。

## 修改与重建

- 改脚本逻辑：编辑 `src/standalone/calendar-data.ts` → 在 `F:\ForAI\日历卡片` 项目内 `npm run build:data`（含类型检查）→ 回归 `node calendar-data.mjs month 2026-10` 抽查。
- 内嵌新年份（免去 --holidays）：把 `YYYY.json` 放入项目 `data/holidays/`，在 `src/standalone/calendar-data.ts` 顶部补一行 import 并加入 files 表，重新构建。
- 注意：`src/standalone` 不在主 tsconfig 检查范围内，**改完必须构建+冒烟**，不要只跑编辑器检查。
