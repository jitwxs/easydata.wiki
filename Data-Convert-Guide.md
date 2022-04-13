`Data Convert` 是 Data Verify 功能的副产品，可以通过以下 API 直接使用：

```java
@Test
public void testConvert() {
    final ConvertProvider provider = ProviderFactory.delegate(ConvertProvider.class);

    final Boolean aBoolean = provider.convert("true", boolean.class);
    assertTrue(aBoolean);

    final Date date = provider.convert("1649809682988", Date.class);
    assertEquals(1649809682988L, date.getTime());

    final BigDecimal bigDecimal = provider.convert("15.666", BigDecimal.class);
    assertEquals(0, bigDecimal.compareTo(new BigDecimal("15.666")));
}
```

