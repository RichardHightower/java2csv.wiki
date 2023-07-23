# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```

# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```

# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```

# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```

# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```

# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```

# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```

# com.cloudurable.docgen
## METHOD JAVADOC public void visit(ClassOrInterfaceDeclaration cls, Void arg)

### visit


```java
METHOD JAVADOC: /**
 * Visit a class or interface declaration.
 * 
 * @param cls the class or interface declaration to visit
 * @param arg the argument to pass to the visitor
 */

```
## CLASS JAVADOCS Main


**com.cloudurable.docgen.Main**


```java
/**
 * The Main class is the entry point of the application.
 * It contains the main method that is executed when the program starts.
 */
public class Main {
  
  /**
   * The main method is the starting point of the application.
   * It is called when the program starts and is responsible for executing the program logic.
   *
   * @param args The command line arguments passed to the program.
   */
  public static void main(String[] args) {
    // code goes here
  }
}
```

## METHOD JAVADOC public static String extractSequenceDiagram(String mermaidCode)

### extractSequenceDiagram


```java
/**
 * Extracts the sequence diagram from a given mermaid code.
 *
 * @param mermaidCode The mermaid code containing the sequence diagram.
 * @return The extracted sequence diagram as a string.
 */
public static String extractSequenceDiagram(String mermaidCode) {
    mermaidCode = mermaidCode.replace("```mermaid\n", "").replace("```", "");
    String[] lines = mermaidCode.split("\n");
    StringBuilder extractedCode = new StringBuilder();
    boolean foundStart = false;
    for (String line : lines) {
        if (line.startsWith("sequenceDiagram")) {
            foundStart = true;
            extractedCode.append(line).append("\n");
        } else if (foundStart) {
            if (!line.isEmpty() && line.charAt(0) == ' ') {
                extractedCode.append(line).append("\n");
            } else {
                extractedCode.append("\n");
            }
        }
    }
    return extractedCode.toString().trim();
}
```
## METHOD JAVADOC public static CompletableFuture<String> chat(String input, String system)

### chat


```java
/**
 * Method to initiate a chat with the OpenAI API, using the given input and system message.
 *
 * @param input  The user's message input.
 * @param system The system's message input.
 * @return A CompletableFuture that resolves to a String representing the output message from the chat.
 * @throws IllegalStateException If there is an error handling the request.
 */
public static CompletableFuture<String> chat(String input, String system) {
    // Create a new OpenAIClient instance
    final var client = OpenAIClient.builder()
            .validateJson(true)
            .setApiKey(System.getenv("OPENAI_API_KEY"))
            .build();

    // Create a new ChatRequest with the provided input and system messages
    final var chatRequest = ChatRequest.builder()
            .addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\n").replace("\t", "\t")).build())
            .addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\n").replace("\t", "\t")).build())
            .build();

    // Perform an asynchronous chat with the OpenAI API
    return client.chatAsync(chatRequest)
            .thenApply(chat -> {
                if (chat.getResponse().isPresent()) {
                    // If a response is present, extract the output message and return it
                    String output = chat.getResponse().get().getChoices().get(0).getMessage().getContent();
                    return output;
                } else {
                    // If no response is present, throw an exception with detailed error information
                    String errorMessage = String.format("Error handling request\ninput: %s\nsystem: %s\nstatus code: %d\nstatus message: %s",
                            input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
                    System.err.println(errorMessage);
                    throw new IllegalStateException(errorMessage);
                }
            });
}
```
## METHOD JAVADOC public static Result runMmdc(File input, File output)

### runMmdc


```java
METHOD JAVADOC: 
/**
 * Runs the Mermaid Markdown Converter (mmdc) command with the specified input and output files.
 * 
 * @param input the input file to convert
 * @param output the output file to save the converted result
 * @return the result of running the command, including the exit code, output, error, and any exceptions that occurred
 */

```
## METHOD JAVADOC public void genDesignDoc()

### genDesignDoc


