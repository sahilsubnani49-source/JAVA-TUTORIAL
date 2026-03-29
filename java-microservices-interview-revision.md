# Java Microservices Interview Revision Tutorial

As of March 29, 2026.

This guide is written for interview revision, not for showing off fancy buzzwords. The goal is simple: if someone asks you a microservices question, you should be able to explain the trade-off, sketch the architecture, and write a small but credible Java example.

The examples below are Java 21 friendly and mostly Spring Boot 3.x/4.x friendly. Many companies are still on Spring Boot 3.x in production, so that is completely normal in interviews.

## 1. How to use this guide

Use this in three passes.

1. First pass: read sections 2 to 6 for the core concepts.
2. Second pass: practice sections 7 to 14 with the code examples.
3. Final pass before an interview: revise sections 15 to 18.

A very strong interview answer usually covers these 7 points:

1. Service boundary
2. Communication style
3. Data ownership
4. Consistency model
5. Resilience strategy
6. Security model
7. Observability and operations

If you answer in that order, you will sound structured.

## 2. Current stack notes worth knowing

A few up-to-date things are useful to know so your answer does not sound stuck in 2021.

- Spring Boot reference docs currently show `Spring Boot 4.0.5`.
- Spring Cloud docs still describe the classic distributed-system building blocks: distributed configuration, service discovery, service-to-service calls, load balancing, circuit breakers, and distributed messaging.
- Spring Framework docs now position `RestClient` as the synchronous HTTP client with a fluent API, and explicitly say `RestTemplate` is deprecated in favor of `RestClient`.
- Spring Framework also supports HTTP Service Clients, which are interface-based declarative clients.
- Spring Cloud OpenFeign docs currently say the project is considered feature-complete and suggest migrating to Spring HTTP Service Clients instead.
- Spring Boot tracing docs show `spring-boot-starter-opentelemetry` as the main OpenTelemetry starter for OTLP-based export.
- Testcontainers for Java currently lists version `2.0.4` on its homepage.
- Java virtual threads are now mainstream interview material for Java 21 based services.

Translation for interviews: you should still know Feign, Eureka, RestTemplate, and Hystrix history, but when speaking about modern code you should be comfortable with `RestClient`, HTTP Service Clients, OpenTelemetry, Testcontainers, and Java 21.

## 3. What is a microservice really?

A microservice is a small, independently deployable service that owns a specific business capability and usually its own data.

Good answer:

- It is not just a small REST API.
- It should map to a business boundary, not just a technical layer.
- It should be independently deployable and independently evolvable.
- It should avoid tight runtime and data coupling.

### Benefits

- Teams can deploy faster.
- Services can scale independently.
- Failures can be isolated better.
- Different services can use different data models or technologies if justified.

### Costs

- Distributed systems are harder than monoliths.
- Network calls fail.
- Observability becomes mandatory, not optional.
- Data consistency becomes trickier.
- Testing and local development get more complex.

### When not to use microservices

Say this clearly in interviews because it shows maturity.

- Small team
- Early-stage product
- Unclear domain boundaries
- Low deployment frequency
- No platform maturity for CI/CD, monitoring, tracing, security, and automation

A modular monolith is often the right starting point.

### 30-second interview answer

"Microservices are independently deployable services organized around business capabilities. They help with team autonomy and scaling, but they introduce distributed-system problems like network failures, observability, and eventual consistency. I usually prefer a modular monolith first, then split services when team boundaries and scale justify the operational complexity."

## 4. Example architecture we will use

We will revise using a simple commerce workflow.

- `order-service` creates orders
- `inventory-service` reserves stock
- `payment-service` charges payment
- `notification-service` sends email/SMS
- Kafka is used for domain events
- Each service owns its own database

```mermaid
flowchart LR
    C[Client] --> G[API Gateway]
    G --> O[Order Service]
    O --> I[Inventory Service]
    O --> P[Payment Service]
    O --> K[(Kafka)]
    K --> N[Notification Service]
    O --> ODB[(order_db)]
    I --> IDB[(inventory_db)]
    P --> PDB[(payment_db)]
```

This is a good interview example because it lets you talk about:

- synchronous REST calls
- asynchronous messaging
- sagas
- outbox pattern
- retries and circuit breakers
- observability
- database-per-service

## 5. Core building blocks you should remember

### 5.1 Bounded context

A service should own a business capability.

Examples:

- `order-service` owns order lifecycle
- `inventory-service` owns stock and reservation rules
- `payment-service` owns payment authorization and settlement

Bad split:

- `user-controller-service`
- `user-repository-service`
- `user-utils-service`

That is technical slicing, not domain slicing.

### 5.2 Database per service

Each service should own its data store.

Why?

- Loose coupling
- Independent schema evolution
- Better autonomy
- Better control over consistency rules

Anti-pattern:

- Multiple services directly reading and writing the same tables

If services share a database, they are not truly independent.

### 5.3 API Gateway

An API gateway handles north-south traffic, meaning traffic from clients into the platform.

Common responsibilities:

- routing
- authentication
- rate limiting
- request aggregation
- header propagation
- cross-cutting concerns

