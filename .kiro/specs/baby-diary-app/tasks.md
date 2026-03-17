# 实现计划：宝宝日记 App

## 概述

基于 React Native（Expo）+ TypeScript 技术栈，按分层架构逐步实现：先搭建项目骨架与数据层，再实现服务层与状态层，最后完成 UI 界面与统计模块，全程以属性测试和单元测试保障正确性。

## 任务

- [x] 1. 初始化项目结构与核心类型定义
  - 使用 `npx create-expo-app` 初始化 TypeScript 项目
  - 安装依赖：`expo-sqlite`、`zustand`、`react-native-gifted-charts`、`@react-native-async-storage/async-storage`、`jest`、`fast-check`、`@testing-library/react-native`
  - 创建目录结构：`src/types`、`src/db`、`src/services`、`src/stores`、`src/screens`、`src/components`
  - 在 `src/types/index.ts` 中定义所有数据模型：`FeedingMode`、`NursingSide`、`FeedingRecord`、`SleepEvent`、`WeeklyStats`、`DailySummary`、`DayStats`
  - _需求：1.1, 1.2, 1.3, 1.6, 2.2, 2.3, 3.1, 3.2_


- [x] 2. 实现 DatabaseManager 与数据库初始化
  - [x] 2.1 实现 `DatabaseManager`（`src/db/DatabaseManager.ts`）
    - 实现 `initialize()`：建表（feeding_records、sleep_events）及索引，超时 2 秒则抛出错误
    - 实现 `getDB()`：返回已初始化的 SQLiteDatabase 实例
    - _需求：4.1, 4.5_A
  - [ ]* 2.2 为 DatabaseManager 编写单元测试
    - 测试正常初始化流程
    - 测试超时场景（mock 超时）
    - 测试初始化失败时抛出错误
    - _需求：4.1, 4.5_

- [x] 3. 实现 FeedingRepository 与 SleepRepository
  - [x] 3.1 实现 `FeedingRepository`（`src/db/FeedingRepository.ts`）
    - 实现 `save(record: FeedingRecord)`、`findById(id)`、`findByDateRange(start, end)`
    - _需求：1.6, 4.4_
  - [ ]* 3.2 为 FeedingRepository 编写属性测试
    - **属性 4：喂奶记录存储 round-trip**
    - **Validates: 需求 1.6**
  - [ ]* 3.3 为 FeedingRepository 编写属性测试
    - **属性 11：按日期范围查询的边界正确性**
    - **Validates: 需求 4.4**
  - [x] 3.4 实现 `SleepRepository`（`src/db/SleepRepository.ts`）
    - 实现 `save(event: SleepEvent)`、`findById(id)`、`findByDateRange(start, end)`
    - _需求：2.3, 4.4_
  - [ ]* 3.5 为 SleepRepository 编写属性测试
    - **属性 7：睡眠记录存储 round-trip**
    - **Validates: 需求 2.3**

- [x] 4. 检查点 - 确保所有测试通过
  - 确保所有测试通过，如有疑问请向用户确认。


- [x] 5. 实现 TimerService
  - [x] 5.1 实现 `TimerService`（`src/services/TimerService.ts`）
    - 实现 `start()`、`stop()`、`getElapsed()`、`isRunning()`
    - 使用 `Date.now()` 记录 startTimestamp，避免后台计时漂移
    - _需求：1.4, 1.5, 2.1, 2.4_
  - [x] 5.2 实现 `persist()` 与 `restore()`
    - 将 startTimestamp 写入 AsyncStorage，App 启动时恢复计时状态
    - 恢复失败时静默处理，从当前时间重新开始
    - _需求：1.7, 2.5_
  - [ ]* 5.3 为 TimerService 编写属性测试
    - **属性 2：计时器 start/stop round-trip**
    - **Validates: 需求 1.4, 1.5, 2.4**
  - [ ]* 5.4 为 TimerService 编写属性测试
    - **属性 3：计时器后台持久化恢复**
    - **Validates: 需求 1.7, 2.5**

- [x] 6. 实现 FeedingService
  - [x] 6.1 实现 `FeedingService`（`src/services/FeedingService.ts`）
    - 实现 `startFeeding(mode, side?)`、`stopFeeding(sessionId)`、`saveRecord(record)`、`getRecordsByDateRange(start, end)`
    - 在 `saveRecord` 中校验亲喂时必须有 side，否则抛出 ValidationError
    - _需求：1.1, 1.2, 1.3, 1.6, 1.8_
  - [ ]* 6.2 为 FeedingService 编写单元测试
    - 测试 ValidationError（亲喂缺少 side）
    - 测试 Local_Storage 写入失败时保留会话数据并设置错误状态
    - _需求：1.8_
  - [ ]* 6.3 为 FeedingService 编写属性测试
    - **属性 5：写入失败时保留当前会话数据**
    - **Validates: 需求 1.8**

- [x] 7. 实现 SleepService
  - [x] 7.1 实现 `SleepService`（`src/services/SleepService.ts`）
    - 实现 `startSleep()`、`stopSleep(sessionId)`、`saveEvent(event)`、`getEventsByDateRange(start, end)`
    - 在 `stopSleep` 中计算 `durationMinutes = Math.floor((wakeTime - sleepTime) / 60000)`
    - _需求：2.1, 2.2, 2.3, 2.6_
  - [ ]* 7.2 为 SleepService 编写属性测试
    - **属性 6：睡眠时长计算不变量**
    - **Validates: 需求 2.2**
  - [ ]* 7.3 为 SleepService 编写属性测试
    - **属性 5：写入失败时保留当前会话数据（睡眠侧）**
    - **Validates: 需求 2.6**

