# 技术设计文档：数胎动 & 图文日记

## 概述（Overview）

本设计文档描述在现有"宝宝日记"App 上新增两个功能模块的技术方案：

1. **数胎动（Fetal Movement Counter）**：支持三时段（上午/中午/下午）各 1 小时计数会话，每次胎动点击记录时间戳并播放 Give Me Five 击掌动画，每日估算 = 三时段之和 × 4，异常值（<10 或 >20）红色警告，支持历史记录按日期分组查看。
2. **图文日记（Diary）**：支持发布文字（最多 1000 字）+ 最多 9 张图片 + 心情标签（happy/emo/nothing），时间线倒序展示，分页加载（每页 20 条），图片全屏浏览，支持删除日记及关联图片。

复用现有技术栈和架构模式：
- **React Native（Expo）+ TypeScript**
- **expo-sqlite**（DatabaseManager 已有）
- **Zustand** 状态管理
- **TimerService** 计时器（需扩展支持多实例/带 key 的计时）
- 新增依赖：**expo-image-picker**（图片选择）、**expo-file-system**（图片本地存储）

---

## 架构（Architecture）

沿用现有分层架构，新增模块遵循相同的 Screen → Store → Service → Repository → DB 分层模式：

```
┌──────────────────────────────────────────────────────┐
│                    UI Layer（界面层）                  │
│  FetalMovementScreen / DiaryTimelineScreen /          │
│  DiaryEditorScreen / ImageViewerModal                 │
│  GiveMeFiveAnimation（击掌动画组件）                    │
└────────────────────────┬─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│                 State Layer（状态层）                  │
│  fetalMovementStore / diaryStore                      │
└────────────────────────┬─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│               Service Layer（服务层）                  │
│  FetalMovementService / DiaryService / ImageService   │
│  TimerService（复用，扩展带 key 的多实例计时）          │
└────────────────────────┬─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│             Repository Layer（数据层）                 │
│  FetalMovementRepository / DiaryRepository            │
│  DatabaseManager（扩展建表）                           │
└────────────────────────┬─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│              Local Storage（本地存储）                 │
│  expo-sqlite / expo-file-system（图片文件）            │
└──────────────────────────────────────────────────────┘
```

### 关键设计决策

1. **TimerService 扩展**：现有 TimerService 是单实例计时器。数胎动需要独立的 1 小时倒计时，通过新增带 `key` 参数的方法（`startWithKey(key)` / `stopWithKey(key)`）支持多计时器并行，不影响现有喂奶/睡眠计时。
2. **图片存储策略**：使用 `expo-file-system` 将用户选择的图片复制到 `${documentDirectory}diary_images/` 目录，数据库仅存储相对路径。删除日记时同步删除图片文件。
3. **Give Me Five 动画**：使用 React Native 内置 `Animated` API 实现击掌扩散效果（scale + opacity），无需额外动画库，动画持续 800ms。
4. **分页加载**：日记时间线使用 offset/limit 分页，FlatList 的 `onEndReached` 触发加载下一页，每页 20 条。
5. **每日估算公式**：`dailyEstimate = (morningCount + noonCount + afternoonCount) × 4`，部分时段未完成时仅基于已完成时段计算并标注"部分数据"。

---

## 组件与接口（Components and Interfaces）

### FetalMovementService

负责胎动会话的生命周期管理和每日汇总计算。

```typescript
interface FetalMovementService {
  // 会话管理
  startSession(period: TimePeriod): FetalMovementSession;
  recordMovement(sessionId: string): FetalMovementEvent;
  endSession(sessionId: string): FetalMovementSession;

  // 持久化
  saveSession(session: FetalMovementSession): Promise<void>;

  // 查询
  getSessionsByDate(date: string): Promise<FetalMovementSession[]>;
  getSessionsByDateRange(start: string, end: string): Promise<FetalMovementSession[]>;

  // 每日汇总
  getDailySummary(date: string): DailyFetalSummary;
  calculateDailyEstimate(sessions: FetalMovementSession[]): number;
}
```

### DiaryService

负责日记的 CRUD 操作。

