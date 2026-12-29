<!--
Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements.  See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to You under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

-->

# seatunnel-shade

Apache SeaTunnel Shade — shaded (relocated) JARs of third-party libraries for Apache SeaTunnel.

Each module wraps a single third-party library, relocating its packages under `org.apache.seatunnel.shade.*` to avoid classpath conflicts when SeaTunnel itself depends on different versions of the same libraries.

This source tree targets **3.0.2**. See the [release notes](RELEASE_NOTES.txt) for the changes since 3.0.1.

## Modules

| Module                           | Library | Library version in 3.0.2 |
|----------------------------------|---------|---------|
| `seatunnel-shade-hazelcast`      | Hazelcast | 5.3.5 |
| `seatunnel-shade-hadoop3-uber`   | Hadoop Client | 3.4.3 |
| `seatunnel-shade-jackson`        | Jackson | 2.18.11 |
| `seatunnel-shade-guava`          | Guava | 27.0-jre |
| `seatunnel-shade-hadoop-aws`     | Hadoop AWS | 3.4.3 |
| `seatunnel-shade-arrow`          | Apache Arrow | 15.0.1 |
| `seatunnel-shade-hikari`         | HikariCP | 4.0.3 |
| `seatunnel-shade-thrift-service` | Apache Doris Thrift | 1.0.0 |
| `seatunnel-shade-janino`         | Janino | 3.1.12 |
| `seatunnel-shade-scala-compiler` | Scala Compiler | 2.12.15 |
| `seatunnel-shade-jetty`          | Jetty | 9.4.58.v20250814 |
| `seatunnel-shade-commons-lang3`  | Commons Lang3 | 3.18.0 |
| `seatunnel-shade-calcite`        | Apache Calcite | 1.38.0 |
| `seatunnel-shade-jackson-yaml`   | Jackson | 2.18.11 |

## Build

Use Java 11 or later for the Hazelcast 5.3 runtime.

```bash
# Full build (skip tests, skip RAT license check)
mvn -B -DskipTests -Drat.skip=true clean install

# Build with parallelism
mvn -B -DskipTests -Drat.skip=true -T 2C clean install

# Build single module + dependencies
mvn -B -DskipTests -pl seatunnel-shade-guava -am clean install

# Build single module only (no dependencies)
mvn -B -DskipTests -pl seatunnel-shade-guava clean install
```

The builds of `seatunnel-shade-hadoop3-uber` and `seatunnel-shade-hadoop-aws` both use Hadoop 3.4.3 (`3.4.3-3.0.2`).
For Hadoop logging, SeaTunnel supplies its Log4j 2 SLF4J binding and Log4j 1.2 API bridge at runtime. Standalone consumers must supply a compatible logging setup.

## Release

### Third-party licenses in 3.0.2

Each JAR lists its bundled licenses in `META-INF/LICENSE`. The following components are distributed in binary form only. Their source code is available from the linked projects or Maven Central.