- [x] 8. 检查点 - 确保所有测试通过
  - 确保所有测试通过，如有疑问请向用户确认。


- [x] 9. 实现 StatisticsService
  - [x] 9.1 实现 `StatisticsService`（`src/services/StatisticsService.ts`）
    - 实现 `getWeeklyStats(weekStart)`：返回固定 7 天数组，无记录天填充 0
    - 实现 `getDailySummary(date)`：返回当日喂奶总数、各方式分布、总睡眠时长
    - 实现 `refreshToday()`：新增记录后刷新当日汇总
    - _需求：3.1, 3.2, 3.3, 3.4, 3.5_
  - [ ]* 9.2 为 StatisticsService 编写属性测试
    - **属性 8：周视图始终返回 7 天数据（含空天为 0）**
    - **Validates: 需求 3.1, 3.4**
  - [ ]* 9.3 为 StatisticsService 编写属性测试
    - **属性 9：每日汇总与原始记录一致**
    - **Validates: 需求 3.2, 3.5**
  - [ ]* 9.4 为 StatisticsService 编写属性测试
    - **属性 10：周视图数据范围正确性**
    - **Validates: 需求 3.3**

- [x] 10. 实现 Zustand Stores
  - [x] 10.1 实现 `feedingStore`（`src/stores/feedingStore.ts`）
    - 管理当前喂奶会话状态（mode、side、isRunning、error）
    - 调用 FeedingService 保存记录，写入失败时保留会话数据并设置 error
    - _需求：1.1, 1.2, 1.3, 1.6, 1.8_
  - [x] 10.2 实现 `sleepStore`（`src/stores/sleepStore.ts`）
    - 管理当前睡眠会话状态（isRunning、elapsedMinutes、error）
    - 调用 SleepService 保存事件，写入失败时保留会话数据并设置 error
    - _需求：2.1, 2.2, 2.3, 2.4, 2.6_
  - [x] 10.3 实现 `statsStore`（`src/stores/statsStore.ts`）
    - 管理周视图和每日汇总数据，提供 `loadWeek(weekStart)` 和 `loadDay(date)` action
    - 新增记录后自动调用 `refreshToday()`
    - _需求：3.1, 3.2, 3.3, 3.5_

- [x] 11. 检查点 - 确保所有测试通过
  - 确保所有测试通过，如有疑问请向用户确认。


- [x] 12. 实现喂奶记录 UI（FeedingScreen）
  - [x] 12.1 实现 `FeedingScreen`（`src/screens/FeedingScreen.tsx`）
    - 渲染喂养方式选择器（亲喂/瓶喂/奶粉）
    - 当方式为亲喂时显示哺乳侧选项（左/右），否则隐藏
    - 渲染计时器显示（实时秒数）与开始/停止按钮
    - 连接 feedingStore，保存成功后重置表单，失败时显示 Toast 错误提示
    - _需求：1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.8_
  - [ ]* 12.2 为 FeedingScreen 编写 UI 测试
    - **属性 1：喂养方式决定哺乳侧可见性**
    - **Validates: 需求 1.2, 1.3**

- [x] 13. 实现睡眠记录 UI（SleepScreen）
  - [x] 13.1 实现 `SleepScreen`（`src/screens/SleepScreen.tsx`）
    - 渲染入睡/唤醒按钮，计时器运行时持续显示已累计分钟数
    - 连接 sleepStore，保存成功后重置，失败时显示 Toast 错误提示
    - _需求：2.1, 2.2, 2.3, 2.4, 2.6_
  - [ ]* 13.2 为 SleepScreen 编写单元测试
    - 测试计时器显示更新
    - 测试写入失败时 Toast 提示
    - _需求：2.4, 2.6_

- [x] 14. 实现数据统计 UI（StatsScreen）
  - [x] 14.1 实现 `StatsScreen`（`src/screens/StatsScreen.tsx`）
    - 渲染 7 天周视图图表（react-native-gifted-charts），展示每日喂奶次数和睡眠时长
    - 渲染上一周/下一周切换按钮，切换时从 statsStore 加载对应周数据
    - 渲染当日汇总：总喂奶次数、各方式分布、总睡眠时长
    - 无记录天显示 0，查询失败时显示加载失败提示与重试按钮
    - _需求：3.1, 3.2, 3.3, 3.4, 3.5_
  - [ ]* 14.2 为 StatsScreen 编写单元测试
    - 测试空数据天显示 0
    - 测试加载失败时显示重试按钮
    - _需求：3.4_

- [x] 15. 实现 HomeScreen 与导航
  - 实现 `HomeScreen`（`src/screens/HomeScreen.tsx`）：展示今日喂奶次数和最近睡眠时长快览
  - 配置底部 Tab 导航（Home / Feeding / Sleep / Stats）
  - 在 App 启动时调用 `DatabaseManager.initialize()`，失败时显示全屏错误提示阻止进入主界面
  - 在 App 启动时调用 `TimerService.restore()` 恢复计时状态
  - _需求：4.1, 4.2, 4.5_

- [x] 16. 最终检查点 - 确保所有测试通过
  - 确保所有测试通过，如有疑问请向用户确认。

## 备注

- 标有 `*` 的子任务为可选项，可在 MVP 阶段跳过以加快进度
- 每个任务均引用具体需求条款，确保可追溯性
- 属性测试使用 fast-check，每个属性最少运行 100 次迭代
- 每个属性测试文件需包含注释：`// Feature: baby-diary-app, Property {N}: {属性描述}`
- 单元测试使用 Jest，Repository 层测试使用内存 SQLite
