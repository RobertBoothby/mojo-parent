# Mojo Parent

Parent POM for Maven plugins and Mojos in the `com.robertboothby` namespace.

## Using version 0.4.0

Use JDK 27 and Maven 3.10.3. In a child project, add the following after
`<modelVersion>` and use `maven-plugin` packaging.

```xml
<parent>
    <groupId>com.robertboothby</groupId>
    <artifactId>maven-plugin-parent</artifactId>
    <version>0.4.0</version>
    <relativePath/>
</parent>
```

Child plugins target Java 27 by default and require Java 27 or later to run.
The `maven.compiler.release` property controls both compilation and the Java
requirement in the generated plugin descriptor. The parent manages build plugin
versions and provides Maven Core, Maven Plugin Tools annotations, and JUnit 4
for tests.

To try the parent locally before publication, run `mvn install` in this directory.

## Publishing to Maven Central

1. Check that the release version in the POM and the example above match.
2. Confirm that the `central` server in `~/.m2/settings.xml` uses a valid
   [Central Portal token](https://central.sonatype.org/publish/generate-portal-token/).
3. Run `mvn -Prelease clean verify` to sign the POM locally. Check the signature
   with `gpg --verify target/maven-plugin-parent-0.4.0.pom.asc pom.xml`.
4. Commit the verified changes and tag the release commit (for example, `0.4.0-RELEASE`).
5. **Run `mvn -Prelease clean deploy` only when ready to publish.** The
   [Central Publishing plugin](https://central.sonatype.org/publish/publish-portal-maven/)
   automatically publishes after validation because `autoPublish` is enabled.
6. Check [Central Portal deployments](https://central.sonatype.com/publishing/deployments)
   for the `Published` status. Maven can finish while publication is still in progress.