```typescript
interface DiaryService {
  createEntry(text: string, imageUris: string[], mood: MoodTag): Promise<DiaryEntry>;
  deleteEntry(entryId: string): Promise<void>;
  getEntries(offset: number, limit: number, moodFilter?: MoodTag): Promise<DiaryEntry[]>;
  getEntryById(entryId: string): Promise<DiaryEntry | null>;
}
```

### ImageService

负责图片的本地文件操作。

```typescript
interface ImageService {
  pickImages(maxCount: number): Promise<string[]>;           // 调用 expo-image-picker
  copyToLocal(sourceUris: string[]): Promise<string[]>;      // 复制到本地目录，返回本地路径
  deleteImages(localPaths: string[]): Promise<void>;         // 删除本地图片文件
  getFullPath(relativePath: string): string;                 // 相对路径 → 绝对路径
}
```

### FetalMovementRepository

```typescript
interface FetalMovementRepository {
  saveSession(session: FetalMovementSession): Promise<void>;
  saveEvents(events: FetalMovementEvent[]): Promise<void>;
  findSessionsByDate(date: string): Promise<FetalMovementSession[]>;
  findSessionsByDateRange(startDate: string, endDate: string): Promise<FetalMovementSession[]>;
  findEventsBySessionId(sessionId: string): Promise<FetalMovementEvent[]>;
}
```

### DiaryRepository

```typescript
interface DiaryRepository {
  save(entry: DiaryEntry): Promise<void>;
  deleteById(id: string): Promise<void>;
  findByPage(offset: number, limit: number, moodFilter?: MoodTag): Promise<DiaryEntry[]>;
  findById(id: string): Promise<DiaryEntry | null>;
}
```

### GiveMeFiveAnimation（UI 组件）

```typescript
interface GiveMeFiveAnimationProps {
  visible: boolean;          // 控制动画触发
  onAnimationEnd: () => void; // 动画结束回调
}
```

使用 `Animated.parallel` 组合 scale（0.5 → 1.5）和 opacity（1 → 0）实现击掌扩散效果，持续 800ms。

### Zustand Stores

**fetalMovementStore**：
```typescript
interface FetalMovementState {
  activeSession: FetalMovementSession | null;
  todaySessions: FetalMovementSession[];
  dailyEstimate: number;
  isPartialData: boolean;
  showAnimation: boolean;
  error: string | null;

  selectPeriodAndStart(period: TimePeriod): void;
  recordMovement(): void;
  endSession(): Promise<void>;
  loadTodaySessions(): Promise<void>;
  dismissAnimation(): void;
}
```

**diaryStore**：
```typescript
interface DiaryState {
  entries: DiaryEntry[];
  hasMore: boolean;
  isLoading: boolean;
  moodFilter: MoodTag | null;
  error: string | null;

  loadEntries(reset?: boolean): Promise<void>;
  publishEntry(text: string, imageUris: string[], mood: MoodTag): Promise<void>;
  deleteEntry(entryId: string): Promise<void>;
  setMoodFilter(mood: MoodTag | null): void;
}
```

---

## 数据模型（Data Models）

### TypeScript 类型定义

```typescript
// 时段
export type TimePeriod = 'morning' | 'noon' | 'afternoon';

// 心情标签
export type MoodTag = 'happy' | 'emo' | 'nothing';

// 胎动会话
export interface FetalMovementSession {
  id: string;                          // UUID
  period: TimePeriod;                  // 时段
  date: string;                        // 'YYYY-MM-DD'
  startTime: number;                   // 开始时间戳（毫秒）
  endTime: number | null;              // 结束时间戳（毫秒），进行中为 null
  totalCount: number;                  // 本次会话胎动总次数
  events: FetalMovementEvent[];        // 胎动事件列表
  createdAt: number;
}

// 单次胎动事件
export interface FetalMovementEvent {
  id: string;                          // UUID
  sessionId: string;                   // 所属会话 ID
  timestamp: number;                   // 胎动时间戳（毫秒）
}

// 每日胎动汇总
export interface DailyFetalSummary {
  date: string;                        // 'YYYY-MM-DD'
  morningCount: number;
  noonCount: number;
  afternoonCount: number;
  completedPeriods: TimePeriod[];      // 已完成的时段列表
  dailyEstimate: number;               // (sum) × 4
  isPartialData: boolean;              // 是否部分数据
  warningLevel: 'normal' | 'low' | 'high'; // 正常 / 偏少 / 偏多
}

// 日记条目
export interface DiaryEntry {
  id: string;                          // UUID
  text: string;                        // 文字内容（最多 1000 字符）
  imagePaths: string[];                // 图片相对路径列表（最多 9 张）
  mood: MoodTag;                       // 心情标签
  createdAt: number;                   // 创建时间戳（毫秒）
}
```