Do not put all business logic in the gateway.

### 5.4 Service discovery

Historically this meant Eureka or Consul.

In Kubernetes, service discovery is often handled by cluster DNS and Services, so you may not need Eureka at all.

Strong interview line:

"On Kubernetes, I usually prefer platform-native discovery first, and I add library-level discovery only if the use case really needs it."

### 5.5 Configuration management

Use externalized configuration.

Examples:

- environment variables
- Config Server
- Kubernetes ConfigMaps and Secrets
- Vault for secrets

Do not hardcode secrets in application code or YAML committed to Git.

### 5.6 Synchronous vs asynchronous communication

Synchronous:

- REST/gRPC
- caller waits for response
- easier to reason about initially
- tighter runtime coupling

Asynchronous:

- Kafka/RabbitMQ/Pulsar
- better decoupling and resilience
- better for fan-out and eventual consistency
- harder debugging and ordering semantics

### 5.7 Resilience patterns

You should know these by heart.

- timeout
- retry
- circuit breaker
- bulkhead
- rate limiter
- fallback
- idempotency

## 6. Minimal Spring Boot service example

This section is intentionally small but realistic enough for an interview whiteboard or pair round.

### 6.1 Domain model

```java
package com.example.order.domain;

import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.Version;

import java.time.Instant;

@Entity
@Table(name = "orders")
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Version
    private long version;

    private String customerId;
    private String sku;
    private int quantity;

    @Enumerated(EnumType.STRING)
    private OrderStatus status;

    private Instant createdAt;

    protected Order() {
    }

    public Order(String customerId, String sku, int quantity) {
        this.customerId = customerId;
        this.sku = sku;
        this.quantity = quantity;
        this.status = OrderStatus.CREATED;
        this.createdAt = Instant.now();
    }

    public Long getId() {
        return id;
    }

    public String getCustomerId() {
        return customerId;
    }

    public String getSku() {
        return sku;
    }

    public int getQuantity() {
        return quantity;
    }

    public OrderStatus getStatus() {
        return status;
    }

    public void confirm() {
        this.status = OrderStatus.CONFIRMED;
    }

    public void cancel() {
        this.status = OrderStatus.CANCELLED;
    }
}
```

```java
package com.example.order.domain;

public enum OrderStatus {
    CREATED,
    CONFIRMED,
    CANCELLED
}
```

Note the `@Version` field. That is optimistic locking and it is a good advanced topic to mention in interviews.

### 6.2 DTOs

```java
package com.example.order.api;

import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;

public record CreateOrderRequest(
        @NotBlank String customerId,
        @NotBlank String sku,
        @Min(1) int quantity
) {
}
```

```java
package com.example.order.api;

public record OrderResponse(Long id, String status) {
}
```

### 6.3 Repository

```java
package com.example.order.domain;

import org.springframework.data.jpa.repository.JpaRepository;

public interface OrderRepository extends JpaRepository<Order, Long> {
}
```

### 6.4 Service layer

```java
package com.example.order.application;

import com.example.order.api.CreateOrderRequest;
import com.example.order.api.OrderResponse;
import com.example.order.domain.Order;
import com.example.order.domain.OrderRepository;
import jakarta.transaction.Transactional;
import org.springframework.stereotype.Service;

@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    @Transactional
    public OrderResponse createOrder(CreateOrderRequest request) {
        Order order = new Order(
                request.customerId(),
                request.sku(),
                request.quantity()
        );

        orderRepository.save(order);
        return new OrderResponse(order.getId(), order.getStatus().name());
    }
}
```

### 6.5 Controller

```java
package com.example.order.api;

import com.example.order.application.OrderService;
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public OrderResponse create(@Valid @RequestBody CreateOrderRequest request) {
        return orderService.createOrder(request);
    }
}
```

### 6.6 Global exception handler

```java
package com.example.order.api;

import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail handleValidation(MethodArgumentNotValidException ex) {
        ProblemDetail detail = ProblemDetail.forStatus(HttpStatus.BAD_REQUEST);
        detail.setTitle("Validation failed");
        detail.setDetail(ex.getBindingResult().getErrorCount() + " validation error(s)");
        return detail;
    }
}
```

### 6.7 Interview takeaways from this small example

Mention these if asked to explain the code.

- The service owns its domain and persistence.
- Validation happens at the API boundary.
- Transactions are kept inside the service layer.
- DTOs protect the external contract from internal entity changes.
- `ProblemDetail` is a clean modern way to return errors.

## 7. Inter-service communication in modern Spring

This is a very common interview topic now.

### 7.1 `RestClient` for synchronous blocking calls

According to Spring Framework docs, `RestClient` is the synchronous fluent client, and `RestTemplate` is deprecated in favor of it.

```java
package com.example.order.client;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class ClientConfig {

    @Bean
    RestClient inventoryRestClient(RestClient.Builder builder) {
        return builder
                .baseUrl("http://inventory-service")
                .build();
    }
}
```

