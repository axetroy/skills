---
name: v8-profile-guided-optimization
description: 使用 CPU Profile、--trace-opt 及进阶 V8 诊断参数指导 Node.js/V8 代码优化决策。当用户报告性能问题、怀疑函数过大导致 V8 放弃优化、询问是否需要拆分函数、遇到频繁 deopt、怀疑内联或 OSR 失效、或 GC 干扰性能时使用本技能。即使未明确提及 "cpuprofile" 或 "trace-opt"，只要涉及 "V8 优化"、"函数太大"、"调用开销"、"deopt"、"内联"、"OSR" 等场景也应触发。
---

# V8 性能优化：基于证据的决策流程

## 核心原则

**先测量，再动手。** 不要凭直觉判断"函数太大"或"调用开销太高"。V8 的优化决策由运行时 profiler 驱动。只有 `--cpu-prof`、`--trace-opt` 及相关诊断参数确认的瓶颈才值得修改。

违反此原则的优化是猜测，不是工程。

## 第一步：采集基础证据

### 1.1 生成 CPU Profile

```bash
node --cpu-prof --cpu-prof-dir=/tmp/profiles app.js
```

进程正常退出后生成 `.cpuprofile` 文件。若进程被强制杀死，profile 可能不完整。

编程式采集（适合精确控制采样窗口）：

```js
const inspector = require("node:inspector");
const fs = require("node:fs");
const session = new inspector.Session();
session.connect();
session.post("Profiler.enable", () => {
  session.post("Profiler.start", () => {
    runHotCode(); // 只测量目标代码
    session.post("Profiler.stop", (err, { profile }) => {
      fs.writeFileSync("./hot.cpuprofile", JSON.stringify(profile));
    });
  });
});
```

### 1.2 开启优化追踪

```bash
node --trace-opt --trace-deopt app.js 2>&1 | tee opt.log
```

关注以下输出模式：

| 输出关键词                       | 含义                     |
| -------------------------------- | ------------------------ |
| `[marking ... for optimization]` | 函数被标记为待优化       |
| `[optimizing ...]`               | 正在优化                 |
| `[completed optimizing ...]`     | 优化完成                 |
| `[aborted optimizing ...]`       | 优化中止                 |
| `[did not optimize ...]`         | **未被优化**（关键信号） |
| `bailout` / `deopt`              | 优化后发生去优化         |

## 第二步：判读基础证据

### 2.1 从 CPU Profile 定位热点

在 Chrome DevTools 的 Performance 面板加载 `.cpuprofile`：

- **Self Time 高**：自身逻辑耗时，首要优化目标。
- **Total Time 高但 Self Time 低**：主要是子调用耗时，不要动它，去看子函数。
- **火焰图宽且平的顶部帧**：热点所在。

### 2.2 从 `--trace-opt` 判断优化状态

**信号 A：`did not optimize` 且原因是 size**

V8 有硬性上限：字节码超过 **60 KB** 的函数会被判定为 `DoNotOptimize`，永远不会被 TurboFan 优化。若你的函数出现在此列表，**拆分是必要的**。

**信号 B：函数被优化但频繁 deopt**

类型反馈不稳定。问题不在函数大小，而在输入类型多态或隐藏类变化。拆分不能解决，需检查调用点的类型一致性。

**信号 C：函数从未出现在 `--trace-opt` 输出中**

执行频率不够高。若 CPU Profile 显示它确实是热点，检查是否被内联到了调用者中，或外层函数过大导致连带跳过。

### 2.3 关键阈值速查

| 阈值                               | 数值     | 含义                                       |
| ---------------------------------- | -------- | ------------------------------------------ |
| `kMaxSizeOpt`                      | 60 KB    | 超过此字节码大小的函数永不被 TurboFan 优化 |
| `max_inlined_bytecode_size`        | 460 字节 | 单次内联的字节码上限                       |
| `max_inlined_bytecode_size_small`  | 30 字节  | "小函数"的宽松内联上限                     |
| `kProfilerTicksBeforeOptimization` | 2        | 需被采样至少 2 次才触发优化                |

## 第三步：决策与操作

### 场景 A：函数接近或超过 60 KB，`--trace-opt` 显示 `did not optimize`

**操作：拆分热循环，不要拆成几十个小函数。**

只把执行频率最高的循环或代码块抽成独立函数。

