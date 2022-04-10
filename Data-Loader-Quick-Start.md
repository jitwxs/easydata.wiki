在本节中，将为您快速展示 easydata 的数据加载功能。

> 本页面源码见：[com.github.jitwxs.easydata.sample.bean.WebsiteUserTest](https://github.com/jitwxs/easydata/blob/master/easydata-sample/src/test/java/com/github/jitwxs/easydata/sample/bean/WebsiteUserTest.java)

## 01 数据准备

首先我使用 [mockaroo](https://www.mockaroo.com) 随机生成测试数据，假设数据格式如下：

![](./img/20220329234148791.png)

创建对应的 Java Bean:

```java
@Data
public class WebsiteUser {

    private int id;

    private String firstName;

    private String lastName;

    private int age;

    private String email;

    private SexEnum gender;

    private String ipAddress;

    private String agent;

    private LocalDateTime createTime;
}
```

## 02 本地数据加载

### 2.1 加载 CSV 数据

在 `resouces` 目录下创建 *easydata/loader/website_user.csv* 文件，文件内容如下：

```csv
id,first_name,last_name,age,email,gender,ip_address,agent,create_time
1,Pepito,MacShane,2,pmacshane0@mashable.com,Male,229.152.71.123,"Mozilla/5.0 (Macintosh; U; Intel Mac OS X 10_5_8; zh-tw) AppleWebKit/533.16 (KHTML, like Gecko) Version/5.0 Safari/533.16",2022-03-28 17:11:06
2,Con,Dine-Hart,48,cdinehart1@omniture.com,Female,232.143.248.181,Mozilla/5.0 (Windows NT 6.2; rv:21.0) Gecko/20130326 Firefox/21.0,2021-09-05 02:33:50
3,Amelita,Pennoni,77,apennoni2@state.gov,Female,76.91.68.251,"Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/27.0.1453.93 Safari/537.36",2021-10-28 10:13:10
4,Sheela,O'Shiel,94,soshiel3@arstechnica.com,Female,127.230.59.89,Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:25.0) Gecko/20100101 Firefox/25.0,2021-03-30 06:30:47
5,Thacher,Okenfold,76,tokenfold4@purevolume.com,Bigender,172.53.50.228,"Mozilla/5.0 (Windows NT 6.2) AppleWebKit/537.4 (KHTML, like Gecko) Chrome/22.0.1229.94 Safari/537.4",2021-12-05 18:53:14
```

编写用例：

```java
@Test
public void loadCsv() {
    final LoaderProperties properties = LoaderProperties.builder().url("/easydata/loader/website_user.csv").build();

    final List<WebsiteUser> userList = Loader.FILE_LOADER.loading(WebsiteUser.class, properties);

    Assertions.assertNotNull(userList);
    Assertions.assertEquals(5, userList.size());
}
```

### 2.2 加载 JSON 数据

在 `resouces` 目录下创建 *easydata/loader/website_user.json* 文件，文件内容如下：

```json
[{
  "id": 1,
  "first_name": "Karlyn",
  "last_name": "Chaize",
  "age": 82,
  "email": "kchaize0@wikispaces.com",
  "gender": "Female",
  "ip_address": "240.224.4.223",
  "agent": "Mozilla/5.0 (X11; Linux i686) AppleWebKit/535.2 (KHTML, like Gecko) Ubuntu/11.10 Chromium/15.0.874.120 Chrome/15.0.874.120 Safari/535.2",
  "create_time": "2022-01-03 15:28:19"
}, {
  "id": 2,
  "first_name": "Nollie",
  "last_name": "Tunny",
  "age": 2,
  "email": "ntunny1@cdc.gov",
  "gender": "Genderqueer",
  "ip_address": "3.251.168.196",
  "agent": "Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/29.0.1547.62 Safari/537.36",
  "create_time": "2021-08-01 19:44:45"
}, {
  "id": 3,
  "first_name": "Almeria",
  "last_name": "MacGebenay",
  "age": 55,
  "email": "amacgebenay2@sitemeter.com",
  "gender": "Non-binary",
  "ip_address": "201.32.93.245",
  "agent": "Mozilla/5.0 (Windows NT 7.1) AppleWebKit/534.30 (KHTML, like Gecko) Chrome/12.0.742.112 Safari/534.30",
  "create_time": "2021-09-27 15:11:51"
}, {
  "id": 4,
  "first_name": "Shurwood",
  "last_name": "Beedom",
  "age": 31,
  "email": "sbeedom3@bizjournals.com",
  "gender": "Male",
  "ip_address": "63.214.99.76",
  "agent": "Mozilla/5.0 (X11; NetBSD) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/27.0.1453.116 Safari/537.36",
  "create_time": "2022-03-12 17:26:30"
}, {
  "id": 5,
  "first_name": "Jarid",
  "last_name": "Laden",
  "age": 94,
  "email": "jladen4@apache.org",
  "gender": "Male",
  "ip_address": "57.162.181.250",
  "agent": "Mozilla/5.0 (Windows NT 6.0; WOW64) AppleWebKit/534.24 (KHTML, like Gecko) Chrome/11.0.696.34 Safari/534.24",
  "create_time": "2021-11-22 00:03:23"
}]
```

编写用例：

```java
@Test
public void loadJson() {
    final LoaderProperties properties = LoaderProperties.builder().url("/easydata/loader/website_user.json").build();

    final List<WebsiteUser> userList = Loader.FILE_LOADER.loading(WebsiteUser.class, properties);

    Assertions.assertNotNull(userList);
    Assertions.assertEquals(5, userList.size());
}
```

## 03 远程数据

### 2.3 加载数据库数据

这里我使用 `testcontainer` 进行测试，你也可以将以下 DDL 语句创建在本地的数据库中。

```sql
create table website_user (
                           id INT,
                           first_name VARCHAR(50),
                           last_name VARCHAR(50),
                           age INT,
                           email VARCHAR(50),
                           gender VARCHAR(50),
                           ip_address VARCHAR(20),
                           agent VARCHAR(128),
                           create_time DATE
);
insert into website_user (id, first_name, last_name, age, email, gender, ip_address, agent, create_time) values (1, 'Bobbie', 'Nevill', 58, 'bnevill0@google.com', 'Female', '116.182.208.91', 'Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:16.0.1) Gecko/20121011 Firefox/21.0.1', '2021-08-29 00:05:19');
insert into website_user (id, first_name, last_name, age, email, gender, ip_address, agent, create_time) values (2, 'Sibyl', 'Bezants', 25, 'sbezants1@zimbio.com', 'Non-binary', '248.28.91.246', 'Mozilla/5.0 (X11; Linux i686) AppleWebKit/534.30 (KHTML, like Gecko) Chrome/12.0.742.91 Chromium/12.0.742.91 Safari/534.30', '2021-09-16 16:32:38');
insert into website_user (id, first_name, last_name, age, email, gender, ip_address, agent, create_time) values (3, 'Melesa', 'Hutchins', 38, 'mhutchins2@printfriendly.com', 'Female', '87.22.197.179', 'Mozilla/5.0 (Windows NT 5.1) AppleWebKit/535.1 (KHTML, like Gecko) Chrome/14.0.815.0 Safari/535.1', '2021-07-13 07:41:06');
insert into website_user (id, first_name, last_name, age, email, gender, ip_address, agent, create_time) values (4, 'Sigismundo', 'Galloway', 78, 'sgalloway3@histats.com', 'Male', '145.67.209.103', 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10_7_2) AppleWebKit/535.1 (KHTML, like Gecko) Chrome/14.0.835.186 Safari/535.1', '2021-10-03 23:21:23');
insert into website_user (id, first_name, last_name, age, email, gender, ip_address, agent, create_time) values (5, 'Cristin', 'MacHarg', 71, 'cmacharg4@ox.ac.uk', 'Genderqueer', '102.92.94.22', 'Mozilla/5.0 (Windows NT 6.2; rv:22.0) Gecko/20130405 Firefox/23.0', '2022-01-15 11:59:25');
```

编写用例：

```java
@Container
private static final JdbcDatabaseContainer container = new MySQLContainer()
    .withDatabaseName("MOCK_DB")
    .withInitScript("easydata/sql/website_user.sql");

@Test
public void loadMySQL() {
    final MySQLConnection connection = new MySQLConnection(
                container.getDriverClassName(),
                container.getUsername(),
                container.getPassword(),
                container.getJdbcUrl());

    final LoaderProperties properties = LoaderProperties.builder().url("SELECT * FROM website_user").build();

    final List<WebsiteUser> userList = new Loader(connection).loading(WebsiteUser.class, properties);

    Assertions.assertNotNull(userList);
    Assertions.assertEquals(5, userList.size());
}
```
