https://start.spring.io/#!type=gradle-project&language=java&platformVersion=2.3.4.RELEASE&packaging=jar&jvmVersion=15&groupId=fhnw.dreamteam&artifactId=stocks-tracker&name=stocks-tracker&description=Tracks%20stocks%20owned%20on%20different%20platforms&packageName=fhnw.dreamteam.stocks-tracker&dependencies=mysql,postgresql,web,security,configuration-processor,devtools,testcontainers,lombok,h2,validation,sqlserver,data-jpa

Dependencies:
- MySQL Driver (Self explanatory)
- PostgreSQL Driver (Self explanatory)
- MS SQL Server Driver (Self explanatory)
- H2 Database (In-Memory Database)
- Lombok (https://springframework.guru/spring-boot-with-lombok-part-1/)
    - No need to define variable types specifically with var and val
        - var -> variable -> can change
        - val -> value -> cannot change
    - Replaces getters and setters with @Getter, @Setter
    - Creates constructors with @NoArgsConstructor, @AllArgsConstructor
    - Does the above two with @Data
    - Defines non null variables in arguments with @NotNull)
- Validation (https://reflectoring.io/bean-validation-with-spring-boot/)
    - Validate Request Body
    - Validate Path Variables and Request Parameters
    - Validate general Input (With Services)
    - Validate JPA (ORM) Entities)
    - Implement custom validators
    - Example:
        - @Min(1)
        - @Max(10)
        - @Pattern(regexp = "^[0-9]{1,3}\\.[0-9]{1,3}\\.[0-9]{1,3}\\.[0-9]{1,3}$") # (IP address)
- Security
- Web
    - ???
- DevTools
    - Automatic Restart of Server after changing something
    - Live Reload -> changes a resource in the browser after it being changed (???)
    - Remote debugging
- Testcontainers
    - Creates database instances with Docker Containers(???)
- Configuration Processor (https://stackoverflow.com/a/53708051/4156752)
    - Helps the IDE when creating the application.yml config
- Data JPA (https://thorben-janssen.com/what-is-spring-data-jpa-and-why-should-you-use-it/)
    - Create ORM Entities, called JPA in this case

TODO Implement:
- OpenAPI (https://springframework.guru/should-i-use-spring-rest-docs-or-openapi/)
- GraphQL and GraphiQL (https://www.baeldung.com/spring-graphql)
- JWT (https://github.com/jwtk/jjwt || https://dzone.com/articles/spring-boot-security-json-web-tokenjwt-hello-world)
