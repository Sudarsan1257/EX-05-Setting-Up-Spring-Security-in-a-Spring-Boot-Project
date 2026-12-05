# EXP05-Setting-Up-Spring-Security-in-a-Spring-Boot-Project
## AIM:
To write a program for setting up Spring Security in a Spring Boot project to secure endpoints with basic authentication and role-based access control.

## ALGORITHM:
Create a Spring Boot Project with the following dependencies:

Spring Web

Spring Security

Spring Boot DevTools (optional)

Add Spring Security dependency in pom.xml (if not using Spring Initializr).

Create a configuration class extending WebSecurityConfigurerAdapter (or using SecurityFilterChain for newer Spring versions).

Define an in-memory user with username, password, and roles using UserDetailsService.

Secure your REST endpoints using annotations or in the security config class.

Run and test the app using a browser or Postman:

Secure endpoints will prompt for username and password.

## PROGRAM CODE:
### pom.xml (Dependencies)
```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-security</artifactId>
    </dependency>
</dependencies>
```
### SecurityConfig.java (Spring Boot 3.x / Spring Security 6+)
```java

package com.example.springsecurity;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http)
            throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .requestMatchers("/user").hasRole("USER")
                .requestMatchers("/admin").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .httpBasic(org.springframework.security.config.Customizer
                    .withDefaults());

        return http.build();
    }

    @Bean
    public InMemoryUserDetailsManager userDetailsService() {

        UserDetails user = User.builder()
                .username("user")
                .password("{noop}password")
                .roles("USER")
                .build();

        UserDetails admin = User.builder()
                .username("admin")
                .password("{noop}admin123")
                .roles("ADMIN")
                .build();

        return new InMemoryUserDetailsManager(user, admin);
    }
}

```
### HelloController.java
```java

package com.example.springsecurity;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

    @GetMapping("/public")
    public String publicEndpoint() {
        return "This is a public endpoint.";
    }

    @GetMapping("/private")
    public String privateEndpoint() {
        return "This is a secured endpoint. You are authenticated!";
    }

    @GetMapping("/user")
    public String userEndpoint() {
        return "Welcome USER! You have USER role access.";
    }

    @GetMapping("/admin")
    public String adminEndpoint() {
        return "Welcome ADMIN! You have ADMIN role access.";
    }
}

```
### Output 
#### Without Authentication (localhost:8080/public)
<img width="959" height="481" alt="image" src="https://github.com/user-attachments/assets/0813456a-8073-4465-9c73-36505e59e9e7" />

#### With Authentication (localhost:8080/private)
<img width="959" height="511" alt="image" src="https://github.com/user-attachments/assets/2f5867b3-47b2-4811-853b-b571201035ac" />
<img width="959" height="501" alt="image" src="https://github.com/user-attachments/assets/5c64cfe2-b56f-4b42-9a90-a4863f4f086f" />

#### With Authentication (localhost:8080/admin)
<img width="1918" height="1011" alt="image" src="https://github.com/user-attachments/assets/3de2ede0-0286-46bd-822d-f999d0c14620" />
<img width="1914" height="1008" alt="image" src="https://github.com/user-attachments/assets/7e845c71-c43d-4ef3-8c99-afc131946ebd" />

### Result
The Springboot Application to secure endpoints with basic authentication is successfully executed. 
