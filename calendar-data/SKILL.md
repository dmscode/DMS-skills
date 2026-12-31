---
name: calendar-data
description: 生成指定日/周/月/年的 JSON 日历数据（公历、农历含闰月与干支生肖、二十四节气、农历与公历节日、法定节假日与调休、ISO 周号与年内第几周、月相名称与照明百分比、星座、八字四柱、基础黄历、数九/三伏/入梅出梅/三候七十二候、汇总统计）。单文件 CLI，零运行时依赖，支持 --fields/--profile 按需选字段。只要用户或某个工具需要日历数据、农历数据、假期安排 JSON、周数计算、月相照明、星座、黄历宜忌、八字、数九三伏等——即使没提“日历”两个字，也无论当前在哪个项目——都用本 skill。
---

# calendar-data · 独立日历数据脚本（v2）

一个单文件 Node CLI，输出指定日/周/月/年的 JSON 日历数据。**零运行时 npm 依赖**，tyme4ts（农历/节气/八字/黄历/时令）与 astronomy-engine（月面照明）及 2026–2027 法定假期数据已内嵌，可整文件拷贝到任何有 Node.js ≥18 的机器使用。

## 脚本位置与源工程

- **脚本随本 skill 分发**：`scripts/calendar-data.mjs`（本 skill 基目录下，见调用时给出的 Base directory）。在任何项目里直接 `node <skill基目录>\scripts\calendar-data.mjs …`；若目标项目要长期使用，**把脚本拷贝进目标项目**再运行。
- 单文件约 290 KB（含第三方 MIT 许可注释），Node.js ≥18，零运行时 npm 依赖。
- **可读源码工程已重建**：`F:\ForAI\日历卡片`（`src/`、`scripts/`、`test/`、`docs/需求-v2.md`、`backup/calendar-data-v1-20261105.mjs`）。改逻辑在工程内 `npm run build`，把 `dist/calendar-data.mjs` 覆盖回本 skill 的 `scripts/calendar-data.mjs`。
- **正本与副本一致性**：`F:\ForAI\日历卡片\dist\calendar-data.mjs` 与本 skill 的 `scripts/calendar-data.mjs` 应逐字节一致，以工程重建为准。
- 完整字段说明、逐字段示例与变更记录见 [references/数据格式.md](references/数据格式.md)；需求与口径见 [references/需求-v2.md](references/需求-v2.md)；第三方许可见 skill 根目录 `THIRD_PARTY_NOTICES.md`（脚本头部也内嵌了完整 MIT 文本）。

## 快速用法

```bash
node <skill基目录>\scripts\calendar-data.mjs day   2026-10-01                     # 单日
node <skill基目录>\scripts\calendar-data.mjs week  2026-W41                      # 周（ISO 周号或日期锚点）
node <skill基目录>\scripts\calendar-data.mjs month 2026-10 --profile calendar    # 月：旧字段 + 星座 + 月相
node <skill基目录>\scripts\calendar-data.mjs day   2026-10-01 --fields phase,constellation
node <skill基目录>\scripts\calendar-data.mjs day   2026-10-01 --fields bazi --time 14:30
node <skill基目录>\scripts\calendar-data.mjs week  2026-W41 --fields season       # 时令（数九/三伏/入梅出梅/三候七十二候）
node <skill基目录>\scripts\calendar-data.mjs day   2026-10-01 --profile almanac   # 黄历 + 时令 + 月相
node <skill基目录>\scripts\calendar-data.mjs year  2027 --out calendar-2027-summary.json
node <skill基目录>\scripts\calendar-data.mjs month 2028-01 --holidays ./2028.json --out jan.json
node <skill基目录>\scripts\calendar-data.mjs --list-fields                      # 列出分区与预设
```

