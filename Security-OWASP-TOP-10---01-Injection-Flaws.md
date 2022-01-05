# Code Injection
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




# HTTP Injection
 




# LDAP Injection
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





# NoSQL Injection
💣 User data is used in the query without any checks, which gives an attacker the ability to use NoSQL injection to obtain or modify the data.
```
Document document = mongoTemplate.executeCommand("db.Post.find(" + authorId + ")");
```
👍🏻 The data received from users must be checked for NoSQL injection before being used in the query since an attacker can perform such injections to modify or obtain information from the database. Spring Data has a built-in mechanism for checking and sanitizing query parameters from NoSQL injection.	
```
@Repository
public interface PostRepository extends MongoRepository<Post, UUID> {
    Page<Post> findAll(Pageable pageable);
    List<Post> findByAuthorId(String authorId);
}
```
***
💣 The application shouldn`t use any NoSQL queries without users` input sanitizing. It`s a lack of security, and an adversary can exploit this vulnerability to perform dangerous injections.
```
        Document document = template.executeCommand(
                "{find: \"games\", " +
                "filter:{name:{$regex: \"^.*" + name + ".*$\", $options: 'i'}," +
                        "state: '" + EntityState.ACTIVE.getName() + "'}," +
                "projection: {name: 1, price: 1, user_score: 1}," +
                "sort: {publishing_date: -1}," +
                "skip: " + skipCount + "," +
                "limit: " + currentPage.getPageSize() + "," +
                "batchSize: " + currentPage.getPageSize() +
                "}"
        );
```
👍🏻 The application should use only trusted mechanisms to work with the database. So, Spring Data provides robust functional to sanitize users` input and perform secure queries, preventing NoSQL injection vulnerability.
```
    @Override
    public List<Game> findAllByNameLike(String name,
                                        Pageable currentPage) {
        Query query = new Query();
        query.addCriteria(Criteria.where("name").regex(name));
        query.addCriteria(Criteria.where("state").is(EntityState.ACTIVE));
        query.with(Sort.by(Sort.Direction.DESC, "publishingDate"));
        query.with(currentPage);
        return template.find(query, Game.class);
    }
```






# OS Command Injection
💣 If users can write commands, it might lead to a vulnerability. An attacker can deviate from the script provided by the application and execute his own, for example, to shut down the server.
```
process = Runtime.getRuntime().exec(String.format(command));
```
👍🏻 Inability of users to write commands provides good protection against OS command injection. Hard-coded scripts do not allow an attacker to introduce their own ones.
```
public class CommandExecutor {
    final String COMMAND_PING_TEST =
            "cmd.exe /c ping 127.0.0.1";

    public String executeWithPing() {
        try {
            String result = pingTest(COMMAND_PING_TEST);
            return result;
        } catch (IOException | InterruptedException e) {
            log.error("Ping test failed");
        }
        return "Ping test failed";
    }

    private String pingTest(String command)
            throws IOException, InterruptedException {
        Process process;
        process = Runtime.getRuntime()
                .exec(String.format(command));
        String result = CharStreams.toString(new InputStreamReader(
                process.getInputStream(), "cp866"));
        process.waitFor();
        return result;
    }
}
```
***
💣 The application shouldn`t use OS commands without any users` input and access control. It`s a severe security gap, so an attacker can use this vulnerability and compromise system files.
```
Process process = Runtime.getRuntime().exec("del " + filename);
```
👍🏻 The application should avoid direct using OS commands to change the filesystem. Using such trusted mechanisms as Java NIO and users` permission validation is a secure solution. This approach protects the application from OS Command Injection vulnerability.
```
    public void removeFileByName(Authentication auth,
                                 String filename) throws IOException {
        Optional<TrackFile> trackFileCandidate = fileRepository
                .findByName(filename);

        if (!trackFileCandidate.isPresent()) {
            throw new FileNotFoundException();
        }

        TrackFile file = trackFileCandidate.get();

        checkFileOwner(file.getOwner(), auth);

        String fileName = file.getPath().concat(file.getName());
        removeFile(fileName, file);
    }
```