```java
package com.example.order.client;

import org.springframework.stereotype.Component;
import org.springframework.web.client.RestClient;

@Component
public class InventoryClient {

    private final RestClient restClient;

    public InventoryClient(RestClient inventoryRestClient) {
        this.restClient = inventoryRestClient;
    }

    public InventoryAvailability getAvailability(String sku) {
        return restClient.get()
                .uri("/api/inventory/{sku}", sku)
                .retrieve()
                .body(InventoryAvailability.class);
    }
}
```

```java
package com.example.order.client;

public record InventoryAvailability(String sku, int available, boolean reservable, String reason) {
}
```

When to use it:

- simple synchronous request-response
- blocking stack
- straightforward code
- teams not using reactive programming heavily

### 7.2 HTTP Service Client for declarative interfaces

Spring Framework also supports interface-based HTTP clients.

```java
package com.example.order.client;

import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.service.annotation.GetExchange;
import org.springframework.web.service.annotation.HttpExchange;

@HttpExchange("/api/inventory")
public interface InventoryHttpApi {

    @GetExchange("/{sku}")
    InventoryAvailability get(@PathVariable String sku);
}
```

```java
package com.example.order.client;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;
import org.springframework.web.client.support.RestClientAdapter;
import org.springframework.web.service.invoker.HttpServiceProxyFactory;

@Configuration
public class InventoryHttpApiConfig {

    @Bean
    InventoryHttpApi inventoryHttpApi(RestClient.Builder builder) {
        RestClient client = builder.baseUrl("http://inventory-service").build();
        HttpServiceProxyFactory factory = HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(client))
                .build();
        return factory.createClient(InventoryHttpApi.class);
    }
}
```

This gives you a type-safe, declarative client without reaching for Feign first.

### 7.3 Feign is still asked in interviews

You still need to know it.

```java
@FeignClient(name = "inventory-service")
public interface InventoryFeignClient {

    @GetMapping("/api/inventory/{sku}")
    InventoryAvailability get(@PathVariable String sku);
}
```

But there is an important modern note: Spring Cloud OpenFeign docs now describe the project as feature-complete and suggest migrating toward Spring HTTP Service Clients.

That means a strong answer is:

"I know Feign well and I can work with it, but for greenfield Spring work I would evaluate HTTP Service Clients first because they are the direction Spring is emphasizing."

### 7.4 `WebClient`

Use `WebClient` when:

- you are on a reactive stack
- you need streaming
- you need very high concurrency with non-blocking I/O
- you are already using Reactor end to end

Do not force reactive code into a mostly imperative application just because it sounds advanced.

### 7.5 Great interview comparison answer

- `RestClient`: best for simple blocking calls in modern Spring
- `WebClient`: non-blocking and reactive
- Feign: still common, but not the main forward-looking answer anymore
- HTTP Service Clients: declarative and modern, good for clear contracts

## 8. Messaging with Kafka

Messaging is important because microservices often need loose coupling.

### 8.1 Concepts you should know

- topic
- partition
- consumer group
- offset
- at-least-once delivery
- ordering per partition key
- schema evolution

### 8.2 Event model

```java
package com.example.order.events;

import java.time.Instant;
import java.util.UUID;

public record OrderCreatedEvent(
        UUID eventId,
        Long orderId,
        String customerId,
        String sku,
        int quantity,
        Instant occurredAt
) {
}
```

### 8.3 Producer example

```java
package com.example.order.events;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Component;

@Component
public class OrderEventPublisher {

    private final KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate;

    public OrderEventPublisher(KafkaTemplate<String, OrderCreatedEvent> kafkaTemplate) {
        this.kafkaTemplate = kafkaTemplate;
    }

    public void publish(OrderCreatedEvent event) {
        kafkaTemplate.send("orders.created", String.valueOf(event.orderId()), event);
    }
}
```

### 8.4 Consumer example

```java
package com.example.notification.messaging;

import com.example.order.events.OrderCreatedEvent;
import lombok.extern.slf4j.Slf4j;
import org.springframework.kafka.annotation.KafkaListener;
import org.springframework.stereotype.Component;

@Slf4j
@Component
public class NotificationListener {

    @KafkaListener(topics = "orders.created", groupId = "notification-service")
    public void onOrderCreated(OrderCreatedEvent event) {
        log.info("Sending notification for order {}", event.orderId());
    }
}
```

### 8.5 What to say in interviews

- Kafka gives you decoupling and asynchronous processing.
- Ordering is only guaranteed per partition, not globally across the topic.
- Consumers should be idempotent because duplicate delivery can happen.
- Mature systems usually use schema governance such as Avro or Protobuf plus a schema registry.

### 8.6 Common pitfall

Do not say "Kafka gives exactly-once everywhere" without qualification.

A better answer is:

"Exactly-once semantics depend on the full system design. In practice I design consumers to be idempotent and assume at-least-once delivery unless I have a very specific end-to-end guarantee."

## 9. Data consistency patterns

This is where many interviews become more interesting.

### 9.1 Why distributed transactions are hard

In a monolith, one ACID database transaction is often enough.

In microservices, a workflow may involve multiple services and multiple databases.

Examples:

- create order
- reserve inventory
- authorize payment
- send notification

Now you have to answer:

- What if payment succeeds but inventory fails?
- What if the event is published but the DB update fails?
- What if the consumer gets the same event twice?

### 9.2 Why 2PC is not the default answer

Two-phase commit sounds attractive in theory but is rarely the preferred answer in modern microservices because it creates tight coupling, coordination overhead, and reduced availability.

Better interview answer:

"I usually prefer local transactions plus sagas, outbox, and idempotency rather than distributed XA transactions across services."

### 9.3 Saga pattern

A saga is a sequence of local transactions coordinated either by events or by an orchestrator.

#### Choreography

Services react to events.

Example flow:

1. `order-service` creates order and emits `OrderCreated`
2. `inventory-service` reserves stock and emits `InventoryReserved`
3. `payment-service` charges payment and emits `PaymentAuthorized`
4. `order-service` marks order confirmed

Compensation example:

- if payment fails, emit `PaymentFailed`
- inventory releases reservation
- order is cancelled

#### Orchestration

A central coordinator drives the flow.

Use orchestration when:

- workflows are long
- error handling is complex
- you need explicit state transitions
- you want a clearer audit trail

### 9.4 Transactional outbox pattern

This is an excellent interview topic.

Problem:

- If you save data in the database and publish to Kafka in separate steps, you can end up with an inconsistent state.

Example failure:

1. order row saved
2. app crashes before Kafka publish
3. database says order exists, but other services never hear about it

Solution:

- write the business change and an outbox record in the same database transaction
- publish from the outbox later

### 9.5 Outbox entity example

```java
package com.example.order.outbox;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Lob;
import jakarta.persistence.Table;

import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "outbox_event")
public class OutboxEvent {

    @Id
    private UUID id;

    private String aggregateType;
    private String aggregateId;
    private String eventType;

    @Lob
    @Column(nullable = false)
    private String payload;

    private boolean published;
    private Instant createdAt;

    protected OutboxEvent() {
    }

    public OutboxEvent(String aggregateType, String aggregateId, String eventType, String payload) {
        this.id = UUID.randomUUID();
        this.aggregateType = aggregateType;
        this.aggregateId = aggregateId;
        this.eventType = eventType;
        this.payload = payload;
        this.published = false;
        this.createdAt = Instant.now();
    }

    public UUID getId() {
        return id;
    }

    public String getAggregateType() {
        return aggregateType;
    }

    public String getAggregateId() {
        return aggregateId;
    }

    public String getPayload() {
        return payload;
    }

    public boolean isPublished() {
        return published;
    }

    public void markPublished() {
        this.published = true;
    }
}
```

### 9.6 Write business row and outbox row in one transaction

```java
package com.example.order.application;

import com.example.order.api.CreateOrderRequest;
import com.example.order.api.OrderResponse;
import com.example.order.domain.Order;
import com.example.order.domain.OrderRepository;
import com.example.order.outbox.OutboxEvent;
import com.example.order.outbox.OutboxEventRepository;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import jakarta.transaction.Transactional;
import org.springframework.stereotype.Service;

@Service
public class OrderApplicationService {

    private final OrderRepository orderRepository;
    private final OutboxEventRepository outboxEventRepository;
    private final ObjectMapper objectMapper;

    public OrderApplicationService(
            OrderRepository orderRepository,
            OutboxEventRepository outboxEventRepository,
            ObjectMapper objectMapper
    ) {
        this.orderRepository = orderRepository;
        this.outboxEventRepository = outboxEventRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional
    public OrderResponse placeOrder(CreateOrderRequest request) throws JsonProcessingException {
        Order order = orderRepository.save(new Order(
                request.customerId(),
                request.sku(),
                request.quantity()
        ));

        String payload = objectMapper.writeValueAsString(new OrderPlacedPayload(order.getId(), order.getSku()));
        outboxEventRepository.save(new OutboxEvent("Order", String.valueOf(order.getId()), "OrderCreated", payload));

        return new OrderResponse(order.getId(), order.getStatus().name());
    }

    public record OrderPlacedPayload(Long orderId, String sku) {
    }
}
```

### 9.7 Polling publisher example

```java
package com.example.order.outbox;

import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Component
public class OutboxPublisher {

    private final OutboxEventRepository outboxEventRepository;
    private final KafkaTemplate<String, String> kafkaTemplate;

    public OutboxPublisher(OutboxEventRepository outboxEventRepository, KafkaTemplate<String, String> kafkaTemplate) {
        this.outboxEventRepository = outboxEventRepository;
        this.kafkaTemplate = kafkaTemplate;
    }

    @Scheduled(fixedDelay = 1000)
    @Transactional
    public void publishPendingEvents() {
        List<OutboxEvent> events = outboxEventRepository.findTop100ByPublishedFalseOrderByCreatedAtAsc();

        for (OutboxEvent event : events) {
            kafkaTemplate.send("outbox.event." + event.getAggregateType().toLowerCase(), event.getAggregateId(), event.getPayload());
            event.markPublished();
        }
    }
}
```

At scale, many teams replace polling with CDC using Debezium. That is a very good advanced point to mention.

### 9.8 Idempotent consumer

Because duplicate delivery can happen, consumers should safely ignore replays.