| 命令 | 输入 | 输出 |
|---|---|---|
| `day YYYY-MM-DD` | 单个公历日期 | `{ type:"day", date, weekStartsOn, summary, day:DayRecord }` |
| `week YYYY-MM-DD \| YYYY-Www` | 日期锚点或 ISO 周号 | `{ type:"week", anchor, weekStartsOn, isoWeek, range, summary, days[7] }` |
| `month YYYY-MM` | 公历年月 | `{ type:"month", month, weekStartsOn, meta, summary, days[] }` |
| `year YYYY` | 公历年份 | `{ type:"year", year, weekStartsOn, summary, months[12] }`（**只有汇总，不返回逐日**） |

选项：

| 选项 | 说明 |
|---|---|
| `--fields <分区,...>` | 每日字段的**绝对列表**（`base` 自动包含；`all` 表示全部分区）；优先级高于 `--profile` |
| `--profile <名称>` | 字段预设：`minimal` / `standard`（默认，等价 v1 默认输出）/ `calendar` / `almanac` / `full` |
| `--week-starts-on <0\|1>` | 周起始，默认 1=周一；只接受字面量 `0`/`1` |
| `--time <HH:mm>` | 北京时间时刻，仅用于 `bazi`（提供后输出完整四柱；不提供时 `hour:null`） |
| `--holidays <file.json>` | holiday-cn 格式假期数据，可重复；**按日期覆盖**（见下） |
| `--out <file>` | 写入文件（目标存在即覆盖，不自动创建父目录；与任一 `--holidays` 同路径会被拒绝） |
| `--list-fields` | 列出分区与预设，exit 0 |
| `--help` | 显示用法，exit 0 |

## 字段分区与预设（按需输出）

| 分区 | 每日输出 | 说明 |
|---|---|---|
| `base` | 日期/年/月/日、`weekday`/`weekdayLabel`/`isWeekend`、`isoWeek`、`weekOfMonth`、`dayOfYear`、`weekOfYear` | 始终包含 |
| `lunar` | `lunar:{isLeapMonth,monthName,dayName,text,ganzhiYear,zodiac,festival}` | 农历年干支/生肖按**春节**切换 |
| `term` | `solarTerm` | 仅节气当天非 null |
| `solarFestival` | `solarFestival` | 公历节日 |
| `holiday` | `holiday:{status,name,badge}` 或 `null` | 来自假期数据 |
| `phase` | `phase:{name,index,illuminationPct}` | 月相八阶段 + 照明百分比（北京时间 12:00） |
| `constellation` | `constellation:{name,label}` | 如 `{name:"天秤",label:"天秤座"}` |
| `bazi` | `bazi:{year,month,day,hour}` | 四柱；未传 `--time` 时 `hour:null` |
| `season` | `season:{nine,dog,plumRain,phenology}` | 数九、三伏、入梅/出梅/梅雨、三候七十二候；不在区间为 null |
| `almanac` | `almanac:{yi,ji,duty,twelveStar,twentyEightStar,pengZu,fetus,nineStar,clash}` | 基础黄历 |

| `--profile` | 包含分区 |
|---|---|
| `minimal` | `base` |
| `standard`（默认） | `base,lunar,term,solarFestival,holiday`（v1 默认字段） |
| `calendar` | `standard + constellation,phase` |
| `almanac` | `standard + constellation,phase,season,almanac` |
| `full` | 全部分区（含 `bazi`） |

- `summary` 与 month 的 `meta` **始终输出**；`--fields` 只控制每日记录里的分区。
- `year` 只做汇总，`--fields/--profile/--time` 对其无效果（忽略）；`--holidays/--week-starts-on` 仍生效。
- 不需要的字段不要请求：不请求 `phase` 就不做天文照明计算，不请求 `almanac`/`season`/`bazi` 就不算黄历/时令/八字。

## 关键口径