# Path Traversal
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
💣   User input has been transferred from the directory name to the file name. This approach does not protect the application from Path Traversal since user input is still not sanitized and is used to compile the file name.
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
***
📓 Identify and review file system interactions within the application and work out how the directory or file paths are being constructed. If any external inputs are used to build paths, inspect their data flows to see if any of them will allow path characters that may affect the final path accessed. These special path characters typically include dot (.), forward slash(/) and backslash (\).

💣 The lack of validation of unreliable user input and generate a unique file name creates a Path Traversal vulnerability.
```
    public String getUserActivityHistory(String email)
            throws IOException, InterruptedException {
           ....
 -      String fileName = fileService.
 -             generatePathToFile(email, EXTENSION_FILE);
```
👍🏻 User input should be verified before being processed. Also, it is recommended to create unique file names using secure random algorithms such as java.util.UUID to prevent an attacker from reading arbitrary files on the server on which the application is running. All this prevents the Path Traversal vulnerability.
```
    String fileName = fileService.generatePathToFile(fileSavePathPrefix,
                EXTENSION_FILE);
..
    public String generatePathToFile(String fileSavePathPrefix,
                                      String extension) {
        return fileSavePathPrefix
                + File.separator
                + generateFileName(extension);
    }

    private String generateFileName(String extension) {
        String newName = UUID.randomUUID().toString();
        return newName + '.' + extension;
    }
```






# Local File Inclusion
💣 Using the dynamic request parameter in the `th:insert` tag can lead to Local File Inclusion. An attacker can manipulate the path to the local resources through the HTTP request parameter and reveal sensitive data.
```
    <div th:with="Menu=${T(com.shop.guitars.util.Utils)
            .getRequestParameter(#httpServletRequest,'menuUrl')}">
    <div th:insert="${Menu}"></div>
```
💣  Thymeleaf including parts of another page as fragment using `th:include`. But the path to this HTML fragment can still be manipulated by an attacker through the dynamic request parameter. Thus sensitive data can be compromised.
```
<div th:include="${Menu}"></div>
```
💣  Thymeleaf including parts of another page as fragment using `th:replace`. But the path to this HTML fragment still can be manipulated by an attacker through the dynamic request parameter.
```
<div th:replace="${Menu}"></div>
```
💣 Using the denylist filter for the path value of the local resource may be insufficient as an attacker may bypass it. Thus, an attacker can still reveal sensitive data.
```
public class Utils {

    private final static String XF_HEADER = "X-Forwarded-For";
    private final static String COMMA = ",";

    private static final String[] denyListScheme = {
            "personalInfo.html",
            "traders.html"
    };

    public static String getClientIP(HttpServletRequest request) {
        final String xfHeader = request.getHeader(XF_HEADER);
        if (xfHeader == null) {
            return request.getRemoteAddr();
        }
        return xfHeader.split(COMMA)[0];
    }

    public static String getRequestParameter(
            HttpServletRequest request, String requestAttribute) {
        String parameter = request.getParameter(requestAttribute);
        if (Arrays.asList(denyListScheme).contains(parameter)) {
            return EMPTY_STRING;
        }
        return parameter;
    }
}
```
👍🏻 The application should avoid passing user input to any filesystem/framework API for the dynamic include of the HTML content. The lack of using request parameters during HTML inclusion in the `th:insert` tag prevents Local File Inclusion. Thus, an attacker can not manipulate the resource path for malicious injection.
```
<body>
    <h1>Guitars shop</h1>
    <div th:insert="menu::copy"></div>
</body>
...
class MainController {
    private final String MAIN_SHOP_PAGE = "mainShopPage.html";

    @GetMapping(value = {ROOT_PAGE_URL, INDEX_PAGE_URL})
    public String rootPage() {
        return MAIN_SHOP_PAGE;
    }
}
```
***
💣 In this case, the path for uploading the file is retrieved from the request. This approach is insecure because an attacker can easily manipulate the data being sent to gain access to the application source code and other configuration files, which would help them to perpetrate additional attacks.
```
    private void save(MultipartFile file, String path) {
        String realPathToUploads = request.getServletContext().getRealPath(path);
```
💣 The application uses the constant file uploading path, which is defined in the internal source code. However, saving a file without file validation makes the solution vulnerable.
```
    private static final String PATH = "/uploads/ems/";
    @Override
    public List<EmployeeRequestVO> uploadEmployeeUsingXml(MultipartFile file) {
        save(file); //save file to system
        ...
    }
        ...
    private void save(MultipartFile file) {
        String realPathToUploads = request.getServletContext().getRealPath(PATH);
        ...
    }
```
👍🏻 The application uses the constant file uploading path, which is defined in the internal source code and validates the uploaded file. The best practice is never to share the file path to the client-side.
```
    private static final String XML_MIME_TYPE = "text/xml";
    private static final long HUNDRED_KB_IN_BYTES = 102400;
    private static final String PATH = "/uploads/ems/";

    public List<EmployeeRequestVO> uploadEmployeeUsingXml(MultipartFile file) {
        save(file); //save file to system
           ...
    }
    @Override
    public boolean isValidFile(MultipartFile file, Model model) {
        if (file.isEmpty()) {
            model.addAttribute("error",
                    "File can not be empty");
            return false;
        }
        if (file.getSize() > HUNDRED_KB_IN_BYTES) {
            model.addAttribute("error",
                    "Please upload a file with size less than 100 KB");
            return false;
        }
        if (!XML_MIME_TYPE.equalsIgnoreCase(file.getContentType())) {
            model.addAttribute("error",
                    "Please upload valid .xml file only");
            return false;
        }
        return true;
    }

    private void save(MultipartFile file) {
        String realPathToUploads = request.getServletContext().getRealPath(PATH);
           ...
```








