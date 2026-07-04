# Dependency Sources Reference

All dependency sources and javadocs have been downloaded and are available for exploration.

## Quick Statistics

- **Total Dependencies:** 48 (7 direct + 41 transitive)
- **Source Files Downloaded:** 46 JAR files
- **Total Repository Size:** 131 MB
- **Executable JAR Size:** 19 MB (includes all dependencies)

## Direct Dependencies with Sources

### RESTEasy Framework (5 modules)
- `org.jboss.resteasy:resteasy-jaxb-provider:3.15.6.Final` [SOURCE + JAVADOC]
- `org.jboss.resteasy:resteasy-jackson2-provider:3.15.6.Final` [SOURCE + JAVADOC]
- `org.jboss.resteasy:resteasy-netty4:3.15.6.Final` [SOURCE + JAVADOC]
- `org.jboss.resteasy:resteasy-jaxrs:3.15.6.Final` [SOURCE + JAVADOC]
- `org.jboss.resteasy:resteasy-spring:3.15.6.Final` [SOURCE + JAVADOC]

### Spring Framework (6 modules)
- `org.springframework:spring-context:5.3.31` [SOURCE + JAVADOC]
- `org.springframework:spring-beans:5.3.31` [SOURCE + JAVADOC]
- `org.springframework:spring-core:5.3.31` [SOURCE + JAVADOC]
- `org.springframework:spring-aop:5.3.31` [SOURCE + JAVADOC]
- `org.springframework:spring-expression:5.3.31` [SOURCE + JAVADOC]
- `org.springframework:spring-jcl:5.3.31` [SOURCE + JAVADOC]

### Validation
- `org.hibernate.validator:hibernate-validator:6.2.5.Final` [SOURCE + JAVADOC]

## Transitive Dependencies (Top Categories)

### JSON Processing (Jackson - 6 modules)
- jackson-core, jackson-databind, jackson-annotations
- jackson-jaxrs-json-provider, jackson-jaxrs-base
- jackson-module-jaxb-annotations

### Network I/O (Netty + HTTP - 4 modules)
- `io.netty:netty-all:4.1.51.Final` ⭐ 3.3MB source
- `org.apache.httpcomponents:httpclient:4.5.13`
- `org.apache.httpcomponents:httpcore:4.4.13`
- `org.reactivestreams:reactive-streams:1.0.3`

### XML/JAXB Processing (6 modules)
- glassfish-jaxb runtime and utilities
- JBoss JAXB API specs
- Jakarta activation APIs

### Utilities (9 modules)
- `com.google.guava:guava:28.1-jre` ⭐ 2.6MB
- Google failureaccess, listenablefuture
- JSON patch libraries (fge)
- Apache Commons (IO, logging, codec)

## Repository Structure

All sources are stored in Maven's local repository:

```
~/.m2/repository/
├── com/
│   ├── fasterxml/jackson/core/      (Jackson JSON)
│   ├── github/fge/                  (JSON utilities)
│   ├── github/luben/                (Compression)
│   ├── google/guava/                (Utilities)
│   └── sun/activation/              (Jakarta activation)
├── io/
│   └── netty/                       (Netty networking)
├── jakarta/                         (Jakarta EE specs)
├── org/
│   ├── apache/                      (HTTP Client, Commons)
│   ├── checkerframework/            (Type checking)
│   ├── glassfish/jaxb/              (JAXB implementation)
│   ├── jboss/                       (RESTEasy, JBoss specs)
│   ├── reactivestreams/             (Reactive streams)
│   └── springframework/              (Spring Framework)
└── com/taoxiaopang/                 (Your project)
```

## Accessing Sources in Your IDE

### IntelliJ IDEA
1. Maven sources are automatically indexed
2. **Ctrl+Click** (or **Cmd+Click** on Mac) on any class to view source
3. **Hover** over methods to see javadoc
4. **Right-click** → "Find Usages" to trace where classes are used

### Eclipse
1. Right-click project → Maven → Download Sources
2. **Ctrl+Click** on classes to view source
3. Use Search → File Search to find code patterns

### VS Code (with Maven Extensions)
1. Install "Maven for Java" extension
2. Sources are indexed automatically
3. Use "Go to Definition" to navigate

## Command Line Navigation

### Find all Netty source files
```bash
find ~/.m2/repository -name "*netty*sources.jar"
```

### Extract and explore specific library
```bash
cd ~/.m2/repository/io/netty/netty-all/4.1.51.Final/
unzip netty-all-4.1.51.Final-sources.jar
find . -name "*.java" | head -20
```

