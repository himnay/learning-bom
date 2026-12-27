# <span style="color:hsl(52,80%,38%)">learning-bom</span>

<img src="image/maven-logo.png" alt="Maven logo" width="80"/>

This repo holds one Maven file, and that file holds one thing: the list of library versions that about
thirty `learning-*` and `llm-*` projects share. Such a file is called a **Bill of Materials (BOM)**. It
contains no code and produces no jar.

Coordinates: `com.org.learning:learning-bom:3.1.1` (packaging `pom`).

Projects do not use the BOM directly. They have [`super-pom`](https://github.com/himnay/super-pom) as
their parent, and `super-pom` imports the BOM. If you only want to know which versions you get, go to
[section 4](#4-what-does-it-manage).

<a id="table-of-contents"></a>
## <span style="color:hsl(355,80%,58%)"><a name="h-00-table-of-contents"><img src="images/icons/heading/README/00-table-of-contents.svg" height="36" align="middle" alt="Table of Contents"></a></span>

1. 🔀 [What problem does a BOM solve?](#1-what-problem-does-a-bom-solve)
2. 🧩 [How does Maven use a BOM?](#2-how-does-maven-use-a-bom)
   - 2.1 [`<dependencyManagement>` is a price list, not a shopping basket](#21-dependencymanagement-is-a-price-list-not-a-shopping-basket)
   - 2.2 [`scope=import` copies in another table](#22-scopeimport-copies-in-another-table)
   - 2.3 [Who wins when two tables list the same library?](#23-who-wins-when-two-tables-list-the-same-library)
3. 🏗️ [Where does this BOM sit?](#3-where-does-this-bom-sit)
   - 3.1 [Four entries here do not decide the version](#31-four-entries-here-do-not-decide-the-version)
4. 📦 [What does it manage?](#4-what-does-it-manage)
   - 4.1 [Imported BOMs](#41-imported-boms)
   - 4.2 [Single libraries](#42-single-libraries)
5. 📌 [Which versions are held back, and why?](#5-which-versions-are-held-back-and-why)
   - 5.1 [Resilience4j stays at 2.3.0](#51-resilience4j-stays-at-230)
   - 5.2 [Two earlier holds, both lifted](#52-two-earlier-holds-both-lifted)
6. 🛠️ [How do you change something?](#6-how-do-you-change-something)
   - 6.1 [Upgrade a version or add a library](#61-upgrade-a-version-or-add-a-library)
   - 6.2 [What happens after a push?](#62-what-happens-after-a-push)
7. 🏷️ [How is the BOM itself versioned?](#7-how-is-the-bom-itself-versioned)

<a id="1-what-problem-does-a-bom-solve"></a>
## <span style="color:hsl(132,80%,58%)">1. 🔀 <a name="h-01-what-problem-does-a-bom-solve"><img src="images/icons/heading/README/01-what-problem-does-a-bom-solve.svg" height="36" align="middle" alt="What problem does a BOM solve?"></a></span>

The projects are separate repos, each with its own `pom.xml`, but they use many of the same libraries.
If every `pom.xml` wrote its own version numbers, four things would go wrong:

- **Versions drift apart.** One project is on Resilience4j 2.2, its neighbour on 2.4, only because they
  were last touched in different months. The same code then behaves differently in each.
- **Upgrades are repeated work.** One new Spring Boot version means the same edits in thirty repos, with
  thirty chances of a typo.
- **Some versions do not work together**, and Maven does not warn you. The application fails at startup
  instead ([section 5](#5-which-versions-are-held-back-and-why) has a real case). Each team would have to
  find that out for itself.
- **Nobody can answer "which version do we run?"** when a security advisory for a library appears.

A BOM turns this around. The version is written once, here. A project only says *that* it uses a library:

```xml
<dependency>
    <groupId>org.apache.pdfbox</groupId>
    <artifactId>pdfbox</artifactId>   <!-- no <version>: it comes from the BOM -->
</dependency>
```

Spring does the same with `spring-boot-dependencies`, and Spring Cloud, Spring AI and Testcontainers each
publish a BOM of their own. This one imports those and adds the libraries they do not cover.

<a id="2-how-does-maven-use-a-bom"></a>
## <span style="color:hsl(270,80%,58%)">2. 🧩 <a name="h-02-how-does-maven-use-a-bom"><img src="images/icons/heading/README/02-how-does-maven-use-a-bom.svg" height="36" align="middle" alt="How does Maven use a BOM?"></a></span>

<a id="21-dependencymanagement-is-a-price-list-not-a-shopping-basket"></a>
### <span style="color:hsl(47,80%,50%)">2.1 `<dependencyManagement>` is a price list, not a shopping basket</span>

A `<dependencies>` block puts libraries on the classpath. A `<dependencyManagement>` block does not. It is a
table that says: *if* this library is used, use this version. The table also applies to libraries that
arrive indirectly, through another library. That matters because without it Maven takes the version
declared nearest to your project, which may be an old one.

A child project inherits the table from its parent.

<a id="22-scopeimport-copies-in-another-table"></a>
### <span style="color:hsl(185,80%,58%)">2.2 `scope=import` copies in another table</span>

A project can have only one parent, but it can import any number of tables. An entry with type `pom` and
scope `import` means: take the whole `<dependencyManagement>` table of that file and add it to mine.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-dependencies</artifactId>
    <version>${spring-boot.version}</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
```

This scope only works inside `<dependencyManagement>`.

<a id="23-who-wins-when-two-tables-list-the-same-library"></a>
### <span style="color:hsl(322,80%,58%)">2.3 Who wins when two tables list the same library?</span>

Maven looks in this order and stops at the first match:

1. A `<version>` written on the dependency in the project itself.
2. An entry in the project's own `<dependencyManagement>`, or **inherited from a parent**.
3. An **imported** BOM. If several imported BOMs list the library, the one imported first wins.

Maven does not report that it ignored the others. Two consequences are easy to miss:

- **The order of the imports in this file matters.** Spring Boot comes first, so that its tested set of
  versions wins over what Spring Cloud or Spring AI would bring.
- **A parent beats this BOM.** `super-pom` has Spring Boot's own parent POM as its parent, so anything
  Spring Boot manages is decided there. The next section shows what that means.

<a id="3-where-does-this-bom-sit"></a>
## <span style="color:hsl(100,80%,58%)">3. 🏗️ <a name="h-03-where-does-this-bom-sit"><img src="images/icons/heading/README/03-where-does-this-bom-sit.svg" height="36" align="middle" alt="Where does this BOM sit?"></a></span>

<img src="images/diagrams/readme-01-where-does-this-bom-sit.jpg" width="566" alt="Where does this BOM sit?">

<img src="images/tables/README/where-does-this-bom-sit.webp" width="700" alt="Table: Where does this BOM sit? (spring-boot-starter-parent, learning-bom, super-pom, A project)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Where does this BOM sit? -->
| Step                                                        | What it contributes                                                                                |
|-------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `spring-boot-starter-parent`                                | Spring Boot's plugin settings and the versions of everything Spring Boot manages                   |
| `learning-bom`                                              | Versions of Spring Cloud, Spring AI, LangChain4j and the single libraries in section 4             |
| [`super-pom`](https://github.com/himnay/super-pom#readme)   | Joins the two, and adds the Java version (27) and the shared build plugins                         |
| A project                                                   | Names `super-pom` as its parent and lists dependencies without versions. It never mentions the BOM |

</details>

So a new project needs only this in its `pom.xml`. After that it can use every library of section 4 without a
version:

```xml
<parent>
    <groupId>com.org.llm</groupId>
    <artifactId>super-pom</artifactId>
    <version>1.2.2</version>
    <relativePath/>   <!-- take it from the Maven repository, not from the folder above -->
</parent>
```

Neither POM is on Maven Central. On a new machine, first check out this repo and `super-pom`, and run
`mvn -N install` in each, this one first.

`super-pom` is the only POM that imports the BOM. It does so with this entry, so a project should not repeat it:

```xml
<dependency>
    <groupId>com.org.learning</groupId>
    <artifactId>learning-bom</artifactId>
    <version>${learning-bom.version}</version>
    <type>pom</type>
    <scope>import</scope>
</dependency>
```

<a id="31-four-entries-here-do-not-decide-the-version"></a>
### <span style="color:hsl(237,80%,58%)">3.1 Four entries here do not decide the version</span>

Because the parent wins, a change to these properties in this repo alone has no effect on the projects:

<img src="images/tables/README/four-entries-here-do-not-decide-the-version.webp" width="700" alt="Table: Four entries here do not decide the version (spring-boot.version, testcontainers.version, micrometer-context-propagation.version, ojdbc.version)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Four entries here do not decide the version -->
| Property here            | What decides it instead                      | What projects get today (Dec 2026)      |
|--------------------------|----------------------------------------------|-----------------------------------------|
| `spring-boot.version`    | The parent version in `super-pom`            | 4.1.2, the same as here                 |
| `testcontainers.version` | Spring Boot, which manages Testcontainers too | 2.0.5, the same as here                |
| `micrometer-context-propagation.version` | Spring Boot, through Micrometer | 1.2.1, the same as here               |
| `ojdbc.version`          | Spring Boot, which manages the Oracle driver too | **23.26.3.0.0**, not 23.26.4.0.0 as here |

</details>

They are not useless: they keep the BOM complete for a project that imports it without having Spring Boot's
parent POM above it. To
override a version that Spring Boot manages, set Spring Boot's own property in `super-pom`, for example
`oracle-database.version` for the Oracle driver. `super-pom` already does this with `lombok.version`.

<a id="4-what-does-it-manage"></a>
## <span style="color:hsl(15,80%,58%)">4. 📦 <a name="h-04-what-does-it-manage"><img src="images/icons/heading/README/04-what-does-it-manage.svg" height="36" align="middle" alt="What does it manage?"></a></span>

All versions are those of learning-bom 3.1.1 (as of Nov 2026).

<a id="41-imported-boms"></a>
### <span style="color:hsl(152,80%,58%)">4.1 Imported BOMs</span>

Each of these brings the versions of a whole family of artifacts. They are listed in import order:

<img src="images/tables/README/imported-boms.webp" width="860" alt="Table: Imported BOMs (org.springframework.boot:spring-boot-dependencies, org.springframework.cloud:spring-cloud-dependencies, org.springframework.ai:spring-ai-bom, org.testcontainers:testcontainers-bom, …)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Imported BOMs -->
| BOM                                                   | Property                 | Version    | Covers                                                    |
|-------------------------------------------------------|--------------------------|------------|-----------------------------------------------------------|
| `org.springframework.boot:spring-boot-dependencies`   | `spring-boot.version`    | `4.1.2`    | Spring Boot, Spring, Jackson, Tomcat and many more         |
| `org.springframework.cloud:spring-cloud-dependencies` | `spring-cloud.version`   | `2025.1.4` | Gateway, Config, OpenFeign, and Resilience4j (`2.3.0`)     |
| `org.springframework.ai:spring-ai-bom`                | `spring-ai.version`      | `2.0.2`    | The Spring AI starters and model clients                  |
| `org.testcontainers:testcontainers-bom`               | `testcontainers.version` | `2.0.5`    | Every Testcontainers module                               |
| `dev.langchain4j:langchain4j-bom`                     | `langchain4j-bom.version` | `1.23.0`  | The LangChain4j core modules                              |

</details>

<a id="42-single-libraries"></a>
### <span style="color:hsl(290,80%,58%)">4.2 Single libraries</span>

**Web and API**

<img src="images/tables/README/single-libraries.webp" width="700" alt="Table: Single libraries (org.springdoc:springdoc-openapi-starter-webmvc-ui, -webflux-ui, io.swagger.parser.v3:swagger-parser, org.openapitools:jackson-databind-nullable)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Single libraries -->
| Artifact | Property | Version | Used for |
|---|---|---|---|
| `org.springdoc:springdoc-openapi-starter-webmvc-ui`, `-webflux-ui` | `springdoc.version` | `3.2.0` | OpenAPI document and Swagger UI, for Spring MVC or WebFlux |
| `io.swagger.parser.v3:swagger-parser` | `swagger-parser.version` | `2.1.48` | Reading an OpenAPI document, for example in a contract test |
| `org.openapitools:jackson-databind-nullable` | `jackson-databind-nullable.version` | `0.2.13` | Needed by classes that `openapi-generator` creates: tells "field missing" from "field set to `null`" |

</details>

**Monitoring and logging**

<img src="images/tables/README/artifact-property-version-used-for.webp" width="700" alt="Table: Artifact, Property, Version, Used for (de.codecentric:spring-boot-admin-starter-server, -client, org.jolokia:jolokia-support-springboot, io.github.mweirauch:micrometer-jvm-extras, …)">

<details><summary>Table as text (to search, copy and use the links)</summary>

| Artifact | Property | Version | Used for |
|---|---|---|---|
| `de.codecentric:spring-boot-admin-starter-server`, `-client` | `spring-boot-admin.version` | `4.1.5` | A web page that shows the state of running Spring Boot applications |
| `org.jolokia:jolokia-support-springboot` | `jolokia.version` | `2.6.5` | JMX over HTTP at `/actuator/jolokia`, for the JMX view of Spring Boot Admin. Servlet applications only, not WebFlux |
| `io.github.mweirauch:micrometer-jvm-extras` | `micrometer-jvm-extras.version` | `0.3.0` | The memory and threads of the whole process as the operating system sees them, not only the heap |
| `io.micrometer:context-propagation` | `micrometer-context-propagation.version` | `1.2.1` | Carrying [`ThreadLocal`][ThreadLocal] values such as trace ids into async and reactive code |
| `net.logstash.logback:logstash-logback-encoder` | `logstash-logback.version` | `9.0` | Log lines as JSON |

</details>

**Scheduling**

<img src="images/tables/README/artifact-property-version-used-for-2.webp" width="700" alt="Table: Artifact, Property, Version, Used for (net.javacrumbs.shedlock:shedlock-spring, -provider-jdbc-template, -provider-redis-spring, -micrometer)">

<details><summary>Table as text (to search, copy and use the links)</summary>

| Artifact | Property | Version | Used for |
|---|---|---|---|
| `net.javacrumbs.shedlock:shedlock-spring`, `-provider-jdbc-template`, `-provider-redis-spring`, `-micrometer` | `shedlock.version` | `7.11.0` | Running a [`@Scheduled`][Scheduled] job on one instance at a time, with a lock in a database or Redis |

</details>

**Documents and AI**

<img src="images/tables/README/artifact-property-version-used-for-3.webp" width="700" alt="Table: Artifact, Property, Version, Used for (org.apache.pdfbox:pdfbox, org.apache.poi:poi-ooxml, net.sourceforge.tess4j:tess4j, com.anthropic:anthropic-java, dev.langchain4j:langchain4j-community-redis)">

<details><summary>Table as text (to search, copy and use the links)</summary>

| Artifact | Property | Version | Used for |
|---|---|---|---|
| `org.apache.pdfbox:pdfbox` | `pdfbox.version` | `3.0.8` | Reading and writing PDF files |
| `org.apache.poi:poi-ooxml` | `poi-ooxml.version` | `6.0.0` | Reading and writing Word, Excel and PowerPoint files |
| `net.sourceforge.tess4j:tess4j` | `tess4j.version` | `5.21.0` | Text from scanned pages (OCR, through Tesseract) |
| `com.anthropic:anthropic-java` | `anthropic-java.version` | `3.7.0` | Calling the Claude API directly, without Spring AI |
| `dev.langchain4j:langchain4j-community-redis` | `langchain4j-redis.version` | `1.23.0-beta33` | LangChain4j with Redis. The community modules have their own beta releases and are not in `langchain4j-bom` |

</details>

**Data and messaging**

<img src="images/tables/README/artifact-property-version-used-for-4.webp" width="700" alt="Table: Artifact, Property, Version, Used for (com.oracle.database.jdbc:ojdbc17, org.apache.avro:avro, io.confluent:kafka-avro-serializer)">

<details><summary>Table as text (to search, copy and use the links)</summary>

| Artifact | Property | Version | Used for |
|---|---|---|---|
| `com.oracle.database.jdbc:ojdbc17` | `ojdbc.version` | `23.26.4.0.0` | The Oracle driver. Projects get another version, see [section 3.1](#31-four-entries-here-do-not-decide-the-version) |
| `org.apache.avro:avro` | `avro.version` | `1.12.2` | Messages with a schema |
| `io.confluent:kafka-avro-serializer` | `confluent.version` | `8.4.1` | Avro messages in Kafka with the Schema Registry. Not on Maven Central: `super-pom` adds the Confluent repository |

</details>

**Codes**

<img src="images/tables/README/artifact-property-version-used-for-5.webp" width="700" alt="Table: Artifact, Property, Version, Used for (com.google.zxing:core, javase, dev.samstevens.totp:totp, totp-spring-boot-starter)">

<details><summary>Table as text (to search, copy and use the links)</summary>

| Artifact | Property | Version | Used for |
|---|---|---|---|
| `com.google.zxing:core`, `javase` | `zxing.version` | `3.5.4` | Creating and reading QR codes. `javase` adds image files |
| `dev.samstevens.totp:totp`, `totp-spring-boot-starter` | `samstevens-totp.version` | `1.7.1` | One-time passwords for two-factor login (TOTP, RFC 6238) |

</details>

<a id="5-which-versions-are-held-back-and-why"></a>
## <span style="color:hsl(67,80%,50%)">5. 📌 <a name="h-05-which-versions-are-held-back-and-why"><img src="images/icons/heading/README/05-which-versions-are-held-back-and-why.svg" height="36" align="middle" alt="Which versions are held back, and why?"></a></span>

The rule is to use the latest stable version. A library may stay behind only for a specific reason that was
tested, and that reason is written down here.

<a id="51-resilience4j-stays-at-230"></a>
### <span style="color:hsl(205,80%,58%)">5.1 Resilience4j stays at 2.3.0</span>

This BOM does not manage Resilience4j. The version comes from Spring Cloud, and projects use
`resilience4j-spring-boot3` without a version, also on Spring Boot 4. That looks wrong, so here is why:

- Version 2.4.0 has two starters. The new `resilience4j-spring-boot4` is for Spring Boot 4, and
  `resilience4j-spring-boot3` now contains a check that refuses to start on Spring Boot 4.
- Spring Cloud CircuitBreaker 5.0.3, part of the current Spring Cloud release, still depends on
  `resilience4j-spring-boot3`. With 2.4.0, that check stops every application that uses it, with
  "only compatible with Spring Boot 3.x". The check cannot be switched off.
- Version 2.3.0 has no such check and works.

Two attempts to use 2.4.0 anyway failed. In 2.0.0 this BOM imported `resilience4j-bom` 2.4.0, which changed
nothing, because Spring Cloud is imported earlier and already brings 2.3.0. In 2.1.0 it managed
`resilience4j-spring-boot4` on its own, and projects got a 2.4.0 starter on top of 2.3.0 core modules.
Version 3.0.0 removed both.

**Look again** when a Spring Cloud release ships a CircuitBreaker built on `resilience4j-spring-boot4`.

<a id="52-two-earlier-holds-both-lifted"></a>
### <span style="color:hsl(342,80%,58%)">5.2 Two earlier holds, both lifted</span>

- **Testcontainers** was held at 1.21.4, because 2.x renamed its modules (`postgresql` became
  `testcontainers-postgresql`, and so on), moved the container classes to other packages and dropped JUnit 4. But Spring Boot 4.1
  already brought in the 2.x core, so projects had both lines on the classpath. BOM 2.0.0 moved to 2.0.5,
  and the tests of all projects were changed at the same time.
- **ShedLock** was held at 5.16.0, because 7.x was thought to have dropped `shedlock-micrometer`. It had not, so
  the hold was removed.

The lesson from both: check that the reason is still true before you hold a version, and lift the hold in
the same change that adapts the code.

<a id="6-how-do-you-change-something"></a>
## <span style="color:hsl(120,80%,58%)">6. 🛠️ <a name="h-06-how-do-you-change-something"><img src="images/icons/heading/README/06-how-do-you-change-something.svg" height="36" align="middle" alt="How do you change something?"></a></span>

<a id="61-upgrade-a-version-or-add-a-library"></a>
### <span style="color:hsl(257,80%,58%)">6.1 Upgrade a version or add a library</span>

1. **Check that Spring Boot does not manage it already.** If it does, an entry here has no effect
   ([section 3.1](#31-four-entries-here-do-not-decide-the-version)).
2. **Edit `pom.xml`.** To upgrade, change the property. To add, create a property named after the
   library and an entry under `<dependencyManagement>` next to related ones:

   ```xml
   <dependency>
       <groupId>com.example</groupId>
       <artifactId>my-lib</artifactId>
       <version>${my-lib.version}</version>
   </dependency>
   ```

   If the library publishes its own BOM, import that instead of listing its artifacts one by one, and
   mind the order of the imports.
3. **If you hold a version back,** write the reason in a comment beside it and in section 5: what breaks, and
   when to look again.
4. **Raise the `<version>` of this BOM** ([section 7](#7-how-is-the-bom-itself-versioned)) and update
   the tables above.
5. **Install it locally:** run `mvn install` in this directory.
6. **Pass it on.** Set `learning-bom.version` in `super-pom`, give `super-pom` a new version and install it too.
   Then raise the parent version in each project. Until then a project keeps the versions it has.

For a new **Spring Boot** version, also change the parent version in `super-pom`, to the same number.

To see which version a project really gets, run this in the project:

```bash
mvn dependency:tree -Dincludes=org.apache.pdfbox
```

<a id="62-what-happens-after-a-push"></a>
### <span style="color:hsl(35,80%,58%)">6.2 What happens after a push?</span>

- [`ci.yml`](.github/workflows/ci.yml) runs `mvn verify` on every push to `main` and on every pull request.
  With only a POM to check, that shows that the file is valid and all imported BOMs can be found.
- [`publish.yml`](.github/workflows/publish.yml) publishes the BOM to GitHub Packages on every push to
  `main`, for tools such as Dependabot that see only one repo. A version that is already there is skipped,
  because GitHub Packages never replaces a release. A change without a new version number is therefore not published.

<a id="7-how-is-the-bom-itself-versioned"></a>
## <span style="color:hsl(172,80%,58%)">7. 🏷️ <a name="h-07-how-is-the-bom-itself-versioned"><img src="images/icons/heading/README/07-how-is-the-bom-itself-versioned.svg" height="36" align="middle" alt="How is the BOM itself versioned?"></a></span>

<img src="images/tables/README/how-is-the-bom-itself-versioned.webp" width="700" alt="Table: How is the BOM itself versioned? (Patch, Minor, Major)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: How is the BOM itself versioned? -->
| Part      | Raised when                                                                                                            |
|-----------|------------------------------------------------------------------------------------------------------------------------|
| **Patch** | Only version numbers of existing entries change                                                                        |
| **Minor** | A library or an imported BOM is added                                                                                  |
| **Major** | An entry is removed, or a change such as another import order can silently give projects different versions            |

</details>

A patch release of the BOM can still contain a major release of a library, so read the list before you
upgrade.

<img src="images/tables/README/version-date-what-changed.webp" width="700" alt="Table: Version, Date, What changed (3.1.1, 3.1.0, 3.0.1, 3.0.0, 2.1.0, 2.0.0)">

<details><summary>Table as text (to search, copy and use the links)</summary>

| Version | Date     | What changed |
|---------|----------|--------------|
| 3.1.1   | Nov 2026 | Every entry to its latest stable version, among them Spring Boot 4.1.2, Spring Cloud 2025.1.4 and Spring AI 2.0.2. Two are major library versions that may need code changes: Apache POI 6.0.0 and anthropic-java 3.7.0 |
| 3.1.0   | Oct 2026 | Added `jolokia-support-springboot` |
| 3.0.1   | Sep 2026 | Spring Boot Admin 4.1.3, LangChain4j 1.20.1 |
| 3.0.0   | Sep 2026 | Removed the Resilience4j entries: Spring Cloud decides the version (section 5.1) |
| 2.1.0   | Sep 2026 | Added `resilience4j-spring-boot4`. Do not use this version (section 5.1) |
| 2.0.0   | Sep 2026 | Testcontainers 2.x with its new module names; `resilience4j-bom` in place of single entries |

</details>

<!-- Classes mentioned above, linked to their source. -->

[Scheduled]: https://github.com/spring-projects/spring-framework/blob/v7.0.10/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java
[ThreadLocal]: https://github.com/openjdk/jdk/blob/jdk-27-ga/src/java.base/share/classes/java/lang/ThreadLocal.java
