From build.gradle.kts before most recent pushes:
```
// Logging
implementation("org.slf4j:slf4j-api:1.7.36")
implementation("org.springframework.boot:spring-boot-starter-logging") // For Spring logging (should config logback)
```
Newest SB brings it itself.

logback.xml in resources defines the pattern and policy for logs. We log into "logs" folder at root.