```java
/**
 * Generates the design documentation for the provided Java classes.
 *
 * @throws IOException If an I/O error occurs while generating the documentation.
 */

```
## METHOD JAVADOC private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep)

### sequenceDiagramGen


```java
/**
 * Generates a sequence diagram for a given method.
 * 
 * @param mermaid The directory where the Mermaid files are stored.
 * @param images The directory where the generated images will be stored.
 * @param javaClass The JavaItem representing the class containing the method.
 * @param javaMethod The JavaItem representing the method.
 * @param stepByStep The step-by-step instructions for generating the sequence diagram.
 * @return The result of generating the sequence diagram.
 */
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    ...
}
*/
```
## METHOD JAVADOC private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction)

### generateSequence


```java
/**
 * Generates the sequence diagram for a given method.
 *
 * @param imageForMethod           The image name of the generated sequence diagram.
 * @param markdownBuilder          The StringBuilder object to append the generated markdown.
 * @param mermaidMethodFile        The File object to write the mermaid content.
 * @param pngMethodFile            The File object to write the generated PNG image.
 * @param methodInstruction        The instruction for the method.
 * @return The generated markdown with sequence diagram.
 */

```
## METHOD JAVADOC private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod)

### briefDescriptionOfMethod


```java
/**
 * This method generates a brief description of what the given method does.
 * 
 * @param javaClass The JavaItem representing the class where the method is defined.
 * @param javaMethod The JavaItem representing the method.
 * @return A brief description of what the method does in markdown format.
 */
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " 
            + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" 
            + "
BODY:
 %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), 
            "output should be in markdown format").get();
            
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append(" Overview 
");
            markdownBuilder.append("
").append(output).append("
");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod)

### stepByStepMethodDescription


```java
/**
 * Generates a step-by-step description of a method.
 *
 * This method takes in a Java class and a Java method as parameters and generates a step-by-step
 * description of the method based on its body. The description is generated by running the method's
 * body through a natural language processing algorithm, which processes the text and extracts the
 * important steps. The method then formats the extracted steps into a Markdown format and returns
 * the result as a string.
 *
 * @param javaClass  The Java class containing the method.
 * @param javaMethod The Java method for which the description is generated.
 * @return A step-by-step description of the method in a Markdown format, or an empty string if the
 * description could not be generated.
 */

```
## METHOD JAVADOC private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems)

### mapPackageToClassDefs


```java
/**
 * This method maps JavaItem objects to their respective packages and class definitions.
 * 
 * @param javaItems List of JavaItem objects to map
 * @return Map containing package names as keys and a list of class definitions as values
 */
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE)
            .filter(javaItem -> javaItem.getParent() == null)
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Test"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests"))
            .filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase"))
            .forEach(javaItem -> {
                String fullyQualifiedName = javaItem.getName();
                System.out.println(javaItem.getSimpleName());
                int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
                String packageName = fullyQualifiedName.substring(0, lastDotIndex);
                
                List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
                classDefs.add(javaItem.getDefinition() + "\n" + String.join("\n",
                        javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD)
                            .filter(field -> field.getParent() == javaItem)
                            .map(field -> {
                                String definition = field.getDefinition();
                                int index = definition.indexOf('=');
                                if (index == -1) {
                                    return definition;
                                } else {
                                    return definition.substring(0, index);
                                }
                            })
                            .collect(Collectors.toList())
                            .toArray(new String[0])));
                            
                classNameByPackage.put(packageName, classDefs);
            });
            
    return classNameByPackage;
}

```
## METHOD JAVADOC private static void generateAll(File outputDir)

### generateAll


```java
/**
 * Class responsible for generating a combined Markdown file from multiple Markdown files in a directory.
 */

```
## METHOD JAVADOC private static void generateJavaDocAll(File outputDir)

### generateJavaDocAll


```java
/**
 * Generates a single Markdown file containing the contents of all the JavaDoc files present in the specified directory.
 *
 * @param outputDir The directory where the generated Markdown file will be saved.
 * @throws IOException If an I/O error occurs while reading the JavaDoc files or writing the output file.
 */

