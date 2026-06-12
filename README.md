# Spring Boot - Mini application de gestion de livres

## Objectif

Créer une mini-application **Java Spring Boot** permettant de gérer des livres avec :

- inscription utilisateur
- connexion utilisateur
- ajout de livres
- affichage des livres
- modification des livres
- suppression des livres
- interface Thymeleaf
- style avec Tailwind CSS
- base de données MySQL

---

## 1. Prérequis

Avant de commencer, vérifier que les outils suivants sont installés :

```bash
java -version
mvn -v
node -v
npm -v
```

Rôle :

- `java` : exécuter l'application Spring Boot
- `maven` : gérer les dépendances Java
- `node` : gérer les outils front
- `npm` : gérer les dépendances JavaScript/CSS

---

## 2. Créer le projet Spring Boot

Aller sur :

```txt
https://start.spring.io
```

Configuration conseillée :

```txt
Project: Maven
Language: Java
Spring Boot: 3.5.x ou 4.x
Packaging: Jar
Java: 17 ou 21
Group: com.example
Artifact: books
Name: books
```

Dépendances à ajouter :

```txt
Spring Web
Spring Data JPA
Spring Security
Thymeleaf
MySQL Driver
Validation
Lombok
Spring Boot DevTools
```

Rôle :

- `Spring Web` : créer les contrôleurs HTTP
- `Spring Data JPA` : communiquer avec la base de données
- `Spring Security` : gérer connexion, déconnexion et protection des routes
- `Thymeleaf` : moteur de templates HTML côté serveur
- `MySQL Driver` : connecter Spring Boot à MySQL
- `Validation` : valider les formulaires
- `DevTools` : améliorer le confort de développement

---

## 3. Structure attendue du projet

```txt
spring-books/
├── src/
│   ├── main/
│   │   ├── java/com/example/books/
│   │   │   ├── BooksApplication.java
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java
│   │   │   │   └── BookController.java
│   │   │   ├── dto/
│   │   │   │   ├── RegisterRequest.java
│   │   │   │   └── BookRequest.java
│   │   │   ├── entity/
│   │   │   │   ├── User.java
│   │   │   │   └── Book.java
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   └── BookRepository.java
│   │   │   ├── service/
│   │   │   │   ├── UserService.java
│   │   │   │   └── BookService.java
│   │   │   └── exception/
│   │   │       └── ResourceNotFoundException.java
│   │   └── resources/
│   │       ├── templates/
│   │       │   ├── auth/
│   │       │   │   ├── login.html
│   │       │   │   └── register.html
│   │       │   └── books/
│   │       │       ├── index.html
│   │       │       ├── form.html
│   │       │       └── show.html
│   │       ├── static/
│   │       │   └── css/
│   │       │       ├── input.css
│   │       │       └── output.css
│   │       └── application.properties
│   └── test/
├── pom.xml
├── package.json
└── tailwind.config.js
```

---

## 4. Configurer MySQL

Dans `src/main/resources/application.properties` :

```properties
spring.application.name=spring-books

spring.datasource.url=jdbc:mysql://localhost:3306/db_books?createDatabaseIfNotExist=true&useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

spring.thymeleaf.cache=false
```

Rôle :

- `spring.datasource.url` : configure la connexion MySQL
- `spring.datasource.username` : utilisateur MySQL
- `spring.datasource.password` : mot de passe MySQL
- `spring.jpa.hibernate.ddl-auto=update` : crée ou met à jour les tables automatiquement
- `spring.thymeleaf.cache=false` : désactive le cache Thymeleaf en développement

> En production, il est préférable d'utiliser **Flyway** ou **Liquibase** au lieu de `ddl-auto=update`.

---

## 5. Créer l'entité User

Fichier :

```txt
src/main/java/com/example/books/entity/User.java
```