```java
package com.example.notification.messaging;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

import java.time.Instant;
import java.util.UUID;

@Entity
@Table(name = "processed_message")
public class ProcessedMessage {

    @Id
    private UUID messageId;
    private Instant processedAt;

    protected ProcessedMessage() {
    }

    public ProcessedMessage(UUID messageId) {
        this.messageId = messageId;
        this.processedAt = Instant.now();
    }
}
```

```java
@Transactional
public void handle(OrderCreatedEvent event) {
    if (processedMessageRepository.existsById(event.eventId())) {
        return;
    }

    emailSender.sendOrderEmail(event.orderId(), event.customerId());
    processedMessageRepository.save(new ProcessedMessage(event.eventId()));
}
```

### 9.9 Golden sentence for interviews

"In distributed systems I assume duplicate delivery, partial failure, and eventual consistency. I use local transactions, transactional outbox, sagas, and idempotent consumers to keep behavior reliable."

## 10. Resilience patterns with Resilience4j

Spring Cloud and Resilience4j are still strong interview topics.

### 10.1 What each pattern solves

- timeout: do not wait forever
- retry: handle transient failures
- circuit breaker: stop hammering a failing dependency
- bulkhead: isolate resources so one dependency does not consume everything
- rate limiter: protect the service from overload
- fallback: degrade gracefully

### 10.2 Important nuance

Do not blindly retry everything.

Good retry candidates:

- timeouts
- temporary network issues
- `503 Service Unavailable`

Bad retry candidates:

- validation failures
- duplicate writes without idempotency
- permanent business failures

### 10.3 Configuration example

```yaml
resilience4j:
  retry:
    instances:
      inventory:
        max-attempts: 3
        wait-duration: 200ms
  circuitbreaker:
    instances:
      inventory:
        sliding-window-size: 10
        minimum-number-of-calls: 5
        failure-rate-threshold: 50
        wait-duration-in-open-state: 10s
  timelimiter:
    instances:
      inventory:
        timeout-duration: 2s
```

### 10.4 Code example

```java
package com.example.order.client;

import io.github.resilience4j.circuitbreaker.annotation.CircuitBreaker;
import io.github.resilience4j.retry.annotation.Retry;
import org.springframework.stereotype.Service;

@Service
public class InventoryGateway {

    private final InventoryHttpApi inventoryHttpApi;

    public InventoryGateway(InventoryHttpApi inventoryHttpApi) {
        this.inventoryHttpApi = inventoryHttpApi;
    }

    @Retry(name = "inventory")
    @CircuitBreaker(name = "inventory", fallbackMethod = "fallback")
    public InventoryAvailability getAvailability(String sku) {
        return inventoryHttpApi.get(sku);
    }

    private InventoryAvailability fallback(String sku, Throwable throwable) {
        return new InventoryAvailability(sku, 0, false, "inventory-service-unavailable");
    }
}
```

### 10.5 Circuit breaker vs retry

This gets asked a lot.

- Retry assumes the failure may be temporary.
- Circuit breaker assumes the downstream system is unhealthy and stops repeated calls for a while.

Good spoken answer:

"I usually combine short timeouts with limited retries for transient failures, and a circuit breaker to avoid cascading failure when the dependency is truly unhealthy."

### 10.6 Bulkhead idea

If payment-service is slow, you do not want all web threads or all connection pool resources to get exhausted waiting on it.

Bulkheads can be:

- separate thread pools
- separate connection pools
- semaphore-based concurrency limits

## 11. Observability: logs, metrics, traces

In microservices, observability is not a bonus feature. It is how you survive production.

### 11.1 Three pillars

- logs: what happened
- metrics: how much/how often
- traces: where latency and failure happened across services

### 11.2 Actuator basics

Useful endpoints to know:

- `/actuator/health`
- `/actuator/health/liveness`
- `/actuator/health/readiness`
- `/actuator/metrics`
- `/actuator/prometheus`
- `/actuator/info`

### 11.3 Tracing starter in modern Spring Boot

Current Spring Boot tracing docs show `spring-boot-starter-opentelemetry` for OTLP-based tracing.

Example:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  tracing:
    sampling:
      probability: 1.0
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: http://otel-collector:4318/v1/traces
```

Use lower sampling in real production unless you intentionally want full capture.

### 11.4 Custom observation example

```java
package com.example.payment.application;

import io.micrometer.observation.Observation;
import io.micrometer.observation.ObservationRegistry;
import org.springframework.stereotype.Service;

@Service
public class PaymentService {

    private final ObservationRegistry observationRegistry;
    private final PaymentGateway paymentGateway;

    public PaymentService(ObservationRegistry observationRegistry, PaymentGateway paymentGateway) {
        this.observationRegistry = observationRegistry;
        this.paymentGateway = paymentGateway;
    }

