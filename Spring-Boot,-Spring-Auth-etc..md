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
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/css/stylesLogin.css", "/js/scriptLogin.js", "/login").permitAll()
                .anyRequest().authenticated()
            )
            .formLogin(form -> form
                .loginPage("/login")
                .permitAll()
            )
            .logout(logout -> logout
                .logoutRequestMatcher(new AntPathRequestMatcher("/logout"))
                .permitAll()
            )
            .sessionManagement(sess -> sess
                .sessionCreationPolicy(org.springframework.security.config.http.SessionCreationPolicy.ALWAYS)
            );

        return http.build();
    }
```

Also Overriding UserDetailService.