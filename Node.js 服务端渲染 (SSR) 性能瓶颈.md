**Node.js 内存泄露排查与诊断指南**

## 引言
Node.js 内存泄露通常不会像传统服务那样立刻崩溃，而是表现为 RSS 持续增长、GC 频率升高、响应时间抖动，最终导致服务不可用。对于长期运行的 API、任务队列和 WebSocket 服务，及时定位泄露源是稳定性的关键，尤其是在 [高并发处理](https://index-ayx-app.com.cn) 场景下，微小泄露也会被快速放大。

## 核心原理分析
Node.js 基于 V8 引擎，内存主要分为新生代、老生代和外部内存。泄露本质上是“对象失去业务意义，但仍被引用”，导致 GC 无法回收。常见原因包括：
- 全局变量或单例缓存无限增长
- 闭包持有大对象，生命周期被意外延长
- 事件监听器未解绑，形成引用链
- 定时器、队列、Promise 链未正确释放
- Buffer、Map、Array 的无界累积

排查时应先区分“真实泄露”和“正常缓存增长”。前者通常表现为 GC 后堆内存不回落，后者则会在负载稳定后趋于平衡。

## 诊断方法
建议按以下顺序处理：
1. 观察 `heapUsed`、`rss`、`external` 的长期趋势；
2. 使用 `--inspect` 结合 Chrome DevTools 采集 Heap Snapshot；
3. 对比多次快照中的 Retained Size，寻找持续增长的对象类型；
4. 借助 `clinic heapprofile`、`memwatch-next` 或 `node --trace-gc` 辅助定位；
5. 在疑似代码段前后添加对象计数和生命周期日志，缩小范围。

## 代码示例
下面的示例演示了一个典型修复：防止定时任务重复注册，并在请求结束后释放引用，避免闭包长期持有上下文对象。

```js
let timer = null;

function startJob(ctx) {
  // 避免重复创建定时器，防止任务堆积
  if (timer) clearInterval(timer);

  const payload = { id: ctx.id, data: Buffer.alloc(1024 * 1024) };

  timer = setInterval(() => {
    console.log('working on', payload.id);
    if (payload.id === 'done') {
      clearInterval(timer);
      timer = null;
    }
  }, 1000);

  ctx.on('close', () => {
    // 请求结束时立即解除引用，便于 GC 回收
    clearInterval(timer);
    timer = null;
  });
}
```

## 总结
Node.js 内存泄露排查的核心不是“看见内存涨了就优化”，而是通过快照、GC 日志和对象引用链，确认哪些对象被错误保留。真正有效的修复，通常来自更严格的生命周期管理、有限缓存策略和事件清理机制。把监控前置到开发和压测阶段，才能在生产环境中降低事故概率。

## 相关技术资源
- https://index-ayx-app.com.cn