# Remote File Inclusion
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




# SQL Injection
💣 Using unvalidated input to create a JPA query can lead to SQL-injection. An attacker can exploit this vulnerability and get sensitive data from the database.
```
        String jql = "from GuitarEntity g where g.modelName='" + modelName + "'";
        TypedQuery<GuitarEntity> q = entityManager.createQuery(jql, GuitarEntity.class);
```
👍🏻 Automated query creation from method names by Spring Data JPA uses the API criteria which makes creating complex query services more straightforward and safe. It sanitizes query parameters before their binding and protects the web-application from SQL-injection.
```
@Repository
public interface GuitarRepository extends JpaRepository<GuitarEntity, Long> {
    Optional<GuitarEntity> findByUid(String uid);
    Optional<GuitarEntity> findByModelName(String modelName);
    List<GuitarEntity> findByManufacturer(String manufacturer);
    List<GuitarEntity> findByTrader_Username(String username);
}
```
***
💣 Custom sanitization of query input parameters is often a vulnerable solution as special and command characters vary across database implementations. An attacker can detect weak spots in the implementation and perform specific SQL Injection attacks.
```
public abstract class Sanitizer {
    private static final String SPECIAL_CHARACTERS_PATTERN = "([#;'\\\\])";
    private static final String ESCAPED = "\\\\$1";

    @SuppressWarnings("unchecked")
    public static <T> T sanitize(T value) {
        if (value instanceof String) {
-           var result = (String) value;
-           result = result.replaceAll(SPECIAL_CHARACTERS_PATTERN, ESCAPED);
-           return (T) result;
        }
        return value;
    }
}
```
👍🏻 It is recommended to construct SQL queries using HIbernate Criteria API or allowing Spring Data JPA to derive them from method names. Both approaches provide reliable parameter sanitization, thus prevent the inclusion of maliciously crafted query parameters from user-controlled input.
```
public interface QuestionInteractionRepository
        extends CrudRepository<QuestionInteraction, String>
{
    List<QuestionInteraction> findAllByUsernameAndTestId(String username,
                                                         String testId);

}
```
***
💣 User-controlled input parameters of SQL queries should always be sanitized, as their raw inclusion is a severe security flaw. The maliciously crafted parameter might contain dangerous SQL instructions. Their execution leads to wide range of disastrous consequences for the application: from database leakage to unwanted modifications of data state.
```
        String query = MessageFormat.format(USER_QUERY, login);
        List<UserEntity> userEntityList =
                jdbcTemplate.query(query, this::userEntityMapper);
```
👍🏻 It is recommended to construct SQL queries using HIbernate Criteria API or allowing Spring Data JPA to derive them from method names. Both approaches provide reliable parameter sanitization, thus preventing the inclusion of maliciously crafted query parameters from user-controlled input.
```
@Repository
public interface UserRepository extends JpaRepository<UserEntity, Long> {

    Optional<UserEntity> findByLogin(String login);
...
```
***
💣 Code dynamically constructs and executes an SQL query without filtering the user inputs.
```
			Query query = session.createQuery(
			        "from UserInfo user where user.user_name='"+username+"'");
			user = (UserInfo) query.uniqueResult();
```
👍🏻 The solution is making use of Criteria to set the parameter in the user search query. The method PreparedStatement::setParameter() is used behind the scenes and will take care of performing proper sanitation.
```
			Criteria crit = session.createCriteria(UserInfo.class);
			Criterion user_name = Restrictions.eq("user_name",username);
			crit.add(user_name);
			crit.setMaxResults(1);
			user = (UserInfo) crit.uniqueResult();
```
***
💣 The SQL queries in UserCrudServiceImpl:updateUser() and UserCrudServiceImpl:deleteUser() are constructed through StringBuilder(). This means the input is simply being concatenated into the query, leaving the queries vulnerable to SQL injection attacks.
```
1)      StringBuilder query = new StringBuilder(updateMailQuery)
                .append("set mail_id = '").append(mailUpdateVO.getNewMailId())
                .append("' where user_id = '").append(mailUpdateVO.getUserId())
                .append("' and mail_id = '").append(mailUpdateVO.getOldMailId()).append("'");

        try (Connection con = dataSource.getConnection()) {
            Statement statement = con.createStatement();
            if (!statement.execute(query.toString())) {
			....
2)      StringBuilder query = new StringBuilder(deleteUserQuery)
                .append("where user_id = '").append(userId)
                .append("' and mail_id = '").append(mail_id).append("'");

        try (Connection con = dataSource.getConnection()) {
            Statement statement = con.createStatement();
            if (!statement.execute(query.toString())) {
			....
```
👍🏻 Parameterized SQL queries are implemented via PreparedStatement objects to perform all database operations that take user input. Because PreparedStatement uses bound parameters to execute database queries without relying on user input and any character in the user-provided data is only inserted within the already compiled SQL statement, this approach protects the application from SQL injection attacks.
```
@Service
public class UserCrudServiceImpl implements UserCrudService {

    private final String updateMailQuery = "update users set mail_id = ? " +
            "where user_id = ? and mail_id = ?";
    private final String deleteUserQuery = "delete from users " +
            "where user_id = ? and mail_id = ?";

    @Autowired
    private DataSource dataSource;

    @Override
    public CommonResponse updateUser(MailUpdateVO mailUpdateVO) {
        try (Connection con = dataSource.getConnection()) {
            PreparedStatement statement = con.prepareStatement(updateMailQuery);
            statement.setString(1, mailUpdateVO.getNewMailId());
            statement.setString(2, mailUpdateVO.getUserId());
            statement.setString(3, mailUpdateVO.getOldMailId());
            if (!statement.execute()) {
                return new CommonResponse("Mail updated successfully", 1, mailUpdateVO.getNewMailId());
            } else {
                return new CommonResponse("Something went wrong", 0, mailUpdateVO.getOldMailId());
            }
        } catch (Exception e) {
            e.printStackTrace();
            return new CommonResponse("Something went wrong", 0, mailUpdateVO.getOldMailId());
        }
    }

    @Override
    public CommonResponse deleteUser(String userId, String mail_id) {
        try (Connection con = dataSource.getConnection()) {
            PreparedStatement statement = con.prepareStatement(deleteUserQuery);
            statement.setString(1, userId);
            statement.setString(2, mail_id);
            if (!statement.execute()) {
                return new CommonResponse("User deleted successfully", 1, userId);
            } else {
                return new CommonResponse("Something went wrong", 0, userId);
            }
        } catch (Exception e) {
            e.printStackTrace();
            return new CommonResponse("Something went wrong", 0, userId);
        }
    }
}
```