```java
package com.example.books.entity;

import jakarta.persistence.*;
import java.time.Instant;

@Entity
@Table(name = "users")
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 180)
    private String email;

    @Column(nullable = false)
    private String password;

    @Column(nullable = false, length = 50)
    private String role = "ROLE_USER";

    @Column(nullable = false)
    private Instant createdAt = Instant.now();

    public Long getId() {
        return id;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }

    public String getRole() {
        return role;
    }

    public void setRole(String role) {
        this.role = role;
    }
}
```

Rôle :

- représente un utilisateur en base de données
- contient l'email, le mot de passe hashé et le rôle
- sera utilisé par Spring Security pour l'authentification

---

## 6. Créer l'entité Book

Fichier :

```txt
src/main/java/com/example/books/entity/Book.java
```

```java
package com.example.books.entity;

import jakarta.persistence.*;
import java.time.Instant;
import java.time.LocalDate;

@Entity
@Table(name = "books")
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 180)
    private String title;

    @Column(nullable = false, length = 120)
    private String author;

    @Column(length = 30)
    private String isbn;

    @Column(columnDefinition = "TEXT")
    private String description;

    private LocalDate publishedAt;

    @Column(nullable = false)
    private boolean available = true;

    @Column(nullable = false)
    private Instant createdAt = Instant.now();

    public Long getId() {
        return id;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getAuthor() {
        return author;
    }

    public void setAuthor(String author) {
        this.author = author;
    }

    public String getIsbn() {
        return isbn;
    }

    public void setIsbn(String isbn) {
        this.isbn = isbn;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public LocalDate getPublishedAt() {
        return publishedAt;
    }

    public void setPublishedAt(LocalDate publishedAt) {
        this.publishedAt = publishedAt;
    }

    public boolean isAvailable() {
        return available;
    }

    public void setAvailable(boolean available) {
        this.available = available;
    }
}
```

Rôle :

- représente un livre en base de données
- correspond à la table `books`
- contient les informations métier principales du livre

---

## 7. Créer les repositories

### UserRepository

Fichier :

```txt
src/main/java/com/example/books/repository/UserRepository.java
```

```java
package com.example.books.repository;

import com.example.books.entity.User;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    boolean existsByEmail(String email);
}
```

### BookRepository

Fichier :

```txt
src/main/java/com/example/books/repository/BookRepository.java
```

```java
package com.example.books.repository;

import com.example.books.entity.Book;
import org.springframework.data.jpa.repository.JpaRepository;

public interface BookRepository extends JpaRepository<Book, Long> {
}
```

Rôle :

- centraliser l'accès aux données
- éviter d'écrire manuellement les requêtes CRUD classiques
- utiliser les méthodes fournies par `JpaRepository`

Méthodes disponibles automatiquement :

```txt
findAll()
findById()
save()
deleteById()
existsById()
```

---

## 8. Créer les DTO

### RegisterRequest

Fichier :

```txt
src/main/java/com/example/books/dto/RegisterRequest.java
```

```java
package com.example.books.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public class RegisterRequest {

    @NotBlank
    @Email
    private String email;

    @NotBlank
    @Size(min = 8, message = "Le mot de passe doit contenir au moins 8 caractères")
    private String password;

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }

    public String getPassword() {
        return password;
    }

    public void setPassword(String password) {
        this.password = password;
    }
}
```

### BookRequest

Fichier :

```txt
src/main/java/com/example/books/dto/BookRequest.java
```

```java
package com.example.books.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;
import java.time.LocalDate;

public class BookRequest {

    @NotBlank
    @Size(max = 180)
    private String title;

    @NotBlank
    @Size(max = 120)
    private String author;

    @Size(max = 30)
    private String isbn;

    private String description;

    private LocalDate publishedAt;

    private boolean available = true;

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getAuthor() {
        return author;
    }

    public void setAuthor(String author) {
        this.author = author;
    }

    public String getIsbn() {
        return isbn;
    }

    public void setIsbn(String isbn) {
        this.isbn = isbn;
    }

    public String getDescription() {
        return description;
    }

    public void setDescription(String description) {
        this.description = description;
    }

    public LocalDate getPublishedAt() {
        return publishedAt;
    }

    public void setPublishedAt(LocalDate publishedAt) {
        this.publishedAt = publishedAt;
    }

    public boolean isAvailable() {
        return available;
    }

    public void setAvailable(boolean available) {
        this.available = available;
    }
}
```