    public PaymentResult authorize(ChargeRequest request) {
        Observation observation = Observation.start("payment.authorize", observationRegistry)
                .lowCardinalityKeyValue("provider", "demo-gateway");

        try (Observation.Scope scope = observation.openScope()) {
            return paymentGateway.authorize(request);
        } catch (RuntimeException ex) {
            observation.error(ex);
            throw ex;
        } finally {
            observation.stop();
        }
    }
}
```

### 11.5 Trace propagation tip that interviewers like

Spring Boot docs explicitly note that for automatic trace propagation over the network, you should use the auto-configured `RestTemplateBuilder`, `RestClient.Builder`, or `WebClient.Builder`. If you create the client manually, trace propagation may not happen automatically.

That is a very practical point and a good interview differentiator.

### 11.6 Correlation IDs

Correlation IDs help connect logs to traces. Spring Boot docs note that correlation IDs depend on context propagation.

A good production habit:

- include trace/span IDs in logs
- never log secrets
- avoid logging large payloads by default
- use structured JSON logs where possible

### 11.7 Key metrics to mention

- request rate
- p95 and p99 latency
- error rate
- JVM heap
- GC pauses
- database pool usage
- Kafka lag
- retry count
- circuit breaker state

## 12. Security for microservices

Security questions are common even in backend interviews.

### 12.1 Main layers

- external auth: who is the user?
- internal auth: which service is calling which service?
- transport security: is the connection encrypted?
- secret management: where are credentials stored?

### 12.2 JWT resource server example

```java
package com.example.order.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configurers.AbstractHttpConfigurer;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .csrf(AbstractHttpConfigurer::disable)
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health/**").permitAll()
                        .anyRequest().authenticated())
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
                .build();
    }
}
```

### 12.3 Service-to-service security

Common options:

- client credentials flow
- mTLS
- service mesh identity
- signed internal tokens

Good interview note:

"I do not automatically forward the end-user JWT to every downstream service unless the domain truly needs end-user identity propagation. Often an internal service identity is more appropriate."

### 12.4 Secrets

Store secrets in:

- Vault
- AWS Secrets Manager
- Kubernetes Secrets with proper access control
- cloud-native secret managers

Do not store passwords in source control.

## 13. Testing strategy

Microservices interviewers care about testing because distributed systems are easy to break.

### 13.1 Testing pyramid for microservices

- unit tests for business logic
- integration tests for DB, messaging, serialization, configuration
- contract tests for service interfaces
- end-to-end tests for a few critical flows only

### 13.2 Testcontainers example

Testcontainers is a strong answer because it proves you care about realistic integration tests.

```java
package com.example.order;

import com.example.order.domain.Order;
import com.example.order.domain.OrderRepository;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.containers.PostgreSQLContainer;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;

import static org.assertj.core.api.Assertions.assertThat;

@Testcontainers
@SpringBootTest
class OrderRepositoryIntegrationTest {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Autowired
    OrderRepository orderRepository;

    @Test
    void savesOrder() {
        Order order = orderRepository.save(new Order("cust-1", "sku-1", 2));
        assertThat(order.getId()).isNotNull();
    }
}
```

### 13.3 Why Testcontainers is good

- realistic dependencies
- clean repeatable environments
- better than "works on my machine"
- catches SQL, schema, driver, and container configuration issues early

### 13.4 Contract testing

Use contract tests when many clients depend on a service.

Two common approaches:

- provider-driven contracts
- consumer-driven contracts

Strong answer:

"For internal APIs with multiple consumers, I like contract tests so we catch API breaks before deployment instead of discovering them in shared environments."

## 14. Deployment and operations

A good microservices answer is incomplete without production thinking.

### 14.1 Simple Dockerfile

```dockerfile
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/order-service.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75.0", "-jar", "/app/app.jar"]
```

For Spring Boot, buildpacks are also a strong answer if your platform supports them.

### 14.2 Kubernetes probes

Kubernetes docs distinguish three probe types.

- startup probe: app has started initialization successfully
- liveness probe: app is not deadlocked or permanently unhealthy
- readiness probe: app is ready to accept traffic

Spring Boot also has built-in availability support and exposes liveness/readiness groups through Actuator.

### 14.3 Deployment example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: your-registry/order-service:1.0.0
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /actuator/health/readiness
              port: 8080
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /actuator/health/liveness
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 10
          startupProbe:
            httpGet:
              path: /actuator/health
              port: 8080
            failureThreshold: 30
            periodSeconds: 5
          resources:
            requests:
              cpu: "250m"
              memory: "512Mi"
            limits:
              cpu: "1000m"
              memory: "1024Mi"
```

### 14.4 Important readiness/liveness nuance

Spring Boot docs explicitly warn that liveness should not depend on external systems because that can cause cascading restarts. Readiness can consider external dependencies more carefully because it controls traffic routing, not restarts.

That is a very strong interview point.

### 14.5 Graceful shutdown

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

You should also think about:

- finishing in-flight requests
- stopping message consumers cleanly
- draining load balancer traffic
- committing offsets safely

## 15. Interesting advanced topics that help you stand out

### 15.1 Virtual threads

Oracle docs describe virtual threads as lightweight threads suited for high-throughput applications that spend a lot of time waiting on I/O.

Key points:

- They improve scale and throughput, not raw CPU speed.
- They are great for thread-per-request style with blocking I/O.
- They are not magic for CPU-bound workloads.
- Watch out for pinning, especially around `synchronized` and native calls.

Spring Boot 3.2+ introduced property-based support in its docs:

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

Excellent interview answer:

"If the service uses blocking I/O and Java 21, I would evaluate virtual threads because they let me keep simple imperative code while scaling concurrency better. I would still watch DB connection pools, pinning, and downstream bottlenecks."

### 15.2 Native images

Pros:

- lower startup time
- lower memory footprint
- good for scale-to-zero or short-lived workloads

Cons:

- more complex build pipeline
- more framework compatibility concerns
- harder debugging in some cases

Good answer:

"I use native images when startup and memory matter enough to justify build and operability complexity."

### 15.3 gRPC vs REST

REST:

- human readable
- browser friendly
- great for public APIs
- strong ecosystem and debugging simplicity

gRPC:

- binary protocol over HTTP/2
- strong typed contracts with Protobuf
- efficient for internal service-to-service calls
- better for low-latency internal RPC in some cases

A mature answer is not "gRPC is always better".

### 15.4 API gateway vs service mesh

- API gateway handles north-south traffic
- service mesh focuses on east-west traffic between services

Gateway examples:

- auth at the edge
- rate limiting
- routing
- request shaping

Mesh examples:

- mTLS between services
- retries and traffic policies
- telemetry

### 15.5 CQRS and event sourcing

These are interesting, but do not oversell them.

Use when:

- write model and read model are very different
- audit history matters a lot
- domain events are first-class

Do not use just to sound advanced.

### 15.6 Schema evolution

If you publish events, contracts matter.

Rules of thumb:

- prefer additive changes
- avoid renaming/removing fields casually
- use versioned contracts if needed
- document compatibility rules

### 15.7 Platform-native discovery on Kubernetes

A strong modern answer is:

"If I am running on Kubernetes, I first evaluate native Services and DNS for discovery. I do not automatically add Eureka unless the platform constraints justify it."

## 16. Common interview questions with model answers

### 1. What is the difference between a monolith and microservices?

A monolith is a single deployable unit, while microservices split business capabilities into independently deployable services. Microservices improve team autonomy and scaling, but they add network, consistency, observability, and deployment complexity.

### 2. Why do microservices usually own their own database?

Because shared databases create tight coupling at the schema level. Database-per-service allows independent schema evolution, clearer ownership, and better separation of business rules.

### 3. Why not split everything into microservices immediately?

Because operational complexity is real. If the team is small or boundaries are unclear, a modular monolith is usually cheaper and safer.

### 4. What is eventual consistency?

It means different services may not reflect the same state at the exact same moment, but the system converges over time. This is common when workflows are coordinated asynchronously through events.

### 5. What is the saga pattern?

A saga is a sequence of local transactions across services with compensating actions when a step fails. It avoids distributed XA-style transactions while still coordinating a business workflow.

### 6. What is the transactional outbox pattern?

It solves the dual-write problem by saving the business change and event record in the same database transaction, then publishing from the outbox later. This keeps the database state and event stream aligned more reliably.

### 7. What is idempotency?

Idempotency means repeating the same operation does not change the final result beyond the first successful execution. It is essential for retries and duplicate message handling.

### 8. Retry vs circuit breaker?

Retry handles transient failures. Circuit breaker prevents repeated calls to an already unhealthy dependency and protects the rest of the system.

### 9. How do you avoid cascading failure?

Use timeouts, retries with limits, circuit breakers, bulkheads, backpressure, fallbacks, and proper load shedding. Also avoid tying liveness to shared external dependencies.

### 10. How do you trace a request across services?

Use distributed tracing with OpenTelemetry or Micrometer Tracing, propagate trace context through HTTP and messaging, and ensure logs include correlation data like trace/span IDs.

### 11. What is an API gateway?

It is the entry point for client traffic into your platform. It typically handles authentication, routing, rate limiting, and other cross-cutting concerns.

### 12. When would you use messaging instead of REST?

When you want loose coupling, fan-out, buffering, asynchronous workflows, or better tolerance of downstream unavailability. REST is better when the caller needs an immediate answer.

### 13. What are the downsides of messaging?

More operational complexity, harder debugging, eventual consistency, ordering challenges, and schema governance problems if contracts are unmanaged.

### 14. How do you secure service-to-service communication?

Typically with mTLS, service identities, client credentials, or signed internal tokens. I also store secrets in a secure manager instead of source control.

### 15. How do you test microservices well?

I combine unit tests, integration tests with Testcontainers, contract tests for service APIs, and a small number of end-to-end tests for critical paths.

### 16. What is the difference between readiness and liveness?

Readiness controls whether traffic should be routed to the instance. Liveness determines whether the process should be restarted because it cannot recover.

### 17. What is optimistic locking?

It detects concurrent modifications using a version field such as `@Version`. It is useful when conflicts are possible but not constant.

### 18. REST vs gRPC?

REST is simpler and more ecosystem-friendly, especially for external APIs. gRPC is better for strongly typed internal RPC and can be more efficient over HTTP/2.

### 19. WebClient vs RestClient?

`RestClient` is the modern blocking fluent client. `WebClient` is the reactive non-blocking client and is better when the whole pipeline benefits from non-blocking I/O.

### 20. How would you migrate from monolith to microservices?

I would first modularize the monolith, identify clear bounded contexts, extract one service at a time around high-value seams, and add observability and CI/CD early so the platform is ready before the split becomes large.

## 17. Common mistakes to avoid in interviews

- Saying microservices are always better than monoliths
- Ignoring operational complexity
- Forgetting database ownership
- Using retry as the answer to every failure
- Not mentioning idempotency with messaging
- Saying Kafka gives global ordering
- Treating liveness and readiness as the same thing
- Forgetting observability
- Designing synchronous calls for every interaction
- Sharing entity classes across service boundaries
- Returning internal database schema directly as API contract
- Forwarding user tokens everywhere without reasoning about trust boundaries

## 18. 15-minute rapid revision checklist

If you have only 15 minutes before the interview, revise this list.

### Must-know concepts

- bounded context
- database per service
- API gateway
- service discovery
- synchronous vs asynchronous communication
- saga
- outbox pattern
- idempotency
- circuit breaker
- observability
- readiness vs liveness
- contract testing

### Must-know modern Java/Spring talking points

- Java 21 virtual threads
- `RestClient`
- HTTP Service Clients
- Feign is common, but feature-complete
- OpenTelemetry for tracing
- Testcontainers for integration tests

### Must-know production points

- timeouts first
- limited retries
- circuit breakers
- trace propagation
- structured logging
- graceful shutdown
- resource limits

## 19. Practice prompts

Use these to practice speaking answers out loud.

### Prompt 1

Design an order placement flow for an e-commerce app using Java microservices.

What you should cover:

- order, inventory, payment, notification
- sync vs async boundaries
- saga or orchestration
- outbox pattern
- idempotent consumers
- tracing and metrics

### Prompt 2

A downstream payment service is slow and causing your order API to time out. What do you do?

What you should cover:

- timeout
- retry only when safe
- circuit breaker
- bulkhead
- fallback
- observability and dashboards
- probe behavior

### Prompt 3

Your Kafka consumer processed the same message twice and charged the user twice. How do you fix the design?

What you should cover:

- idempotency key
- processed-message table
- unique constraints
- transaction boundaries
- payment provider idempotency support

## 20. Final summary answer you can reuse

If the interviewer asks for your overall approach, this is a strong balanced answer:

"I treat microservices as a business-boundary decision, not just a deployment style. I prefer clear bounded contexts, database-per-service, and a mix of synchronous and asynchronous communication depending on the use case. For reliability I use timeouts, retries, circuit breakers, idempotency, sagas, and the transactional outbox pattern. For operations I consider tracing, metrics, structured logging, readiness/liveness probes, security, and realistic integration testing with Testcontainers. If the team or platform is not ready for that complexity, I would start with a modular monolith first."

## 21. Source-backed references and current notes

These were used to keep the guide current.

- Spring Boot reference, current docs showing `Spring Boot 4.0.5`: [https://docs.spring.io/spring-boot/reference/](https://docs.spring.io/spring-boot/reference/)
- Spring Boot application availability and liveness/readiness guidance: [https://docs.spring.io/spring-boot/reference/features/spring-application.html](https://docs.spring.io/spring-boot/reference/features/spring-application.html)
- Spring Boot tracing and OpenTelemetry starter guidance: [https://docs.spring.io/spring-boot/reference/actuator/tracing.html](https://docs.spring.io/spring-boot/reference/actuator/tracing.html)
- Spring Framework REST clients, including `RestClient`, `RestTemplate`, and HTTP Service Clients: [https://docs.spring.io/spring-framework/reference/integration/rest-clients.html](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- Spring Cloud overview and common distributed-system patterns: [https://docs.spring.io/spring-cloud/docs/current/reference/htmlsingle/](https://docs.spring.io/spring-cloud/docs/current/reference/htmlsingle/)
- Spring Cloud OpenFeign docs noting the project is feature-complete and suggesting migration to HTTP Service Clients: [https://docs.spring.io/spring-cloud-openfeign/reference/spring-cloud-openfeign.html](https://docs.spring.io/spring-cloud-openfeign/reference/spring-cloud-openfeign.html)
- Spring Cloud Gateway overview: [https://spring.io/projects/spring-cloud-gateway/](https://spring.io/projects/spring-cloud-gateway/)
- Micrometer Observation components: [https://docs.micrometer.io/micrometer/reference/observation/components.html](https://docs.micrometer.io/micrometer/reference/observation/components.html)
- OpenTelemetry Java docs: [https://opentelemetry.io/docs/languages/java/](https://opentelemetry.io/docs/languages/java/)
- Testcontainers for Java docs and current version page: [https://java.testcontainers.org/](https://java.testcontainers.org/)
- Kubernetes liveness, readiness, and startup probes: [https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- Oracle virtual threads guide: [https://docs.oracle.com/en/java/javase/22/core/virtual-threads.html](https://docs.oracle.com/en/java/javase/22/core/virtual-threads.html)
- Debezium outbox event router and outbox pattern guidance: [https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)

