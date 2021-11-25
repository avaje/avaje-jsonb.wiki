# Dependencies

Add dependency for `avaje-jsonb`

```xml
<dependency>
  <groupId>io.avaje</groupId>
  <artifactId>avaje-jsonb</artifactId>
  <version>0.5</version>
</dependency>
```

Add `avaje-jsonb-generator` annotation processor as provided scope dependency.
```xml
<!-- annotation processor -->
<dependency>
  <groupId>io.avaje</groupId>
  <artifactId>avaje-jsonb-generator</artifactId>
  <version>0.5</version>
  <scope>provided</scope>
</dependency>
```

## maven-compiler-plugin

If annotation processors are already specified via `build / plugins / plugin / maven-compiler-plugin` 
then instead of adding `avaje-jsonb-generator` as a provided scope dependency we should instead add
it to the configuration of `maven-compiler-plugin` like:

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <configuration>
    <annotationProcessorPaths> <!-- All annotation processors specified here -->
      <path>
        <groupId>io.avaje</groupId>
        <artifactId>avaje-jsonb-generator</artifactId>
        <version>0.5</version>
      </path>
      <path>
          ... other annotation processor ...
      </path>
    </annotationProcessorPaths>
  </configuration>
</plugin>
``` 