Rôle des DTO :

- éviter d'exposer directement les entités JPA dans les formulaires
- séparer validation web et modèle de persistance
- rendre le code plus propre, maintenable et testable

---

## 9. Créer le service utilisateur

Fichier :

```txt
src/main/java/com/example/books/service/UserService.java
```

```java
package com.example.books.service;

import com.example.books.dto.RegisterRequest;
import com.example.books.entity.User;
import com.example.books.repository.UserRepository;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Service;

@Service
public class UserService {

    private final UserRepository userRepository;
    private final PasswordEncoder passwordEncoder;

    public UserService(
            UserRepository userRepository,
            PasswordEncoder passwordEncoder
    ) {
        this.userRepository = userRepository;
        this.passwordEncoder = passwordEncoder;
    }

    public void register(RegisterRequest request) {
        if (userRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException("Cet email est déjà utilisé");
        }

        User user = new User();
        user.setEmail(request.getEmail());
        user.setPassword(passwordEncoder.encode(request.getPassword()));
        user.setRole("ROLE_USER");

        userRepository.save(user);
    }
}
```

Rôle :

- gérer l'inscription
- vérifier l'unicité de l'email
- hasher le mot de passe
- sauvegarder l'utilisateur

---

## 10. Créer le service Book

Fichier :

```txt
src/main/java/com/example/books/service/BookService.java
```

```java
package com.example.books.service;

import com.example.books.dto.BookRequest;
import com.example.books.entity.Book;
import com.example.books.repository.BookRepository;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class BookService {

    private final BookRepository bookRepository;

    public BookService(BookRepository bookRepository) {
        this.bookRepository = bookRepository;
    }

    public List<Book> findAll() {
        return bookRepository.findAll();
    }

    public Book findById(Long id) {
        return bookRepository.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("Livre introuvable"));
    }

    public Book create(BookRequest request) {
        Book book = new Book();
        applyRequest(book, request);
        return bookRepository.save(book);
    }

    public Book update(Long id, BookRequest request) {
        Book book = findById(id);
        applyRequest(book, request);
        return bookRepository.save(book);
    }

    public void delete(Long id) {
        if (!bookRepository.existsById(id)) {
            throw new IllegalArgumentException("Livre introuvable");
        }

        bookRepository.deleteById(id);
    }

    private void applyRequest(Book book, BookRequest request) {
        book.setTitle(request.getTitle());
        book.setAuthor(request.getAuthor());
        book.setIsbn(request.getIsbn());
        book.setDescription(request.getDescription());
        book.setPublishedAt(request.getPublishedAt());
        book.setAvailable(request.isAvailable());
    }
}
```

Rôle :

- centraliser la logique applicative des livres
- créer un livre
- modifier un livre
- supprimer un livre
- récupérer les livres

---

## 11. Configurer Spring Security

Fichier :

```txt
src/main/java/com/example/books/config/SecurityConfig.java
```

