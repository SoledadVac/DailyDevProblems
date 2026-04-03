---
name: spring-boot-crud-patterns
description: "Generate entity classes, mapper interfaces, service layers, REST controllers, and DTO mappings for Spring Boot 3 services with MyBatis-Plus and feature-focused architecture; apply when scaffolding CRUD endpoints, modeling aggregates, or building persistence layers for REST APIs."
allowed-tools: Read, Write, Bash
---

# Spring Boot CRUD Patterns

Deliver feature-aligned CRUD services that separate domain, application, presentation, and infrastructure layers while preserving Spring Boot 3.5+ conventions. Use when implementing database-backed REST endpoints with MyBatis-Plus.

## When to Use

- Implement REST endpoints for create/read/update/delete workflows backed by MyBatis-Plus.
- Scaffold feature packages following DDD-inspired architecture with aggregates and repositories.
- Introduce DTO records, request validation, and controller mappings.
- Diagnose CRUD regressions, repository contracts, or transaction boundaries.

## Prerequisites

- Java 17+ project with Spring Boot 3.5.x, `spring-boot-starter-web`, and `mybatis-plus-boot-starter`.
- Constructor injection enabled (Lombok `@RequiredArgsConstructor` or explicit constructors).
- Access to a relational database (Testcontainers recommended for integration tests).

## Quickstart Workflow

1. **Establish Feature Structure** — Create `feature/<name>/` directories for `domain`, `application`, `presentation`, and `infrastructure`.
2. **Model the Aggregate** — Define domain entities with factory methods; capture invariants in domain methods.
   ```java
   public class Product {
       private String id;
       private String name;
       private BigDecimal price;

       public static Product create(String name, BigDecimal price) {
           if (price.compareTo(BigDecimal.ZERO) <= 0) throw new IllegalArgumentException("Price must be positive");
           Product p = new Product();
           p.id = UUID.randomUUID().toString();
           p.name = name;
           p.price = price;
           return p;
       }
   }
   ```
   Checkpoint: compile with `mvn compile` to verify domain model.
3. **Expose Domain Ports** — Declare repository interfaces in `domain/repository`.
   ```java
   public interface ProductRepository {
       Product save(Product product);
       Optional<Product> findById(String id);
       Page<Product> findAll(int page, int size);
   }
   ```
4. **Provide Infrastructure Adapter** — Implement adapters in `infrastructure/persistence` that map domain models to MyBatis-Plus entities.
   ```java
   @Repository
   @RequiredArgsConstructor
   public class ProductRepositoryImpl implements ProductRepository {
       private final ProductMapper mapper;

       @Override
       public Product save(Product product) {
           ProductEntity entity = toEntity(product);
           mapper.insert(entity);
           return toDomain(entity);
       }
   }
   ```
   Checkpoint: run `mvn test -pl feature-module` to verify adapter wiring.
5. **Implement Application Services** — Create transactional use cases under `application/service`.
   ```java
   @Service
   @RequiredArgsConstructor
   public class ProductService {
       private final ProductRepository productRepository;

       @Transactional
       public ProductResponse create(CreateProductRequest request) {
           Product product = Product.create(request.name(), request.price());
           return ProductResponse.from(productRepository.save(product));
       }
   }
   ```
6. **Publish REST Controllers** — Map DTO records under `presentation/rest` with proper status codes.
   ```java
   @RestController
   @RequestMapping("/api/products")
   @RequiredArgsConstructor
   public class ProductController {
       private final ProductService productService;

       @PostMapping
       public ResponseEntity<ProductResponse> create(@Valid @RequestBody CreateProductRequest request) {
           return ResponseEntity.status(HttpStatus.CREATED).body(productService.create(request));
       }

       @GetMapping("/{id}")
       public ResponseEntity<ProductResponse> findById(@PathVariable String id) {
           return ResponseEntity.ok(productService.findById(id));
       }
   }
   ```
7. **Validate with Tests** — Run unit tests for domain logic and integration tests with Testcontainers.
   ```bash
   mvn test    # Unit tests for domain logic
   mvn verify  # Integration tests with Testcontainers
   ```

## Implementation Patterns

### Domain Layer
- Define immutable aggregates with factory methods (`Product.create`) to centralize invariants.
- Use value objects (`Money`, `Stock`) for type safety.
- Keep domain objects framework-free; avoid persistence annotations in the domain package.

### Presentation Layer
- Return `ResponseEntity` with codes: `201 Created` on POST, `200 OK` on GET/PUT, `204 No Content` on DELETE.
- Apply `@Valid` on request DTOs and handle errors with `@ControllerAdvice`.

## Constraints

- Never expose persistence entities directly in controllers; use DTO records at API boundaries.
- Do not mix field and constructor injection; maintain immutability for testing.
- Keep business logic in domain/application layers, not in controllers or repository adapters.
- Ensure migrations (Liquibase/Flyway) mirror aggregate evolution before deploying schema changes.

## References

- [HTTP method matrix, annotation catalog, DTO patterns](references/crud-reference.md)
- [Progressive examples from starter to advanced feature implementation](references/examples-product-feature.md)
- [Spring Boot reference documentation excerpts](references/spring-official-docs.md)
- [Python generator for CRUD scaffolding](scripts/generate_crud_boilerplate.py) — Usage: `python scripts/generate_crud_boilerplate.py --spec entity.json --package com.example.product --output ./generated`
- [Generator usage guide](references/generator-usage.md)
