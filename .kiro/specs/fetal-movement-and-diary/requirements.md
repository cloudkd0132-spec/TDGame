# 需求文档：数胎动 & 图文日记

## 简介

本文档描述"宝宝日记"App 新增的两个功能模块：

1. **数胎动（Fetal Movement Counter）**：帮助孕妈妈按三个时段（上午、中午、下午）各记录 1 小时胎动次数，三次计数之和乘以 4 得出每日估算总次数，当总次数 < 10 或 > 20 时给予红色警告。
2. **图文日记（Diary）**：类似朋友圈的图文发布功能，支持文字内容、多张图片和心情标签（开心/emo/无事发生），按时间线展示，全部数据本地存储。

技术栈与现有模块保持一致：**React Native（Expo）+ TypeScript + expo-sqlite + Zustand**。

---

## 词汇表

- **App**：宝宝日记移动应用程序
- **胎动计数器（Fetal_Movement_Counter）**：负责记录单次计数会话中每次胎动事件的模块
- **胎动会话（Fetal_Movement_Session）**：一次完整的数胎动过程（固定 1 小时），包含时段标识、开始时间、结束时间、胎动事件列表和总次数
- **胎动事件（Fetal_Movement_Event）**：单次胎动的时间戳记录
- **时段（Time_Period）**：上午（morning）、中午（noon）、下午（afternoon）三个时段之一
- **每日胎动汇总（Daily_Fetal_Summary）**：一天内三个时段的胎动次数之和乘以 4 的估算总次数
- **计时器（Timer）**：复用现有 TimerService，用于计量胎动会话的持续时长（固定 1 小时）
- **日记模块（Diary_Module）**：负责发布、存储和展示图文日记的模块
- **日记条目（Diary_Entry）**：一条图文日记，包含文字内容、图片列表、心情标签和创建时间
- **心情标签（Mood_Tag）**：开心（happy）、emo（emo）、无事发生（nothing）三种标签之一
- **本地存储（Local_Storage）**：设备本地持久化数据库（expo-sqlite），不依赖网络
- **图片存储（Image_Storage）**：设备本地文件系统，用于持久化日记图片文件

---

## 需求

### 需求 1：数胎动——开始与结束会话

**用户故事：** 作为孕妈妈，我希望按时段（上午/中午/下午）各进行 1 小时的数胎动会话，以便准确记录每日胎动情况。

#### 验收标准

1. THE Fetal_Movement_Counter SHALL 提供上午、中午、下午三个时段供用户选择。
2. WHEN 用户选择时段并点击"开始数胎动"，THE Fetal_Movement_Counter SHALL 创建一个新的 Fetal_Movement_Session，记录时段标识和开始时间戳，并启动 Timer。
3. WHILE 会话处于进行中状态，THE Fetal_Movement_Counter SHALL 在界面上持续显示已用时长（精确到秒）和剩余时长（1 小时倒计时）。
4. WHEN Timer 达到 1 小时，THE Fetal_Movement_Counter SHALL 自动结束会话，记录结束时间戳，并将完整的 Fetal_Movement_Session 写入 Local_Storage。
5. WHEN 用户在 1 小时内手动点击"结束"，THE Fetal_Movement_Counter SHALL 停止 Timer，记录结束时间戳，并将完整的 Fetal_Movement_Session 写入 Local_Storage。
6. IF 用户在会话进行中退出 App，THEN THE Timer SHALL 保持后台计时状态，并在用户返回时显示已累计时长。
7. IF 保存 Fetal_Movement_Session 时 Local_Storage 写入失败，THEN THE Fetal_Movement_Counter SHALL 向用户显示错误提示并保留当前会话数据。
8. IF 当天某个时段已有完成的会话记录，THEN THE Fetal_Movement_Counter SHALL 在该时段选项上显示已完成标记和胎动次数。

---

### 需求 2：数胎动——记录单次胎动

**用户故事：** 作为孕妈妈，我希望在会话中每感受到一次胎动就点击一次，以便精确记录每次胎动的时间。

#### 验收标准

1. WHILE 会话处于进行中状态，THE Fetal_Movement_Counter SHALL 提供一个可点击的计数按钮。
2. WHEN 用户点击计数按钮，THE Fetal_Movement_Counter SHALL 创建一个 Fetal_Movement_Event，记录当前时间戳，并将其追加到当前会话的事件列表中。
3. WHEN 用户点击计数按钮，THE Fetal_Movement_Counter SHALL 播放一个"Give Me Five"动态效果动画（如手掌击掌扩散动画），作为正向反馈，动画持续时间不超过 1 秒。
4. WHILE 会话处于进行中状态，THE Fetal_Movement_Counter SHALL 实时显示当前会话的胎动总次数。
4. WHILE 会话处于进行中状态，THE Fetal_Movement_Counter SHALL 实时显示当前会话的胎动总次数。
5. WHILE 会话处于进行中状态，THE Fetal_Movement_Counter SHALL 以列表形式显示本次会话中每个 Fetal_Movement_Event 的时间戳。
6. IF 用户在会话进行中退出 App 后返回，THEN THE Fetal_Movement_Counter SHALL 恢复显示已记录的胎动事件列表和总次数。

---

### 需求 3：数胎动——每日汇总与警告

**用户故事：** 作为孕妈妈，我希望看到每日胎动估算总次数，并在异常时收到警告，以便及时关注胎儿健康。

#### 验收标准