```java
package com.example.books.config;

import com.example.books.repository.UserRepository;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.core.userdetails.User;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;

@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/register", "/login", "/css/**").permitAll()
                        .requestMatchers("/books/**").authenticated()
                        .anyRequest().permitAll()
                )
                .formLogin(form -> form
                        .loginPage("/login")
                        .defaultSuccessUrl("/books", true)
                        .permitAll()
                )
                .logout(logout -> logout
                        .logoutSuccessUrl("/login?logout")
                        .permitAll()
                )
                .build();
    }

    @Bean
    public UserDetailsService userDetailsService(UserRepository userRepository) {
        return email -> userRepository.findByEmail(email)
                .map(user -> User.builder()
                        .username(user.getEmail())
                        .password(user.getPassword())
                        .roles(user.getRole().replace("ROLE_", ""))
                        .build())
                .orElseThrow(() -> new UsernameNotFoundException("Utilisateur introuvable"));
    }

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

Rôle :

- rendre `/register` et `/login` publics
- protéger `/books/**`
- configurer la page de connexion
- configurer la déconnexion
- charger les utilisateurs depuis MySQL
- hasher les mots de passe avec BCrypt

---

## 12. Créer AuthController

Fichier :

```txt
src/main/java/com/example/books/controller/AuthController.java
```

```java
package com.example.books.controller;

import com.example.books.dto.RegisterRequest;
import com.example.books.service.UserService;
import jakarta.validation.Valid;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.*;

@Controller
public class AuthController {

    private final UserService userService;

    public AuthController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/login")
    public String login() {
        return "auth/login";
    }

    @GetMapping("/register")
    public String registerForm(Model model) {
        model.addAttribute("registerRequest", new RegisterRequest());
        return "auth/register";
    }

    @PostMapping("/register")
    public String register(
            @Valid @ModelAttribute RegisterRequest registerRequest,
            BindingResult bindingResult
    ) {
        if (bindingResult.hasErrors()) {
            return "auth/register";
        }

        userService.register(registerRequest);

        return "redirect:/login?registered";
    }
}
```

Rôle :

- afficher le formulaire d'inscription
- traiter l'inscription
- afficher la page de connexion
- déléguer la logique d'inscription à `UserService`

---

## 13. Créer BookController

Fichier :

```txt
src/main/java/com/example/books/controller/BookController.java
```

```java
package com.example.books.controller;

import com.example.books.dto.BookRequest;
import com.example.books.entity.Book;
import com.example.books.service.BookService;
import jakarta.validation.Valid;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.*;

@Controller
@RequestMapping("/books")
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) {
        this.bookService = bookService;
    }

    @GetMapping
    public String index(Model model) {
        model.addAttribute("books", bookService.findAll());
        return "books/index";
    }

    @GetMapping("/new")
    public String createForm(Model model) {
        model.addAttribute("bookRequest", new BookRequest());
        model.addAttribute("mode", "create");
        return "books/form";
    }

    @PostMapping
    public String create(
            @Valid @ModelAttribute BookRequest bookRequest,
            BindingResult bindingResult,
            Model model
    ) {
        if (bindingResult.hasErrors()) {
            model.addAttribute("mode", "create");
            return "books/form";
        }

        bookService.create(bookRequest);
        return "redirect:/books";
    }

    @GetMapping("/{id}/edit")
    public String editForm(@PathVariable Long id, Model model) {
        Book book = bookService.findById(id);

        BookRequest request = new BookRequest();
        request.setTitle(book.getTitle());
        request.setAuthor(book.getAuthor());
        request.setIsbn(book.getIsbn());
        request.setDescription(book.getDescription());
        request.setPublishedAt(book.getPublishedAt());
        request.setAvailable(book.isAvailable());

        model.addAttribute("bookRequest", request);
        model.addAttribute("bookId", id);
        model.addAttribute("mode", "edit");

        return "books/form";
    }

    @PostMapping("/{id}")
    public String update(
            @PathVariable Long id,
            @Valid @ModelAttribute BookRequest bookRequest,
            BindingResult bindingResult,
            Model model
    ) {
        if (bindingResult.hasErrors()) {
            model.addAttribute("bookId", id);
            model.addAttribute("mode", "edit");
            return "books/form";
        }

        bookService.update(id, bookRequest);

        return "redirect:/books";
    }

    @PostMapping("/{id}/delete")
    public String delete(@PathVariable Long id) {
        bookService.delete(id);
        return "redirect:/books";
    }
}
```

Rôle :

- gérer les routes `/books`
- afficher la liste des livres
- afficher le formulaire d'ajout
- traiter la création
- afficher le formulaire de modification
- traiter la modification
- traiter la suppression

---

## 14. Template login

Fichier :

```txt
src/main/resources/templates/auth/login.html
```

```html
<!DOCTYPE html>
<html lang="fr" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Connexion</title>
    <link rel="stylesheet" th:href="@{/css/output.css}">
</head>
<body class="min-h-screen flex items-center justify-center bg-gray-100">

<div class="w-full max-w-md bg-white p-8 rounded-xl shadow-lg">
    <h1 class="text-2xl font-bold text-center mb-6">Connexion</h1>

    <div th:if="${param.error}" class="mb-4 p-3 bg-red-100 text-red-700 rounded">
        Email ou mot de passe incorrect.
    </div>

    <div th:if="${param.logout}" class="mb-4 p-3 bg-green-100 text-green-700 rounded">
        Vous êtes déconnecté.
    </div>

    <div th:if="${param.registered}" class="mb-4 p-3 bg-green-100 text-green-700 rounded">
        Compte créé avec succès.
    </div>

    <form th:action="@{/login}" method="post" class="space-y-4">
        <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
            <input type="email" name="username"
                   class="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none"
                   placeholder="Votre email">
        </div>

        <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Mot de passe</label>
            <input type="password" name="password"
                   class="w-full px-3 py-2 border rounded-lg focus:ring-2 focus:ring-blue-500 focus:outline-none"
                   placeholder="Votre mot de passe">
        </div>

        <button type="submit"
                class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition">
            Se connecter
        </button>
    </form>

    <p class="mt-4 text-center text-sm text-gray-600">
        Pas de compte ?
        <a th:href="@{/register}" class="text-blue-600 hover:underline">S'inscrire</a>
    </p>
</div>

</body>
</html>
```

---

## 15. Template register

Fichier :

```txt
src/main/resources/templates/auth/register.html
```

```html
<!DOCTYPE html>
<html lang="fr" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Inscription</title>
    <link rel="stylesheet" th:href="@{/css/output.css}">
</head>
<body class="min-h-screen flex items-center justify-center bg-gray-100">

<div class="w-full max-w-md bg-white p-8 rounded-xl shadow-lg">
    <h1 class="text-2xl font-bold text-center mb-6">Créer un compte</h1>

    <form th:action="@{/register}" th:object="${registerRequest}" method="post" class="space-y-4">

        <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
            <input type="email" th:field="*{email}"
                   class="w-full px-3 py-2 border rounded-lg"
                   placeholder="Votre email">
            <p th:if="${#fields.hasErrors('email')}" th:errors="*{email}" class="text-red-600 text-sm"></p>
        </div>

        <div>
            <label class="block text-sm font-medium text-gray-700 mb-1">Mot de passe</label>
            <input type="password" th:field="*{password}"
                   class="w-full px-3 py-2 border rounded-lg"
                   placeholder="Votre mot de passe">
            <p th:if="${#fields.hasErrors('password')}" th:errors="*{password}" class="text-red-600 text-sm"></p>
        </div>

        <button type="submit"
                class="w-full bg-blue-600 text-white py-2 rounded-lg hover:bg-blue-700 transition">
            Créer mon compte
        </button>
    </form>

    <p class="mt-4 text-center text-sm text-gray-600">
        Déjà un compte ?
        <a th:href="@{/login}" class="text-blue-600 hover:underline">Se connecter</a>
    </p>
</div>

</body>
</html>
```

---

## 16. Template liste des livres

Fichier :

```txt
src/main/resources/templates/books/index.html
```

```html
<!DOCTYPE html>
<html lang="fr" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title>Livres</title>
    <link rel="stylesheet" th:href="@{/css/output.css}">
</head>
<body class="bg-gray-100 min-h-screen">

<div class="max-w-5xl mx-auto py-8 px-4">
    <div class="flex justify-between items-center mb-6">
        <h1 class="text-3xl font-bold">Liste des livres</h1>

        <a th:href="@{/books/new}"
           class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">
            Ajouter un livre
        </a>
    </div>

    <div class="bg-white shadow rounded-xl overflow-hidden">
        <table class="w-full">
            <thead class="bg-gray-50">
            <tr>
                <th class="p-3 text-left">Titre</th>
                <th class="p-3 text-left">Auteur</th>
                <th class="p-3 text-left">ISBN</th>
                <th class="p-3 text-left">Disponible</th>
                <th class="p-3 text-right">Actions</th>
            </tr>
            </thead>

            <tbody>
            <tr th:each="book : ${books}" class="border-t">
                <td class="p-3" th:text="${book.title}"></td>
                <td class="p-3" th:text="${book.author}"></td>
                <td class="p-3" th:text="${book.isbn} ?: '-'"></td>
                <td class="p-3" th:text="${book.available ? 'Oui' : 'Non'}"></td>
                <td class="p-3 text-right space-x-2">
                    <a th:href="@{/books/{id}/edit(id=${book.id})}"
                       class="text-blue-600 hover:underline">
                        Modifier
                    </a>

                    <form th:action="@{/books/{id}/delete(id=${book.id})}" method="post" class="inline">
                        <button class="text-red-600 hover:underline"
                                onclick="return confirm('Supprimer ce livre ?')">
                            Supprimer
                        </button>
                    </form>
                </td>
            </tr>
            </tbody>
        </table>
    </div>
</div>

</body>
</html>
```

---

## 17. Template formulaire livre

Fichier :

```txt
src/main/resources/templates/books/form.html
```

```html
<!DOCTYPE html>
<html lang="fr" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta charset="UTF-8">
    <title th:text="${mode == 'create' ? 'Ajouter un livre' : 'Modifier un livre'}"></title>
    <link rel="stylesheet" th:href="@{/css/output.css}">
</head>
<body class="bg-gray-100 min-h-screen">

<div class="max-w-2xl mx-auto py-8 px-4">
    <div class="bg-white p-8 rounded-xl shadow">
        <h1 class="text-2xl font-bold mb-6"
            th:text="${mode == 'create' ? 'Ajouter un livre' : 'Modifier un livre'}">
        </h1>

        <form th:action="${mode == 'create'} ? @{/books} : @{/books/{id}(id=${bookId})}"
              th:object="${bookRequest}"
              method="post"
              class="space-y-4">

            <div>
                <label class="block text-sm font-medium mb-1">Titre</label>
                <input th:field="*{title}" class="w-full px-3 py-2 border rounded-lg">
                <p th:if="${#fields.hasErrors('title')}" th:errors="*{title}" class="text-red-600 text-sm"></p>
            </div>

            <div>
                <label class="block text-sm font-medium mb-1">Auteur</label>
                <input th:field="*{author}" class="w-full px-3 py-2 border rounded-lg">
                <p th:if="${#fields.hasErrors('author')}" th:errors="*{author}" class="text-red-600 text-sm"></p>
            </div>

            <div>
                <label class="block text-sm font-medium mb-1">ISBN</label>
                <input th:field="*{isbn}" class="w-full px-3 py-2 border rounded-lg">
            </div>

            <div>
                <label class="block text-sm font-medium mb-1">Description</label>
                <textarea th:field="*{description}" class="w-full px-3 py-2 border rounded-lg"></textarea>
            </div>

            <div>
                <label class="block text-sm font-medium mb-1">Date de publication</label>
                <input type="date" th:field="*{publishedAt}" class="w-full px-3 py-2 border rounded-lg">
            </div>

            <div class="flex items-center gap-2">
                <input type="checkbox" th:field="*{available}">
                <label>Disponible</label>
            </div>

            <div class="flex justify-between">
                <a th:href="@{/books}" class="text-gray-600 hover:underline">Retour</a>

                <button type="submit"
                        class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700">
                    Enregistrer
                </button>
            </div>
        </form>
    </div>
</div>

</body>
</html>
```

---

## 18. Installer Tailwind CSS

```bash
npm init -y
npm install -D tailwindcss@3 postcss autoprefixer
npx tailwindcss init
```

Dans `tailwind.config.js` :

```js
module.exports = {
  content: [
    "./src/main/resources/templates/**/*.html",
    "./src/main/resources/static/**/*.js"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