### SQLite 表结构（新增）

```sql
-- 胎动会话表
CREATE TABLE IF NOT EXISTS fetal_movement_sessions (
  id TEXT PRIMARY KEY,
  period TEXT NOT NULL CHECK(period IN ('morning', 'noon', 'afternoon')),
  date TEXT NOT NULL,                    -- 'YYYY-MM-DD'
  start_time INTEGER NOT NULL,
  end_time INTEGER,                      -- NULL 表示进行中
  total_count INTEGER NOT NULL DEFAULT 0,
  created_at INTEGER NOT NULL
);

-- 胎动事件表
CREATE TABLE IF NOT EXISTS fetal_movement_events (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL,
  timestamp INTEGER NOT NULL,
  FOREIGN KEY (session_id) REFERENCES fetal_movement_sessions(id) ON DELETE CASCADE
);

-- 日记表
CREATE TABLE IF NOT EXISTS diary_entries (
  id TEXT PRIMARY KEY,
  text TEXT NOT NULL DEFAULT '',
  image_paths TEXT NOT NULL DEFAULT '[]', -- JSON 数组存储图片相对路径
  mood TEXT NOT NULL DEFAULT 'nothing' CHECK(mood IN ('happy', 'emo', 'nothing')),
  created_at INTEGER NOT NULL
);

-- 索引
CREATE INDEX IF NOT EXISTS idx_fetal_session_date ON fetal_movement_sessions(date);
CREATE INDEX IF NOT EXISTS idx_fetal_event_session ON fetal_movement_events(session_id);
CREATE INDEX IF NOT EXISTS idx_diary_created ON diary_entries(created_at);
CREATE INDEX IF NOT EXISTS idx_diary_mood ON diary_entries(mood);
```

### Mermaid ER 图

```mermaid
erDiagram
    fetal_movement_sessions ||--o{ fetal_movement_events : contains
    fetal_movement_sessions {
        TEXT id PK
        TEXT period
        TEXT date
        INTEGER start_time
        INTEGER end_time
        INTEGER total_count
        INTEGER created_at
    }
    fetal_movement_events {
        TEXT id PK
        TEXT session_id FK
        INTEGER timestamp
    }
    diary_entries {
        TEXT id PK
        TEXT text
        TEXT image_paths
        TEXT mood
        INTEGER created_at
    }
```


---

## 正确性属性（Correctness Properties）

*属性（Property）是在系统所有合法执行路径中都应成立的特征或行为——本质上是对系统应做什么的形式化陈述。属性是人类可读规范与机器可验证正确性保证之间的桥梁。*

### 属性 1：会话生命周期 round-trip

*对于任意* 合法的 TimePeriod，创建会话后应产生一个包含正确 period、有效 startTime、endTime 为 null 的 FetalMovementSession；手动结束后 endTime 应为非 null 且 endTime >= startTime，保存后按 id 查询应取回字段一致的会话。

**Validates: Requirements 1.2, 1.5**

### 属性 2：已用时长 + 剩余时长 = 3600 秒

*对于任意* 正在进行的胎动会话，在任意时刻 elapsed + remaining 应恒等于 3600（秒），其中 elapsed = (now - startTime) / 1000，remaining = 3600 - elapsed。

**Validates: Requirements 1.3**

### 属性 3：记录胎动递增计数

*对于任意* 正在进行的会话，每次调用 recordMovement 应使 events 列表长度增加 1，且 totalCount 应始终等于 events.length。

**Validates: Requirements 2.2, 2.4**

