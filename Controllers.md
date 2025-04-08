The "C" in MVC architecture.

Controllers do the following:
* Serve html views and their static files
* Handle mapping along with GET and POST
* Hold attributes
* Maps to a model and interacts with DTOs

Simple example from the codebase:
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

POST and GET in order to view the site as well as use it for file uploads:
```
/* Imports and packages here */

@Controller
public class SubmissionController {

    @Value("${spring.upload.directory}") // From YAML
    private String uploadDirectory;

    @GetMapping("/upload")
    public String showUploadForm() {
        return "upload";
    }

    @PostMapping("/upload")
    public String singleFileUpload(@RequestParam("file") MultipartFile file, Model model) {
        if (file.isEmpty()) {
            model.addAttribute("error", "Please select a file to upload.");
            return "upload";
        }

        try {
            File directory = new File(uploadDirectory);
            if (!directory.exists()) {
                directory.mkdirs();
            }

            byte[] bytes = file.getBytes();
            Path path = Paths.get(uploadDirectory + File.separator + file.getOriginalFilename());
            Files.write(path, bytes);

            model.addAttribute("success", "File uploaded successfully!");
            model.addAttribute("fileName", file.getOriginalFilename());
        } catch (IOException e) {
            e.printStackTrace();
            model.addAttribute("error", "An error occurred during file upload: " + e.getMessage());
        }

        return "upload";
    }
}
```
DTO stuff:
```
package org.edu_app.controller;

import io.swagger.v3.oas.annotations.tags.Tag;
import lombok.RequiredArgsConstructor;
import org.modelmapper.ModelMapper;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;
import org.edu_app.model.dto.EnrollmentCreateDTO;
import org.edu_app.model.dto.EnrollmentDTO;
import org.edu_app.model.entity.Enrollment;
import org.edu_app.service.EnrollmentService;

import java.util.List;

@RestController
@RequiredArgsConstructor
@RequestMapping("/enrollments")
@Tag(name = "enrollment", description = "Enrollment API")
public class EnrollmentController {
    private final EnrollmentService enrollmentService;
    private final ModelMapper modelMapper;

    @PostMapping("/add")
    public void addEnrollment(@RequestBody EnrollmentCreateDTO enrollmentCreateDTO) {
        enrollmentService.addEnrollment(enrollmentCreateDTO);
    }

    @DeleteMapping("/delete/{id}")
    public void deleteEnrollment(@PathVariable Long id) {
        enrollmentService.deleteEnrollment(id);
    }

    @GetMapping("/{id}")
    public EnrollmentDTO getEnrollment(@PathVariable Long id) {
        Enrollment enrollment = enrollmentService.getEnrollment(id);
        return modelMapper.map(enrollment, EnrollmentDTO.class);
    }

    @GetMapping
    public List<EnrollmentDTO> getAllEnrollments() {
        List<Enrollment> enrollments = enrollmentService.getAllEnrollments();
        return enrollments.stream()
                .map(e -> modelMapper.map(e, EnrollmentDTO.class))
                .toList();
    }
}
```