1. **年份范围**：请求年份 1900–2100（含）；超出报错 exit 1。跨年周/月可能带出相邻年份日期。
2. **周号**：
   - `isoWeek` 是 ISO-8601（周属于其周四所在年；与 `weekStartsOn` 无关；`2026-12-28` → `2026-W53`，`2027-01-01` → `2026-W53`）。
   - `weekOfYear` 是“今年的第几周”：1 起，**含 1 月 1 日的那周为第 1 周**，按 `weekStartsOn` 对齐。例：2027-01-01（周五，周一为周首）→ `weekOfYear:1`；2027-01-04 → `2`；`year 2027` 的 `weeksInYear:53`，而 ISO 周 `isoWeeksInYear:52`。`dayOfYear` 为年内第几天（1 起）。
   - week 数据集的 `weekOfMonth` 恒为 null；day 数据集有月内周号。
3. **农历年干支 vs 八字**：
   - `lunar.ganzhiYear` / `lunar.zodiac`：农历年（春节切换）。2026-02-04～02-16 为乙巳/蛇，02-17 起丙午/马；2027-02-06 起丁未/羊。
   - `bazi`：年柱立春换年、月柱按节令、日/时柱由 `--time` 决定（23:00 起子时换日）；只输出四柱，不输出十神、藏干、纳音、大运等。不传 `--time` 时只给年/月/日三柱，`hour:null`。
4. **月相与照明**：
   - `phase.name`：`新月、蛾眉月、上弦月、盈凸月、满月、亏凸月、下弦月、残月`，index 0–7；由 tyme4ts 按实际朔望弦时刻分段（不是简单按农历日）。
   - `phase.illuminationPct`：0–100，保留 1 位小数；当日**北京时间 12:00** 的月面照明百分比（astronomy-engine `phase_fraction`）。与月相名称在朔望/弦日边界可能相差 1 天，两者不互相推导。
5. **时令 `season` 与二十四节气不冲突**：二十四节气按太阳黄经每 15° 划分；七十二候/三候是每个节气的三候细分（初候/次候/末候，每候约 5 天）；数九从冬至起 81 天；三伏按夏至/立秋后的庚日；入梅/出梅按节气+干支。它们可以同日并存，`season` 为独立可选字段，不覆盖 `solarTerm`。
6. **黄历 `almanac` 仅基础项**：宜忌、建除十二神、十二值神、二十八宿、彭祖百忌、胎神、九星、冲煞。属传统民俗规则，仅供参考；不做神煞全表/时辰吉凶/深命理。
7. **明确不做**：藏历、伊斯兰历；精确月出/月落、日月食；2028+ 法定假期预测；企业/个人自定义工作日历；跨时区/多语言。
8. **汇总 `summary`**：`start/end/days/weekdays/weekends/offDays/makeupDays/restDays/workDays/terms/festivals/holidays`。`offDays`/`makeupDays` 只统计假期数据里的 off/work 条目；`restDays`/`workDays` 是结合周末与调休后的实际休息/工作日，`workDays + restDays = days`。`holidays` 是查询范围内连续同名 off 段（跨范围会切开）。`year.summary` 额外有 `year/daysInYear/leapYear/weeksInYear/isoWeeksInYear`；`year.months` 是 12 个月的 summary。

## 假期数据与 `--holidays`

- 内置仅 **2026、2027** 两年，来自国务院办公厅通知（2026 国办发明电〔2025〕7号；2027 国办发明电〔2026〕10号，`papers` 保留官方链接）。
- **2028+ 不内置、不预测**：等国务院通知发布后再更新内嵌数据；在此之前请求会得到 stderr `[警告] 未内置 YYYY 年假期数据，该年按普通周末处理（可用 --holidays 提供文件）`，exit 0。
- `--holidays <file.json>`：holiday-cn 格式 `{year, days:[{name,date,isOffDay}]}`（可带 `papers/$schema/$id`），UTF-8（允许 BOM），可重复。
  - **按日期覆盖**：以内置数据为底，外部文件按命令行顺序逐条覆盖日期；后文件同日覆盖前文件；**未列出的日期保留原值**（不再整年清空内置）。
  - 严格校验：`year` 为 1900–2100 整数；`days` 非空数组；每条 `name` 非空字符串、`date` 合法且年份等于 `year`、`isOffDay` 严格布尔、同文件日期不重复。文件不存在/不可读/非法 JSON/任一校验失败 → `[错误]` exit 1（不再静默降级）。
  - 文件声明的年份视为已有数据（抑制该年的未内置警告）。

