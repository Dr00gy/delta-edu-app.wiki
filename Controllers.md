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