### List all Jackson classes
```bash
jar tf ~/.m2/repository/com/fasterxml/jackson/core/jackson-databind/2.11.3/jackson-databind-2.11.3-sources.jar | grep "\.java" | head -20
```

### Search for a specific pattern across all dependencies
```bash
find ~/.m2/repository -name "*.jar" -path "*sources*" -exec jar tf {} \; | grep "ClassName"
```

## Key Libraries to Explore for Learning

### 1. Netty (Networking)
**Purpose:** Async event-driven network application framework  
**Key Classes:**
- `io.netty.channel.Channel` - Network socket abstraction
- `io.netty.channel.ChannelHandler` - Event handler interface
- `io.netty.eventloop.EventLoop` - I/O thread pool
- `io.netty.buffer.ByteBuf` - Buffer management

**Learn:** Async I/O, event loops, channel pipelines

### 2. Spring Framework (Dependency Injection)
**Purpose:** Enterprise application framework  
**Key Classes:**
- `org.springframework.context.ApplicationContext` - Bean container
- `org.springframework.beans.factory.BeanFactory` - Bean creation
- `org.springframework.beans.Autowired` - Dependency injection
- `org.springframework.stereotype.Component` - Bean annotation

**Learn:** IoC containers, bean lifecycle, dependency injection patterns

### 3. RESTEasy (REST API)
**Purpose:** JAX-RS implementation for REST services  
**Key Classes:**
- `javax.ws.rs.Path` - URL routing
- `javax.ws.rs.core.Response` - HTTP responses
- `org.jboss.resteasy.core.Dispatcher` - Request routing
- `org.jboss.resteasy.plugins.server.netty.NettyJaxrsServer` - Server integration

**Learn:** REST principles, HTTP handling, resource routing

### 4. Jackson (JSON Processing)
**Purpose:** JSON serialization/deserialization  
**Key Classes:**
- `com.fasterxml.jackson.databind.ObjectMapper` - Main API
- `com.fasterxml.jackson.core.JsonFactory` - JSON parsing
- `com.fasterxml.jackson.annotation.JsonProperty` - Field mapping

**Learn:** JSON parsing, object mapping, serialization

### 5. Google Guava (Utilities)
**Purpose:** Core libraries for Java  
**Key Classes:**
- `com.google.common.collect.Lists` - Collection utilities
- `com.google.common.base.Preconditions` - Validation
- `com.google.common.cache.Cache` - Caching

**Learn:** Functional utilities, collection patterns, caching strategies

## Learning Path

### Phase 1: Understand the Stack (1-2 hours)
1. Read Spring context initialization in your `RestServer.java`
2. Explore `ApplicationContext.xml` to see bean definitions
3. Study how RESTEasy integrates with Spring

### Phase 2: Trace the Request Flow (2-3 hours)
1. User makes HTTP request to `/api/v1.0/user/login`
2. Netty receives it and passes to RESTEasy
3. RESTEasy routes to `UserService.userLogin()`
4. Spring resolves `UserServiceImpl` bean
5. Response is serialized with Jackson

### Phase 3: Deep Dive into Key Libraries (4-6 hours each)
1. **Netty:** Event loop, channel pipeline, buffer management
2. **Spring:** Bean factory, AOP, property resolution
3. **RESTEasy:** Resource scanning, provider chain
4. **Jackson:** Annotation processing, type inference

## Useful Grep Patterns

### Find all @Component classes in Spring
```bash
find ~/.m2/repository/org/springframework -name "*sources.jar" -exec jar xf {} \; 2>/dev/null
grep -r "@Component" . | head -20
```

### Find HTTP handler implementations in Netty
```bash
find ~/.m2/repository/io/netty -name "*sources.jar" -exec unzip -q {} \;
find . -name "*.java" -exec grep -l "ChannelInboundHandler" {} \; | head -10
```

### Search for REST endpoint annotations
```bash
find ~/.m2/repository/org/jboss/resteasy -name "*sources.jar" -exec unzip -q {} \;
grep -r "@Path\|@GET\|@POST" . --include="*.java" | head -20
```

## Next Steps

1. **Open your IDE** and navigate to any Spring class
2. **Ctrl+Click** to view the source and understand implementation
3. **Use Find Usages** to see how classes are used
4. **Set breakpoints** and debug to see runtime behavior
5. **Explore the dependency graph** using graphify visualizations

---

Generated: 2026-07-04  
All 48 dependencies with sources available for exploration  
Total size: 131 MB in ~/.m2/repository/
