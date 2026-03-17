# 需求文档

## 简介

"宝宝日记"是一款移动端 App，帮助家长记录和追踪婴幼儿的日常喂奶与睡眠情况。App 提供计时器、喂养方式选择、睡眠时长统计，以及周视图图表和每日汇总，所有数据本地持久化存储。

## 词汇表

- **App**：宝宝日记移动应用程序
- **喂奶记录器（Feeding_Recorder）**：负责记录喂奶事件的模块
- **睡眠记录器（Sleep_Recorder）**：负责记录睡眠事件的模块
- **计时器（Timer）**：用于计量喂奶或睡眠持续时长的组件
- **喂养方式（Feeding_Mode）**：亲喂（母乳直接哺乳）、瓶喂（瓶装母乳）或奶粉三种方式之一
- **哺乳侧（Nursing_Side）**：左侧或右侧，仅适用于亲喂方式
- **睡眠事件（Sleep_Event）**：一次完整的入睡到唤醒的记录
- **数据统计模块（Statistics_Module）**：负责汇总和展示喂奶与睡眠数据的模块
- **本地存储（Local_Storage）**：设备本地持久化数据库，不依赖网络

---

## 需求

### 需求 1：喂奶记录

**用户故事：** 作为家长，我希望记录每次喂奶的时间、时长、方式和哺乳侧，以便追踪宝宝的喂养规律。

#### 验收标准

1. THE Feeding_Recorder SHALL 提供亲喂、瓶喂、奶粉三种喂养方式供用户选择。
2. WHEN 用户选择亲喂方式，THE Feeding_Recorder SHALL 提供左侧和右侧两个哺乳侧选项。
3. WHEN 用户选择瓶喂或奶粉方式，THE Feeding_Recorder SHALL 隐藏哺乳侧选项。
4. WHEN 用户开始喂奶，THE Timer SHALL 开始计时并以秒为单位实时更新显示。
5. WHEN 用户结束喂奶，THE Timer SHALL 停止计时并记录本次喂奶时长。
6. WHEN 一次喂奶记录保存成功，THE Feeding_Recorder SHALL 将喂养方式、哺乳侧（如适用）、开始时间和时长写入 Local_Storage。
7. IF 用户在计时器运行时退出页面，THEN THE Timer SHALL 保持后台计时状态，并在用户返回时显示已累计时长。
8. IF 保存喂奶记录时 Local_Storage 写入失败，THEN THE Feeding_Recorder SHALL 向用户显示错误提示并保留当前记录数据。

---

### 需求 2：睡眠记录

**用户故事：** 作为家长，我希望记录宝宝每次的入睡和唤醒时间，以便了解宝宝的睡眠规律。

#### 验收标准

1. WHEN 用户标记宝宝入睡，THE Sleep_Recorder SHALL 记录入睡时间戳并启动 Timer。
2. WHEN 用户标记宝宝唤醒，THE Sleep_Recorder SHALL 记录唤醒时间戳、停止 Timer 并计算本次睡眠时长（单位：分钟）。
3. WHEN 一次睡眠事件保存成功，THE Sleep_Recorder SHALL 将入睡时间、唤醒时间和睡眠时长写入 Local_Storage。
4. WHILE 计时器处于运行状态，THE Sleep_Recorder SHALL 在界面上持续显示已累计睡眠时长（精确到分钟）。
5. IF 用户在睡眠计时器运行时退出 App，THEN THE Timer SHALL 保持后台计时状态，并在用户返回时显示已累计时长。
6. IF 保存睡眠记录时 Local_Storage 写入失败，THEN THE Sleep_Recorder SHALL 向用户显示错误提示并保留当前记录数据。

---

### 需求 3：数据统计

**用户故事：** 作为家长，我希望查看喂奶和睡眠的统计图表，以便直观了解宝宝的日常规律。

#### 验收标准

1. THE Statistics_Module SHALL 提供以 7 天为单位的周视图图表，分别展示每日喂奶次数和每日总睡眠时长。
2. WHEN 用户查看某一天的汇总，THE Statistics_Module SHALL 显示当日喂奶总次数、各喂养方式次数分布，以及当日总睡眠时长。
3. WHEN 用户在周视图中切换至上一周或下一周，THE Statistics_Module SHALL 从 Local_Storage 加载对应周的数据并更新图表。
4. IF 某天没有任何记录，THEN THE Statistics_Module SHALL 在图表中将该天的数值显示为 0，而非留空或报错。
5. THE Statistics_Module SHALL 在每次新增喂奶或睡眠记录后，自动刷新当日汇总数据。

---

### 需求 4：本地数据持久化

**用户故事：** 作为家长，我希望所有记录数据保存在设备本地，以便在无网络环境下也能正常使用。

#### 验收标准

1. THE Local_Storage SHALL 在 App 首次启动时完成数据库初始化，初始化时间不超过 2 秒。
2. THE App SHALL 在无网络连接的情况下支持全部喂奶记录、睡眠记录和数据统计功能。
3. WHEN 用户卸载并重新安装 App，THE Local_Storage SHALL 清除所有历史数据（不提供云备份）。
4. THE Local_Storage SHALL 支持按日期范围查询喂奶记录和睡眠记录。
5. IF Local_Storage 初始化失败，THEN THE App SHALL 向用户显示错误提示并阻止进入主界面，直至存储恢复正常。
