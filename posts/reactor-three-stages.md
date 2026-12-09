# Reactor Execution in Multi-Layer Calls: Assemble → Subscribe → Execution

This demo shows the three stages of Reactor execution when `Flux` objects are nested across several layers (Controller → Service → Client):

1. **Assemble**: build the pipeline objects; no business logic runs.
2. **Subscribe**: the subscription signal travels from downstream to upstream; `Flux.defer` lambdas run along the way.
3. **Execution**: data flows from upstream to downstream, one element at a time.

## Contents

- [Project Structure](#project-structure)
- [Code](#code)
- [Output](#output)
- [Analysis](#analysis)
- [Observing Signals with `.log()`](#observing-signals-with-log)
- [Summary](#summary)
- [Running the Demo](#running-the-demo)

## Project Structure

```text
DemoApplication   (subscriber, entry point)
      │ subscribe
      ▼
DemoController    (controller layer, Flux.defer + map)
      │ subscribe
      ▼
DemoService       (service layer, Flux.defer + map)
      │ subscribe
      ▼
DemoClient        (data source, Flux.defer + Flux.just)
```

| Class | Responsibility |
|---|---|
| `DemoClient` | Data source. Two `Flux` layers: the inner `Flux.just` produces the data; the outer `Flux.defer` prints a line and returns the inner `Flux`. |
| `DemoService` | Service layer. A `println` stands in for business logic, then calls `DemoClient.call` and transforms the data. |
| `DemoController` | Controller layer. A `println` stands in for other controller logic, then calls `DemoService.process` and encodes the response. |
| `DemoApplication` | The app that drives the demo and subscribes twice. |

## Code

### DemoClient

```java
public class DemoClient {

    public Flux<String> call(String requestId) {
        return Flux.defer(() -> {
            System.out.println("[Client] defer executing: " + requestId);

            return Flux.just("Hello", "Reactor")
                    .doOnSubscribe(subscription -> System.out.println("[Client] Flux Just is subscribed"))
                    .doOnNext(data -> System.out.println("[Client] PRODUCE data: " + data));
        }).doOnSubscribe(subscription -> System.out.println("[Client] Out Layer Flux defer is subscribed"));
    }
}
```

### DemoService

```java
public class DemoService {
    private final DemoClient client = new DemoClient();

    public Flux<String> process(String requestId) {
        return Flux.defer(() -> {
            System.out.println("[Service] defer executing " + requestId);

            return client.call(requestId)
                    .map(data -> {
                        System.out.println("[Service] PROCESS data: " + data);
                        return data.toUpperCase();
                    });
        }).doOnSubscribe(subscription -> System.out.println("[Service] Out Layer Flux defer is subscribed"));
    }
}
```

### DemoController

```java
public class DemoController {
    private final DemoService demoService = new DemoService();

    public Flux<String> handle(String requestId) {
        return Flux.defer(() -> {
            System.out.println("[Controller] defer executing: " + requestId);

            return demoService.process(requestId)
                    .map(data -> {
                        System.out.println("[Controller] CODEC response: " + data);
                        return "SSE:" + data;
                    });
        }).doOnSubscribe(subscription -> System.out.println("[Controller] Out Layer Flux defer is subscribed"));
    }
}
```

### DemoApplication

```java
public class DemoApplication {

    public static void main(String[] args) {

        DemoController controller = new DemoController();

        System.out.println("========================Assemble Stage Start=========================");

        Flux<String> result = controller.handle("Req-001");

        System.out.println("=====================First time subscribe Start=============================");

        result.subscribe(data ->
                System.out.println("[Subscriber] receive data: " + data)
        );

        System.out.println("======================Second time subscribe Start===========================");

        result.subscribe(data ->
                System.out.println("[Subscriber] receive data: " + data)
        );
    }
}
```

## Output

```text
========================Assemble Stage Start=========================
=====================First time subscribe Start=============================
[Controller] defer executing: Req-001
[Service] defer executing Req-001
[Client] defer executing: Req-001
[Client] Flux Just is subscribed
[Client] Out Layer Flux defer is subscribed
[Service] Out Layer Flux defer is subscribed
[Controller] Out Layer Flux defer is subscribed
[Client] PRODUCE data: Hello
[Service] PROCESS data: Hello
[Controller] CODEC response: HELLO
[Subscriber] receive data: SSE:HELLO
[Client] PRODUCE data: Reactor
[Service] PROCESS data: Reactor
[Controller] CODEC response: REACTOR
[Subscriber] receive data: SSE:REACTOR
======================Second time subscribe Start===========================
[Controller] defer executing: Req-001
[Service] defer executing Req-001
[Client] defer executing: Req-001
[Client] Flux Just is subscribed
[Client] Out Layer Flux defer is subscribed
[Service] Out Layer Flux defer is subscribed
[Controller] Out Layer Flux defer is subscribed
[Client] PRODUCE data: Hello
[Service] PROCESS data: Hello
[Controller] CODEC response: HELLO
[Subscriber] receive data: SSE:HELLO
[Client] PRODUCE data: Reactor
[Service] PROCESS data: Reactor
[Controller] CODEC response: REACTOR
[Subscriber] receive data: SSE:REACTOR
```

## Analysis

### Stage 1: Assemble

```java
Flux<String> result = controller.handle("Req-001");
```

**Nothing is printed.**

- The `DemoController`, `DemoService` and `DemoClient` **objects** were created when `new DemoController()` ran (field initializers), but this is plain Java object creation.
- `handle()` creates only the **Controller-layer** `Flux`: a `Flux.defer(...)` wrapped by `doOnSubscribe`. The lambda is stored, **not invoked**.
- Therefore `[Controller] defer executing` is not printed, and `demoService.process()` has not been called. The `Flux` objects of the Service and Client layers do not exist yet.

> **Conclusion:** the Assemble stage only creates some object instances and the outermost `Flux`. No business logic runs.

### Stage 2: Subscribe

```java
result.subscribe(data -> System.out.println("[Subscriber] receive data: " + data));
```

```text
[Controller] defer executing: Req-001
[Service] defer executing Req-001
[Client] defer executing: Req-001
[Client] Flux Just is subscribed
[Client] Out Layer Flux defer is subscribed
[Service] Out Layer Flux defer is subscribed
[Controller] Out Layer Flux defer is subscribed
```

**The subscription goes from downstream to upstream.** In this demo, the Controller is the most downstream layer and `Flux.just` is the most upstream.

1. `result.subscribe` subscribes the Controller `Flux`; its `defer` lambda runs and calls `demoService.process()`, creating the Service `Flux`.
2. The Service `Flux` is subscribed; its lambda runs and calls `client.call()`, creating the Client `Flux`.
3. The Client `Flux` is subscribed; its lambda runs and creates `Flux.just(...)`, which is subscribed last.

That is why the `defer executing` lines appear in the order **Controller → Service → Client**.

**The `onSubscribe` signal goes back the opposite way.** Once the innermost `Flux.just` is subscribed, it sends `onSubscribe` back to its subscriber, and the signal travels in reverse: `Flux.just` → Client `defer` → Service `defer` → Controller `defer`. Each `doOnSubscribe` fires as the signal passes, so the `is subscribed` lines appear in the order **Client → Service → Controller**.

### Stage 3: Execution

```text
[Client] PRODUCE data: Hello
[Service] PROCESS data: Hello
[Controller] CODEC response: HELLO
[Subscriber] receive data: SSE:HELLO
```

`Flux.just` emits the data one element at a time, and each element flows from upstream to downstream, layer by layer, until it reaches the subscriber. Because `Flux.just` is synchronous, `Hello` travels through the whole chain before `Reactor` is emitted.

### Cold publisher: subscribing twice

`result` is a **cold publisher**. Each `subscribe` re-runs the whole pipeline: the `defer` lambdas are invoked again, brand-new `Flux` objects are created, and the data is generated again. This is why the second subscription prints exactly the same output as the first.

The same `DemoClient` object is used both times, but `call()` is invoked twice and returns a different `Flux` each time.

| Phase | `DemoClient` object | `call()` invoked | Client `Flux` |
|---|---|---|---|
| `new DemoController()` | created | no | does not exist |
| Assemble (`handle()`) | exists | no | does not exist |
| Each `subscribe` | same object | yes, every time | a new one every time |

### Why `defer executing` prints only in the Subscribe stage

The `println` inside a `defer` lambda body runs when the subscription reaches that `defer`: it calls the supplier once to create the inner `Flux`, subscribes to it, and then only passes signals through. Data (`onNext`) flows through the inner operators, so the supplier is not called again until the next `subscribe`.

| Location | Runs when | Times per subscribe |
|---|---|---|
| `defer` lambda body | subscription arrives | once |
| `doOnSubscribe` lambda | `onSubscribe` signal passes | once |
| `map` / `doOnNext` lambda | each element passes | once per element |

Rule of thumb: 
Code outside any callback runs in the Assemble stage; 
callbacks triggered by subscription/request signals run in the Subscribe stage; 
callbacks triggered by data/termination signals run in the Execution stage.

## Observing Signals with `.log()`

To see the signal sequence explicitly, add `.log()` to each layer.

**DemoApplication**

```java
Flux<String> result = controller.handle("Req-001").log("Controller");
```

**DemoClient**

```java
return Flux.just("Hello", "Reactor")
        .log("Just")
        .doOnSubscribe(...)
        .doOnNext(...);
```

**DemoService**

```java
return client.call(requestId)
        .log("Client")
        .map(...);
```

**DemoController**

```java
return demoService.process(requestId)
        .log("demoService")
        .map(...);
```

### Output with `.log()`

```text
========================Assemble Stage Start=========================
SLF4J(I): Connected with provider of type [ch.qos.logback.classic.spi.LogbackServiceProvider]
22:09:39.521 [main] DEBUG reactor.util.Loggers -- Using Slf4j logging framework
=====================First time subscribe Start=============================
[Controller] defer executing: Req-001
[Service] defer executing Req-001
[Client] defer executing: Req-001
22:09:39.552 [main] INFO Just -- | onSubscribe([Synchronous Fuseable] FluxArray.ArraySubscription)
[Client] Flux Just is subscribed
[Client] Out Layer Flux defer is subscribed
22:09:39.554 [main] INFO Client -- onSubscribe(FluxPeek.PeekSubscriber)
[Service] Out Layer Flux defer is subscribed
22:09:39.554 [main] INFO demoService -- onSubscribe(FluxPeek.PeekSubscriber)
[Controller] Out Layer Flux defer is subscribed
22:09:39.554 [main] INFO Controller -- onSubscribe(FluxPeek.PeekSubscriber)
22:09:39.555 [main] INFO Controller -- request(unbounded)
22:09:39.556 [main] INFO demoService -- request(unbounded)
22:09:39.556 [main] INFO Client -- request(unbounded)
22:09:39.556 [main] INFO Just -- | request(unbounded)
22:09:39.556 [main] INFO Just -- | onNext(Hello)
[Client] PRODUCE data: Hello
22:09:39.557 [main] INFO Client -- onNext(Hello)
[Service] PROCESS data: Hello
22:09:39.557 [main] INFO demoService -- onNext(HELLO)
[Controller] CODEC response: HELLO
22:09:39.557 [main] INFO Controller -- onNext(SSE:HELLO)
[Subscriber] receive data: SSE:HELLO
22:09:39.557 [main] INFO Just -- | onNext(Reactor)
[Client] PRODUCE data: Reactor
22:09:39.557 [main] INFO Client -- onNext(Reactor)
[Service] PROCESS data: Reactor
22:09:39.558 [main] INFO demoService -- onNext(REACTOR)
[Controller] CODEC response: REACTOR
22:09:39.558 [main] INFO Controller -- onNext(SSE:REACTOR)
[Subscriber] receive data: SSE:REACTOR
22:09:39.558 [main] INFO Just -- | onComplete()
22:09:39.559 [main] INFO Client -- onComplete()
22:09:39.559 [main] INFO demoService -- onComplete()
22:09:39.559 [main] INFO Controller -- onComplete()
======================Second time subscribe Start===========================
[Controller] defer executing: Req-001
[Service] defer executing Req-001
[Client] defer executing: Req-001
22:09:39.560 [main] INFO Just -- | onSubscribe([Synchronous Fuseable] FluxArray.ArraySubscription)
[Client] Flux Just is subscribed
[Client] Out Layer Flux defer is subscribed
22:09:39.561 [main] INFO Client -- onSubscribe(FluxPeek.PeekSubscriber)
[Service] Out Layer Flux defer is subscribed
22:09:39.561 [main] INFO demoService -- onSubscribe(FluxPeek.PeekSubscriber)
[Controller] Out Layer Flux defer is subscribed
22:09:39.561 [main] INFO Controller -- onSubscribe(FluxPeek.PeekSubscriber)
22:09:39.561 [main] INFO Controller -- request(unbounded)
22:09:39.561 [main] INFO demoService -- request(unbounded)
22:09:39.562 [main] INFO Client -- request(unbounded)
22:09:39.562 [main] INFO Just -- | request(unbounded)
22:09:39.562 [main] INFO Just -- | onNext(Hello)
[Client] PRODUCE data: Hello
22:09:39.562 [main] INFO Client -- onNext(Hello)
[Service] PROCESS data: Hello
22:09:39.562 [main] INFO demoService -- onNext(HELLO)
[Controller] CODEC response: HELLO
22:09:39.562 [main] INFO Controller -- onNext(SSE:HELLO)
[Subscriber] receive data: SSE:HELLO
22:09:39.562 [main] INFO Just -- | onNext(Reactor)
[Client] PRODUCE data: Reactor
22:09:39.562 [main] INFO Client -- onNext(Reactor)
[Service] PROCESS data: Reactor
22:09:39.562 [main] INFO demoService -- onNext(REACTOR)
[Controller] CODEC response: REACTOR
22:09:39.562 [main] INFO Controller -- onNext(SSE:REACTOR)
[Subscriber] receive data: SSE:REACTOR
22:09:39.563 [main] INFO Just -- | onComplete()
22:09:39.563 [main] INFO Client -- onComplete()
22:09:39.563 [main] INFO demoService -- onComplete()
22:09:39.563 [main] INFO Controller -- onComplete()
```

### What the log shows

The signals appear in a fixed order: `onSubscribe()` → `request()` → `onNext()` → `onComplete()`, and each travels in a specific direction.

| Signal | Direction | Order in the log |
|---|---|---|
| `onSubscribe` | upstream → downstream | `Just` → `Client` → `demoService` → `Controller` |
| `request(unbounded)` | downstream → upstream | `Controller` → `demoService` → `Client` → `Just` |
| `onNext` | upstream → downstream | `Just` → `Client` → `demoService` → `Controller` → subscriber |
| `onComplete` | upstream → downstream | `Just` → `Client` → `demoService` → `Controller` |

`subscribe(consumer)` requests an unbounded number of elements by default, which is why `request(unbounded)` is sent upstream right after `onSubscribe` reaches the subscriber. Data only starts flowing after that request arrives at `Flux.just`.

## Summary

| Question | Answer |
|---|---|
| What happens in Assemble? | Object instances and the outermost `Flux` are created; `defer` lambdas are **not** executed. |
| What triggers execution? | `subscribe()`. |
| Order of `defer` lambdas | Outer → inner (Controller → Service → Client), because the subscription travels upstream. |
| Order of `doOnSubscribe` | Inner → outer (Client → Service → Controller), because `onSubscribe` travels downstream. |
| Direction of data (`onNext`) | Upstream → downstream (Client → Service → Controller → Subscriber). |
| Multiple subscriptions | Cold publisher: the whole pipeline is re-executed on every subscribe. |

> **Rule of thumb:** the subscription goes upstream, the data goes downstream. `defer` unfolds while the subscription travels up, and `doOnSubscribe` fires as the `onSubscribe` signal travels back down.

## Running the Demo

Add the following dependencies to your `pom.xml`:

```xml
<dependency>
    <groupId>io.projectreactor</groupId>
    <artifactId>reactor-core</artifactId>
    <version>3.7.12</version>
</dependency>
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.5.12</version>
</dependency>
```

`logback-classic` is only needed for the `.log()` variant; without a logging implementation, `.log()` prints nothing useful.
