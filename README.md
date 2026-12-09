# EXPERIMENT 5

## Title
Setting Up Spring Security in a Spring Boot Project

## AIM
To write a program for setting up Spring Security in a Spring Boot project to secure endpoints with Basic Authentication and role-based access control.

## SOFTWARE REQUIREMENTS
- Java JDK 17
- IntelliJ IDEA
- Spring Boot
- Spring Web
- Spring Security
- Maven
- Postman or Web Browser

## THEORY

**Spring Security:** Spring Security is a framework that provides authentication and authorization features for Java applications. It protects applications against unauthorized access.

**Authentication:** Authentication is the process of verifying the identity of a user using credentials such as a username and password.

**Authorization:** Authorization determines what resources or operations an authenticated user is allowed to access.

**Basic Authentication:** Basic Authentication is an HTTP authentication mechanism in which the client sends a username and password in the HTTP Authorization header. It should be used over HTTPS in production.

**Role-Based Access Control (RBAC):** RBAC is a security mechanism in which permissions are assigned based on user roles, such as USER and ADMIN.

**In-Memory Authentication:** In-memory authentication stores user details in the application's memory instead of using a database. It is useful for demonstrations and testing.

## ALGORITHM

1. Create a Spring Boot project using Spring Initializr.
2. Add Spring Web and Spring Security dependencies.
3. Create a security configuration class.
4. Configure a SecurityFilterChain to define endpoint access rules.
5. Configure a PasswordEncoder to securely encode passwords.
6. Create in-memory users with usernames, passwords, and roles using InMemoryUserDetailsManager.
7. Create a REST controller with public, private, user, and admin endpoints.
8. Run the Spring Boot application.
9. Test the endpoints using a browser or Postman.
10. Verify authentication and role-based authorization.

## PROGRAM CODE

### 1. pom.xml

Add the following dependencies inside the dependencies section:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

### 2. SecurityConfig.java

```java
package com.example.demo.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.Customizer;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.provisioning.InMemoryUserDetailsManager;
import org.springframework.security.web.SecurityFilterChain;

@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http)
            throws Exception {

        http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public").permitAll()
                .requestMatchers("/admin").hasRole("ADMIN")
                .requestMatchers("/user").hasAnyRole("USER", "ADMIN")
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults());

        return http.build();
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    @Bean
    public InMemoryUserDetailsManager userDetailsService() {

        UserDetails user = User.builder()
                .username("user")
                .password(passwordEncoder().encode("password"))
                .roles("USER")
                .build();

        UserDetails admin = User.builder()
                .username("admin")
                .password(passwordEncoder().encode("admin123"))
                .roles("ADMIN")
                .build();

        return new InMemoryUserDetailsManager(user, admin);
    }
}
```

### 3. HelloController.java

```java
package com.example.demo.controller;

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
        return "Welcome USER! You have user access.";
    }

    @GetMapping("/admin")
    public String adminEndpoint() {
        return "Welcome ADMIN! You have administrator access.";
    }
}
```

### 4. SpringSecurityDemoApplication.java

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringSecurityDemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringSecurityDemoApplication.class, args);
    }
}
```

## EXECUTION PROCEDURE

1. Open IntelliJ IDEA and create a new Spring Boot project named `spring-security-demo`.
2. Select Maven as the build system and Java 17 as the JDK.
3. Add Spring Web, Spring Security, and Spring Boot DevTools dependencies.
4. Create a package named `config` and create `SecurityConfig.java`.
5. Configure the security filter chain to permit public access and protect private endpoints.
6. Configure BCrypt password encoding and create in-memory users with USER and ADMIN roles.
7. Create a package named `controller` and create `HelloController.java`.
8. Define REST endpoints for public, private, user, and admin access.
9. Run the main Spring Boot application class.
10. Test the endpoints using Postman or a web browser.

## TEST CASES

<img width="1600" height="781" alt="image" src="https://github.com/user-attachments/assets/d6e85c45-3374-4945-b301-26f4d587212d" />


<img width="1600" height="786" alt="image" src="https://github.com/user-attachments/assets/68382170-da3f-4d14-af07-decbd46c1775" />


<img width="1600" height="791" alt="image" src="https://github.com/user-attachments/assets/967e6d73-1aa5-4bcd-8ec6-f759ffb78bb9" />


<img width="1600" height="766" alt="image" src="https://github.com/user-attachments/assets/3a2e5c54-6d79-4659-9144-863530b9c031" />



## RESULT

Thus, Spring Security was successfully configured in a Spring Boot application using Basic Authentication and role-based access control. Public and secured REST endpoints were created and tested, and access permissions were verified using different user roles.
