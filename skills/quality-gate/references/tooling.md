# Tooling

These settings have not been built or tested. Check current versions before using them.

## Maven: Google format with Spotless

```xml
<plugin>
  <groupId>com.diffplug.spotless</groupId>
  <artifactId>spotless-maven-plugin</artifactId>
  <version>3.10.4</version>
  <configuration>
    <java>
      <googleJavaFormat>
        <version>1.36.1</version>
        <style>GOOGLE</style>
      </googleJavaFormat>
      <removeUnusedImports/>
    </java>
  </configuration>
  <executions>
    <execution><goals><goal>check</goal></goals></execution>
  </executions>
</plugin>
```

Fix formatting with `mvn spotless:apply`. Newer formatter releases may not work with this plugin version.

## Also add
| Tool | Catches |
|------|---------|
| Error Prone | Bug patterns at compile time |
| NullAway | Null dereferences |
| SpotBugs | Bytecode-level defects |
| Checkstyle `google_checks.xml` | Naming and Javadoc rules a formatter cannot fix |
| typescript-eslint, eslint-plugin-react-hooks | Type and hook errors |
| hadolint | Dockerfile mistakes |
| Dependabot | Outdated or vulnerable dependencies |