| Module | Component | License |
| --- | --- | --- |
| Calcite | [Jakarta Transactions](https://github.com/eclipse-ee4j/jta-api/tree/1.3.3) | EPL-2.0 |
| Hadoop3 Uber and Jetty | [Servlet API](https://jcp.org/en/jsr/detail?id=340) | CDDL-1.0 |
| Hadoop3 Uber | [JSP API](https://jcp.org/en/jsr/detail?id=245) and [JAX-RS API](https://jcp.org/en/jsr/detail?id=311) | CDDL-1.0 |
| Hadoop3 Uber | [Jersey](https://github.com/javaee/jersey-1.x) and [JAXB API](https://github.com/javaee/jaxb-spec) | CDDL-1.1 |
| Scala Compiler | [Lato](https://www.latofonts.com/) and [Source Code Pro](https://github.com/adobe-fonts/source-code-pro/tree/1.017) fonts | SIL OFL-1.1 |
| Thrift Service | [Common Annotations API](https://jcp.org/en/jsr/detail?id=250) | CDDL-1.0 |

### Optional OpenSSL provider for S3A and ABFS

The Hadoop AWS and Hadoop3 Uber JARs do not bundle WildFly OpenSSL. Its
[DirectByteBufferDeallocator](https://github.com/wildfly-security/wildfly-openssl/blob/2.2.5.Final/java/src/main/java/org/wildfly/openssl/util/DirectByteBufferDeallocator.java)
carries an LGPL-2.1-or-later header. S3A defaults to JSSE. ABFS in `Default`
mode falls back to JSSE when the OpenSSL provider is absent.

If you set `fs.s3a.ssl.channel.mode` or `fs.azure.ssl.channel.mode` to
`OpenSSL`, install [WildFly OpenSSL 2.2.5.Final](https://repo.maven.apache.org/maven2/org/wildfly/openssl/wildfly-openssl/2.2.5.Final/)
on the same runtime classpath as the Hadoop JARs on each node and follow
the [provider's native library instructions](https://github.com/wildfly-security/wildfly-openssl/tree/2.2.5.Final).
For Maven applications, add `org.wildfly.openssl:wildfly-openssl:2.2.5.Final`
with runtime scope.

### Full release

Deploy all modules from a prepared release checkout. Set both the root POM version and
`seatunnel.shade.version`, together with every child POM's parent version, to the release
version before deploying. For 3.0.2, all three use `3.0.2`.

```bash
mvn -B -DskipTests -Drat.skip=true clean deploy
```

### Partial release (one or a few modules)

When upstream SeaTunnel changes only affect a subset of shade modules, use `-pl` to deploy only the changed modules. Running a full deploy would hit already-published versions and fail with a Nexus 400 error.

**Example**: SeaTunnel added a Calcite plugin and aligned the Scala version — only 3 modules need redeploy.

**Steps**:

```bash
# 1. Verify locally (skip GPG signing)
mvn -B -DskipTests -Drat.skip=true -Dgpg.skip=true \
  -pl seatunnel-shade-calcite,seatunnel-shade-janino,seatunnel-shade-scala-compiler \
  clean install

# 2. Check JAR sizes under target/, then deploy to Apache repository
mvn -B -DskipTests -Drat.skip=true \
  -pl seatunnel-shade-calcite,seatunnel-shade-janino,seatunnel-shade-scala-compiler \
  clean deploy
```

**Key points**:

- **Full release (all modules)**: Set `seatunnel.shade.version` in root `pom.xml` and use `${library.version}-${seatunnel.shade.version}` for all module versions. Root POM `<version>` and every child POM's parent version must be the actual release version (e.g. `3.0.2`, not `${revision}`).
- **Incremental release (partial modules)**: After the parent POM is released, its `<properties>` cannot be updated in a new release. Override the library version in the child module's own `<properties>` block, then use the same `${lib.version}-${seatunnel.shade.version}` expression — it will resolve to the child's property value, not the parent's. The version string must differ from already-published artifacts to avoid a Nexus 400 conflict.
- **For a partial release**, run `mvn clean deploy` with `-pl` — unchanged modules must not be redeployed, or Nexus will reject them with a 400 error.
- If only the shade plugin configuration changed (not the library version), you must bump the version manually before deploying.

**Background**: The shade project must release before its consumers (e.g. `apache/seatunnel`) can build. Once `seatunnel-shade:3.0.1` is published, its POM properties are frozen. A child module that continues referencing the parent's property will resolve to the old value, since the parent's `<properties>` cannot be updated in an incremental release. The fix is to declare the updated property in the child module's own `<properties>` block — Maven child properties override parent properties, so the same version expression produces the new value. Prepare a partial release from the published baseline (`v3.0.1`), retaining its released parent and shade suffix rather than using `main`'s snapshot parent.

**Incremental release example** (upgrading Hazelcast `5.1.7` → `5.3.5`):

Parent `pom.xml` (already released, cannot be changed):
```xml
<hazelcast.version>5.1.7</hazelcast.version>
```

Child `seatunnel-shade-hazelcast/pom.xml` **before** incremental release:
```xml
<parent>
    <groupId>org.apache.seatunnel</groupId>
    <artifactId>seatunnel-shade</artifactId>
    <version>3.0.1</version>
</parent>

<artifactId>seatunnel-shade-hazelcast</artifactId>
<version>${hazelcast.version}-${seatunnel.shade.version}</version>
```

Child `seatunnel-shade-hazelcast/pom.xml` **after** incremental release:
```xml
<parent>
    <groupId>org.apache.seatunnel</groupId>
    <artifactId>seatunnel-shade</artifactId>
    <version>3.0.1</version>
</parent>

<artifactId>seatunnel-shade-hazelcast</artifactId>
<version>${hazelcast.version}-${seatunnel.shade.version}</version>   <!-- resolves to 5.3.5-3.0.1 -->

<properties>
    <hazelcast.version>5.3.5</hazelcast.version>   <!-- overrides parent's property -->
</properties>
```

Deploy with `-pl` to avoid touching unchanged modules:
```bash
mvn -B -DskipTests -Drat.skip=true -pl seatunnel-shade-hazelcast clean deploy
```

### Tagging

```bash
git tag v3.0.2
git push origin v3.0.2
```

Use a new tag for every release. Do not move existing release tags.

## Adding a new module

1. Add the new module to `<modules>` and `<properties>` in root `pom.xml`.

2. Create the module POM following `seatunnel-shade-commons-lang3/pom.xml` (Pattern A — produces `original-` + shaded JAR):

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" ...>
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.apache.seatunnel</groupId>
        <artifactId>seatunnel-shade</artifactId>
        <version>3.0.2</version>
    </parent>

    <artifactId>seatunnel-shade-xxx</artifactId>
    <version>${xxx.version}-${seatunnel.shade.version}</version>
    <name>SeaTunnel : Shade : Xxx</name>

    <dependencies>
        <dependency>
            <groupId>...</groupId>
            <artifactId>...</artifactId>
            <version>${xxx.version}</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-shade-plugin</artifactId>
                <executions>
                    <execution>
                        <goals>
                            <goal>shade</goal>
                        </goals>
                        <phase>package</phase>
                        <configuration>
                            <createDependencyReducedPom>true</createDependencyReducedPom>
                            <dependencyReducedPomLocation>${project.basedir}/target/dependency-reduced-pom.xml</dependencyReducedPomLocation>
                            <filters>
                                <filter>
                                    <artifact>*:*</artifact>
                                    <excludes>
                                        <exclude>META-INF/*.SF</exclude>
                                        <exclude>META-INF/*.DSA</exclude>
                                        <exclude>META-INF/*.RSA</exclude>
                                    </excludes>
                                </filter>
                            </filters>
                            <relocations>
                                <relocation>
                                    <pattern>original.package</pattern>
                                    <shadedPattern>${seatunnel.shade.package}.original.package</shadedPattern>
                                </relocation>
                            </relocations>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>flatten-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## Updating SeaTunnel after release

After publishing new shade artifacts, the SeaTunnel project (`apache/seatunnel`) needs corresponding changes to consume the updated versions.

### 1. Update version properties

In SeaTunnel's root `pom.xml`, each shade module has a corresponding version property:

```xml
<properties>
    <seatunnel.shade.version>3.0.2</seatunnel.shade.version>
    <seatunnel.shade.hazelcast.version>5.3.5</seatunnel.shade.hazelcast.version>
    <seatunnel.shade.guava.version>27.0-jre</seatunnel.shade.guava.version>
    <seatunnel.shade.janino.version>3.1.12</seatunnel.shade.janino.version>
    <seatunnel.shade.scala-compiler.version>2.12</seatunnel.shade.scala-compiler.version>
    <seatunnel.shade.calcite.version>1.38.0</seatunnel.shade.calcite.version>
    <!-- ... other shade modules ... -->
</properties>
```

The effective dependency version is assembled as `${seatunnel.shade.<lib>.version}-${seatunnel.shade.version}` (e.g. `1.38.0-3.0.2`).

When a shade module is updated, bump the corresponding `<lib>.version` property. For example, after a partial release upgrading Hazelcast from `5.1.7` to `5.3.5`:

```diff
- <seatunnel.shade.hazelcast.version>5.1.7</seatunnel.shade.hazelcast.version>
+ <seatunnel.shade.hazelcast.version>5.3.5</seatunnel.shade.hazelcast.version>
```

If the `seatunnel.shade.version` itself changes (e.g. `3.0.1` → `3.0.2`), it affects **all** shade dependencies and every module must be republished.

### 2. Declare the shaded dependency

All shade modules are centrally managed in SeaTunnel's root `<dependencyManagement>`. For new shade modules, add a corresponding entry following the standard pattern:

```xml
<dependency>
    <groupId>org.apache.seatunnel</groupId>
    <artifactId>seatunnel-shade-<name></artifactId>
    <version>${seatunnel.shade.<name>.version}-${seatunnel.shade.version}</version>
</dependency>
```

Existing modules (14 in total) follow this pattern:

```xml
<dependency>
    <groupId>org.apache.seatunnel</groupId>
    <artifactId>seatunnel-shade-hadoop3-uber</artifactId>
    <version>${seatunnel.shade.hadoop.version}-${seatunnel.shade.version}</version>
</dependency>
<dependency>
    <groupId>org.apache.seatunnel</groupId>
    <artifactId>seatunnel-shade-guava</artifactId>
    <version>${seatunnel.shade.guava.version}-${seatunnel.shade.version}</version>
</dependency>
<dependency>
    <groupId>org.apache.seatunnel</groupId>
    <artifactId>seatunnel-shade-jackson</artifactId>
    <version>${seatunnel.shade.jackson.version}-${seatunnel.shade.version}</version>
</dependency>
<dependency>
    <groupId>org.apache.seatunnel</groupId>
    <artifactId>seatunnel-shade-calcite</artifactId>
    <version>${seatunnel.shade.calcite.version}-${seatunnel.shade.version}</version>
</dependency>
<!-- ... remaining modules follow the same pattern ... -->
```

### Summary checklist

For each changed shade module:

| Step | Location in SeaTunnel |
|------|----------------------|
| Bump version property | Root `pom.xml` → `<properties>` → `seatunnel.shade.<lib>.version` |
| Declare dependency (if consumed) | Root `pom.xml` → `<dependencyManagement>` |
| Update code imports | All `.java` files using the library |