### 属性 4：写入失败时保留会话数据

*对于任意* 胎动会话保存操作，当 Local_Storage 写入抛出错误时，Store 中的 activeSession 不应被清除，且 error 状态应被设置为非空字符串。

**Validates: Requirements 1.7**

### 属性 5：已完成时段标记正确性

*对于任意* 日期和一组已完成的会话记录，completedPeriods 列表应精确包含所有 endTime 非 null 的会话对应的 period，且每个已完成时段的胎动次数应等于该会话的 totalCount。

**Validates: Requirements 1.8**

### 属性 6：每日估算计算正确性

*对于任意* 三个非负整数 morningCount、noonCount、afternoonCount 和任意已完成时段子集，dailyEstimate 应等于已完成时段计数之和 × 4；当已完成时段少于 3 个时 isPartialData 应为 true，等于 3 个时应为 false。

**Validates: Requirements 3.1, 3.2**

### 属性 7：警告级别分类完备性

*对于任意* 非负整数 dailyEstimate，当 dailyEstimate < 10 时 warningLevel 应为 'low'，当 dailyEstimate > 20 时应为 'high'，当 10 ≤ dailyEstimate ≤ 20 时应为 'normal'。这三个区间构成完整分区，无遗漏无重叠。

**Validates: Requirements 3.3, 3.4, 3.5, 4.2**

### 属性 8：按日期范围查询边界正确性

*对于任意* 日期范围 [startDate, endDate] 和一组胎动会话，findSessionsByDateRange 返回的所有会话的 date 字段应满足 startDate ≤ date ≤ endDate，且范围内的所有会话都应被返回（不遗漏）。

**Validates: Requirements 4.4, 8.3**

### 属性 9：日记条目验证规则

*对于任意* 文字内容和图片列表组合：(a) 文字长度超过 1000 字符时应拒绝发布；(b) 图片数量超过 9 张时应拒绝发布；(c) 文字为空且图片列表为空时应拒绝发布。验证失败时不应写入任何数据。

**Validates: Requirements 5.1, 5.2, 5.8**

### 属性 10：日记发布 round-trip

*对于任意* 合法的日记条目（文字 ≤ 1000 字符、图片 ≤ 9 张、至少有文字或图片），发布后按 id 查询应取回 text、mood、imagePaths 长度一致的记录。

**Validates: Requirements 5.6**

### 属性 11：日记发布原子性

*对于任意* 日记发布操作，当图片复制到 Image_Storage 失败时，Local_Storage 中不应存在该条目的记录（即不写入任何部分数据）。

**Validates: Requirements 5.7**

### 属性 12：日记分页查询正确性

*对于任意* offset 和 limit=20 的分页查询，返回的条目数应 ≤ 20，且按 createdAt 降序排列；连续两页的结果不应有重叠条目。

**Validates: Requirements 6.1, 6.4, 8.4**

### 属性 13：心情标签筛选正确性

*对于任意* MoodTag 筛选值，返回的所有日记条目的 mood 字段应与筛选值一致，且数据库中所有匹配该 mood 的条目都应被返回。

**Validates: Requirements 6.5**

### 属性 14：日记删除完整清理

*对于任意* 已存在的日记条目，删除后：(a) 按 id 查询 Local_Storage 应返回 null；(b) 该条目关联的所有图片文件应从 Image_Storage 中移除；(c) 该条目不应出现在时间线查询结果中。

**Validates: Requirements 7.1, 7.2, 7.3**

### 属性 15：删除失败时保留条目

*对于任意* 日记删除操作，当 Local_Storage 删除抛出错误时，该条目应仍可通过 id 查询到，Store 中的 entries 列表应保持不变，且 error 状态应被设置。

**Validates: Requirements 7.4**

---

## 错误处理（Error Handling）

