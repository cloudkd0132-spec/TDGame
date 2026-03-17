# Implementation Plan: 数胎动 & 图文日记

## Overview

在现有 baby-diary-app 项目上新增"数胎动"和"图文日记"两个功能模块。沿用 Screen → Store → Service → Repository → DB 分层架构，使用 TypeScript + expo-sqlite + Zustand 技术栈。实现按数据层 → 服务层 → 状态层 → UI 层自底向上推进，先完成数胎动模块，再完成图文日记模块，最后集成到主导航。

## Tasks

- [x] 1. 扩展数据层：类型定义与数据库初始化
  - [x] 1.1 新增 TypeScript 类型定义
    - 在 `src/types/index.ts` 中新增 `TimePeriod`、`MoodTag`、`FetalMovementSession`、`FetalMovementEvent`、`DailyFetalSummary`、`DiaryEntry` 类型
    - _Requirements: 8.1_
  - [x] 1.2 扩展 DatabaseManager 建表
    - 在 `src/db/DatabaseManager.ts` 中新增 `fetal_movement_sessions`、`fetal_movement_events`、`diary_entries` 三张表的 CREATE TABLE 语句及索引
    - 在 `initialize()` 方法中执行新增建表语句
    - _Requirements: 8.1, 8.5_
  - [x] 1.3 实现 FetalMovementRepository
    - 创建 `src/db/FetalMovementRepository.ts`
    - 实现 `saveSession`、`saveEvents`、`findSessionsByDate`、`findSessionsByDateRange`、`findEventsBySessionId` 方法
    - _Requirements: 8.3, 4.4_
  - [x] 1.4 实现 DiaryRepository
    - 创建 `src/db/DiaryRepository.ts`
    - 实现 `save`、`deleteById`、`findByPage`（offset/limit + mood 筛选）、`findById` 方法
    - _Requirements: 8.4, 6.4_
  - [ ]* 1.5 属性测试：按日期范围查询边界正确性
    - **Property 8: 按日期范围查询边界正确性**
    - 使用 fast-check 生成随机日期范围和会话数据，验证 findSessionsByDateRange 返回结果的 date 字段均在 [startDate, endDate] 范围内且无遗漏
    - **Validates: Requirements 4.4, 8.3**
  - [ ]* 1.6 属性测试：日记分页查询正确性
    - **Property 12: 日记分页查询正确性**
    - 使用 fast-check 验证 findByPage 返回条目数 ≤ limit，按 createdAt 降序排列，连续两页无重叠
    - **Validates: Requirements 6.1, 6.4, 8.4**
  - [ ]* 1.7 属性测试：心情标签筛选正确性
    - **Property 13: 心情标签筛选正确性**
    - 使用 fast-check 验证按 mood 筛选返回的所有条目 mood 字段一致，且无遗漏
    - **Validates: Requirements 6.5**

- [x] 2. Checkpoint - 数据层验证
  - Ensure all tests pass, ask the user if questions arise.

- [x] 3. 实现数胎动服务层
  - [x] 3.1 扩展 TimerService 支持多实例计时
    - 在 `src/services/TimerService.ts` 中新增 `startWithKey(key)`、`stopWithKey(key)`、`getElapsedWithKey(key)`、`isRunningWithKey(key)`、`persistWithKey(key)`、`restoreWithKey(key)` 方法
    - 使用 Map 存储多个 key 对应的 startTimestamp，不影响现有无 key 方法
    - _Requirements: 1.2, 1.3, 1.6_
  - [x] 3.2 实现 FetalMovementService
    - 创建 `src/services/FetalMovementService.ts`
    - 实现 `startSession(period)`：创建会话、启动带 key 的 Timer
    - 实现 `recordMovement(sessionId)`：创建胎动事件、追加到会话
    - 实现 `endSession(sessionId)`：停止 Timer、记录结束时间、保存到数据库
    - 实现 `saveSession(session)`：持久化会话和事件
    - 实现 `getSessionsByDate(date)`、`getSessionsByDateRange(start, end)`：查询历史
    - 实现 `getDailySummary(date)`、`calculateDailyEstimate(sessions)`：每日汇总计算，包含 warningLevel 判定
    - _Requirements: 1.2, 1.4, 1.5, 2.2, 3.1, 3.2, 3.3, 3.4, 3.5, 4.1_
  - [ ]* 3.3 属性测试：会话生命周期 round-trip
    - **Property 1: 会话生命周期 round-trip**
    - 验证 startSession 产生正确 period、有效 startTime、endTime 为 null；endSession 后 endTime >= startTime
    - **Validates: Requirements 1.2, 1.5**
  - [ ]* 3.4 属性测试：记录胎动递增计数
    - **Property 3: 记录胎动递增计数**
    - 验证每次 recordMovement 使 events.length 增加 1，totalCount === events.length
    - **Validates: Requirements 2.2, 2.4**
  - [ ]* 3.5 属性测试：每日估算计算正确性
    - **Property 6: 每日估算计算正确性**
    - 使用 fast-check 生成随机计数和已完成时段子集，验证 dailyEstimate = 已完成时段之和 × 4，isPartialData 正确
    - **Validates: Requirements 3.1, 3.2**
  - [ ]* 3.6 属性测试：警告级别分类完备性
    - **Property 7: 警告级别分类完备性**
    - 使用 fast-check 生成随机 dailyEstimate，验证 <10 → low，>20 → high，10-20 → normal
    - **Validates: Requirements 3.3, 3.4, 3.5, 4.2**

