## Using X repo and X service to fetch data into GUI
This is a DashboardController which uses the Submission repo and service to get 3 latest submissions into the table:
```
package org.edu_app.controller;

import org.edu_app.model.dto.UserDTO;
import org.edu_app.utils.InitDBManager;
import org.edu_app.model.entity.Submission;
import org.edu_app.model.entity.Role;
import org.edu_app.service.SubmissionService;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.User;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.beans.factory.annotation.Autowired;

import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.List;

@Controller
public class DashboardController {

    @Autowired
    private InitDBManager dbManager;

    @Autowired
    private SubmissionService submissionService;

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

            if (userDetails != null && userDetails.getRole() == Role.STUDENT) {
                List<Submission> latestSubmissions = submissionService.getLatestSubmissionsByStudent(userDetails.getId());
                model.addAttribute("submissions", latestSubmissions);
            }
        } else {
            model.addAttribute("name", "Unknown");
            model.addAttribute("role", "Unknown");
            model.addAttribute("submissions", List.of());
        }
        model.addAttribute("date", formattedDate);

        return "index";
    }
}
```

Repo and service have a few predefined methods, for this functionality, we had to create a new one using JPA naming conventions:
```
package org.edu_app.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import org.edu_app.model.entity.Submission;
import org.edu_app.model.entity.User;

import java.util.List;

@Repository
public interface SubmissionRepository extends JpaRepository<Submission, Long> {
    void deleteAllByStudent(User student);

    List<Submission> findByAssignmentId(Long assignmentId);

    List<Submission> findByStudentId(Long studentId);

    List<Submission> findTop3ByStudentIdOrderBySubmittedAtDesc(Long studentId);
}
```
Its service:
```
package org.edu_app.service;

import jakarta.persistence.EntityNotFoundException;
import jakarta.transaction.Transactional;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.stereotype.Component;
import org.edu_app.model.entity.Submission;
import org.edu_app.repository.SubmissionRepository;

import java.time.LocalDateTime;
import java.util.List;

@Service
@Component
@RequiredArgsConstructor
public class SubmissionService {
    private final SubmissionRepository submissionRepository;

    @Transactional
    public void addSubmission(Submission submission) {
        submissionRepository.save(submission);
    }

    @Transactional
    public void updateSubmission(Long submissionId, Submission submission) {
        Submission existingSubmission = submissionRepository.findById(submissionId)
                .orElseThrow(() -> new EntityNotFoundException("Submission with id " + submissionId + " not found"));

        existingSubmission.setStudentComment(submission.getStudentComment());
        existingSubmission.setSubmittedAt(LocalDateTime.now());

        submissionRepository.save(existingSubmission);
    }


    @Transactional
    public void deleteSubmission(Long submissionId) {
        Submission submission = submissionRepository.findById(submissionId)
                .orElseThrow(() -> new EntityNotFoundException("Submission with id " + submissionId + " not found"));
        submissionRepository.delete(submission);
    }


    public Submission getSubmission(Long id) {
        return submissionRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("Submission with id " + id + " not found"));
    }

    public List<Submission> getSubmissionsByAssignment(Long assignmentId) {
        return submissionRepository.findByAssignmentId(assignmentId);
    }

    public List<Submission> getSubmissionsByStudent(Long studentId) {
        return submissionRepository.findByStudentId(studentId);
    }

    public List<Submission> getAllSubmissions() {
        return submissionRepository.findAll();
    }

    public List<Submission> getLatestSubmissionsByStudent(Long studentId) {
        return submissionRepository.findTop3ByStudentIdOrderBySubmittedAtDesc(studentId);
    }
}
```
And SubmissionController from Swagger:
```
package org.edu_app.controller;

import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.RequiredArgsConstructor;
import org.modelmapper.ModelMapper;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;
import org.edu_app.model.dto.SubmissionCreateDTO;
import org.edu_app.model.dto.SubmissionDTO;
import org.edu_app.model.entity.Submission;
import org.edu_app.service.SubmissionService;

import java.util.List;

@RestController
@RequiredArgsConstructor
@RequestMapping("/submission")
@Tag(name = "submission", description = "Submission API")
public class SubmissionController {

    private final SubmissionService submissionService;
    private final ModelMapper modelMapper;

    @PostMapping("/add")
    public void addSubmission(@RequestBody SubmissionCreateDTO submissionCreateDTO) {
        Submission submission = modelMapper.map(submissionCreateDTO, Submission.class);
        submissionService.addSubmission(submission);
    }

    // EDIT Komentáře od studenta
    @PutMapping("/update/{id}")
    public void updateSubmission(@PathVariable Long id, @RequestBody SubmissionDTO submissionDTO) {
        Submission submission = modelMapper.map(submissionDTO, Submission.class);
        submissionService.updateSubmission(id, submission);
    }

    @DeleteMapping("/delete/{id}")
    public void deleteSubmission(@PathVariable Long id) {
        submissionService.deleteSubmission(id);
    }

    @GetMapping("/{id}")
    public SubmissionDTO getSubmission(@PathVariable Long id) {
        Submission submission = submissionService.getSubmission(id);
        return modelMapper.map(submission, SubmissionDTO.class);
    }

    @GetMapping("/assignment/{assignmentId}")
    public List<SubmissionDTO> getSubmissionsByAssignment(@PathVariable Long assignmentId) {
        List<Submission> submissions = submissionService.getSubmissionsByAssignment(assignmentId);
        return submissions.stream()
                .map(s -> modelMapper.map(s, SubmissionDTO.class))
                .toList();
    }

    @GetMapping("/student/{studentId}")
    public List<SubmissionDTO> getSubmissionsByStudent(@PathVariable Long studentId) {
        List<Submission> submissions = submissionService.getSubmissionsByStudent(studentId);
        return submissions.stream()
                .map(s -> modelMapper.map(s, SubmissionDTO.class))
                .toList();
    }
    @GetMapping
    public List<SubmissionDTO> getAllSubmissions() {
        List<Submission> submissions = submissionService.getAllSubmissions();
        return submissions.stream()
                .map(s -> modelMapper.map(s, SubmissionDTO.class))
                .toList();
    }

    @GetMapping("/student/{studentId}/latest")
    public List<SubmissionDTO> getLatestSubmissionsByStudent(@PathVariable Long studentId) {
        List<Submission> submissions = submissionService.getLatestSubmissionsByStudent(studentId);
        return submissions.stream()
                .map(s -> modelMapper.map(s, SubmissionDTO.class))
                .toList();
    }


}
```
Dashboards html page:
```
<!DOCTYPE html>
<html lang="en" xmlns:th="http://www.thymeleaf.org">
  <head>
    <meta content="text/html; charset=UTF-8" />
    <link rel="stylesheet" type="text/css" th:href="@{/css/styles.css}" />
    <title>Edu Home</title>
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

      <div class="content"> <!-- NOTE: Student view -->
        <div id="db-div" class="container-sub">
          <h2>Your latest submissions:</h2>
          <table class="custom-table">
            <thead>
                <tr class="table-headers">
                    <th>Assignment:</th>
                    <th>Course:</th>
                    <th>Date submitted:</th>
                </tr>
            </thead>
            <tbody>
                <tr th:each="submission : ${submissions}">
                    <td th:text="${submission.assignment.name}">Assignment Name</td>
                    <td>Course Name</td>
                    <td th:text="${#temporals.format(submission.submittedAt, 'dd.MM.yyyy')}">Submission Date</td>
                </tr>
            </tbody>
        </table>
        </div>

        <div id="db-div" class="container-grad">
          <h2>Your latest grades:</h2>
          <table class="custom-table">
            <thead>
                <tr class="table-headers">
                    <th>Assignment:</th>
                    <th>Course:</th>
                    <th>Grade:</th>
                </tr>
            </thead>
            <tbody>
                <tr data-status="excellent">
                    <td>Boeing essay</td>
                    <td>English 1</td>
                    <td>1</td>
                </tr>
                <tr data-status="poor">
                    <td>Project in Eclipse</td>
                    <td>Java 2</td>
                    <td>5</td>
                </tr>
            </tbody>
        </table>
        </div>

        <div id="db-div" class="container-exp">
          <h2>Your latest exports:</h2>
          <table class="custom-table">
            <thead>
                <tr class="table-headers">
                    <th>Assignment:</th>
                    <th>Course:</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td></td>
                    <td></td>
                </tr>
                <tr>
                    <td></td>
                    <td></td>
                </tr>
            </tbody>
        </table>
        </div>
      </div>

    </div>
    <script th:src="@{/js/script.js}"></script>
    
  </body>
</html>
```

