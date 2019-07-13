# 多Profile支持

Maven + Spring boot 可以在打包时确定运行环境，以支持同一套代码在不同环境中使用不同配置的目的

## Maven 多 Profile

在 pom.xml 中定义多个 profile 我们使用 `deploy.type` 来激活 Spring boot 的特定 Profile

```xml
<profiles>
    <profile>
        <id>qa</id>
        <properties>
            <deploy.type>qa</deploy.type>
        </properties>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
    </profile>
    <profile>
        <id>test</id>
        <properties>
            <deploy.type>test</deploy.type>
        </properties>
    </profile>
</profiles>
```

## Spring boot 多 Profile

`application.properties` 文件中定义通用的配置，这个 `deploy.type` 在maven 打包时确定

```properties
spring.profiles.active=@deploy.type@
```

按照 [Spring boot 的规范](https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html#boot-features-external-config-profile-specific-properties)， application-{profile}.properties 格式命名特定 profile 的配置，用于提供不同环境生效不同配置

## 如何操作

### 命令行

```bash
cd xx   #项目根目录
mvn clean package -Pqa -DskipTests  # 先清空编译目录，生效 maven qa profile, 跳过测试步骤
java -Dfile.encoding=UTF-8 -classpath xxx  me.rainstorm.boot.BootTestApplication # 这步没有测试，从 idea 的 console 中复制简化后的命令
```

### IDEA 工具

IDEA 集成 Maven 一键切换 Profile

![配置执行时打包](http://image.rainstorm.vip/boot-init/wiki/idea-mvn-profile.png)

1. 配置执行时 mvn 命令，做到每次运行重新打包
2. Active Profiles 不能填，否则会覆盖下面的切换配置
3. 激活特定的 Profile
4. 点击运行项目即可查看
5. `me.rainstorm.boot.dao-access-time-warn-threshold` 配置 `qa` 和 `test` 环境配置的值不同，运行以后会有不同的值输出

![](http://image.rainstorm.vip/boot-init/wiki/mvn-profile-active.jpeg)

```java
@Configuration
@ConfigurationProperties(prefix = SelfDefineProperties.SELF_DEFINE_GLOBAL_PREFIX)
@Data
public class SelfDefineProperties {
    private static final String CATEGORY = SelfDefineProperties.class.getSimpleName();
    public static final String SELF_DEFINE_GLOBAL_PREFIX = "me.rainstorm.boot";


    // ....

    private Integer daoAccessTimeWarnThreshold = 200;

    @PostConstruct
    private void post() {
        LogUtil.info(LogBuilder.init(CATEGORY, "post")
                .setMessage(String.format("daoAccessTimeWarnThreshold: %s", daoAccessTimeWarnThreshold)).build());
    }
}
```

```
2019-07-13 16:24:23,354 [restartedMain] INFO  com.rainstorm.boot.skyLog - [SelfDefineProperties][post][][] - ; message: daoAccessTimeWarnThreshold: 400
```
