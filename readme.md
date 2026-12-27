# Mojo Parent

Parent POM for Maven plugins and Mojos in the `com.robertboothby` namespace.

## Using the 0.4.0 snapshot

With JDK 27 and Maven 3.10.3, run `mvn install` in this directory. In a child
project, add the following after `<modelVersion>` and use `maven-plugin` packaging.

```xml
<parent>
    <groupId>com.robertboothby</groupId>
    <artifactId>maven-plugin-parent</artifactId>
    <version>0.4.0-SNAPSHOT</version>
    <relativePath/>
</parent>
```

Child plugins target Java 27 by default and require Java 27 or later to run.
The `maven.compiler.release` property controls both compilation and the Java
requirement in the generated plugin descriptor. The parent manages build plugin
versions and provides Maven Core, Maven Plugin Tools annotations, and JUnit 4
for tests.
