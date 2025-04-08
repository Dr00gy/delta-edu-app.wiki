* General desired path: src/main/resources
* For SVG and other: /public/images
* CSS, JS, HTML: /static/css or /static/js and /templates/

Dashboard and its corresponding index.html:
```
/* Imports and packages here */

@Controller
public class DashboardController {

    @GetMapping("/")
    public String home(Model model) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy");
        String formattedDate = LocalDate.now().format(formatter);

        model.addAttribute("name", "Dusko");
        model.addAttribute("date", formattedDate);
        model.addAttribute("role", "Student");
        return "index";
    }
}
```
Model attributes used and correct usage of paths for accessing other pages, images, etc.:
```<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta content="text/html; charset=UTF-8">
    <link rel="stylesheet" type="text/css" th:href="@{/css/styles.css}">
    <title>Edu Home</title>
</head>
<body>
    <button class="mode-toggle" onclick="toggleMode()">
        <img class="mode-icon" th:src="@{/images/mode.svg}" alt="Dark / Light Mode" width="30">
    </button>

    <button class="burger" onclick="toggleMenu()">☰</button>
    <nav class="menu" id="menu">
        <button class="close-btn" id="close-menu">←</button>
        <!-- Some quick overview of stuff from the other pages with a link and who is logged in at what date. -->
        <a href="/api">Dashboard</a>
        <!-- For students, a list of subjects they are signed into. For teachers, subjects that they manage and signed in students. -->
        <a href="subjects">Subjects</a>
        <!-- For students, a view of their homework and projects listed by course. For teachers, student works listed by course. -->
        <a href="submissions">Submissions</a>
        <!-- For students, grades listed by course. For teachers, grades they have given to each student listed by course. -->
        <a href="grading">Grading</a>
        <a href="login">Temp login</a>
        <a href="upload">Temp upload</a>
    </nav>
    <div class="session-info">
        <p th:text="|Hello, ${name}!|">Hello, user!</p>
        <p th:text="|Today is ${date}|">Today is ...</p>
        <p th:text="|You are logged in as ${role}.|">You are logged in as ...</p>
    </div>
<script th:src="@{/js/script.js}"></script>
</body>
</html>
```

We use th: and not technically valid HTML5.

DashboardController using DTO to change the Views attributes (changes content based on who is logged in):
```
package org.edu_app.controller;

import org.edu_app.model.dto.UserDTO;
import org.edu_app.utils.InitDBManager;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.User;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.beans.factory.annotation.Autowired;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;

@Controller
public class DashboardController {

    @Autowired
    private InitDBManager dbManager;

    @GetMapping("/")
    public String showHome(Model model) {
        // Get authenticated user email
        String authenticatedEmail = ((User) SecurityContextHolder.getContext().getAuthentication().getPrincipal()).getUsername();

        // Fetch user details via initial DB manager
        UserDTO userDetails = dbManager.getUserDetails(authenticatedEmail);

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd.MM.yyyy");
        String formattedDate = LocalDate.now().format(formatter);

        // Add attributes to model from userDetails
        if (userDetails != null) {
            model.addAttribute("name", userDetails.getFirstName());
            model.addAttribute("role", userDetails.getRole());
        } else {
            model.addAttribute("name", "Unknown");
            model.addAttribute("role", "Unknown");
        }
        model.addAttribute("date", formattedDate);

        return "index";
    }
}
```
## Thymeleaf switch case based on auth user role:
```
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
<head>
    <meta content="text/html; charset=UTF-8">
    <link rel="stylesheet" type="text/css" th:href="@{/css/styles.css}">
    <title>Edu Subjects</title>
</head>
<body>
    <header class="header">
      <div class="session-info">
        <p class="bigger-p" th:text="|Hello, ${name}!|">Hello, user!</p>
        <p class="lesser-p" th:text="|Today is ${date}|">Today is ...</p>
        <p class="bigger-p" th:text="|You are logged in as ${role}.|">You are logged in as ...</p>
      </div>

      <div class="header-actions">
        <button class="mode-toggle" onclick="toggleMode()">
          <img class="mode-icon" th:src="@{/images/mode.svg}" alt="Dark / Light Mode" />
        </button>
        <button class="logout"><a href="login"><img class="logout-icon" th:src="@{/images/logout.svg}" alt="Logout"/></a></button>
      </div>
    </header>

    <button class="burger" onclick="toggleMenu()">☰</button>

    <div class="main-container">
      <nav class="menu" id="menu">
        <button class="close-btn" id="close-menu">←</button>
        <!-- Some quick overview of stuff from the other pages with a link and who is logged in at what date. -->
        <a href="/">Dashboard</a>
        <!-- For students, a list of subjects they are signed into. For teachers, subjects that they manage and signed in students. -->
        <a href="subjects">Subjects</a>
        <!-- For students, a view of their homework and projects listed by course. For teachers, student works listed by course. -->
        <a href="submissions">Submissions</a>
        <!-- For students, grades listed by course. For teachers, grades they have given to each student listed by course. -->
        <a href="grading">Grading</a>
      </nav>

      <div class="content">
        <div id="db-div" class="container-sub">
          <h2>Your courses:</h2>
          <table class="custom-table">
            <thead>
                <tr class="table-headers">
                    <th>Course:</th>
                    <th>Teacher:</th>
                    <th>Status:</th>
                </tr>
            </thead>
            <tbody>
              <tr th:each="subject : ${subjects}" th:if="${role} == 'STUDENT'">
                <td>
                  <a th:href="@{/subjects/{id}(id=${subject.id})}"
                     th:text="${subject.name}" class="subject-link">Subject Name</a>
                </td>
                <td th:text="${subject.teacher.firstName + ' ' + subject.teacher.lastName}">Teacher Name</td>
                <td>Enrolled</td> <!-- TODO: Change to missing or non missing deadlines like in Figma --> 
              </tr>
            
              <tr th:each="subject : ${subjects}" th:if="${role} == 'TEACHER'">
                <td>
                  <a th:href="@{/subjects/{id}(id=${subject.id})}"
                     th:text="${subject.name}" class="subject-link">Subject Name</a>
                </td>
                <td>You</td>
                <td th:text="${subjectEnrollmentMap[subject.id]}">Enrollments</td> <!-- TODO: Link to and create student management page --> 
              </tr>
            
              <tr th:each="subject : ${subjects}" th:if="${role} == 'ADMIN'">
                <td>
                  <a th:href="@{/subjects/{id}(id=${subject.id})}"
                     th:text="${subject.name}" class="subject-link">Subject Name</a>
                </td>
                <td th:text="${subject.teacher.firstName + ' ' + subject.teacher.lastName}">Teacher Name</td>
                <td th:text="${subjectEnrollmentMap[subject.id]}">Enrollments</td>
              </tr>
            </tbody>
            
        </table>
        </div>

    </div>
    <script th:src="@{/js/script.js}"></script>
  </body>
</html>
```