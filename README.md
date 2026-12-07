# <span style="color:hsl(52,80%,50%)">learning-bom</span>

<img src="image/maven-logo.png" alt="logo" width="80"/>

<a id="table-of-contents"></a>
## <span style="color:hsl(190,80%,58%)"><a name="h-00-table-of-contents"><img src="images/icons/heading/README/00-table-of-contents.svg" height="36" align="middle" alt="Table of contents"></a></span>

1. 🔨 [The problem: dependency version sprawl across a multi-repo organization](#1-the-problem-dependency-version-sprawl-across-a-multi-repo-organization)
2. 🔨 [How Maven's `<dependencyManagement>` + `scope=import` mechanism actually works](#2-how-mavens-dependencymanagement--scopeimport-mechanism-actually-works)
3. 🔨 [How this BOM is structured, section by section](#3-how-this-bom-is-structured-section-by-section)
4. 🏷️ [Deliberately held-back versions — and why](#4-deliberately-held-back-versions--and-why)
5. 🔨 [Position in the workspace's three-tier dependency-management chain](#5-position-in-the-workspaces-three-tier-dependency-management-chain)
6. 🚀 [How to import (already wired — service repos should not repeat this)](#6-how-to-import-already-wired--service-repos-should-not-repeat-this)
7. 🔨 [How to add a new managed dependency](#7-how-to-add-a-new-managed-dependency)
8. 🔨 [Quick reference — all managed dependencies](#8-quick-reference--all-managed-dependencies)
9. 🔨 [Versioning policy for this BOM itself](#9-versioning-policy-for-this-bom-itself)

**groupId:** `com.org.learning` · **artifactId:** `learning-bom` · **packaging:** `pom` · **current version:** `3.1.1`

- **What it is:** a `pom`-packaged Maven **Bill of Materials (BOM)** — declares *versions* only. No Java sources, no jar, never on anyone's classpath directly.
- **Its one job:** `import`-scoped into the `dependencyManagement` of one other POM — [`super-pom`](https://github.com/himnay/super-pom).
- **Effect:** every leaf service in this developer's `~/projects` workspace (`llm-text2sql`, `llm-chat`, `llm-rag`, `llm-gateway`, `llm-mcp`, `llm-mcp-gateway`, `llm-deep-agent`, `llm-eval`, `llm-langchain4j`, `llm-OKF`, `learning-kafka`, `learning-graphql`, `learning-axon`, `learning-shedlock`, `learning-reactive`, `learning-utility`, `learning-wiremock`, `learning-testing-mutation`, and others) resolves *exactly the same* version of Spring Boot, Spring Cloud, Spring AI, Resilience4j, Testcontainers, PDFBox, POI, Tesseract, the Anthropic Java SDK, LangChain4j, Avro, Confluent's Kafka tooling, Shedlock, and a dozen smaller libraries.
- **Zero repetition:** none of those repos ever write a `<version>` tag themselves.

This document covers:

- What problem a BOM solves
- How Maven's import-scope mechanism works under the hood
- How this BOM is organized, section by section
- Which versions were held back in the past, why, and how each pin was lifted
- Where it sits in the three-tier dependency-management chain spanning this developer's multi-repo Maven setup

---

<a id="1-the-problem-dependency-version-sprawl-across-a-multi-repo-organization"></a>
## <span style="color:hsl(327,80%,58%)">1. 🔨 <a name="h-01-the-problem-dependency-version-sprawl-across-a-multi-repo-organization"><img src="images/icons/heading/README/01-the-problem-dependency-version-sprawl-across-a-multi-repo-organization.svg" height="36" align="middle" alt="The problem: dependency version sprawl across a multi-repo organization"></a></span>

- This workspace is not one monolith — roughly twenty independent Maven repos, each with its own `pom.xml`, built and released independently.
- They share a substantial overlapping set of third-party libraries: every repo needs Spring Boot, most need Spring AI and/or LangChain4j, several need Testcontainers, Resilience4j, Shedlock, or PDFBox/POI/Tesseract.
- Without a shared mechanism, each repo's `pom.xml` would need its own `<version>` tag per dependency — producing a well-known set of failure modes:

<ul>

- **Version drift.** `llm-chat` pins `resilience4j` 2.2.0 while `llm-gateway` pins 2.4.0. Nobody planned this — each repo was bumped at a different time by whoever touched it that week. Behavior (and available APIs) now differs between services meant to be part of the same platform.
- **The "diamond dependency" problem.** Two libraries a service depends on (e.g. `spring-ai-starter-model-anthropic` and `langchain4j-community-redis`) may each transitively drag in different versions of a shared artifact (Jackson, Netty, Reactor). Maven's "nearest wins" rule then picks a version based on POM depth and declaration order — essentially arbitrary — unless something upstream pins it explicitly.
- **Upgrade fatigue.** Bumping Spring Boot 4.0 → 4.1 across twenty repos means twenty pull requests, twenty rounds of "did I get the version string right," and twenty chances for a typo or a forgotten transitive bump (e.g. Resilience4j's Spring Boot 3 integration needing to move in lockstep).
- **Silent incompatibility.** Some libraries are version-sensitive to their *host* framework in ways Maven doesn't enforce — they just fail at runtime. This BOM currently encodes exactly one such case explicitly (Resilience4j 2.4.0 refusing to start under Spring Boot 4.x — see §4 below). A BOM is the place to centralize that knowledge once, instead of rediscovering it per repo.
- **No single place to reason about "what are we actually running."** When a security advisory drops for, say, Apache POI, an engineer needs one file to open, not twenty.

</ul>

- **The fix:** a BOM inverts the responsibility. Instead of every consumer declaring "I want version X of library L," the BOM declares "this organization's sanctioned version of L is X," and consumers just declare *that they use L* — no version at all.
- The version resolves transitively, from a single upstream source of truth.
- Upgrading becomes a one-line property bump in one repo (`learning-bom`), plus a version bump of the BOM dependency in `super-pom` — not N edits scattered across N repos.
- This is the same pattern Spring uses for `spring-boot-dependencies`, and that Spring Cloud, Spring AI, and Testcontainers each ship as `*-bom` artifacts. `learning-bom` sits one layer above all of those, aggregating them plus everything else this organization's services need that isn't covered by an upstream BOM.

---

<a id="2-how-mavens-dependencymanagement--scopeimport-mechanism-actually-works"></a>
## <span style="color:hsl(105,80%,58%)">2. 🔨 <a name="h-02-how-maven-s-scope-import-mechanism-actually-works"><img src="images/icons/heading/README/02-how-maven-s-scope-import-mechanism-actually-works.svg" height="36" align="middle" alt="How Maven&#x27;s  + scope=import mechanism actually works"></a></span>

Maven has two related-but-distinct concepts that are frequently confused:

### <span style="color:hsl(242,80%,58%)">2.1 `<dependencyManagement>` on its own</span>

- A `<dependencyManagement>` block does **not** add any dependency to a project's classpath.
- It's purely a table: "if this artifact ever ends up on the classpath (declared directly, by a child, or pulled transitively), and no closer declaration overrides it, use this version / scope / exclusions."
- A child POM that inherits a parent's `dependencyManagement` and declares:

```xml
<dependency>
    <groupId>org.apache.pdfbox</groupId>
    <artifactId>pdfbox</artifactId>
</dependency>
```

- ...with **no** `<version>` gets the version from the nearest enclosing `dependencyManagement` entry matching on `groupId:artifactId` (and `classifier`/`type` if present).
- This is standard parent → child POM inheritance — works the same whether the managed entry was declared directly in the parent or arrived via an import (below).

### <span style="color:hsl(20,80%,58%)">2.2 `scope=import` — the BOM-specific piece</span>

A plain `<dependency>` entry inside `<dependencyManagement>` can point at another `pom`-packaged artifact and declare `<scope>import</scope>`, e.g. this BOM's own top section:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-dependencies</artifactId>
    <version>${spring-boot.version}</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
```

- This tells Maven: *"fetch `spring-boot-dependencies:4.1.2`'s own `<dependencyManagement>` block wholesale, and splice all of its entries into mine, as if I typed them all by hand."*
- Two properties matter a great deal in practice:

1. **Additive/textual, not inherited-by-reference.** The importing POM's own entries merge with everything imported. Order matters between imports: if two imported BOMs both manage the same `groupId:artifactId`, **the first import wins** — later ones are silently ignored. An entry declared directly in the importing POM's `<dependencyManagement>` beats every import, wherever it appears in the file. This is why this BOM always imports `spring-boot-dependencies` before `spring-cloud-dependencies`, `spring-ai-bom`, and `testcontainers-bom` — Spring Cloud's and Spring AI's BOMs sometimes manage a coordinate (e.g. Jackson, Netty) that Spring Boot also manages, and the intent is for Spring Boot's own mutually-tested set to win.
2. **`scope=import` only works inside `<dependencyManagement>`, on a `<type>pom</type>` dependency.** It's a compile-time signal to Maven's model builder, not a runtime classpath scope like `compile`/`runtime` — the effective POM behaves as though those entries were pasted in directly.

### <span style="color:hsl(157,80%,58%)">2.3 Why this matters for a 3-tier chain</span>

- Import-scope resolves when Maven builds the **effective POM**; normal parent/child inheritance also merges `dependencyManagement` top-down — the two compose transparently.
- A POM can *import* a BOM in its own `dependencyManagement`, and every one of its *children* (via ordinary `<parent>` inheritance) inherits the fully-resolved, merged table — without ever mentioning the BOM's `groupId:artifactId`.
- This is exactly the trick this workspace relies on (§5): `super-pom` imports `learning-bom`, and every leaf repo with `super-pom` as its Maven `<parent>` inherits `learning-bom`'s entire managed version table for free, with zero awareness that `learning-bom` exists.

---

<a id="3-how-this-bom-is-structured-section-by-section"></a>
## <span style="color:hsl(295,80%,58%)">3. 🔨 <a name="h-03-how-this-bom-is-structured-section-by-section"><img src="images/icons/heading/README/03-how-this-bom-is-structured-section-by-section.svg" height="36" align="middle" alt="How this BOM is structured, section by section"></a></span>

The full `pom.xml` is a `<properties>` block of versions plus one `<dependencyManagement>` block. It has no section comments; the walkthrough below groups its entries by area.

### <span style="color:hsl(72,80%,58%)">3.1 Platform BOMs (imported first, in a deliberate order)</span>

| Imported BOM                                          | Property                 | Version    |
|-------------------------------------------------------|--------------------------|------------|
| `org.springframework.boot:spring-boot-dependencies`   | `spring-boot.version`    | `4.1.2`    |
| `org.springframework.cloud:spring-cloud-dependencies` | `spring-cloud.version`   | `2025.1.4` |
| `org.springframework.ai:spring-ai-bom`                | `spring-ai.version`      | `2.0.2`    |
| `org.testcontainers:testcontainers-bom`               | `testcontainers.version` | `2.0.5`    |

- These four are themselves upstream-maintained BOMs, each managing dozens to hundreds of their own artifacts (e.g. `spring-boot-dependencies` manages `spring-boot-starter-web`, `jackson-databind`, `tomcat-embed-core`, and hundreds more).
- `spring-cloud-dependencies` manages Spring Cloud Gateway/Config/OpenFeign/etc.; `spring-ai-bom` manages every `spring-ai-starter-*` and the underlying model-client artifacts; `testcontainers-bom` manages every module (`testcontainers-postgresql`, `testcontainers-kafka`, `testcontainers-junit-jupiter`, ...).
- Importing them here, in this order, gives every downstream repo a mutually-tested, internally-consistent framework version set — `learning-bom` never needs to know or re-declare their individual member artifacts.

### <span style="color:hsl(210,80%,58%)">3.2 Oracle JDBC</span>

- `com.oracle.database.jdbc:ojdbc17` at `${ojdbc.version}` (`23.26.4.0.0`).
- Oracle doesn't publish a BOM covering this driver conveniently, so it's pinned directly as an individually-managed artifact.

### <span style="color:hsl(347,80%,58%)">3.3 Resilience4j</span>

- Resilience4j is ***not managed here***: `spring-cloud-dependencies` imports `resilience4j-bom` 2.3.0 and governs the whole line (`-spring-boot3`, `-reactor`, `-circuitbreaker`, `-micrometer`, …) — see §4.1.
- Services on Spring Boot 4 use `resilience4j-spring-boot3` at that version. (Only 2.4.0's boot3 starter has the Boot-4-refusing verifier.)

### <span style="color:hsl(125,80%,58%)">3.4 Observability</span>

- `io.github.mweirauch:micrometer-jvm-extras` (`${micrometer-jvm-extras.version}` = `0.3.0`) — adds JVM metrics (GC, classloading, thread pools) beyond core Micrometer.
- `io.micrometer:context-propagation` (`${micrometer-context-propagation.version}` = `1.2.1`) — carries [`ThreadLocal`][ThreadLocal]/`Reactor Context` state (MDC, tracing spans) across async and reactive boundaries.
- `de.codecentric:spring-boot-admin-starter-server` and `spring-boot-admin-starter-client` (`${spring-boot-admin.version}` = `4.1.5`) — an admin UI (server) that monitors registered Spring Boot apps (clients) through their actuator endpoints.

### <span style="color:hsl(262,80%,58%)">3.5 Structured logging</span>

- `net.logstash.logback:logstash-logback-encoder` (`${logstash-logback.version}` = `9.0`) — emits JSON-structured log lines consumable by a log aggregator (ELK/Loki/etc.) instead of plain-text log4j-style formatting.

### <span style="color:hsl(40,80%,58%)">3.6 Distributed scheduling</span>

- `net.javacrumbs.shedlock:shedlock-spring`, `shedlock-provider-jdbc-template`, and `shedlock-provider-redis-spring`, plus `shedlock-micrometer`, all at `${shedlock.version}` (`7.11.0`).
- Shedlock prevents the same [`@Scheduled`][Scheduled] job from running concurrently on more than one instance of a horizontally-scaled service, using a JDBC row lock or Redis lock as the distributed mutex, depending on the provider chosen.

### <span style="color:hsl(177,80%,58%)">3.7 Document processing</span>

| Artifact                        | Property            | Version  | Purpose                                              |
|----------------------------------|---------------------|----------|-------------------------------------------------------|
| `org.apache.pdfbox:pdfbox`      | `pdfbox.version`    | `3.0.8`  | Read/write/manipulate PDF documents                  |
| `org.apache.poi:poi-ooxml`      | `poi-ooxml.version` | `6.0.0`  | Read/write Office Open XML (`.docx`/`.xlsx`/`.pptx`) |
| `net.sourceforge.tess4j:tess4j` | `tess4j.version`    | `5.21.0` | JNA bindings to Tesseract OCR                        |

- These three together cover the document-ingestion pipeline used by the RAG/document-processing repos: extracting text from PDFs, Office documents, and scanned/image-based pages via OCR.

### <span style="color:hsl(315,80%,58%)">3.8 AI SDKs</span>

- `com.anthropic:anthropic-java` at `${anthropic-java.version}` (`3.7.0`) — the official Anthropic Java SDK.
- Used directly (outside Spring AI's abstraction) wherever a repo needs lower-level access to the Claude Messages API, streaming, or tool-use primitives that Spring AI's starter doesn't expose.

### <span style="color:hsl(92,80%,58%)">3.9 langchain4j</span>

- `dev.langchain4j:langchain4j-bom` is imported (`scope=import`, like the platform BOMs in §3.1) at `${langchain4j-bom.version}` (`1.23.0`), managing the core LangChain4j modules (chains, memory, embedding stores, tool integration) as one coordinated set.

Separately, further down the file:

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-community-redis</artifactId>
    <version>${langchain4j-redis.version}</version>
</dependency>
```

- `langchain4j-community-redis` is pinned individually at `${langchain4j-redis.version}` (`1.23.0-beta33`) rather than picked up from the BOM import.
- Reason: `langchain4j-community` modules (Redis, and others) release on their own beta cadence, independent of the core BOM's line — they aren't managed by it at all.
- This entry exists because a repo in this workspace (`llm-rag` or similar) needs Redis-backed embedding storage.

### <span style="color:hsl(230,80%,58%)">3.10 Kafka / Avro ecosystem</span>

| Artifact                             | Property            | Version  |
|---------------------------------------|---------------------|----------|
| `org.apache.avro:avro`               | `avro.version`      | `1.12.2` |
| `io.confluent:kafka-avro-serializer` | `confluent.version` | `8.4.1`  |

- Avro provides the schema/serialization format; Confluent's `kafka-avro-serializer` integrates Avro (de)serialization with the Confluent Schema Registry for Kafka producers/consumers.
- Note: `io.confluent` artifacts are **not** published to Maven Central — any repo consuming this managed version needs Confluent's Maven repository configured (`super-pom` already declares it under `<repositories>`).

### <span style="color:hsl(7,80%,58%)">3.11 Test utilities</span>

- `io.swagger.parser.v3:swagger-parser` (`${swagger-parser.version}` = `2.1.48`) — parses/validates OpenAPI/Swagger specification documents, used in tests asserting a service's generated OpenAPI spec is well-formed or matches a contract.

### <span style="color:hsl(145,80%,58%)">3.12 OpenAPI / Swagger UI</span>

- `org.springdoc:springdoc-openapi-starter-webflux-ui` and `org.springdoc:springdoc-openapi-starter-webmvc-ui`, both at `${springdoc.version}` (`3.2.0`).
- Generates OpenAPI 3 documentation and a Swagger UI page from Spring MVC or WebFlux controller annotations, depending on which stack a repo uses.

### <span style="color:hsl(282,80%,58%)">3.13 QR code processing</span>

- `com.google.zxing:core` and `com.google.zxing:javase`, both at `${zxing.version}` (`3.5.4`).
- Generate/decode QR codes (and other barcode formats); `javase` layers `java.awt`/ImageIO bindings on top of the platform-independent `core`.

### <span style="color:hsl(60,80%,50%)">3.14 TOTP</span>

- `dev.samstevens.totp:totp` and `totp-spring-boot-starter`, both at `${samstevens-totp.version}` (`1.7.1`) — implement RFC 6238 Time-based One-Time Password generation/validation, used for 2FA/MFA flows.

### <span style="color:hsl(197,80%,58%)">3.15 `openapi-generator` "spring" template runtime dependency</span>

- `org.openapitools:jackson-databind-nullable` at `${jackson-databind-nullable.version}` (`0.2.13`).
- Not a library any repo depends on deliberately — it's a small runtime shim the `openapi-generator-maven-plugin`'s `spring` template (configured in `super-pom`) emits references to in generated model classes, to distinguish "field absent" from "field explicitly set to `null`" in JSON.
- Pinned here so generated code always compiles against a known-good version regardless of which repo runs the generator.


### <span style="color:hsl(5,80%,58%)">3.16 JMX over HTTP (Jolokia)</span>

- `org.jolokia:jolokia-support-springboot` at `${jolokia.version}` (`2.6.5`, supports Spring Boot 4).
- Adds the `/actuator/jolokia` endpoint, which Spring Boot Admin's **JMX** view uses to browse MBeans and invoke operations (Hikari pool, Tomcat, caches).
- ***Servlet-only*** — no effect on WebFlux apps (Spring Cloud Gateway, the Spring Boot Admin server).

---

<a id="4-deliberately-held-back-versions--and-why"></a>
## <span style="color:hsl(335,80%,58%)">4. 🏷️ <a name="h-04-deliberately-held-back-versions-and-why"><img src="images/icons/heading/README/04-deliberately-held-back-versions-and-why.svg" height="36" align="middle" alt="Deliberately held-back versions — and why"></a></span>

- ***As of 3.0.1 (Sept 2026) one line is held — by Spring Cloud, not by this BOM.*** Resilience4j follows `spring-cloud-dependencies` (2.3.0) until Spring Cloud CircuitBreaker moves off `resilience4j-spring-boot3` (§4.1). Every other property is on the latest GA. The historical pins below are kept as a record of *why* each upgrade needed (or still needs) a code change.

### <span style="color:hsl(112,80%,58%)">4.1 Resilience4j — still at `2.3.0`, governed by Spring Cloud (re-checked Sept 2026)</span>

- 2.4.0 added a `SpringBoot3Verifier` to `resilience4j-spring-boot3` that fails fast when it loads under Spring Boot 4.
- The same release ships a dedicated ***`resilience4j-spring-boot4`*** starter, so the verifier only fires when you use the wrong starter on Boot 4.
- Why it can't simply move to 2.4.0 + the boot4 starter (tried in 2.0.0/2.1.0, reverted in 3.0.0):
  - ***Spring Cloud CircuitBreaker 5.0.3*** (latest, train 2025.1.4) depends on `resilience4j-spring-boot3`. Forcing 2.4.0 makes its verifier kill every Spring Cloud Gateway / CircuitBreaker app at startup ("only compatible with Spring Boot 3.x"). The verifier has no off-switch.
  - `spring-cloud-dependencies` is imported first and already imports `resilience4j-bom` 2.3.0 — first import wins, so a later `resilience4j-bom` 2.4.0 import is silently ignored (2.0.0's "2.4.0" never took effect).
  - `resilience4j-bom` 2.4.0 does not even list `resilience4j-spring-boot4`; managing it explicitly (2.1.0) produced a boot4 2.4.0 starter on 2.3.0 core modules — a split line.
- ***Rule:*** Boot 4 services use `resilience4j-spring-boot3` (versionless → Spring Cloud's 2.3.0, which has no verifier). Re-check when a Spring Cloud train ships CircuitBreaker on `resilience4j-spring-boot4`.

### <span style="color:hsl(250,80%,58%)">4.2 Testcontainers — was held at `1.21.4` (resolved in 2.0.0)</span>

- Testcontainers 2.x renamed every module artifact with a `testcontainers-` prefix (`postgresql` → `testcontainers-postgresql`, `junit-jupiter` → `testcontainers-junit-jupiter`, `kafka` → `testcontainers-kafka`, …). It also moved container classes into `org.testcontainers.<module>` packages and dropped JUnit 4 support.
- Spring Boot 4.1 already manages Testcontainers ***2.0.5***, so keeping a 1.x `testcontainers-bom` import produced a ***mixed classpath***: Boot's 2.x core next to 1.x modules.
- Fix: the BOM imports `testcontainers-bom` 2.0.5, and every repo's test dependencies and imports were migrated to the 2.x coordinates in the same round of changes.

### <span style="color:hsl(27,80%,58%)">4.3 Shedlock — was held at `5.16.0` (resolved before 2.0.0)</span>

- The original fear was that 7.x dropped the `shedlock-micrometer` module used by `learning-shedlock`. Verification showed it still ships, so the pin was lifted, and 2.0.0 tracks the latest 7.x (`7.11.0`).

**The general pattern:** a pin must carry a *specific, verified, reproducible* reason, and it is lifted in the same change that migrates the dependent code. Before holding anything back, check whether upstream already ships the fix, as Resilience4j did with a Boot 4 starter.

---

<a id="5-position-in-the-workspaces-three-tier-dependency-management-chain"></a>
## <span style="color:hsl(165,80%,58%)">5. 🔨 <a name="h-05-position-in-the-workspace-s-three-tier-dependency-management-chain"><img src="images/icons/heading/README/05-position-in-the-workspace-s-three-tier-dependency-management-chain.svg" height="36" align="middle" alt="Position in the workspace&#x27;s three-tier dependency-management chain"></a></span>

- This BOM is never a Maven `<parent>` of anything — `pom`-packaged, only ever `scope=import`-ed.
- The **parent/child inheritance chain** and the **BOM import** are two separate mechanisms that compose, as described in §2.3:

<ul>

- **`learning-bom`** (this repo) — declares no parent, packaging `pom`, only a `<dependencyManagement>` block. Never depended on directly by a leaf service.
- **`super-pom`** (`com.org.llm:super-pom`) — its Maven `<parent>` is `org.springframework.boot:spring-boot-starter-parent` (inherits Spring Boot's default plugin config, resource filtering, encoding). Inside its own `<dependencyManagement>`, it `import`-scopes `learning-bom` at `${learning-bom.version}` (currently `3.1.1` for `learning-*` repos on super-pom 1.2.2, matching this BOM's own `pom.xml` `<version>` — kept in lockstep by hand today). Also sets the Java baseline (`java.version` 27 since super-pom 1.2.0, 25 before) and centrally wires shared build plugins (Spotless, Maven Enforcer, JaCoCo, `openapi-generator-maven-plugin`, `git-commit-id-maven-plugin`, Surefire/Failsafe with an `--add-opens` flag) that every leaf repo inherits alongside the dependency versions.
- **Leaf repos** (`llm-text2sql`, `llm-chat`, `llm-rag`, `llm-gateway`, `llm-mcp`, `llm-mcp-gateway`, `llm-deep-agent`, `llm-eval`, `llm-langchain4j`, `llm-OKF`, `learning-kafka`, `learning-graphql`, `learning-axon`, `learning-shedlock`, `learning-reactive`, `learning-utility`, `learning-wiremock`, `learning-testing-mutation`, ...) — each declares `com.org.llm:super-pom` as its Maven `<parent>` and nothing more. Dependencies typically have **no `<version>` tag at all** (see `llm-text2sql/pom.xml`'s `<dependencies>` block for a live example: `spring-boot-starter-web`, `spring-ai-starter-model-anthropic`, etc., all unversioned). Every version resolves transitively: leaf → `super-pom` (parent inheritance) → `learning-bom` (import, merged into `super-pom`'s effective `dependencyManagement`) → the concrete pinned version or platform-BOM entry.

</ul>

- The leaf repo never mentions `learning-bom`'s `groupId:artifactId` anywhere in its own `pom.xml`.
- That's the entire point: centralize the *knowledge* of which version to use in exactly one place, while every consumer stays completely unaware of where that knowledge lives.

### <span style="color:hsl(302,80%,58%)">5.1 Chain diagram</span>

```mermaid
flowchart TD
    subgraph BOM["learning-bom  (pom, this repo)"]
        direction TB
        A1["Platform BOM imports:<br/>spring-boot-dependencies 4.1.2<br/>spring-cloud-dependencies 2025.1.4<br/>spring-ai-bom 2.0.2<br/>testcontainers-bom 2.0.5<br/>(resilience4j via spring-cloud: 2.3.0)<br/>langchain4j-bom 1.23.0"]
        A2["Individually managed:<br/>shedlock 7.11.0<br/>pdfbox 3.0.8 · poi-ooxml 6.0.0 · tess4j 5.21.0<br/>anthropic-java 3.7.0 · avro 1.12.2<br/>confluent 8.4.1 · springdoc 3.2.0 · jolokia 2.6.5 · ..."]
    end

    SP["super-pom  (com.org.llm:super-pom)<br/>learning-* repos on 1.2.2 (Java 27, BOM 3.1.1)<br/>llm-* repos on 1.1.4 (Java 25, BOM 3.0.1)<br/>parent = spring-boot-starter-parent<br/>imports learning-bom via &lt;dependencyManagement&gt;<br/>+ wires shared build plugins"]

    BOM -- "scope=import<br/>(dependencyManagement only, no code)" --> SP

    SP -- "&lt;parent&gt; inheritance" --> L1["llm-text2sql"]
    SP -- "&lt;parent&gt; inheritance" --> L2["llm-chat"]
    SP -- "&lt;parent&gt; inheritance" --> L3["llm-rag"]
    SP -- "&lt;parent&gt; inheritance" --> L4["llm-gateway / llm-mcp / llm-mcp-gateway"]
    SP -- "&lt;parent&gt; inheritance" --> L5["learning-kafka / learning-axon / learning-shedlock"]
    SP -- "&lt;parent&gt; inheritance" --> L6["... every other leaf repo"]

    L1 -.->|"no &lt;version&gt; tags —<br/>resolved transitively"| BOM
    L2 -.-> BOM
    L3 -.-> BOM
```

### <span style="color:hsl(80,80%,58%)">5.2 Managed libraries grouped by category</span>

```mermaid
flowchart LR
    BOM(("learning-bom"))

    BOM --> WEB["Web / Framework<br/>spring-boot-dependencies<br/>spring-cloud-dependencies<br/>springdoc-openapi (webflux/webmvc)<br/>swagger-parser<br/>spring-boot-admin (server/client)"]

    BOM --> AI["AI / LLM<br/>spring-ai-bom<br/>anthropic-java<br/>langchain4j-bom<br/>langchain4j-community-redis"]

    BOM --> DATA["Data / Documents<br/>pdfbox · poi-ooxml · tess4j<br/>ojdbc17"]

    BOM --> MSG["Messaging<br/>avro<br/>kafka-avro-serializer (Confluent)"]

    BOM --> RESIL["Resilience / Ops<br/>resilience4j (via spring-cloud-dependencies)<br/>shedlock (spring, jdbc + redis providers, micrometer)<br/>micrometer-jvm-extras<br/>micrometer context-propagation<br/>logstash-logback-encoder"]

    BOM --> TEST["Testing<br/>testcontainers-bom"]

    BOM --> MISC["Misc utilities<br/>zxing (QR)<br/>samstevens totp<br/>jackson-databind-nullable"]
```

---

<a id="6-how-to-import-already-wired--service-repos-should-not-repeat-this"></a>
## <span style="color:hsl(217,80%,58%)">6. 🚀 <a name="h-06-how-to-import-already-wired-service-repos-should-not-repeat-this"><img src="images/icons/heading/README/06-how-to-import-already-wired-service-repos-should-not-repeat-this.svg" height="36" align="middle" alt="How to import (already wired — service repos should not repeat this)"></a></span>

- `super-pom` already performs this import; leaf repos should never need to add it themselves — they simply inherit `super-pom` as their `<parent>`:

```xml
<!-- inside super-pom's pom.xml -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>com.org.learning</groupId>
            <artifactId>learning-bom</artifactId>
            <version>${learning-bom.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

- If a leaf repo ever finds itself declaring a `<version>` for something already listed in §3, that's a signal something is wrong — either it isn't actually inheriting `super-pom` correctly, or the dependency truly isn't managed here yet and belongs in this BOM instead.

---

<a id="7-how-to-add-a-new-managed-dependency"></a>
## <span style="color:hsl(355,80%,58%)">7. 🔨 <a name="h-07-how-to-add-a-new-managed-dependency"><img src="images/icons/heading/README/07-how-to-add-a-new-managed-dependency.svg" height="36" align="middle" alt="How to add a new managed dependency"></a></span>

1. **Add a version property** to `<properties>`, following the existing `<artifactId>.version` convention (e.g. `<my-lib.version>1.2.3</my-lib.version>`).
2. **Add the dependency** under `<dependencyManagement><dependencies>`, next to the entries of the same area (§3 lists the groups).

   ```xml
   <dependency>
       <groupId>com.example</groupId>
       <artifactId>my-lib</artifactId>
       <version>${my-lib.version}</version>
   </dependency>
   ```
3. **If the library ships its own BOM**, prefer importing it (`type=pom`, `scope=import`) over pinning individual artifacts by hand — follow the pattern used for `spring-boot-dependencies`, `spring-cloud-dependencies`, `spring-ai-bom`, `testcontainers-bom`, and `langchain4j-bom`. Place new platform-BOM imports mindfully w.r.t. the "first declaration wins" rule from §2.2 if the new BOM might manage a coordinate an existing one already manages.
4. **If you deliberately hold a version back from latest** (as in §4), add an inline comment directly above the property explaining precisely what breaks at the newer version and what condition would need to be true before it's safe to bump — future maintainers (including yourself, six months from now) shouldn't have to rediscover the reason from scratch.
5. **Bump this BOM's own `<version>`** in `pom.xml` (semantic versioning: patch for version-only bumps, minor for new managed dependencies, major for anything that could break a consumer, e.g. removing a managed entry), run `mvn install` in this directory to publish to the local repository, then bump `<learning-bom.version>` in `super-pom`'s `pom.xml` to match.
6. Leaf repos pick up the change automatically the next time they build against the updated `super-pom` — no leaf repo `pom.xml` needs to change.

---

<a id="8-quick-reference--all-managed-dependencies"></a>
## <span style="color:hsl(132,80%,58%)">8. 🔨 <a name="h-08-quick-reference-all-managed-dependencies"><img src="images/icons/heading/README/08-quick-reference-all-managed-dependencies.svg" height="36" align="middle" alt="Quick reference — all managed dependencies"></a></span>

### <span style="color:hsl(270,80%,58%)">Platform BOMs (import order matters — first declaration wins on overlapping coordinates)</span>

| BOM                                                   | Version    |
|-------------------------------------------------------|------------|
| `org.springframework.boot:spring-boot-dependencies`   | `4.1.2`    |
| `org.springframework.cloud:spring-cloud-dependencies` | `2025.1.4` |
| `org.springframework.ai:spring-ai-bom`                | `2.0.2`    |
| `org.testcontainers:testcontainers-bom`               | `2.0.5`    |
| `dev.langchain4j:langchain4j-bom`                     | `1.23.0`   |

### <span style="color:hsl(47,80%,50%)">Individually pinned dependencies</span>

| Group / Artifact | Version property | Version |
|---|---|---|
| `com.oracle.database.jdbc:ojdbc17` | `ojdbc.version` | `23.26.4.0.0` |
| `io.github.resilience4j:*` (via `spring-cloud-dependencies` → `resilience4j-bom`) | — (Spring Cloud) | `2.3.0` |
| `de.codecentric:spring-boot-admin-starter-server / -client` | `spring-boot-admin.version` | `4.1.5` |
| `io.github.mweirauch:micrometer-jvm-extras` | `micrometer-jvm-extras.version` | `0.3.0` |
| `io.micrometer:context-propagation` | `micrometer-context-propagation.version` | `1.2.1` |
| `net.logstash.logback:logstash-logback-encoder` | `logstash-logback.version` | `9.0` |
| `net.javacrumbs.shedlock:shedlock-spring / -provider-jdbc-template / -provider-redis-spring / -micrometer` | `shedlock.version` | `7.11.0` |
| `org.apache.pdfbox:pdfbox` | `pdfbox.version` | `3.0.8` |
| `org.apache.poi:poi-ooxml` | `poi-ooxml.version` | `6.0.0` |
| `net.sourceforge.tess4j:tess4j` | `tess4j.version` | `5.21.0` |
| `com.anthropic:anthropic-java` | `anthropic-java.version` | `3.7.0` |
| `org.apache.avro:avro` | `avro.version` | `1.12.2` |
| `io.confluent:kafka-avro-serializer` | `confluent.version` | `8.4.1` |
| `dev.langchain4j:langchain4j-community-redis` | `langchain4j-redis.version` | `1.23.0-beta33` |
| `io.swagger.parser.v3:swagger-parser` | `swagger-parser.version` | `2.1.48` |
| `org.springdoc:springdoc-openapi-starter-webflux-ui / -webmvc-ui` | `springdoc.version` | `3.2.0` |
| `com.google.zxing:core / javase` | `zxing.version` | `3.5.4` |
| `dev.samstevens.totp:totp / totp-spring-boot-starter` | `samstevens-totp.version` | `1.7.1` |
| `org.openapitools:jackson-databind-nullable` | `jackson-databind-nullable.version` | `0.2.13` |
| `org.jolokia:jolokia-support-springboot` | `jolokia.version` | `2.6.5` |

---

<a id="9-versioning-policy-for-this-bom-itself"></a>
## <span style="color:hsl(185,80%,58%)">9. 🔨 <a name="h-09-versioning-policy-for-this-bom-itself"><img src="images/icons/heading/README/09-versioning-policy-for-this-bom-itself.svg" height="36" align="middle" alt="Versioning policy for this BOM itself"></a></span>

`learning-bom`'s own `<version>` follows semantic versioning as a signal to `super-pom` (its sole consumer):

<ul>

- **Patch** (`1.1.0` → `1.1.1`): version-number-only bumps to existing managed entries (e.g. bumping `pdfbox.version`), no additions or removals.
- **Minor** (`1.1.0` → `1.2.0`): a new managed dependency or platform BOM is added; existing consumers unaffected unless they start using the new artifact.
- **Major** (`1.1.0` → `2.0.0`): a managed entry is removed, or an existing property's semantics change in a way that could silently change resolved versions for existing consumers (e.g. swapping which platform BOM wins on an overlapping coordinate).

</ul>

- `super-pom` pins the consumed version explicitly via `<learning-bom.version>` — a new `learning-bom` release never affects any leaf repo until `super-pom` is deliberately updated to point at it.
- No "floating latest" resolution anywhere in this chain.
- ***2.0.0 (Sept 2026) is a major bump under this policy***: the Testcontainers 1.x module coordinates (`org.testcontainers:postgresql`, `junit-jupiter`, …) are no longer managed (2.x `testcontainers-*` names instead), and the individual Resilience4j entries were replaced by the `resilience4j-bom` import.
- ***2.1.0 (Sept 2026, superseded)***: added an explicit `resilience4j-spring-boot4` entry — which split the line (see §4.1).
- ***3.0.0 (Sept 2026) is a major bump***: removes the `resilience4j-bom` import, the `resilience4j.version` property and the `resilience4j-spring-boot4` entry; Resilience4j now follows Spring Cloud (2.3.0). Use `resilience4j-spring-boot3`.
- ***3.0.1 (Sept 2026) is a patch bump***: Spring Boot Admin 4.1.3 and LangChain4j 1.20.1 (core BOM; `langchain4j-community-redis` stays on `1.20.0-beta30`, still its latest).
- ***3.1.0 (Oct 2026) is a minor bump***: adds `org.jolokia:jolokia-support-springboot` 2.6.3 (Spring Boot Admin JMX view); nothing existing changes.
- ***3.1.1 (Nov 2026) is a patch bump***: version numbers only, every managed entry to its latest stable release — Spring Boot 4.1.2, Spring Cloud 2025.1.4, Spring Boot Admin 4.1.5, Spring AI 2.0.2, LangChain4j 1.23.0 (`langchain4j-community-redis` 1.23.0-beta33), springdoc 3.2.0, ShedLock 7.11.0, Confluent 8.4.1, ojdbc17 23.26.4.0.0, Jolokia 2.6.5, jackson-databind-nullable 0.2.13, tess4j 5.21.0, and two ***major*** library lines: Apache POI 6.0.0 and anthropic-java 3.7.0 (a patch under §9's policy, but consumers of those two artifacts may need code changes).

<!-- Library classes mentioned above, linked to their source at the versions this project builds with. -->

[Scheduled]: https://github.com/spring-projects/spring-framework/blob/v7.0.9/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java
[ThreadLocal]: https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/lang/ThreadLocal.java
