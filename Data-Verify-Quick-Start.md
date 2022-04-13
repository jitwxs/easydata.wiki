Data Verify 用于比较两个对象是否相等，API 使用如下：

```java
@Test
public void testSimpleType() {
    assertDoesNotThrow(() -> EasyVerify.with(15, 15).verify());

    assertThrows(AssertionError.class, () -> EasyVerify.with(15.5, 15.4).verify());

    assertDoesNotThrow(() -> EasyVerify.with(true, true).verify());

    assertDoesNotThrow(() -> EasyVerify.with("HHH", "HHH").verify());
}
```

核心用法就是 `EasyVerify.with(xxx, yyy).verify()`;



对象类型也可以比较：

```java
final Student student = new Student();
student.setSex(EnumProto.SexEnum.MALE);
student.setName(EasyMock.run(String.class));

final Student student2 = new Student();
student2.setSex(EnumProto.SexEnum.MALE);
student2.setName(student.getName());

assertDoesNotThrow(() -> EasyVerify.with(student, student2).verify());
```

更多示例代码，请参考 com.github.jitwxs.easydata.sample.core.verify Test 包下内容。