# XML Injection




# XPath Injection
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



# XQuery Injection




# Email Injection




# Deserialization of Untrusted Data
  It is often convenient to serialize objects for communication or to save them for later use. However, serialized data or code can be modified. This malformed data or unexpected data could be used to abuse application logic, deny service, or execute arbitrary code when deserialized. This is usually done with "gadget chains", or a series of instances and method invocations that can self-execute during the deserialization process.<br/>
💣 The application uses an unsafe way of interaction between services. It poses a significant security risk because serialized objects may be used to transmit malicious code.
```
        ObjectMessage objectMessage = session.createObjectMessage();
        objectMessage.setObject((Serializable) object);
        objectMessage.setJMSReplyTo(destResp);
        objectMessage.setStringProperty(ACTION_PROPERTY, action);
        objectMessage.setStringProperty(COMMAND_MESSAGE_PROPERTY, command);
        objectMessage.setJMSDeliveryMode(DeliveryMode.NON_PERSISTENT);
        messageProducer.send(objectMessage);
```
👍🏻 When transferring data, it is recommended to use JSON, XML, Protocol Buffers, instead Java objects, since JMS also suffers from Java deserialization vulnerabilities, and its queues can be endpoints for remote code execution. However, the Protocol Buffers used in the application is a safer, well-tested and fast serialization tool.
***
💣 The deserialization process can instantiate any class available from the classpath. Among these classes there can be so-called gadgets - those can create a chain of method invocations during their construction that eventually leads to Remote Code Execution. Also, it is needed to check the metrics of the byte stream, graph size during deserialization. Otherwise, an attacker can send huge amounts of data for deserialization which may cause a denial of service<br/>
💣 A check by `AllowListFilter` has been added, which allows to deserialize only the classes listed there. `CountInputStream` has also been added, which checks common incoming bytes quantity during deserialization. But there is still no checking for graph size and complexity during deserialization to validate normal graph behavior.<br/>
👍🏻 It is needed to check which classes are passed to the deserialization process, the amount of data in the byte stream, the size of the objects graph, and the size of arrays. The check must be performed before instantiating the deserializable object to prevent arbitrary code execution during its construction. Thus the built-in JEP 290: Filter Incoming Serialization Data feature, recommended by Oracle was used. So an attacker can not pass an arbitrary class to deserialisation.
***
💣 The application uses the Java' library ObjectInputStream class and its methods for deserialization, without any checks of incoming data. This allows an attacker, with appropriate preparation, to execute arbitrary code on the server-side.<br/>
👍🏻 When deserializing the incoming objects in the application, developers should choose proper tools to prevent problems and attacks associated with remote code execution. Using the Java library tools, JEP-290, the interface ObjectInputFilter with correctly configured filters for deserializing incoming objects will help to protect the application from executing potentially dangerous code.




# Log Forging



# Resource Injection



# CSS Injection
[SCW](https://portal.securecodewarrior.com/#/assessments/view/5de4cf8468ea72005533c9ef/attempt/61d58a4e6d4cf8007f28e353)