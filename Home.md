![](https://badgen.net/github/stars/jitwxs/addax)![](https://badgen.net/github/forks/jitwxs/addax)![](https://badgen.net/github/release/jitwxs/addax)![](https://badgen.net/github/license/jitwxs/addax)

### Import Dependency

Maven dependency:

```xml
<dependency>
    <groupId>com.github.jitwxs</groupId>
    <artifactId>addax</artifactId>
    <version>${latest-version}</version>
    <scope>test</scope>
</dependency>
```

Or Using Gradle:

```json
dependencies {
    testImplementation "com.github.jitwxs:addax:${latest-version}"
}
```

### Build Requirements

- Java 1.8+ (tested with jdk8)
- Maven 3.0+ (tested with maven 3.6.3)

Once these are in place you can build addax with all tests with:

```
$ mvn clean install
```

If you don't have Docker running locally, you can skip tests with the `-DskipTests` flag set to true:

```
$ mvn clean install -DskipTests=true
```

### Contributing

If you would like to contribute code you can do through GitHub by forking the repository and sending a pull request into the `master` branch.
