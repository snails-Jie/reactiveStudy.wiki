# 反应式编程介绍
在传统的编程范式中，我们一般通过迭代器（Iterator）模式来遍历一个序列。这种遍历方式是由调用者来控制节奏的，采用的是拉的方式。。每次由调用者通过 next()方法来获取序列中的下一个值。

使用反应式流时采用的则是推的方式，即常见的发布者-订阅者模式。当发布者有新的数据产生时，这些数据会被推送到订阅者来进行处理。在反应式流上可以添加各种不同的操作来对数据进行处理，形成数据处理链。这个以声明式的方式添加的处理链只在订阅者进行订阅操作时才会真正执行。

## 负压（backpressure）
 在基本的消息推送模式中，当消息发布者产生数据的速度过快时，会使得消息订阅者的处理速度无法跟上产生的速度，从而给订阅者造成很大的压力。<br/>
 负压的作用在于提供一种从订阅者到生产者的反馈渠道。订阅者可以通过 request()方法来声明其一次所能处理的消息数量，而生产者就只会产生相应数量的消息，直到下一次 request()方法调用。

## Flux 和 Mono
Flux 表示的是包含 0 到 N 个元素的异步序列。在该序列中可以包含三种不同类型的消息通知：正常的包含元素的消息、序列结束的消息和序列出错的消息。当消息通知产生时，订阅者中对应的方法 onNext(), onComplete()和 onError()会被调用<br/>
Mono 表示的是包含 0 或者 1 个元素的异步序列。该序列中同样可以包含与 Flux 相同的三种类型的消息通知。<br/>
Flux 和 Mono 之间可以进行转换。对一个 Flux 序列进行计数操作，得到的结果是一个 Mono<Long>对象。把两个 Mono 序列合并在一起，得到的是一个 Flux 对象。

## 操作符
和 RxJava 一样，Reactor 的强大之处在于可以在反应式流上通过声明式的方式添加多种不同的操作符。下面对其中重要的操作符进行分类介绍
### buffer 和 bufferTimeout
这两个操作符的作用是把当前流中的元素收集到集合中，并把集合对象作为流中的新元素<br/>
在进行收集时可以指定不同的条件：所包含的元素的最大数量或收集的时间间隔<br/>
方法 buffer()仅使用一个条件，而 bufferTimeout()可以同时指定两个条件

### <T> Flux<T> defer(Supplier<? extends Publisher<T>> supplier)
这个方法提供了一种惰性策略，发布者不会一开始发布消息，直到订阅者创建实例
![](https://upload-images.jianshu.io/upload_images/2360355-eccbd4521203c9e0.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/640/format/webp)

类型参数：<br/>
T - 发布者发布或订阅者接受的类型<br/>
参数：<br/>
supplier - 一个发布者的供应者，当订阅的时候回调<br/>
返回：一个惰性的Flux<br/>

fromCallable()、fromCompletionStage()、fromFuture()、fromRunnable()和 fromSupplier()：分别从 Callable、CompletionStage、CompletableFuture、Runnable 和 Supplier 中创建 Mono<br/>
### 代码示例
1.Mono.defer(() ->{ return Mono.fromCallable(() -> clientResources.socketAddressResolver().resolve((redisURI)));}<br/>
2.socketAddressSupplier.doOnError(socketAddressFuture::completeExceptionally).doOnNext(socketAddressFuture::complete).subscribe(xxx,xxxx);<br/>
调用顺序：MonoDefer#subscribe  ---> MonoCallable#subscribe --->Operators#complete--->FluxPeek.PeekSubscriber#onNext  --->执行subscribe自定义逻辑<br/>
 --->订阅后触发回调函数Callable，然后调用doOnNext方法，最后触发subscribe自定义逻辑








 