## 错误与退出码

- `0` 成功（缺年份警告仍为 0）；`1` 数据/运行错误（非法日期、非法周号、年份越界、假期文件错误、写文件失败等）；`2` 用法错误（缺参数值、未知选项/分区/预设、非法 `--week-starts-on`/`--time` 等）。
- stdout 只放 JSON；警告/错误/“已写入 …（N 天）”都走 stderr。错误统一 `[错误] ` 前缀，无 Node 堆栈。
- `--out` 先写同目录临时文件再原子重命名；失败会清理临时文件并给中文错误；目标存在即覆盖，不自动创建父目录。

## 性能参考（单机 Windows / Node v26.14.0 / 冷启动样本）

| 查询 | 耗时 | 输出 |
|---|---|---|
| `month 2026-10 --profile minimal` | ~316 ms | 11,965 B |
| `month 2026-10`（standard，默认） | ~255 ms | 21,975 B |
| `month 2026-10 --profile calendar` | ~374 ms | 28,019 B |
| `month 2026-10 --profile almanac` | ~409 ms | 68,746 B |
| `month 2026-10 --profile full` | ~418 ms | 72,590 B |
| `year 2027`（仅汇总） | ~298 ms | 16,544 B |
| `day 2026-10-01 --profile full --time 14:30` | ~248 ms | 2,676 B |

耗时只作量级参考；冷启动固定成本主要是单文件解析，字段开关主要减少额外逐日计算与 JSON 体积。只要某天/某几小时的数据时优先用 `day`，不要为了单日黄历生成整月。

## 工作流约定

1. **先跑一条命令确认数据**再写消费代码：`node <脚本> day 2026-10-01` 的人肉检查点：`solarFestival:"国庆节"`、`holiday.badge:"休"`。
2. 给其他工具写消费代码前先读 [references/数据格式.md](references/数据格式.md)；需要更细口径看 [references/需求-v2.md](references/需求-v2.md)。
3. **JSON 一律 UTF-8**：Windows cmd 控制台乱码是代码页问题，重定向/管道后内容正确。
4. 旧消费方默认输出字段保持兼容；新能力用 `--fields`/`--profile` 显式请求；`lunar.ganzhiYear/zodiac` 已修正为春节口径（v1 在立春～春节间给的是八字口径）。
5. 请求年份超出 1900–2100、非法月份/日期、不存在的 W53 都会 exit 1；不要用退出码 0 的 stdout 当“输入一定合法”的保证之外再忽略 stderr 的缺年份警告。

## 修改与重建

```powershell
cd F:\ForAI\日历卡片
npm install
npm run build       # src/ → dist/calendar-data.mjs（esbuild 单文件，含完整 MIT 许可注释）
npm test            # 构建 + node --test（约 25s）
npm run regression  # 对照 backup 的 v1 产物做旧字段回归（约 30s）
Copy-Item .\dist\calendar-data.mjs D:\.skills-manager\skills\calendar-data\scripts\calendar-data.mjs -Force
Copy-Item .\THIRD_PARTY_NOTICES.md D:\.skills-manager\skills\calendar-data\THIRD_PARTY_NOTICES.md -Force
Copy-Item .\docs\需求-v2.md D:\.skills-manager\skills\calendar-data\references\需求-v2.md -Force
```

- 内嵌新年份：以国务院通知为准，更新 `src/data/holidays-YYYY.json`（保留 `papers` 官方链接）→ `npm run prepare:holidays` → `npm run build` → 测试/回归 → 同步产物。
- 改字段/口径：改 `src/fields.mjs`、`src/calendar.mjs`、`src/engine.mjs`、`src/moon.mjs` 等可读源码；不要直接手改压缩产物。同步更新 `docs/需求-v2.md`、`references/数据格式.md` 与测试。