- [x] 4. 实现图文日记服务层
  - [x] 4.1 实现 ImageService
    - 创建 `src/services/ImageService.ts`
    - 实现 `pickImages(maxCount)`：调用 expo-image-picker 选择图片
    - 实现 `copyToLocal(sourceUris)`：复制图片到 `${documentDirectory}diary_images/`，返回相对路径
    - 实现 `deleteImages(localPaths)`：删除本地图片文件
    - 实现 `getFullPath(relativePath)`：相对路径转绝对路径
    - _Requirements: 5.3, 5.6, 7.2_
  - [x] 4.2 实现 DiaryService
    - 创建 `src/services/DiaryService.ts`
    - 实现 `createEntry(text, imageUris, mood)`：验证输入（文字 ≤ 1000、图片 ≤ 9、非空）→ 复制图片 → 写入数据库（原子性：图片失败则不写库）
    - 实现 `deleteEntry(entryId)`：删除数据库记录 → 删除关联图片文件
    - 实现 `getEntries(offset, limit, moodFilter?)`：分页查询
    - 实现 `getEntryById(entryId)`：按 ID 查询
    - _Requirements: 5.1, 5.2, 5.6, 5.7, 5.8, 6.4, 7.1, 7.2_
  - [ ]* 4.3 属性测试：日记条目验证规则
    - **Property 9: 日记条目验证规则**
    - 使用 fast-check 验证文字 >1000 字符拒绝、图片 >9 张拒绝、文字空且图片空拒绝
    - **Validates: Requirements 5.1, 5.2, 5.8**
  - [ ]* 4.4 属性测试：日记发布 round-trip
    - **Property 10: 日记发布 round-trip**
    - 验证合法日记发布后按 id 查询取回 text、mood、imagePaths 长度一致
    - **Validates: Requirements 5.6**
  - [ ]* 4.5 属性测试：日记发布原子性
    - **Property 11: 日记发布原子性**
    - 模拟图片复制失败，验证数据库中不存在该条目记录
    - **Validates: Requirements 5.7**
  - [ ]* 4.6 属性测试：日记删除完整清理
    - **Property 14: 日记删除完整清理**
    - 验证删除后按 id 查询返回 null，关联图片文件已移除
    - **Validates: Requirements 7.1, 7.2, 7.3**

- [x] 5. Checkpoint - 服务层验证
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. 实现状态管理层（Zustand Stores）
  - [x] 6.1 实现 fetalMovementStore
    - 创建 `src/stores/fetalMovementStore.ts`
    - 实现 `selectPeriodAndStart(period)`：调用 FetalMovementService.startSession，设置 activeSession
    - 实现 `recordMovement()`：调用 recordMovement，更新 activeSession，触发 showAnimation
    - 实现 `endSession()`：调用 endSession + saveSession，处理保存失败（保留 activeSession，设置 error）
    - 实现 `loadTodaySessions()`：加载当天会话列表，计算 dailyEstimate 和 isPartialData
    - 实现 `dismissAnimation()`：重置 showAnimation
    - _Requirements: 1.2, 1.5, 1.7, 1.8, 2.2, 2.4, 3.1, 3.2_
  - [x] 6.2 实现 diaryStore
    - 创建 `src/stores/diaryStore.ts`
    - 实现 `loadEntries(reset?)`：分页加载日记列表，支持 moodFilter 筛选
    - 实现 `publishEntry(text, imageUris, mood)`：调用 DiaryService.createEntry，成功后刷新列表
    - 实现 `deleteEntry(entryId)`：调用 DiaryService.deleteEntry，处理删除失败（保留条目，设置 error）
    - 实现 `setMoodFilter(mood)`：设置筛选条件并重新加载
    - _Requirements: 5.6, 5.7, 6.1, 6.4, 6.5, 7.1, 7.4_
  - [ ]* 6.3 属性测试：写入失败时保留会话数据
    - **Property 4: 写入失败时保留会话数据**
    - 模拟 saveSession 抛出错误，验证 activeSession 不被清除，error 状态非空
    - **Validates: Requirements 1.7**
  - [ ]* 6.4 属性测试：已完成时段标记正确性
    - **Property 5: 已完成时段标记正确性**
    - 验证 completedPeriods 精确包含所有 endTime 非 null 的会话 period，胎动次数匹配
    - **Validates: Requirements 1.8**
  - [ ]* 6.5 属性测试：删除失败时保留条目
    - **Property 15: 删除失败时保留条目**
    - 模拟 deleteEntry 抛出错误，验证 entries 列表不变，error 状态被设置
    - **Validates: Requirements 7.4**

