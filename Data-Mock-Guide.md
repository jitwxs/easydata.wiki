基本数据类型支持：

```java
final Double aDouble = EasyMock.run(double.class);
```

包装数据类型支持：

```java
final Integer integer = EasyMock.run(Integer.class);
```

---

数组支持：

```java
final char[] chars = EasyMock.run(char[].class);
```

多维数组支持：

```java
final boolean[][][] booleans = EasyMock.run(boolean[][][].class);
```

---

Java 枚举支持：

```java
@Getter
@AllArgsConstructor
public enum SexEnum {
    MALE,
    FEMALE
}
```

```java
final SexEnum sexEnum = EasyMock.run(SexEnum.class);
```

Protobuf 枚举支持：

```protobuf
enum SexEnum {
  DEFAULT_SEX = 0;
  MALE = 1;
  FEMALE = 2;
}
```

```java
final EnumProto.SexEnum sexEnum = EasyMock.run(EnumProto.SexEnum.class);
```

---

Java 对象支持：

```java
final OrderEvaluate orderEvaluate = EasyMock.run(OrderEvaluate.class);
```

Protobuf 对象支持：

```java
final MessageProto.OrderEvaluate orderEvaluate = EasyMock.run(MessageProto.OrderEvaluate.class);
```

---

集合支持：

```java
final List<String> stringList = EasyMock.run(new TypeKit<List<String>>() {
});
```

Map 支持：

```java
final Map<Boolean, Set<BigDecimal>> listMap = EasyMock.run(new TypeKit<Map<Boolean, Set<BigDecimal>>>() {
});
```

---

更多示例请参考：

- com.github.jitwxs.easydata.core.mock.EasyMockTest
- com.github.jitwxs.easydata.sample.core.mock.EasyMockTest

