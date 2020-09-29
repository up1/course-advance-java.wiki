## Code coverage with Jacoco

File pom.xml
```
<plugins>
    ...
    <plugin>
        <groupId>org.jacoco</groupId>
        <artifactId>jacoco-maven-plugin</artifactId>
        <version>0.8.5</version>
        <executions>
            <execution>
                <goals>
                    <goal>prepare-agent</goal>
                </goals>
            </execution>

            <execution>
                <id>report</id>
                <phase>test</phase>
                <goals>
                    <goal>report</goal>
                </goals>
            </execution>
        </executions>
    </plugin>
</plugins>
```

Generate report
```
$mvnw jacoco:report
```


### References
* https://medium.com/@panachai.ny/spring-boot-init-and-improve-jacoco-code-coverage-on-spring-boot-bddd883c76eb