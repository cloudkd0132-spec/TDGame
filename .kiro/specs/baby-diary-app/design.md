# 技术设计文档：宝宝日记 App

## 概述（Overview）

宝宝日记是一款面向移动端（iOS / Android）的婴幼儿日常记录应用，核心功能包括：

- 喂奶记录：支持亲喂、瓶喂、奶粉三种方式，含哺乳侧选择与计时器
- 睡眠记录：记录入睡/唤醒时间戳，自动计算睡眠时长
- 数据统计：7 天周视图图表 + 每日汇总
- 本地持久化：全部数据存储于设备本地 SQLite 数据库，无需网络

技术栈选型：**React Native（Expo）+ TypeScript**，本地数据库使用 **expo-sqlite**，图表使用 **react-native-gifted-charts**，状态管理使用 **Zustand**。

---

## 架构（Architecture）

整体采用分层架构，各层职责清晰：

```
┌─────────────────────────────────────────┐
│              UI Layer（界面层）           │
│  Screens: Home / Feeding / Sleep / Stats │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│           State Layer（状态层）           │
│   Zustand Stores: feedingStore /         │
│   sleepStore / statsStore                │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│          Service Layer（服务层）          │
│  FeedingService / SleepService /         │
│  StatisticsService / TimerService        │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│        Repository Layer（数据层）         │
│  FeedingRepository / SleepRepository /  │
│  DatabaseManager                         │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│         Local Storage（本地存储）         │
│         expo-sqlite / SQLite             │
└─────────────────────────────────────────┘
```

### 关键设计决策

1. **本地优先（Offline-First）**：所有读写操作直接访问本地 SQLite，无网络依赖。
2. **后台计时**：Timer 使用 `Date.now()` 记录开始时间戳，而非依赖 `setInterval` 累加，确保 App 切换到后台后时长仍然准确。
3. **响应式状态**：Zustand store 订阅数据库变更，统计模块在新增记录后自动刷新。

---

## 组件与接口（Components and Interfaces）

### TimerService

负责计时逻辑，使用开始时间戳计算已用时长，避免后台计时漂移。

```typescript
interface TimerService {
  start(): void;                    // 记录 startTimestamp = Date.now()
  stop(): number;                   // 返回已用秒数，清除 startTimestamp
  getElapsed(): number;             // 返回当前已用秒数（不停止）
  isRunning(): boolean;
  persist(): void;                  // 将 startTimestamp 写入 AsyncStorage 以跨会话恢复
  restore(): Promise<void>;         // App 启动时从 AsyncStorage 恢复计时状态
}
```

### FeedingService

```typescript
interface FeedingService {
  startFeeding(mode: FeedingMode, side?: NursingSide): FeedingSession;
  stopFeeding(sessionId: string): FeedingRecord;
  saveRecord(record: FeedingRecord): Promise<void>;
  getRecordsByDateRange(start: Date, end: Date): Promise<FeedingRecord[]>;
}
```

### SleepService

```typescript
interface SleepService {
  startSleep(): SleepSession;
  stopSleep(sessionId: string): SleepEvent;
  saveEvent(event: SleepEvent): Promise<void>;
  getEventsByDateRange(start: Date, end: Date): Promise<SleepEvent[]>;
}
```

### StatisticsService

```typescript
interface StatisticsService {
  getWeeklyStats(weekStart: Date): Promise<WeeklyStats>;
  getDailySummary(date: Date): Promise<DailySummary>;
  refreshToday(): Promise<void>;    // 新增记录后调用，刷新当日汇总
}
```

### DatabaseManager

```typescript
interface DatabaseManager {
  initialize(): Promise<void>;      // 建表，超时 2 秒则抛出错误
  getDB(): SQLiteDatabase;
}
```

---

## 数据模型（Data Models）

### FeedingRecord

```typescript
type FeedingMode = 'nursing' | 'bottle' | 'formula';
type NursingSide = 'left' | 'right';

interface FeedingRecord {
  id: string;               // UUID
  mode: FeedingMode;
  side?: NursingSide;       // 仅 mode === 'nursing' 时有值
  startTime: number;        // Unix 时间戳（毫秒）
  durationSeconds: number;  // 喂奶时长（秒）
  createdAt: number;        // 记录创建时间戳
}
```