1. THE Fetal_Movement_Counter SHALL 计算每日估算总次数 = （上午次数 + 中午次数 + 下午次数）× 4。
2. WHEN 三个时段中有任意时段尚未完成，THE Fetal_Movement_Counter SHALL 仅基于已完成时段计算估算值，并标注"部分数据"。
3. WHEN 每日估算总次数 < 10，THE Fetal_Movement_Counter SHALL 以红色警告样式显示估算值，并附带提示文字"胎动偏少，请注意观察"。
4. WHEN 每日估算总次数 > 20，THE Fetal_Movement_Counter SHALL 以红色警告样式显示估算值，并附带提示文字"胎动偏多，请注意观察"。
5. WHEN 每日估算总次数在 10 至 20 之间（含），THE Fetal_Movement_Counter SHALL 以正常样式显示估算值。

---

### 需求 4：数胎动——历史记录查看

**用户故事：** 作为孕妈妈，我希望查看历史胎动记录，以便了解胎动规律并与医生分享。

#### 验收标准

1. THE Fetal_Movement_Counter SHALL 提供按日期分组的历史记录列表，每天显示三个时段的胎动次数和每日估算总次数。
2. WHEN 每日估算总次数 < 10 或 > 20，THE Fetal_Movement_Counter SHALL 在历史列表中以红色警告样式标记该天。
3. WHEN 用户点击某天的记录，THE Fetal_Movement_Counter SHALL 展示该天各时段会话的详细信息（开始时间、持续时长、胎动次数、事件时间戳列表）。
4. THE Fetal_Movement_Counter SHALL 从 Local_Storage 加载历史会话，支持按日期范围筛选。
5. IF Local_Storage 查询失败，THEN THE Fetal_Movement_Counter SHALL 显示加载失败提示，并提供重试操作。

---

### 需求 5：图文日记——发布日记

**用户故事：** 作为家长，我希望发布包含文字、图片和心情标签的日记，以便记录宝宝成长的珍贵时刻。

#### 验收标准

1. THE Diary_Module SHALL 提供日记编辑界面，支持输入文字内容（最多 1000 个字符）。
2. THE Diary_Module SHALL 支持在一条 Diary_Entry 中附加最多 9 张图片。
3. WHEN 用户选择图片，THE Diary_Module SHALL 从设备相册读取图片并在编辑界面预览。
4. THE Diary_Module SHALL 提供三种心情标签供用户选择：开心（happy）、emo（emo）、无事发生（nothing）。
5. THE Diary_Module SHALL 默认选中"无事发生"标签，用户可切换为其他标签。
6. WHEN 用户发布日记，THE Diary_Module SHALL 将图片文件复制到 Image_Storage，将文字内容、图片路径列表、心情标签和创建时间戳写入 Local_Storage。
7. IF 图片写入 Image_Storage 失败，THEN THE Diary_Module SHALL 向用户显示错误提示，并取消本次发布操作，不写入任何部分数据。
8. IF 文字内容为空且未附加任何图片，THEN THE Diary_Module SHALL 禁用发布按钮，阻止用户提交空日记。

---

### 需求 6：图文日记——时间线展示

**用户故事：** 作为家长，我希望按时间线浏览所有日记，以便回顾宝宝的成长历程。

#### 验收标准

1. THE Diary_Module SHALL 以时间线形式展示所有 Diary_Entry，按创建时间倒序排列。
2. WHEN 时间线加载，THE Diary_Module SHALL 从 Local_Storage 读取 Diary_Entry 列表，并显示每条日记的心情标签、文字内容、图片缩略图和创建时间。
3. WHEN 用户点击图片缩略图，THE Diary_Module SHALL 以全屏模式展示该图片，支持左右滑动浏览同一条日记的多张图片。
4. THE Diary_Module SHALL 支持分页加载，每次加载 20 条 Diary_Entry，WHEN 用户滚动到列表底部，THE Diary_Module SHALL 自动加载下一页。
5. THE Diary_Module SHALL 支持按心情标签筛选日记列表。
6. IF Local_Storage 查询失败，THEN THE Diary_Module SHALL 显示加载失败提示，并提供重试操作。

---

### 需求 7：图文日记——删除日记

**用户故事：** 作为家长，我希望删除不需要的日记条目，以便管理我的日记内容。

#### 验收标准

1. WHEN 用户对某条 Diary_Entry 执行删除操作，THE Diary_Module SHALL 从 Local_Storage 中删除该条目的元数据记录。
2. WHEN 删除 Diary_Entry 成功，THE Diary_Module SHALL 同步删除该条目关联的所有图片文件（从 Image_Storage 中移除）。
3. WHEN 删除操作完成，THE Diary_Module SHALL 从时间线中移除该条目并刷新列表。
4. IF 删除 Local_Storage 记录失败，THEN THE Diary_Module SHALL 向用户显示错误提示，并保留该条目在时间线中的显示。

---

### 需求 8：本地数据持久化扩展

**用户故事：** 作为家长，我希望胎动记录和日记数据都保存在设备本地，以便在无网络环境下正常使用。

#### 验收标准

1. THE Local_Storage SHALL 在 App 启动时为胎动会话表、胎动事件表和日记表完成数据库初始化，初始化时间不超过 2 秒。
2. THE App SHALL 在无网络连接的情况下支持全部数胎动和图文日记功能。
3. THE Local_Storage SHALL 支持按日期范围查询 Fetal_Movement_Session 列表。
4. THE Local_Storage SHALL 支持按分页参数（offset、limit）查询 Diary_Entry 列表，并按创建时间倒序返回。
5. IF Local_Storage 初始化失败，THEN THE App SHALL 向用户显示错误提示并阻止进入主界面，直至存储恢复正常。