```js
// 拆分前：整个 dispatch 循环在一个大函数里
function runVM(code) {
  while (ip < code.length) {
    switch (code[ip++] /* 数百个 case */) {
    }
  }
}

// 拆分后：热循环独立，大函数只做调度
function runHotLoop(code, state) {
  while (ip < code.length) {
    switch (code[ip++] /* 只保留最高频的 5-10 个 opcode */) {
    }
  }
}

function runVM(code) {
  runHotLoop(code, state);
  // 冷路径 fallback
}
```

验收：`runHotLoop` 出现 `completed optimizing`。`runVM` 即使不被优化也无妨（只执行一次调度）。

### 场景 B：函数被优化，但 CPU Profile 显示 Self Time 集中在少数 case

**操作：不要拆函数。** 优化那几个 case 的内部逻辑。函数大小不是问题。

### 场景 C：函数从未被优化，但 CPU Profile 显示它确实是热点

**操作：检查调用链。** 它可能被内联到了一个更大的、未被优化的函数里。用 `--trace-turbo-inlining` 确认内联关系。若被内联进超限函数，需调整拆分：让热点函数**不被内联**（增大其"厚度"使其超过 460 字节内联上限，但仍小于 60 KB），或直接拆出外层函数。

### 场景 D：拆分后出现大量小函数调用，CPU Profile 显示调用开销显著

**操作：合并回去。** 若拆分出的函数字节码小于约 30 字节，V8 会倾向于把它们内联回去。若内联后外层又超限，说明拆分粒度太细。**只保留最热的 1-3 个函数拆分，其余合并。**

## 第四步：验证

每次改动后重新采集两份证据：

```bash
node --cpu-prof --cpu-prof-dir=/tmp/profiles-after app.js
node --trace-opt app.js 2>&1 | grep -E "did not optimize|completed optimizing" | head -50
```

**验收标准**（三项全部满足才算成功）：

1. 目标热点函数的 Self Time 下降（CPU Profile）。
2. 目标函数出现 `completed optimizing` 且无频繁 `deopt`（`--trace-opt`）。
3. 端到端时间下降（改动前后各跑 3 次取中位数，用 `performance.now()` 测量）。

## 进阶诊断：当基础证据不足以定位原因时

基础流程能回答"什么慢"和"是否被优化"。出现以下情况时，加载 [references/advanced-flags.md](references/advanced-flags.md) 做深挖：

- `--trace-opt` 显示函数被优化，但 CPU Profile 显示性能没有改善
- 怀疑拆分出的函数被内联回大函数，拆分无效
- 长循环始终跑在解释器里，怀疑 OSR 未触发
- 函数被优化但频繁 deopt，需要定位类型假设的脆弱点
- GC 暂停可能掩盖了编译器优化的收益

### 参数速查

| 参数                                    | 回答的问题                                        |
| --------------------------------------- | ------------------------------------------------- |
| `--trace-turbo-inlining`                | 谁被内联了、谁没被内联、为什么                    |
| `--trace-osr`                           | 长循环是否触发了栈上替换                          |
| `--print-deopt-stress`                  | 函数有多少个潜在去优化点                          |
| `--trap-on-deopt`                       | 在去优化前中断，配合调试器定位                    |
| `--trace-turbo` / `--trace-turbo-graph` | TurboFan 生成的 IR                                |
| `--print-opt-code`                      | 最终机器码（可用 `--print-opt-code-filter` 过滤） |
| `--trace-gc`                            | GC 事件与暂停时间                                 |
| `--trace-gc-object-stats`               | 对象数量与内存分布                                |

这些是 V8 内部调试选项，无稳定性保证，输出格式可能随版本变化。仅用于分析阶段，不要写入生产启动脚本。判读结论仍须与 CPU Profile 的 Self Time 交叉验证。

## 禁止事项

- **禁止**在没有 CPU Profile 的情况下拆分函数。
- **禁止**把大函数拆成超过 5 个小函数（除非每个都被证实是热点且各自独立被优化）。
- **禁止**用"感觉函数太大了"作为优化依据。只认 `--trace-opt` 的 `did not optimize` 和 CPU Profile 的 Self Time。
- **禁止**拆分后不重新验证。V8 的内联启发式可能让你的拆分无效。
- **禁止**在 `deopt` 频繁时通过拆分来"解决"。deopt 是类型问题，不是大小问题。
