### Spring Boot:

### Spring Auth:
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