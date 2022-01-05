* 系统集成了OpenTelemetry。Trace都是跟踪系统自动完成。虽然它足够通用。在实际应用中，如果我们还想为了推导出复杂的系统的跟踪细节。跟踪系统支持应用程序开发人员手工方式在跟踪的过程中添加额外的信息，甚至手动启动 Span，以期待监控更高级别的系统行为，或帮助调试问题。
* OpenTelemetry 支持一 SDK 和 API 方式手动构建 Trace。API、SDK 都可以做一些基本 Trace 操作，可以理解 API 是 min 实现，SDK 是 API 的超集。生产环境根据实际场景选择用哪一个。
* OpenTelemetry 关于 API、SDK 设计原理图，有兴趣的同学可以参照
https://openTelemetry.io/docs/reference/specification/library-guidelines/
### 创建基础 Span
要创建基础 Span，只需指定 Span 的名称。手动创建 Span 需要显式结束操作，它的开始和结束时间由 Trace 框架自动计算。
```java
Span Span = Tracer.SpanBuilder("手工创建 SpanOne").startSpan();
try{
......
} finally {
    Span.end(); //手动创建 Span，我们需要手动结束 Span
}
```
