# [OWASP TOP-10](https://portal.securecodewarrior.com/#/learning-resources/~2Fapplication_security_weaknesses~2Fweb)
## Injection Flaws
### Injection Flaws - Code Injection
💣 Passing JAVA code through a GET request and its subsequent processing using SpEl expressions is a gross violation of security. An attacker can transfer any malicious JAVA code that is executed in a SpEL expression. Thus there is a "window" for fatal server corruption, DOS attacks, and getting access to private data.
```
        ExpressionParser parser = new SpelExpressionParser();
        Expression exp = parser.parseExpression(filterName);
        String filter = (String) exp.getValue();
```
💣 Hiding from an ordinary user the use of SpEL expressions does not protect the system in any way since the "window" for injections is still open. An attacker can easily find out about this and use it for malicious purposes.
```
	<script>
		function createSpEl(idElem) {
			var elem = document.getElementById(idElem);
			elem.value='new String("' + elem.value + '")';
		}
	</script>
```
👍🏻 Refusing to send SpEl expressions from the client is a correct solution since an attacker does not have room for attack.
```
    @GetMapping("/sellers-products")
    public String getSellerPage(
            Model model,
            @RequestParam(required = false, defaultValue = "") String filterName) {

        List<Book> books = bookService.getBooksByNameLike(filterName);

        model.addAttribute("filterName", filterName);
        model.addAttribute("user_books", books);

        return "sellers-products";
    }
```




### HTTP Injection
 




### LDAP Injection
💣 When registering, an attacker may instead of email try to send a command to search for existing users in the system using special characters.
```
    public void create(UserRegistrationDto userRegistrationDto) {
-       String MY_ENTRY = "cn=" + userRegistrationDto.getEmail().toLowerCase()
-              + "," + BASE_DN;
        try {
            DirContext context = null;
            context = new InitialDirContext(env);
            Attributes attributes = createAttribute(userRegistrationDto);
            context.createSubcontext(MY_ENTRY, attributes);
        } catch (NamingException e) {
            log.error("Create user in LdapBD failed");
            throw new RuntimeException(e);
        }
    }
```
👍🏻 When creating attributes to form a request, all special characters are escaped using owasp's ESAPI. This fully protects against hackers' attempts to introduce malicious commands in the registration form.
```
        String MY_ENTRY = "cn=" + ESAPI.encoder()
                .encodeForLDAP(userRegistrationDto.getEmail().toLowerCase())
                + "," + BASE_DN;
```





### NoSQL Injection





### OS Command Injection





### Injection Flaws - Path Traversal
💣 The application does not validate the input file name. An attacker can access arbitrary files stored in the file system, including configuration and critical system files.
```
String filePath = descPath.get() + File.separator + modelName;
```
👍🏻 The application should not use untrusted input without proper sanitizing to read and send the local server resources from the filesystem. Implementing a file searching in a unique directory on a well-defined path structure prevents directory traversal. Moreover, only an administrator sets the modelName parameter in the database model table. Thus, an attacker can not access files and directories that are stored outside the webroot folder.
```
	List<AirplaneModelEntity> entities =
                airplaneModelRepository.findByModelName(modelName);
        if (entities.isEmpty()) {
            return Optional.empty();
        }
        modelName = entities.get(0).getModelName() ;
        String filePath = descPath.get() + File.separator + modelName;
```
***
💣 Unprocessed user input is used to compile the file name on the server. Based on this, an attacker can inject file system operators into the file name, thus performing unwanted file operations on the server, which can lead to data loss or other server-side problems.
```
    private String getBasePath(String login) {
        UserResponseDto user = userService.getUserByLogin(login);
        String userId = user.getId();
        String name = user.getName();

        String basePath = fileStorageConstants.getAwardsBasePath()
                + File.separator + userId + name;
        return basePath;
    }
```
💣 User input has been transferred from the directory name to the file name. This approach does not protect the application from Path Traversal since user input is still not sanitized and is used to compile the file name.
```
    private String getBasePath(String login) {
        String basePath = fileStorageConstants.getAwardsBasePath();
        return basePath;
    }
    private String getFullFileName(
            UserFile userFile,
            String basePath,
            String login
    ) {
        String originalFileName = userFile.getOriginalFileName();

        String userId = userFile.getOwnerId().toString();
        UserResponseDto user = userService.getUserByLogin(login);

        String extension = getExtension(originalFileName);
        extension = extension == null ? "" : "." + extension;
        String fullFileName =
                basePath + File.separator
                        + userFile.getId() + userId + user.getName()
                        + extension;

        return fullFileName;
    }
```
👍🏻 It is recommended to sanitize user input by using it in a file name on the server or not to use user input for such purposes. To protect against Path Traversal vulnerabilities, the application generates file names automatically as UUIDs without using user input, which ensures the uniqueness of names, while protecting the application from such injections.
```
    @Value("${filestor.path.awards}")
    private String awardsBasePath;
...
    String basePath = fileStorageConstants.getAwardsBasePath();
```