Also note the use of Autowired annotation in the DashboardController for injecting the service and other components. Make sure your imports are also correct, i.e. Submission, Role, SubmissionService etc. JPA already figures out the SQL and table connections. Also note the thymeleaf paths in the "td" elements.

## Using X repo and X service to fetch data into GUI (2/3)
Queries:
```
  @Query("""
        SELECT g FROM Grade g
        WHERE g.submission.student.id = :studentId
        ORDER BY g.id DESC
        """)    
    List<Grade> findTop3ByStudentIdOrderByIdDesc(Long studentId);
```

## Using X repo and X service to fetch data into GUI (3/3)
Advanced naming in Submission Repo:
```List<Submission> findTop3ByAssignment_Subject_TeacherIdOrderBySubmittedAtDesc(Long teacherId);```

## Table row color change based on data status
Thymeleaf can access the data via the "." conventions path like this:
```
<tr th:each="submission : ${submissions}" th:data-status="${submission.submittedAt.isBefore(submission.assignment.deadline) ? 'excellent' : 'poor'}">
  <td th:text="${submission.assignment.name}">Assignment Name</td> 
  <td th:text="${submission.assignment.subject.name}">Subject Name</td>
  <td th:text="${#temporals.format(submission.submittedAt, 'dd.MM.yyyy')}">Submission Date</td>
</tr>
```