Créer le fichier :

```txt
src/main/resources/static/css/input.css
```

Contenu :

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

Dans `package.json` :

```json
{
  "scripts": {
    "dev": "tailwindcss -i ./src/main/resources/static/css/input.css -o ./src/main/resources/static/css/output.css --watch",
    "build": "tailwindcss -i ./src/main/resources/static/css/input.css -o ./src/main/resources/static/css/output.css --minify"
  }
}
```

Compiler les assets :

```bash
npm run dev
```

---

## 19. Lancer l'application

Dans un terminal :

```bash
npm run dev
```

Dans un autre terminal :

```bash
mvn spring-boot:run
```

Accès :

```txt
http://localhost:8080/register
http://localhost:8080/login
http://localhost:8080/books
http://localhost:8080/books/new
```

---

## 20. Tester l'application

Pages à tester :

```txt
/register
/login
/books
/books/new
/books/{id}/edit
```

Rôle :

- `/register` : créer un compte
- `/login` : se connecter
- `/books` : afficher les livres
- `/books/new` : ajouter un livre
- `/books/{id}/edit` : modifier un livre
- suppression : bouton `Supprimer` dans la liste

---

## 21. Commandes utiles

```bash
mvn clean install
mvn spring-boot:run
mvn test
npm run dev
npm run build
```

