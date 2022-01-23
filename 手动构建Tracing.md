## 原理
我们提到 Trace，都是链路追踪系统自动完成的。虽然这很通用，但在实际应用中，我们有些时候还想查看更多的跟踪细节和添加业务监控。链路追踪技术支持应用程序开发人员手工方式在跟踪的过程中添加额外的信息，甚至手动启动 Span，以期待监控更高级别的系统行为，或帮助调试问题。<br />OpenTelemetry 支持以SDK 和 API 方式手动构建 Trace。API、SDK 都可以做一些基本 Trace 操作，可以理解 API 是Min 实现，SDK 是 API 的超集。生产环境根据实际场景选择用哪一个。<br />下面是 OpenTelemetry 关于 API、SDK 设计原理，更多介绍你有兴趣可以参照<br />
[https://openTelemetry.io/docs/reference/specification/library-guidelines/](https://opentelemetry.io/docs/reference/specification/library-guidelines)<br />​
<div align=center>
<img src="https://cdn.nlark.com/yuque/0/2022/png/25529450/1642937599564-31d09e6b-6fd0-4e86-bb81-ec817e9662a0.png" />
</div>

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
<a name="Mrao1"></a>
### 创建带链接 Span
一个 Span 可以连接一个或多个因果相关的其他 Span。实例中我们创建一个 Span，<br />叫做"手工创建 SpanOne",然后分别创建了三个 Span，通过 link 把它们关联成 孩子 Span。最后又创建了一个 Span "childThree-Child",把它作为"childThree"的孩子Span 关联：
```java
@GetMapping("/createSpanAndLink")
public String createSpanAndLink() {
    String SpanName = "手工创建 SpanOne";
    //创建一个 Span，然后创建三个 child Span，最后关联 Span
    Span SpanOne = Tracer.SpanBuilder(SpanName)             
            .startSpan();
    Span childSpan = Tracer.SpanBuilder("childOne")
            .addLink(SpanOne.getSpanContext()).startSpan();
    Span childSpan2 = Tracer.SpanBuilder("childTwo")
            .addLink(SpanOne.getSpanContext()).startSpan();
    Span childSpan3 = Tracer.SpanBuilder("childThree")
            .addLink(SpanOne.getSpanContext()).startSpan();
    //创建一个 Span，关联 childSpan3,作为它的 childSpan
    Span childSpan3Child = Tracer.SpanBuilder("childThree-Child")
            .addLink(childSpan3.getSpanContext()).startSpan();
}
```
我们看看运行程序后，收集的Trace 的效果：Link 将各个 Span 连接起来<br />![](https://cdn.nlark.com/yuque/0/2022/png/25529450/1642937332410-617f91a6-7646-4153-9f76-906c538cb8a8.png#clientId=u7e2ec359-0d25-4&crop=0&crop=0&crop=1&crop=1&from=paste&id=u6a08b145&margin=%5Bobject%20Object%5D&originHeight=405&originWidth=1365&originalType=url&ratio=1&rotation=0&showTitle=false&status=done&style=none&taskId=u6aabba59-147c-4025-9b3c-b9f943db5c9&title=)<br />图四 链路 UI 展示 Trace 中 Span 关系
<a name="FOL2r"></a>
### 设置 Span 属性
在 OpenTelemetry 中，可以自由创建 Span，由实现者使用特定于所表示操作的属性对其进行注释。属性在 Span 上提供有关它追踪的特定操作的附加上下文，比如结果或操作属性。
```java
Span Span = Tracer.SpanBuilder("/resource/path").setSpanKind(Span.Kind.CLIENT).startSpan();
Span.setAttribute("http.method", "GET");
Span.setAttribute("http.url", url.toString());
```
<a name="JXfku"></a>
### 创建带事件的 Span
Span 可以携带零个或多个 Span 属性的命名事件进行注释，每一个事件都是一个 key:value 键值对，并自动携带相应的时间戳。时间戳表示事件的持续时间。
```java
@GetMapping("/event")
public String event(){
	Span span = Span.current();    
	span.updateName("创建 eventDemo");	
	//手动更新 Event 持续时间
    span.addEvent("timeEvent",System.currentTimeMillis()+2000, 
                  TimeUnit.MILLISECONDS);  
    //给 Event 添加相关信息
    Attributes appInfo = Attributes.of(AttributeKey
                         .stringKey("app.id"), "123456",
                    AttributeKey.stringKey("app.name"), "应用程序 demo");     span.addEvent("auth.appinfo", appInfo);  
    logger.info("this is a event"); }
```
在上面程序可以看到，我们还可以给事件手动添加时间戳，这在复杂系统环境下还原真实持续事件很有意义的。看看运行程序后，追踪平台下 Span 生成的的效果：
<div align=center>
<img src="https://cdn.nlark.com/yuque/0/2022/png/25529450/1642937332405-3e45636c-97a0-4449-96fe-f919b0b68c31.png" >
</div>