```
## METHOD JAVADOC public void generateMissingJavaDoc()

### generateMissingJavaDoc


```java
/**
 * Generates missing JavaDoc for the method `generateMissingJavaDoc` in the class `com.cloudurable.docgen.DocGenerator`.
 * The method scans a specified input directory for Java files, processes them, and converts them into JavaDoc markdown format.
 * The generated JavaDoc files are then saved in a specified output directory.
 * 
 * @throws IOException if an I/O error occurs while generating JavaDoc
 * @throws IllegalStateException if the specified input directory does not exist or is not a directory
 */
public void generateMissingJavaDoc() throws IOException {
    // Get the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    
    // Get the input directory and check if it exists and is a directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        // Generate JavaDoc for all Java files in the input directory
        generateJavaDocAll(outputDir);
        
        // Scan the input directory for Java files
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Create a mapping of package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Generate JavaDoc for each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the JavaDoc file for the package already exists, if it does, skip generating JavaDoc for the package
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Generate JavaDoc for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("

");
            
            // Create a stream of classes in the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                // Get the JavaDoc for the class, if it is missing or blank, generate JavaDoc for the class
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                
                // Generate JavaDoc for each method in the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
            
            // Write the generated JavaDoc to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod)

### generateMethodJavaDoc


```java
/**
 * Generates JavaDoc for a method in a Java class.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("
");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "
BODY:
 %s 
 CLASS JAVADOC: %s 
", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format").get();
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("
").append("### ").append(javaMethod.getSimpleName()).append("

");
                markdownBuilder.append("
```java
").append(output).append("
```
");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
} 

/**
 * Generates the JavaDoc for a method in a Java class.
 * The generated JavaDoc will be appended to the given StringBuilder.
 * 
 * @param markdownBuilder      The StringBuilder to append the generated JavaDoc to.
 * @param javaClass            The JavaItem representing the class containing the method.
 * @param classJavaDoc         The JavaDoc for the class.
 * @param javaMethod           The JavaItem representing the method to generate JavaDocs for.
 */
```
## METHOD JAVADOC private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass)

### createMethodFilter


```java
/**
 * Returns a stream of JavaItem objects based on the provided javaItems list and javaClass.
 * 
 * The method filters the javaItems stream based on the following criteria:
 * 1. Filter for JavaItemType.METHOD items only
 * 2. Filter for items that have the parent equal to the provided javaClass
 * 3. Filter for items that meet the following conditions:
 *    - If the method definition contains "public static", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "get", it is considered valid (returns true)
 *    - If the simple name of the method does not start with "set", it is considered valid (returns true)
 *    - If the simple name of the method is not "toString", it is considered valid (returns true)
 *    - If the simple name of the method is not "hashCode", it is considered valid (returns true)
 *    - If the simple name of the method is not "equals", it is considered valid (returns true)
 *    - If the simple name of the method is not "builder", it is considered valid (returns true)
 *    - If the number of lines in the method's body is greater than 5, it is considered valid (returns true)
 *    
 * @param javaItems A list of JavaItem objects to be filtered
 * @param javaClass The JavaItem object representing the class to filter the methods for
 * @return A stream of filtered JavaItem objects that represent the methods in the provided javaItems list and belong to the specified javaClass
 */
```
## METHOD JAVADOC private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp)

### generateJavaDocForClass


```java
/**
 * Generates JavaDocs for a given class.
 *
 * @param javaItems         the list of Java items
 * @param markdownBuilder  the StringBuilder for generating markdown
 * @param javaClass        the JavaItem representing the class
 * @param classJavadocTmp  the temporary string for storing class Javadoc
 * @return the generated class Javadoc
 */
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("

");
    markdownBuilder.append("
**" + javaClass.getName()).append("**
");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
DEFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format").get();
        markdownBuilder.append("

```java
").append(classJavadocTmp).append("
```

");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
} 
 CLASS JAVADOC: /**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */
```
## METHOD JAVADOC private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass)

### generateShortDescriptionForClass


```java
/**
 * Generates a short description for a given Java class.
 *
 * @param javaItems  the list of all Java items in the project
 * @param javaClass  the Java class for which to generate the short description
 * @return  the short description for the Java class in markdown format,
 *          or an empty string if an error occurs
 */
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "
CLASS EFINITION:
 %s 
" + "
METHODS:
%s
FIELDS:
%s
JAVADOC FOR CLASS
%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format").get();
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```
## METHOD JAVADOC public void run()

### run


```java
METHOD JAVADOC: 

/**
 * This method is responsible for running the process of converting Java files from a directory into a CSV format.
 * It takes no parameters and throws an IOException if there is an error while processing the files.
 *
 * The method first obtains the canonical file representation of the input directory path and checks if it exists and is a directory.
 * If the directory exists and is a directory, it proceeds with the conversion process.
 * The method scans the directory using the `scanDirectory` method and obtains a list of `JavaItem` objects.
 *
 * It then uses Java 8 streams to convert each `JavaItem` into a list of strings representing a row of data.
 *
 * With the obtained list of rows, the method creates a `CSVWriter` instance using the output file.
 * It writes the header row by calling the `writeNext` method of the `CSVWriter` instance, passing the array of headers obtained from `JavaItem.headers()`.
 *
 * Finally, the method iterates over the list of rows and writes each row by calling the `writeNext` method of the `CSVWriter` instance,
 * passing the array of strings obtained from each row.
 * The `CSVWriter` is automatically closed using try-with-resources, ensuring proper resource management.
 *
 * If the directory does not exist or is not a directory, an `IllegalStateException` is thrown with an appropriate error message.
 *
 * @throws IOException if there is an error while processing the files.
 * @throws IllegalStateException if the directory does not exist or is not a directory.
 */

```
## METHOD JAVADOC public void genImageIfMissing()

### genImageIfMissing


```java
/**
 * Method used to generate image files if they are missing.
 * The method scans the "mermaid" directory within the output directory and looks for all files with a ".mmd" extension.
 * For each ".mmd" file found, it generates a corresponding ".png" file in the "images" directory.
 * If a ".png" file already exists and the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file, it regenerates the image file.
 * The method uses the "runMmdc" method to convert the ".mmd" file to a ".png" file using the Mmdc command.
 * If there are any errors during the conversion process, it retries up to three times and prints the error message along with the mermaid syntax and output.
 * 
 * @throws Exception if there is an error during the conversion process
 */
public void genImageIfMissing() throws Exception {
    // Get the parent directory of the output file
    File outputDir = new File(this.outputFile).getParentFile();
    
    // Create the "mermaid" and "images" directories within the output directory
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    
    // Get all files in the "mermaid" directory with a ".mmd" extension
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    
    // If there are ".mmd" files found
    if (files != null) {
        // Convert each ".mmd" file to a ".png" file
        List<File> imageFiles = Arrays.stream(files)
                .map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png")))
                .collect(Collectors.toList());
                
        // Process each image file
        imageFiles.forEach(imageFile -> {
            // Get the corresponding ".mmd" file
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            
            // Read the content of the ".mmd" file
            String mermaidContent = FileUtils.readFile(mermaidFile);
            
            // Check if the last modification date of the ".mmd" file is newer than the last modification date of the ".png" file
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                
                // Retry up to three times if there are errors during the conversion process
                for (int i = 0; i < 3; i++) {
                    // If there was a previous error, try to fix it automatically
                    if (!error.isBlank()) {
                        try {
                            // Update the mermaid content to fix the error
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file").get();
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    
                    // Convert the ".mmd" file to a ".png" file using the Mmdc command
                    Result result = runMmdc(mermaidFile, imageFile);
                    
                    // If the conversion was successful, break out of the loop
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        // If there were errors during the conversion, save the error message
                        error = "This mermaid that you generated has errors \n"
                                + "```mermaid\n" + mermaidContent + "\n```\n"
                                + "Can you fix the mermaid syntax and try again and improve descriptions? "
                                + "Please label each line as in System-->>searchNewsFunc should be System-->>searchNewsFunc: return."
                                + "Also activate and deactivate each participant correctly.\n"
                                + "Errors:\n" + result.errors + "\n"
                                + "Output:\n" + result.output;
                    }
                }
            }
        });
    }
}
```
## METHOD JAVADOC public void genImprovements()

### genImprovements


```java
/**
 * Generates improvement documentation based on the provided Java files.
 * 
 * @throws Exception if an error occurs during the generation process
 */
public void genImprovements() throws Exception {
    // Create the output directory
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    
    // Get the canonical file for the input directory
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    
    // Check if the directory exists and is a directory
    if (dir.exists() && dir.isDirectory()) {
        // Generate all output files
        generateAll(outputDir);
        
        // Scan the directory and get a list of Java items
        List<JavaItem> javaItems = scanDirectory(dir);
        
        // Map package names to class definitions
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        
        // Process each package
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            
            // Check if the markdown file already exists, if so, skip
            if (markdownFileForPackage.exists()) {
                return;
            }
            
            // Create the markdown content for the package
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("
");
            
            // Process each class within the package
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("
");
                
                // Process each method within the class
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    
                    // Generate markdown content for improvements
                    generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for bugs or issues
                    generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    // Generate markdown content for coding style
                    generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert in programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    
                    try {
                        final var output = chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown").get();
                        if (output == null || output.isBlank()) {
                            markdownBuilder.append(methodMarkdownBuilder);
                        } else {
                            System.out.println(output);
                            markdownBuilder.append(output);
                        }
                    } catch (Exception e) {
                        markdownBuilder.append(methodMarkdownBuilder);
                    }
                });
            });
            
            // Write the markdown content to the file
            try {
                Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8));
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```
## METHOD JAVADOC public void genBusinessRules()

### genBusinessRules


```java
/**
 * Generates business rules documentation based on the code in the input directory.
 * The documentation is generated in markdown format and saved in the 'biz' subdirectory of the output file location.
 * Each package in the input directory is treated as a separate section in the documentation, with a separate markdown file generated for each package.
 * For each class in a package, a section is created in the markdown file along with a table listing the business rules found in the class.
 * Each method in a class is checked for any business concepts or domain objects and listed in a separate section along with a description.
 *
 * @throws Exception if there is an error while generating or writing the documentation.
 */

```
## METHOD JAVADOC private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat)

### generateContentForMethod


```java
/**
 * Generates content for a method based on its body.
 * 
 * @param title         the title for the generated content
 * @param direction     the direction for the generated content
 * @param markdownBuilder   the StringBuilder to append the generated content to
 * @param javaClass     the JavaItem representing the class containing the method
 * @param javaMethod    the JavaItem representing the method
 * @param outputFormat  the desired output format for the generated content
 */
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder,
        JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" 
                        + "%nBODY: %s %nJAVADOC FOR CLASS:%n%s%n", 
                        direction, javaMethod.getSimpleName(), javaClass.getName(), 
                        javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system).get();
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("%n### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("%n")
                            .append(output).append("%n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
} 

/**
 * Class responsible for processing Java files from a directory and converting them into a CSV format.
 * This is done by using the Builder pattern to set the input directory path and output file name.
 */

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```


# com.cloudurable.docgen.extract
## CLASS JAVADOCS FileUtils


**com.cloudurable.docgen.extract.FileUtils**


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```

## METHOD JAVADOC public static String readFile(java.io.File file)

### readFile


```java
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        try {
            return java.nio.file.Files.readString(file.toPath());
        } catch (java.io.IOException e) {
            throw new RuntimeException(e);
        }
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## METHOD JAVADOC public static void writeFile(java.io.File file, String content)

### writeFile


```java
CLASS JAVADOC: 
/**
 * Utility class for performing file operations.
 */
public class FileUtils {

    /**
     * Reads the content of a file.
     *
     * @param file the file to read
     * @return the content of the file as a string
     */
    public static String readFile(java.io.File file) {
        
    }
    
    /**
     * Writes content to a file.
     * If the file already exists, its content will be replaced.
     *
     * @param file the file to write to
     * @param content the content to write to the file
     */
    public static void writeFile(java.io.File file, String content) {
        
    }
}
```
## CLASS JAVADOCS MarkdownCreator


**com.cloudurable.docgen.extract.MarkdownCreator**


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```

## METHOD JAVADOC public static void main(String[] args)

### main


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        try {
            final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
            final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
            final var visitor = new MarkdownCreator.FileVisitor() {

                private final StringBuilder builder = new StringBuilder();

                /**
                 * Visits a file and appends its content to the StringBuilder.
                 *
                 * @param file the file to visit
                 */
                @Override
                public void visitFile(File file) {
                    builder.append("
## FILE ").append(file).append("

");
                    var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                    builder.append("```").append(fileType).append("
").append(readFile(file)).append("
```
");
                }

                /**
                 * Visits a directory and appends its name to the StringBuilder.
                 *
                 * @param dir the directory to visit
                 */
                @Override
                public void visitDir(File dir) {
                    builder.append("
## DIR ").append(dir).append("

");
                }

                /**
                 * Converts the StringBuilder to a string.
                 *
                 * @return the string representation of the StringBuilder
                 */
                @Override
                public String toString() {
                    return builder.toString();
                }
            };
            walkDir(rootDir, visitor);
            writeFile(outputFile, visitor.toString());
        } catch (Exception ex) {
            ex.printStackTrace();
        }
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir         the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## METHOD JAVADOC public static String extractExt(String fileName)

### extractExt


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
} 

/**
 * Extracts the file extension from the given fileName.
 *
 * @param fileName the name of the file
 * @return the file extension
 */
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```
## METHOD JAVADOC private static void walkDir(File dir, FileVisitor fileVisitor)

### walkDir


```java
/**
 * The MarkdownCreator class is responsible for creating markdown files based on input files and directories.
 * It provides methods for extracting file extensions and recursively walking through directories.
 */
public class MarkdownCreator {

    /**
     * The main method of the MarkdownCreator class.
     * It is the entry point for execution of the program.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation
    }

    /**
     * Extracts the file extension from the given fileName.
     *
     * @param fileName the name of the file
     * @return the file extension
     */
    public static String extractExt(String fileName) {
        // implementation
    }

    /**
     * Recursively walks through the given directory and performs the specified actions on each file in the directory.
     *
     * @param dir the directory to walk through
     * @param fileVisitor the FileVisitor to perform actions on each file
     */
    private static void walkDir(File dir, FileVisitor fileVisitor) {
        // implementation
    }
}
```
## CLASS JAVADOCS ProjectCreator


**com.cloudurable.docgen.extract.ProjectCreator**


```java
/**
 * This class represents a ProjectCreator object which is responsible
 * for creating projects.
 */
public class ProjectCreator {

    /**
     * The main method that is executed when the program starts.
     *
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        // implementation details
    }

    /**
     * Handles the given file by creating a project in the specified output directory.
     *
     * @param outputDir the output directory where the project will be created
     * @param fileName  the name of the file to handle
     * @param lines     the LinkedTransferQueue holding the lines of the file
     */
    private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
        // implementation details
    }
}
```

## METHOD JAVADOC public static void main(String[] args)
## METHOD JAVADOC private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)

### handleFile


```java
/**
 * Handles the given file by creating a project in the specified output directory.
 *
 * @param outputDir the output directory where the project will be created
 * @param fileName  the name of the file to handle
 * @param lines     the LinkedTransferQueue holding the lines of the file
 */
private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines) {
    var line = lines.poll();
    while (line != null) {
        if (line.startsWith("```")) {
            line = lines.poll();
            break;
        }
        line = lines.poll();
    }
    var builder = new StringBuilder();
    while (line != null) {
        if (line.startsWith("```")) {
            break;
        }
        builder.append(line).append("
");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
} 

```