---

## 22. Workflow quotidien

À chaque reprise du projet :

```bash
git pull
mvn clean install
npm install
npm run dev
mvn spring-boot:run
```

---

## 23. Résumé des grandes étapes

```txt
1. Créer projet Spring Boot
2. Ajouter Web, JPA, Security, Thymeleaf, MySQL
3. Configurer application.properties
4. Créer User
5. Créer Book
6. Créer repositories
7. Créer DTO
8. Créer services
9. Configurer Spring Security
10. Créer controllers
11. Créer templates Thymeleaf
12. Installer Tailwind
13. Lancer app
14. Tester register/login/books
```

---

## 24. Bonnes pratiques

- Séparer les responsabilités
- Éviter la logique métier dans les contrôleurs
- Éviter la logique métier dans Thymeleaf
- Utiliser des DTO pour les formulaires
- Utiliser des services pour la logique applicative
- Utiliser des repositories uniquement pour l'accès aux données
- Hasher les mots de passe avec BCrypt
- Protéger les routes sensibles avec Spring Security
- Utiliser Flyway ou Liquibase en production
- Écrire des tests unitaires sur les services
- Écrire des tests d'intégration sur les repositories

---

## 25. Ce que tu peux dire en entretien

```txt
J'ai réalisé une mini-application Spring Boot MVC avec authentification,
gestion CRUD de livres, persistance MySQL via Spring Data JPA et interface Thymeleaf.

J'ai séparé les responsabilités :
- Controller : gestion HTTP et vues
- DTO : validation des entrées utilisateur
- Service : logique applicative
- Repository : accès aux données
- Entity : modèle persistant
- SecurityConfig : authentification et autorisations

L'objectif était d'avoir une architecture simple mais propre, maintenable
et proche d'une application professionnelle.
```

Phrase importante :

```txt
Même sur une mini-application, j'évite de mettre la logique métier dans les contrôleurs
ou dans les templates. Je préfère isoler la logique dans des services testables.
```

---

## 26. Comparaison Symfony / Spring Boot

```txt
Symfony Controller       -> Spring MVC Controller
Doctrine Entity          -> JPA Entity
Doctrine Repository      -> Spring Data Repository
Twig                     -> Thymeleaf
Security Bundle          -> Spring Security
.env                     -> application.properties / application.yml
Maker Bundle             -> Spring Initializr + code manuel
Service Symfony          -> @Service Spring
Migration Doctrine       -> Flyway / Liquibase recommandé
```

---

## 27. Titre professionnel du projet

```txt
Application Java Spring Boot MVC de gestion de livres avec authentification, CRUD, MySQL et Thymeleaf
```

---

## 28. Auteur

Projet Spring Boot - apprentissage fullstack Java / Backend / Frontend.
