### Spring Boot:
``` 
// Spring Boot
implementation("org.springframework.boot:spring-boot-starter")
implementation("org.springframework.boot:spring-boot-starter-web") // For web functionality
implementation("org.springframework.boot:spring-boot-starter-security")

// And in logging:
implementation("org.springframework.boot:spring-boot-starter-logging")
```
Spring paths and @Value returns from YAML:
```spring:
  security:
    user:
      name here
      password here
    basic:
      enabled: false
  application:
    name: edu
  datasource:
    url and port for postgres
    hikari:
      username here
      password here
  jpa:
    hibernate:
      ddl-auto: create-drop
    open-in-view: true
  thymeleaf:
    prefix: classpath:/templates/
    suffix: .html
    mode: HTML
    encoding: UTF-8
  resources:
    static-locations: classpath:/public/, classpath:/static/, classpath:/images/
  upload:
    directory: ./uploads
```

### Spring Auth:
`implementation("org.springframework.boot:spring-boot-starter-security")`
Extending WebSecurityConfigurerAdapter
```
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http
            .authorizeRequests()
                .antMatchers("/login").permitAll() // Allow open access to certain pages
                .anyRequest().authenticated() // All other pages require authentication
            .and()
            .formLogin()
                .loginPage("/login")
                .permitAll()
            .and()
            .logout()
                .permitAll();
    }
```

Also Overriding UserDetailService.