| 场景 | 处理策略 |
|------|----------|
| Local_Storage 初始化失败（建表超时/异常） | 抛出错误，App 显示全屏错误提示，阻止进入主界面（复用现有 DatabaseManager 超时机制） |
| 胎动会话保存失败 | 捕获错误，Store 保留 activeSession 数据不清除，设置 error 状态，UI 显示 Toast 提示 |
| 胎动历史查询失败 | 返回空数组，UI 显示加载失败提示，提供重试按钮 |
| 图片复制到本地目录失败 | 取消整个发布操作，不写入数据库记录（保证原子性），UI 显示错误提示 |
| 日记保存到数据库失败 | 回滚已复制的图片文件（删除），UI 显示错误提示 |
| 日记查询/分页加载失败 | 保持现有列表不变，UI 显示加载失败提示，提供重试按钮 |
| 日记删除失败 | 保留条目在列表中，设置 error 状态，UI 显示 Toast 提示 |
| 图片文件删除失败（日记删除后清理） | 数据库记录已删除成功，图片删除失败静默处理（记录日志），不影响用户操作 |
| expo-image-picker 权限被拒绝 | UI 提示用户前往设置开启相册权限 |
| Timer persist/restore 失败 | 静默处理，从当前时间重新开始（复用现有 TimerService 行为） |

---

## 测试策略（Testing Strategy）

### 双轨测试方法

采用单元测试 + 属性测试互补的方式，确保全面覆盖。

**单元测试**（Jest）：
- 针对具体示例和边界条件
- 覆盖 DatabaseManager 新增表初始化
- 覆盖 Timer 自动结束（1 小时到达）场景
- 覆盖 Give Me Five 动画触发/结束回调
- 覆盖 expo-image-picker 权限拒绝场景
- 覆盖日记发布原子性失败回滚
- 覆盖默认心情标签为 'nothing'
- 覆盖空日记（无文字无图片）禁止发布

**属性测试**（fast-check）：
- 针对上述 15 个正确性属性
- 每个属性测试最少运行 100 次迭代
- 每个正确性属性由一个单独的属性测试实现
- 使用 fast-check 生成器构造随机输入

### 属性测试配置示例

```typescript
import * as fc from 'fast-check';

// Feature: fetal-movement-and-diary, Property 7: 警告级别分类完备性
test('warning level classification is exhaustive and correct', () => {
  fc.assert(
    fc.property(
      fc.integer({ min: 0, max: 100 }),
      (estimate) => {
        const level = getWarningLevel(estimate);
        if (estimate < 10) return level === 'low';
        if (estimate > 20) return level === 'high';
        return level === 'normal';
      }
    ),
    { numRuns: 100 }
  );
});

// Feature: fetal-movement-and-diary, Property 6: 每日估算计算正确性
test('daily estimate calculation with partial data', () => {
  fc.assert(
    fc.property(
      fc.integer({ min: 0, max: 50 }),
      fc.integer({ min: 0, max: 50 }),
      fc.integer({ min: 0, max: 50 }),
      fc.subarray(['morning', 'noon', 'afternoon'] as const),
      (morning, noon, afternoon, completedPeriods) => {
        const counts = { morning, noon, afternoon };
        const summary = calculateDailySummary(counts, completedPeriods);
        const expectedSum = completedPeriods.reduce(
          (sum, p) => sum + counts[p], 0
        );
        return summary.dailyEstimate === expectedSum * 4
          && summary.isPartialData === (completedPeriods.length < 3);
      }
    ),
    { numRuns: 100 }
  );
});
```

### 测试标签格式

每个属性测试必须包含注释：
```
// Feature: fetal-movement-and-diary, Property {N}: {属性描述}
```

### 测试覆盖目标

| 层级 | 工具 | 覆盖目标 |
|------|------|----------|
| Service 层 | Jest + fast-check | 属性 1–7（胎动逻辑）、属性 9–11（日记验证与发布） |
| Repository 层 | Jest + fast-check（内存 SQLite） | 属性 8（日期范围查询）、属性 10（round-trip）、属性 12（分页）、属性 13（筛选）、属性 14（删除） |
| Store 层 | Jest | 属性 4（写入失败保留数据）、属性 15（删除失败保留条目） |
| UI 组件 | React Native Testing Library | Give Me Five 动画触发、心情标签默认值、发布按钮禁用状态 |
| 集成测试 | Jest + expo-sqlite | 数据库初始化、原子性发布失败回滚 |