### SleepEvent

```typescript
interface SleepEvent {
  id: string;               // UUID
  sleepTime: number;        // 入睡时间戳（毫秒）
  wakeTime: number;         // 唤醒时间戳（毫秒）
  durationMinutes: number;  // 睡眠时长（分钟），由 (wakeTime - sleepTime) / 60000 计算
  createdAt: number;
}
```

### WeeklyStats

```typescript
interface DayStats {
  date: string;             // 'YYYY-MM-DD'
  feedingCount: number;
  totalSleepMinutes: number;
}

interface WeeklyStats {
  weekStart: string;        // 'YYYY-MM-DD'
  days: DayStats[];         // 长度固定为 7
}
```

### DailySummary

```typescript
interface DailySummary {
  date: string;
  totalFeedingCount: number;
  feedingByMode: Record<FeedingMode, number>;
  totalSleepMinutes: number;
}
```

### SQLite 表结构

```sql
-- 喂奶记录表
CREATE TABLE IF NOT EXISTS feeding_records (
  id TEXT PRIMARY KEY,
  mode TEXT NOT NULL CHECK(mode IN ('nursing', 'bottle', 'formula')),
  side TEXT CHECK(side IN ('left', 'right')),
  start_time INTEGER NOT NULL,
  duration_seconds INTEGER NOT NULL,
  created_at INTEGER NOT NULL
);

-- 睡眠记录表
CREATE TABLE IF NOT EXISTS sleep_events (
  id TEXT PRIMARY KEY,
  sleep_time INTEGER NOT NULL,
  wake_time INTEGER NOT NULL,
  duration_minutes INTEGER NOT NULL,
  created_at INTEGER NOT NULL
);

-- 日期索引，加速按日期范围查询
CREATE INDEX IF NOT EXISTS idx_feeding_start ON feeding_records(start_time);
CREATE INDEX IF NOT EXISTS idx_sleep_time ON sleep_events(sleep_time);
```

---

## 正确性属性（Correctness Properties）

*属性（Property）是在系统所有合法执行路径中都应成立的特征或行为——本质上是对系统应做什么的形式化陈述。属性是人类可读规范与机器可验证正确性保证之间的桥梁。*

### 属性 1：喂养方式决定哺乳侧可见性

*对于任意* 喂养方式选择，当方式为亲喂（nursing）时哺乳侧选项应可见，当方式为瓶喂（bottle）或奶粉（formula）时哺乳侧选项应隐藏。

**Validates: Requirements 1.2, 1.3**

---

### 属性 2：计时器 start/stop round-trip

*对于任意* 经过时长 N 秒，调用 `start()` 后等待 N 秒再调用 `stop()`，返回值应约等于 N（误差在合理范围内），且 `isRunning()` 应变为 false。

**Validates: Requirements 1.4, 1.5, 2.4**

---

### 属性 3：计时器后台持久化恢复

*对于任意* 正在运行的计时器，调用 `persist()` 后再调用 `restore()`，`getElapsed()` 返回值应大于等于 persist 时的已用时长。

**Validates: Requirements 1.7, 2.5**

---

### 属性 4：喂奶记录存储 round-trip

*对于任意* 合法的 `FeedingRecord`（包含有效的 mode、startTime、durationSeconds，亲喂时含 side），保存后按 id 查询应取回字段完全一致的记录。

**Validates: Requirements 1.6**

---

### 属性 5：写入失败时保留当前会话数据

*对于任意* 喂奶或睡眠记录操作，当 Local_Storage 写入抛出错误时，Store 中的当前会话数据不应被清除，且错误状态应被设置为非空。

**Validates: Requirements 1.8, 2.6**

---

### 属性 6：睡眠时长计算不变量

*对于任意* 睡眠事件，`durationMinutes` 应等于 `Math.floor((wakeTime - sleepTime) / 60000)`，且 `wakeTime >= sleepTime`。

**Validates: Requirements 2.2**

---

### 属性 7：睡眠记录存储 round-trip

*对于任意* 合法的 `SleepEvent`（sleepTime < wakeTime），保存后按 id 查询应取回字段完全一致的记录。