- [x] 7. Checkpoint - 状态层验证
  - Ensure all tests pass, ask the user if questions arise.

- [x] 8. 实现数胎动 UI 界面
  - [x] 8.1 实现 GiveMeFiveAnimation 组件
    - 创建 `src/components/GiveMeFiveAnimation.tsx`
    - 使用 React Native Animated API 实现 scale（0.5→1.5）+ opacity（1→0）击掌扩散动画，持续 800ms
    - 接收 `visible` 和 `onAnimationEnd` props
    - _Requirements: 2.3_
  - [x] 8.2 实现 FetalMovementScreen
    - 创建 `src/screens/FetalMovementScreen.tsx`
    - 时段选择区域：显示上午/中午/下午三个时段按钮，已完成时段显示已完成标记和胎动次数
    - 计时区域：显示已用时长和剩余时长（精确到秒），1 小时倒计时
    - 计数按钮：大按钮，点击触发 recordMovement 和 GiveMeFiveAnimation
    - 实时显示当前会话胎动总次数和事件时间戳列表
    - 每日汇总区域：显示 dailyEstimate，异常值红色警告样式 + 提示文字
    - "开始数胎动"和"结束"按钮
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.8, 2.1, 2.2, 2.3, 2.4, 2.5, 3.1, 3.2, 3.3, 3.4, 3.5_
  - [x] 8.3 实现胎动历史记录界面
    - 在 FetalMovementScreen 中添加历史记录 Tab 或子页面
    - 按日期分组显示历史记录列表，每天显示三时段胎动次数和每日估算总次数
    - 异常天数红色警告标记
    - 点击某天展开详细信息（开始时间、持续时长、胎动次数、事件时间戳列表）
    - 支持按日期范围筛选
    - 加载失败显示提示 + 重试按钮
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [x] 9. 实现图文日记 UI 界面
  - [x] 9.1 实现 DiaryEditorScreen（日记编辑发布）
    - 创建 `src/screens/DiaryEditorScreen.tsx`
    - 文字输入框（最多 1000 字符，显示字数统计）
    - 图片选择区域：调用 ImageService.pickImages，预览已选图片（最多 9 张）
    - 心情标签选择：三个标签按钮（happy/emo/nothing），默认选中 nothing
    - 发布按钮：文字为空且无图片时禁用
    - 发布失败显示错误提示
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.7, 5.8_
  - [x] 9.2 实现 DiaryTimelineScreen（时间线展示）
    - 创建 `src/screens/DiaryTimelineScreen.tsx`
    - 使用 FlatList 展示日记时间线，按 createdAt 倒序
    - 每条日记显示心情标签、文字内容、图片缩略图、创建时间
    - 分页加载：onEndReached 触发加载下一页（每页 20 条）
    - 心情标签筛选栏
    - 删除操作（长按或滑动删除）
    - 加载失败显示提示 + 重试按钮
    - _Requirements: 6.1, 6.2, 6.4, 6.5, 6.6, 7.1, 7.3, 7.4_
  - [x] 9.3 实现 ImageViewerModal（图片全屏浏览）
    - 创建 `src/components/ImageViewerModal.tsx`
    - 全屏展示图片，支持左右滑动浏览同一条日记的多张图片
    - 点击关闭
    - _Requirements: 6.3_

- [x] 10. 集成到主导航
  - [x] 10.1 更新 App.tsx 导航结构
    - 在 Tab.Navigator 中新增"数胎动"和"日记"两个 Tab
    - 导入 FetalMovementScreen、DiaryTimelineScreen
    - 配置 DiaryEditorScreen 为 Stack 导航（从时间线页面跳转）
    - 确保 App 启动时 TimerService 恢复带 key 的计时状态
    - _Requirements: 1.6, 8.2_

- [x] 11. Checkpoint - 全功能集成验证
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document
- Implementation follows bottom-up approach: DB → Service → Store → UI
- 新增依赖需安装：`expo-image-picker`、`expo-file-system`、`fast-check`（dev）
