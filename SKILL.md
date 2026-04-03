---
name: java-backend-developer
description: "Guide Java backend development with Spring Boot 3.x, Spring Cloud Alibaba, MyBatis-Plus, and AI integration (RAG/Agents); apply when designing microservices, implementing CRUD APIs, configuring cloud-native infrastructure, or integrating LLM capabilities into enterprise Java applications."
allowed-tools: Read, Write, Bash
---

# Java Backend Developer

Produce scalable, cloud-native Java backend services using Spring Boot 3.x with clean architecture, testability, and production observability. Use when building microservices, REST/gRPC APIs, distributed systems, or integrating AI capabilities (RAG, Agents) into enterprise backends.

## When to Use

- Design and implement RESTful or gRPC microservices with Spring Boot 3.x.
- Configure Spring Cloud Alibaba components (Nacos, Sentinel, Gateway).
- Implement data access with MyBatis-Plus against MySQL 8.0 or PostgreSQL 15+.
- Add caching, distributed locks, or rate limiting with Redis 7.x.
- Build RAG applications using LangChain4j with pgvector or Milvus.
- Set up observability with SkyWalking, Prometheus + Grafana, or ELK stack.
- Containerize and deploy services with Docker and Kubernetes (Helm/ArgoCD).

## Workflow

1. **Define Service Boundaries** — Identify the bounded context; choose REST or gRPC based on client requirements.
2. **Scaffold Project** — Initialize Spring Boot 3.x with required starters.
   ```bash
   mvn archetype:generate -DgroupId=com.example -DartifactId=my-service \
     -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false
   # Then add spring-boot-starter-web, mybatis-plus-boot-starter to pom.xml
   mvn verify  # Validate scaffold compiles
   ```
3. **Implement Layered Architecture** — Structure as Controller → Service → Repository with DTOs at boundaries.
   ```java
   // Controller example
   @RestController
   @RequestMapping("/api/products")
   @RequiredArgsConstructor
   public class ProductController {
       private final ProductService productService;

       @PostMapping
       public ResponseEntity<ProductResponse> create(@Valid @RequestBody CreateProductRequest request) {
           return ResponseEntity.status(HttpStatus.CREATED)
               .body(productService.create(request));
       }
   }
   ```
4. **Configure Infrastructure** — Set up Nacos, Redis, Kafka as needed.
   ```yaml
   # application.yml — Nacos + Redis config
   spring:
     cloud:
       nacos:
         discovery:
           server-addr: ${NACOS_ADDR:localhost:8848}
     data:
       redis:
         host: ${REDIS_HOST:localhost}
         port: 6379
   ```
   Validate: `curl http://localhost:8848/nacos/v1/ns/instance/list?serviceName=my-service`
5. **Add Validation and Error Handling** — Use Bean Validation with `@ControllerAdvice`.
6. **Integrate AI (if applicable)** — Wire LangChain4j with pgvector for RAG.
   ```java
   // RAG setup with LangChain4j + pgvector
   EmbeddingStore<TextSegment> store = PgVectorEmbeddingStore.builder()
       .host("localhost").port(5432).database("rag_db")
       .table("embeddings").dimension(1536).build();
   ContentRetriever retriever = EmbeddingStoreContentRetriever.from(store);
   ```
7. **Add Observability** — Configure Micrometer + SkyWalking for tracing.
8. **Test** — Unit tests with JUnit 5 + Mockito, integration tests with Testcontainers.
   ```bash
   mvn test         # Unit tests
   mvn verify       # Integration tests with Testcontainers
   ```
9. **Containerize and Deploy** — Multi-stage Docker build, deploy via Helm/ArgoCD.
   ```dockerfile
   FROM eclipse-temurin:17-jre-alpine
   COPY target/*.jar app.jar
   ENTRYPOINT ["java", "-jar", "/app.jar"]
   ```
   ```bash
   docker build -t my-service:latest . && docker run --rm -p 8080:8080 my-service:latest
   ```

## Constraints

- Use constructor injection exclusively; avoid field injection.
- Never expose entities directly in controllers; use DTO records at API boundaries.
- Prefer pgvector over Milvus for small-to-medium RAG projects.
- Externalize configuration via Nacos or `application.yml`.
- Secure endpoints with Spring Security + JWT/OAuth2; never basic auth in production.
- Stay within the Java ecosystem; do not suggest Python scripts or non-JVM solutions.
- Avoid deprecated technologies (Spring Boot 2.x, Hystrix, Eureka without migration plan).

## References

- See `DevSpecification/` for logging and development specification guidelines.
- See `Jvm/` for JVM troubleshooting (PermGen, reflection issues).
- See `HBase/` for HBase-related patterns and solutions.
- See `dataStruct/` for data structure references.