**Validates: Requirements 2.3**

---

### 属性 8：周视图始终返回 7 天数据（含空天为 0）

*对于任意* weekStart 日期，`getWeeklyStats()` 返回的 `days` 数组长度应恒为 7，且无记录的天其 `feedingCount` 和 `totalSleepMinutes` 应为 0 而非 null/undefined。

**Validates: Requirements 3.1, 3.4**

---

### 属性 9：每日汇总与原始记录一致

*对于任意* 一组喂奶记录和睡眠记录，`getDailySummary()` 返回的 `totalFeedingCount` 应等于该日记录总数，`feedingByMode` 各项之和应等于 `totalFeedingCount`，`totalSleepMinutes` 应等于该日所有睡眠事件时长之和。

**Validates: Requirements 3.2, 3.5**

---

### 属性 10：周视图数据范围正确性

*对于任意* weekStart 日期，`getWeeklyStats()` 返回的数据应只包含 `[weekStart, weekStart + 7天)` 范围内的记录，不包含该范围外的记录。

**Validates: Requirements 3.3**

---

### 属性 11：按日期范围查询的边界正确性

*对于任意* 日期范围 `[start, end]` 和一组记录，`getRecordsByDateRange()` 返回的所有记录的时间戳应满足 `start <= timestamp <= end`，且范围内的所有记录都应被返回（不遗漏）。

**Validates: Requirements 4.4**

---

## 错误处理（Error Handling）

| 场景 | 处理策略 |
|------|----------|
| Local_Storage 初始化失败 | 抛出错误，App 显示全屏错误提示，阻止进入主界面 |
| 喂奶/睡眠记录写入失败 | 捕获错误，Store 保留当前会话数据，UI 显示 Toast 错误提示 |
| 数据库查询失败 | 返回空数组，UI 显示加载失败提示，提供重试按钮 |
| 计时器恢复失败（AsyncStorage 读取异常） | 静默失败，从当前时间重新开始计时，记录日志 |
| 无效的 FeedingRecord（如亲喂缺少 side） | Service 层校验，抛出 ValidationError，UI 提示用户补全信息 |

---

## 测试策略（Testing Strategy）

### 双轨测试方法

采用单元测试 + 属性测试互补的方式，确保全面覆盖。

**单元测试**（Jest）：
- 针对具体示例和边界条件
- 覆盖 DatabaseManager 初始化（含超时场景）
- 覆盖 Local_Storage 初始化失败时的 App 阻断行为
- 覆盖各 Service 的错误处理路径

**属性测试**（fast-check）：
- 针对上述 11 个正确性属性
- 每个属性测试最少运行 100 次迭代
- 使用 fast-check 的 `fc.record()`、`fc.integer()`、`fc.constantFrom()` 等生成器构造随机输入

### 属性测试配置示例

```typescript
import * as fc from 'fast-check';

// 属性 4：喂奶记录存储 round-trip
// Feature: baby-diary-app, Property 4: 喂奶记录存储 round-trip
test('feeding record round-trip', () => {
  fc.assert(
    fc.asyncProperty(
      fc.record({
        mode: fc.constantFrom('nursing', 'bottle', 'formula'),
        startTime: fc.integer({ min: 0 }),
        durationSeconds: fc.integer({ min: 1, max: 3600 }),
      }),
      async (record) => {
        const saved = await feedingRepo.save(record);
        const loaded = await feedingRepo.findById(saved.id);
        expect(loaded).toEqual(saved);
      }
    ),
    { numRuns: 100 }
  );
});
```

### 测试标签格式

每个属性测试必须包含注释：
```
// Feature: baby-diary-app, Property {N}: {属性描述}
```

### 测试覆盖目标

| 层级 | 工具 | 覆盖目标 |
|------|------|----------|
| Service 层 | Jest + fast-check | 属性 1–11，100+ 次迭代 |
| Repository 层 | Jest（内存 SQLite） | 属性 4、7、11 的存储验证 |
| UI 组件 | React Native Testing Library | 属性 1 的可见性，示例测试 |
| 集成测试 | Jest + expo-sqlite | 初始化超时、写入失败场景 |