### Local File Inclusion





### Injection Flaws - Remote File Inclusion
💣 The application uses page names from the query parameters to include the necessary files into the header.html page. However, this implementation is vulnerable to Remote File Inclusion(RFI) attacks because an attacker can manipulate the query parameter to include malicious files from external sources.
```
    <li><a href="/user?page=change-password">Change Password</a></li>
    <li role="separator" class="divider"></li>
    <li><a href="/user?page=login">Logout</a></li>
```
👍🏻 The application uses thymeleaf context-relative URLs instead of query parameterized URLs. This approach essentially nullifies any threat of Remote File Inclusion because the filename cannot be manipulated by an attacker.
```
    <li><a th:href="@{/user/change-password}">Change Password</a></li>
    <li role="separator" class="divider"></li>
    <li><a th:href="@{/logout}">Logout</a></li>
```
***
💣 The application allows using files from external sources. An attacker could take advantage of this and include a malicious script into pages.
```
        String recaptchaSource =
                (StringUtils.isNotBlank(req.getParameter("recaptcha")))
                        ? req.getParameter("recaptcha")
                        : RECAPTCHA_SOURCE;
        model.addAttribute("recaptcha", recaptchaSource);
```
💣 Using the dynamic request parameter on the front page can lead to the Remote File Inclusion. An attacker can manipulate the path to include the remote malicious resources through the HTTP request parameter.
```
    <div th:with="recaptcha=${T(com.shop.guitars.util.Utils)
            .getRequestParameter(#httpServletRequest,'recaptcha')}">
    <script src="${recaptcha}"></script>
    </div>
```
💣 Using a blacklist is not a good idea since as it is impossible to consider all sources that are not reliable. Thus, an attacker can easily bypass it using a different URL path.
```
    private static final String[] BLACK_LIST = {
            "www.gooble.com/api.js",
            "www.captcha.com/api.js",
    };
    @GetMapping(value = LOGIN_PAGE_URL)
    public String loginPage(HttpServletRequest req, Model model) {
        String recaptcha = req.getParameter("recaptcha");
        if (StringUtils.isNotBlank(recaptcha)) {
            if (!Arrays.stream(BLACK_LIST)
                    .filter(p->recaptcha.contains(p)).findAny().isPresent()) {
                model.addAttribute("recaptcha", recaptcha);
            } else {
                model.addAttribute("recaptcha", RECAPTCHA_SOURCE);
            }
        }
        return LOGIN_PAGE;
    }
```
👍🏻 The application should use the trusted paths of the resources. Binding the static URL trusted path for the resources prevents dynamic file inclusion. Thus, an attacker can't include a malicious remote script into application pages.
```
    @GetMapping(value = LOGIN_PAGE_URL)
    public String loginPage(Model model) {
        return LOGIN_PAGE;
    }
...
    <script src="https://www.google.com/recaptcha/api.js"></script>
```




### SQL Injection




### XML Injection




### Injection Flaws - XPath Injection
💣 The lack of sanitization of the passed parameters makes it possible for XPath injection. An attacker who took advantage of this vulnerability could gain unauthorized access to other people's data.
```
    private final String GET_FINANCIAL_BY_DOCTOR_ID_EXPRESSION_TEMPLATE
            = "/salary/staff/doctors/doc[@doc_id=\"%s\"]/payment";
        String formattedExpr = String.format(
                GET_FINANCIAL_BY_DOCTOR_ID_EXPRESSION_TEMPLATE,
                doctorId
        );
```
👍🏻 It is recommended to sanitize the passed parameters before executing the XPath request. Escaping the quotes doesn't allow an attacker to embed the subquery in the given parameters. Such sanitation allows to avoid injections, which eliminates the risk of data leakage in the application.
```
        String doctorIdStr
                = xPathComponent.sanitizeExpressionParam(doctorId);
        String formattedExpr = String.format(
                GET_FINANCIAL_BY_DOCTOR_ID_EXPRESSION_TEMPLATE,
                doctorIdStr
        );
```



### XQuery Injection




### Email Injection




### Deserialization of Untrusted Data




### Log Forging



### Resource Injection



### CSS Injection
