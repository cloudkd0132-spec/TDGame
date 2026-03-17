---
inclusion: fileMatch
fileMatchPattern: "**/package.json"
---

# 依赖健康检查规则

每次修改 package.json 或排查构建失败时，必须主动执行以下检查：

## 强制检查清单

1. **死依赖扫描**：对每个 dependency 和 devDependency，用 grepSearch 确认项目中是否有实际 import/require。未使用的依赖必须移除。**例外**：某些包是其他包的运行时隐式依赖（如 `expo-linear-gradient` 被 `react-native-gifted-charts` 在运行时动态加载），即使项目代码中没有直接 import，也不能删除。删除前需检查所有依赖方的 peerDependencies 和运行时行为。

2. **peer dependency 冲突检测**：运行 `npm install --dry-run` 验证依赖解析是否干净。重点关注：
   - React 大版本升级后，第三方库的 peer dependency 是否跟上
   - `react-test-renderer` 在 React 19+ 中已废弃，使用它的测试库会导致 ERESOLVE 冲突
   - devDependencies 的 peer dep 冲突同样会导致 EAS Build 失败（EAS 默认安装 devDependencies）

3. **dependencies vs devDependencies 分类**：测试库（jest、@testing-library、fast-check 等）必须在 devDependencies，不能放在 dependencies。

4. **版本存在性验证**：升级依赖版本前，先用 `npm view <pkg> versions --json` 确认目标版本已正式发布，不要猜测版本号。

## 历史教训

- 2026-03-16：`@testing-library/react-native@13.3.3` 的 peer dep `react-test-renderer` 与 React 19.2.0 产生 ERESOLVE 冲突，导致 EAS Android 构建在 "Install dependencies" 阶段失败。项目中无任何测试文件，该依赖及 jest、@types/jest、fast-check 均为死依赖。同时 expo-linear-gradient 也未被使用。清理后构建恢复。

- 2026-03-16：误删 `expo-linear-gradient` 导致 APK 启动闪退。`react-native-gifted-charts` 的 peer dependency 虽然标记 expo-linear-gradient 为 optional，但其内部代码在模块加载时会强制检查渐变包是否存在，找不到就直接抛异常。教训：**optional peer dependency 不等于运行时不需要**，删除前必须确认该库的实际运行时行为，不能只看 import 语句和 peer dep 声明。
