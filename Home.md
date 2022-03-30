## 01 Import Dependency

### 1.1 From Center Nexus [Recommend]

#### 1.1.1 Maven dependency

```xml
<dependency>
    <groupId>com.github.jitwxs</groupId>
    <artifactId>addax</artifactId>
    <version>${latest-version}</version>
    <scope>test</scope>
</dependency>
```

#### 1.1.2 Gradle

```
dependencies {
    testImplementation "com.github.jitwxs:addax:${latest-version}"
}
```

### 1.2 From Jitpack

#### 1.2.1 Maven dependency

Step1: Add the JitPack repository to your build file

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Step2: Add the dependency

```xml
<dependency>
    <groupId>com.github.jitwxs</groupId>
    <artifactId>addax</artifactId>
    <version>${latest-version}</version>
</dependency>
```

#### 1.2.2 Gradle

Step1: Add it in your root build.gradle at the end of repositories

```
allprojects {
    repositories {
    ...
    maven { url 'https://jitpack.io' }
    }
}
```

Step2: Add the dependency

```
dependencies {
	implementation 'com.github.jitwxs:addax:${latest-version}'
}
```

## 02 Build Requirements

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

## 03 Contributing

If you would like to contribute code you can do through GitHub by forking the repository and sending a pull request into the `master` branch.
