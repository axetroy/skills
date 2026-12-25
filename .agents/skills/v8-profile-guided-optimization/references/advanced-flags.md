# V8 进阶诊断参数详解

本文件是 `SKILL.md` 中"进阶诊断"章节的展开。仅在基础证据（`--cpu-prof` + `--trace-opt`）不足以定位原因时加载。

## 内联决策

`--trace-turbo-inlining` 输出 TurboFan 的内联决策，显示哪个函数被内联进了哪个调用者，或为什么没被内联。

**典型用途**：确认拆分出的小函数是否被内联回调用者。若拆分后目标函数仍出现在调用者的内联列表里，说明拆分没有产生独立的优化单元。此时需要增大被拆函数的"厚度"（使其字节码超过 460 字节的内联上限，但仍小于 60 KB 的优化上限），或直接拆出外层函数。

```bash
node --trace-turbo-inlining app.js 2>&1 | grep -i "inline"
```

## OSR（栈上替换）

`--trace-osr` 追踪长循环是否在解释执行中途被替换为优化代码。

**典型用途**：dispatch 循环很热但 OSR 从未触发，说明循环可能一直跑在解释器或基线代码里。检查循环体是否过大、是否包含阻止 OSR 的结构（如循环内嵌函数定义）。

```bash
node --trace-osr app.js 2>&1 | grep -i "osr"
```

## 去优化分析

`--print-deopt-stress` 打印函数中可能的去优化点数量。数量多意味着类型假设脆弱，轻微的类型变化就会触发 deopt。

`--trap-on-deopt` 在去优化前中断，适合配合 `--inspect` 和调试器精确定位去优化发生时的运行时状态。

```bash
node --print-deopt-stress app.js
node --trap-on-deopt --inspect-brk app.js
```

## TurboFan IR 与机器码

`--trace-turbo` 输出 TurboFan 生成的 IR 文本。
`--trace-turbo-graph` 输出图形化 IR。
`--trace-turbo-scheduled` 输出带调度信息的 IR。
`--print-opt-code` 打印最终机器码，配合 `--print-opt-code-filter=<函数名>` 只打印指定函数。

**典型用途**：怀疑"优化了但没完全优化"时，看 TurboFan 到底把代码变成了什么。适合确认常量折叠、死代码消除、内联是否按预期发生。

```bash
node --trace-turbo --trace-turbo-filter=<函数名> app.js
node --print-opt-code --print-opt-code-filter=<函数名> app.js
```

## GC 行为

`--trace-gc` 记录每次 GC 事件和暂停时间。
`--trace-gc-object-stats` 追踪对象数量和内存使用。

**典型用途**：热循环中频繁分配临时对象时，GC 暂停可能掩盖编译器优化的收益。优先减少热路径上的对象分配（复用缓冲区、避免在 dispatch 循环内创建对象字面量），再评估编译器优化的实际效果。

```bash
node --trace-gc app.js
node --trace-gc-object-stats app.js
```

## 使用约束

- 这些是 V8 内部调试选项，无稳定性保证，输出格式可能随 V8 版本变化。
- 仅用于分析阶段，不要写入生产启动脚本。
- 判读结论须与 CPU Profile 的 Self Time 交叉验证，避免被 IR 或机器码"看起来优化了"误导。
- 参数名和可用性随 Node.js 版本变化，使用前用 `node --v8-options | grep <flag>` 确认当前版本是否支持。
