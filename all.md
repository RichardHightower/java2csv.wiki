# com.cloudurable.docgen.extract
![class diagram](./images/com_cloudurable_docgen_extract.png)
## Class: FileUtils

**com.cloudurable.docgen.extract.FileUtils**
# FileUtils

This is a utility class that provides methods for reading and writing files.

## Methods

- `public static String readFile(java.io.File file)`: 
  This method reads the content of the specified file and returns it as a string. It takes a `File` object as a parameter.

- `public static void writeFile(java.io.File file, String content)`: 
  This method writes the specified content to the specified file. It takes a `File` object and a string content as parameters.

## Fields

There are no public fields in this class.

The `FileUtils` class is a helpful utility for handling file operations efficiently. It provides convenient methods for reading and writing files, making it easier for software engineers to handle file-related tasks in their applications.### Method: readFile
```java
public static String readFile(java.io.File file) {
    try {
        return java.nio.file.Files.readString(file.toPath());
    } catch (java.io.IOException e) {
        throw new RuntimeException(e);
    }
}
```

### readFile Overview 

The `readFile` method, defined in the `com.cloudurable.docgen.extract.FileUtils` class, is a static method that takes a `java.io.File` parameter. 

This method reads the contents of the given file using the `java.nio.file.Files` class and returns the content as a string. 

If an `IOException` occurs during the reading process, it is caught and rethrown as a `RuntimeException`.

### readFile Step by Step  

The `readFile` method in the `FileUtils` class is used to read the content of a file and return it as a string. 

Here are the steps performed by the method:

1. The method takes a file object (`java.io.File`) as the input parameter.

2. It uses the `java.nio.file.Files.readString()` method to read the content of the file and store it as a string.

3. If there is an exception (`java.io.IOException`) thrown during the file reading process, it is caught.

4. If an exception is caught, a new `RuntimeException` is thrown, wrapping the original exception.

5. The method returns the content of the file as a string.

Note: This method assumes that the file exists and is accessible. If any issues occur during the file reading process, a `RuntimeException` is thrown.

```mermaid
sequenceDiagram
    title UML sequence diagram for readFile method

    participant FileUtils
    participant File
    participant IOException
    participant RuntimeException
    participant Files

    activate FileUtils
    activate File

    Note right of FileUtils: readFile(file)

    FileUtils-->>File: toPath()
    activate Files

    FileUtils->>File: readString()
    activate IOException

    alt File exists
        File-->>Files: readString(Path)
        Files-->>FileUtils: string content
    else File does not exist
        IOException-->>FileUtils: exception
        activate RuntimeException
        RuntimeException->>FileUtils: exception
    end

    deactivate Files
    deactivate IOException
    deactivate File
    deactivate FileUtils
```
### Method: writeFile
```java
public static void writeFile(java.io.File file, String content) {
    try {
        java.nio.file.Files.writeString(file.toPath(), content);
    } catch (java.io.IOException e) {
        throw new RuntimeException(e);
    }
}
```

### writeFile Overview 

The `writeFile` method in the `FileUtils` class is a utility method that writes content to a file. 

It takes in two parameters - `file` of type `java.io.File` and `content` of type `String`, representing the file to write to and the content to be written, respectively.

Inside the method, it uses the `java.nio.file.Files.writeString()` method to write the content to the specified file's path. If there is any error during the writing process, it catches the `java.io.IOException` and throws a `RuntimeException`, which wraps the original exception.

Overall, this method simplifies the process of writing content to a file efficiently and handles any potential IOExceptions that may occur.

### writeFile Step by Step  

The `writeFile` method in the `FileUtils` class is a static method that writes the given content to the specified file.

1. The method takes two parameters: a `java.io.File` object representing the file to write to, and a `String` object representing the content to write.

2. Inside the method, the `Files.writeString()` method from the `java.nio.file` package is used to write the content to the file.

3. The `writeString()` method requires the file path as a `java.nio.file.Path` object. This is obtained by calling the `toPath()` method on the `File` object.

4. If any `IOException` occurs during the write operation, it is caught and rethrown as a `RuntimeException`.

Note: This method assumes that the file already exists and has appropriate write permissions.

```mermaid
sequenceDiagram
  title UML Sequence Diagram: writeFile method in com.cloudurable.docgen.extract.FileUtils class

  participant FileUtils
  participant Files
  participant File

  Note left of FileUtils: Create instance of \nFileUtils class

  FileUtils->FileUtils: writeFile(file, content)

  Note over FileUtils: Write content \nto file

  FileUtils->Files: writeString(file.toPath(), content)

  Note over Files: Write content \nto file path

  Files->File: toPath()

  Note right of File: Get file path

  File-->>Files: file path

  Files-->>FileUtils: content written \nto file

  Note over FileUtils: Handling exception \nin case of error

  alt Error Handling
    FileUtils-->>FileUtils: throw RuntimeException(e)
  end
```
## Class: MarkdownCreator

**com.cloudurable.docgen.extract.MarkdownCreator**
#### CLASS DEFINITION:
The `MarkdownCreator` class is a public class that is responsible for creating markdown files. It contains utility methods to extract file extensions, walk through directories, and perform various operations related to markdown file creation.

#### METHODS:
- `public static void main(String[] args)`: The main method of the `MarkdownCreator` class, which is the starting point of the application execution.
- `public static String extractExt(String fileName)`: A method that takes a file name as input and returns its extension as a String.
- `private static void walkDir(File dir, FileVisitor fileVisitor)`: A private method that walks through the provided directory and performs actions specified by the `fileVisitor`.

#### FIELDS:
- `private static final Set<String> allowedExtensions`: A set of allowed file extensions that the `MarkdownCreator` supports. Only files with these extensions will be processed.
- `private static final Map<String, String> extToLang`: A mapping of file extensions to their corresponding programming languages. This mapping is used when generating markdown files.
- `private static final Set<String> ignoreDirectories`: A set of directories to be ignored when traversing the directory structure. Files within these directories will not be processed.

#### JAVADOC FOR CLASS:
The `MarkdownCreator` class is used for creating markdown files. It provides methods to extract file extensions, traverse directories, and perform operations related to markdown file creation. The class also contains a set of allowed file extensions, a mapping of file extensions to programming languages, and a set of directories to be ignored during traversal.### Method: main
```java
public static void main(String[] args) {
    try {
        final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
        final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
        final var visitor = new MarkdownCreator.FileVisitor() {

            private final StringBuilder builder = new StringBuilder();

            @Override
            public void visitFile(File file) {
                builder.append("\n## FILE ").append(file).append("\n\n");
                var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                builder.append("```").append(fileType).append("\n").append(readFile(file)).append("\n```\n");
            }

            @Override
            public void visitDir(File dir) {
                builder.append("\n## DIR ").append(dir).append("\n\n");
            }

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
```

### main Overview 

The `main` method in the `MarkdownCreator` class is responsible for creating a Markdown document based on the files and directories present in a given directory. 

The method takes two optional arguments: `args[0]` which represents the root directory path, and `args[1]` which represents the output file path. If no arguments are provided, the default values are the current directory and a file named "target/output.md" respectively.

The method initializes a `MarkdownCreator.FileVisitor` object, which is an inner class. This visitor class overrides the `visitFile` and `visitDir` methods of the `FileVisitor` interface to process individual files and directories in the root directory.

For each file encountered, the visitor appends a Markdown section with the file name, file type (determined based on its extension), and the contents of the file. The file content is read using the `readFile` method.

For each directory encountered, the visitor appends a Markdown section with the directory name.

After traversing the entire directory tree, the visitor's `toString` method is called, which returns the accumulated Markdown text.

Finally, the generated Markdown text is written to the specified output file using the `writeFile` method. If any exception occurs during the process, it is caught and the stack trace is printed.

Overall, the method extracts documentation from files and directories in a given directory and generates a Markdown document as output.

### main Step by Step  

The `main` method is a static method in the `MarkdownCreator` class that serves as the entry point for the program. It takes in command-line arguments, specifically the root directory path and the output file path, as parameters.

In the method, it first checks if the root directory path and output file path are provided as command-line arguments. If they are not provided, it uses the default values of the current directory and the file "target/output.md" respectively.

Next, it creates an instance of a custom implementation of the `FileVisitor` interface defined within the `MarkdownCreator` class. This implementation overrides the `visitFile` and `visitDir` methods to append information about visited files and directories respectively to a `StringBuilder`.

Then, it invokes the `walkDir` method passing the root directory and the custom `FileVisitor` instance as arguments. The `walkDir` method recursively visits all files and directories in the root directory, and for each file it calls the `visitFile` method of the custom `FileVisitor` instance, and for each directory it calls the `visitDir` method.

After the `walkDir` method completes, the `toString` method of the custom `FileVisitor` instance is invoked to get the constructed Markdown content as a string. This Markdown content is then written to the output file using the `writeFile` method.

If any exception occurs during the execution of the program, the exception is caught and its stack trace is printed to the standard output.

```mermaid
sequenceDiagram
    participant com.cloudurable.docgen.extract.MarkdownCreator
    participant File
    participant StringBuilder
    participant FileVisitor
    participant FileVisitorBuilder
    participant walkDir
    participant rootDir
    participant outputFile
    participant visitor
    participant extToLang
    participant extractExt
    participant readFile
    participant writeFile
    
    Note right of com.cloudurable.docgen.extract.MarkdownCreator: main method
    
    com.cloudurable.docgen.extract.MarkdownCreator->>rootDir: Create rootDir object
    
    com.cloudurable.docgen.extract.MarkdownCreator->>outputFile: Create outputFile object
    
    Note right of com.cloudurable.docgen.extract.MarkdownCreator: FileVisitor implementation
    
    com.cloudurable.docgen.extract.MarkdownCreator->>visitor: Create visitor object
    
    com.cloudurable.docgen.extract.MarkdownCreator->>walkDir: Invoke walkDir
    
    walkDir->>rootDir: Process rootDir
    
    walkDir-->>rootDir: Successful processing
    
    walkDir->>visitor: Invoke visitDir
    
    visitor->>dir: Process dir
    
    visitor-->>visitor: Update builder
    
    walkDir->>visitor: Invoke visitFile
    
    visitor->>file: Process file
    
    visitor-->>visitor: Update builder
    
    visitor-->>visitor: Update fileType
    
    visitor->>file: Invoke extractExt
    
    extractExt-->>file: Get file name
    
    Note right of extractExt: Get file extension
    
    extractExt-->>extToLang: Get language mapping
    
    Note right of extToLang: Mapping of file extensions to programming languages
    
    visitor-->>file: Invoke readFile
    
    readFile-->>file: Read file contents
    
    visitor-->>visitor: Append file contents to builder
    
    visitor-->>outputFile: Invoke writeFile
    
    writeFile-->>outputFile: Write contents to file
    
    com.cloudurable.docgen.extract.MarkdownCreator->>visitor: Get visitor contents
    
    com.cloudurable.docgen.extract.MarkdownCreator-->>outputFile: Write visitor contents to outputFile
    
    Note right of com.cloudurable.docgen.extract.MarkdownCreator: Exception handling
    
    com.cloudurable.docgen.extract.MarkdownCreator-->>Exception: Print stack trace
```
### Method: extractExt
```java
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```

### extractExt Overview 

The `extractExt` method in the `MarkdownCreator` class is responsible for extracting the file extension from a given `fileName`. 

It first checks if the `indexOfLastDot` variable, which represents the position of the last dot in the `fileName`, is -1. If it is, this indicates that there is no dot in the `fileName` and therefore no extension. In this case, the method simply returns the `fileName` as it is.

If the `indexOfLastDot` is not -1, it means that there is at least one dot in the `fileName`. In this case, the method uses the `substring` method to extract the substring starting from the position immediately after the last dot up to the end of the `fileName`. This substring represents the file extension, which is then returned by the method.

Overall, the `extractExt` method allows you to easily determine the file extension from a given `fileName` by extracting the text that comes after the last dot in the `fileName`.

### extractExt Step by Step  

The `extractExt` method declared in the `com.cloudurable.docgen.extract.MarkdownCreator` class is used to extract the file extension from a given file name.

Here is a step-by-step explanation of the method:

1. The method `extractExt` takes a `fileName` as an argument.
2. It first initializes an integer variable `indexOfLastDot` to store the position of the last occurrence of a dot ('.') character in the `fileName` string.
3. The `lastIndexOf` method is called on the `fileName` string, passing the dot ('.') character as a parameter. This method returns the index of the last occurrence of the dot ('.') character in the `fileName` string. If no dot is found, it returns -1.
4. The method then checks if the value of `indexOfLastDot` is -1, indicating that no dot was found in the `fileName` string.
5. If `indexOfLastDot` is -1, it means that there is no file extension in the `fileName`, so the method simply returns the `fileName` as it is.
6. If `indexOfLastDot` is not -1, it means that a dot was found in the `fileName` string.
7. The `substring` method is called on the `fileName` string, passing `indexOfLastDot + 1` as the starting position. This extracts the portion of the `fileName` string starting from the character immediately following the dot ('.') and returns it as a new string.
8. The extracted portion is then returned as the result of the `extractExt` method, representing the file extension of the `fileName`.

In summary, the `extractExt` method extracts the file extension from a given file name by finding the last occurrence of a dot ('.') character in the file name and returning the portion of the string that follows the dot. If no dot is present, it returns the original file name as it is.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - extractExt Method

    participant MarkdownCreator

    Note right of MarkdownCreator: Input: fileName
    MarkdownCreator ->> MarkdownCreator: extractExt(fileName)
    alt Index found
        MarkdownCreator ->> MarkdownCreator: lastIndexOf('.')
        MarkdownCreator ->> MarkdownCreator: fileName.lastIndexOf('.')
        MarkdownCreator ->> MarkdownCreator: indexOfLastDot
    else Index not found
        MarkdownCreator ->> MarkdownCreator: return fileName
    end
    MarkdownCreator ->> MarkdownCreator: fileName.substring(indexOfLastDot + 1)
    MarkdownCreator -->> MarkdownCreator: Output: extension
```
### Method: walkDir
```java
private static void walkDir(File dir, FileVisitor fileVisitor) {
    fileVisitor.visitDir(dir);
    var files = dir.listFiles(pathname -> {
        if (pathname.isDirectory() && !pathname.getName().startsWith(".") && !ignoreDirectories.contains(pathname.getName())) {
            walkDir(pathname, fileVisitor);
            return false;
        }
        final var ext = extractExt(pathname.getName());
        return allowedExtensions.contains(ext);
    });
    if (files != null && files.length > 0) {
        Arrays.stream(files).forEach(fileVisitor::visitFile);
    }
}
```

### walkDir Overview 

The `walkDir` method is used to recursively traverse a directory and its subdirectories, while performing certain actions on each file and directory visited. 

The method takes two parameters: `dir`, which is the directory to be traversed, and `fileVisitor`, which is an object that implements the `FileVisitor` interface. 

Within the method, the `fileVisitor.visitDir()` method is called to perform some action on each directory visited. 

The method then gets a list of files in the current directory by calling `dir.listFiles()`. It filters out directories that start with "." and directories that are included in the `ignoreDirectories` list. For non-ignored directories, it recursively invokes `walkDir()` on each subdirectory. 

For each file, the method checks if its extension is included in the `allowedExtensions` list by calling the `extractExt()` method. If the extension is allowed, the `fileVisitor.visitFile()` method is called to perform some action on the file. 

Finally, if there are any files in the directory, the method uses `Arrays.stream()` to iterate over the files and calls `fileVisitor.visitFile()` on each file.

### walkDir Step by Step  

1. The `walkDir` method is a private static method in the `MarkdownCreator` class, located in the `com.cloudurable.docgen.extract` package.

2. The `walkDir` method takes two parameters: a `File` object named `dir` and a `FileVisitor` object named `fileVisitor`. 

3. The method starts by calling the `visitDir` method of the `fileVisitor` object, passing the `dir` parameter. This indicates that the directory is being visited.

4. The method then declares a variable named `files` and assigns it the result of calling the `listFiles` method on the `dir` object. The `listFiles` method takes a lambda expression as a parameter.

5. Inside the lambda expression, there is an if statement that checks if the current `pathname` is a directory and if its name does not start with a dot (.) and if it is not present in the `ignoreDirectories` collection. If the conditions are met, the `walkDir` method is recursively called with the `pathname` and `fileVisitor` parameters, and returns false.

6. If the conditions in the previous step are not met, the `extractExt` method is called, passing the `pathname`'s name. The result is stored in a variable named `ext`.

7. Finally, the method checks if the `allowedExtensions` collection contains the `ext` value. If it does, true is returned by the lambda expression, indicating that the `pathname` should be included in the `files` array.

8. After the `listFiles` method call, the method checks if the `files` variable is not null and if its length is greater than 0.

9. If the conditions in the previous step are met, the method uses the `Arrays.stream` method to create a stream from the `files` array. It then calls the `visitFile` method of the `fileVisitor` object for each file in the stream.

10. The `visitFile` method indicates that the file is being visited.

11. The `walkDir` method is recursive, meaning it will continue to delve into subdirectories and visit files until all files and directories have been processed.

```mermaid
sequenceDiagram
    title Sequence Diagram for walkDir

    participant FileVisitor
    participant walkDir

    FileVisitor ->>+ walkDir: visitDir(dir)
    alt Check if dir has files
        walkDir ->> walkDir: Get files in dir
        alt Check if file is directory
            walkDir ->> walkDir: Recursively call walkDir()
        else
            walkDir ->>+ FileVisitor: visitFile(file)
            FileVisitor -->>- walkDir: File visited
        end
    end
```
## Class: ProjectCreator

**com.cloudurable.docgen.extract.ProjectCreator**
# ProjectCreator Class

The `ProjectCreator` class is a public class that is used to create and manage projects. It contains several methods and fields that are essential for project creation.

## Methods

- `public static void main(String[] args)`: This method is the entry point for the project. It takes an array of strings as arguments and is responsible for executing the project creation logic.

- `private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)`: This method is a helper method that handles individual files during the project creation process. It takes the output directory, the file name, and a queue of lines as parameters and performs the necessary actions.

## Fields

- `private static final String DIR_MARKER = "## DIR "`: This field is a marker used to identify directories within the project. It is used during the project creation process to determine the structure of the project.

- `private static final String FILE_MARKER = "## FILE "`: This field is a marker used to identify files within the project. It is used during the project creation process to determine which files need to be created and populated.

Note: The class does not have any public constructor as it is designed to be used as a utility class for project creation.### Method: main
```java
public static void main(String[] args) {
    try {
        final var inputFile = args.length > 0 ? new File(args[0]) : new File("./target/output.md");
        final var outputDir = args.length > 1 ? new File(args[1]) : new File("target/project_out");
        outputDir.mkdirs();
        final var contents = readFile(inputFile);
        final var lines = contents.lines().collect(Collectors.toCollection(LinkedTransferQueue::new));
        var line = lines.poll();
        while (line != null) {
            if (line.startsWith(DIR_MARKER)) {
                handleDir(outputDir, line.substring(DIR_MARKER.length() + 1));
            } else if (line.startsWith(FILE_MARKER)) {
                handleFile(outputDir, line.substring(FILE_MARKER.length() + 1), lines);
            }
            line = lines.poll();
        }
    } catch (Exception ex) {
        ex.printStackTrace();
    }
}
```

### main Overview 

The `main` method in the `com.cloudurable.docgen.extract.ProjectCreator` class is the entry point for the software program. It takes in command line arguments, reads an input file (or uses a default file if no input is provided), creates an output directory (or uses a default directory if no output is provided), and processes the contents of the input file to generate a project structure in the output directory.

The method reads the contents of the input file line by line and performs different actions based on the content of each line. If a line starts with a specific marker indicating that it represents a directory, the method creates the corresponding directory in the output directory. If a line starts with a different marker indicating that it represents a file, the method creates the corresponding file in the output directory and writes the remaining lines in the input file as the content of the file.

Any exceptions that occur during the execution of the method are caught and printed to the standard error stream.

### main Step by Step  

The `main` method in the `com.cloudurable.docgen.extract.ProjectCreator` class performs the following steps:

1. It receives command line arguments in the `args` array.

2. It checks if an input file path is provided as the first argument. If yes, it assigns the provided file path to the `inputFile` variable. Otherwise, it assigns the default file path "./target/output.md".

3. It checks if an output directory path is provided as the second argument. If yes, it assigns the provided directory path to the `outputDir` variable. Otherwise, it assigns the default directory path "target/project_out".

4. It creates the output directory and its parent directories if they do not exist.

5. It reads the contents of the input file using the `readFile` method.

6. It converts the contents of the file into a stream of lines using the `lines` method.

7. It creates a `LinkedTransferQueue` to store the lines of the file.

8. It retrieves the first line from the queue using the `poll` method and assigns it to the `line` variable.

9. It enters a loop and continues processing lines until there are no more lines in the queue.

10. Inside the loop, it checks if the current line starts with a specific marker (DIR_MARKER). If yes, it calls the `handleDir` method, passing the output directory and the substring of the line after the marker as arguments.

11. If the line starts with a different marker (FILE_MARKER), it calls the `handleFile` method, passing the output directory, the substring of the line after the marker, and the lines queue as arguments.

12. After processing a line, it retrieves the next line from the queue using the `poll` method and assigns it to the `line` variable.

13. If an exception occurs during the execution of any step, it catches the exception, prints the stack trace, and continues to the next step.

This method is responsible for reading the input file, parsing its lines, and performing actions based on specific markers found in each line. The actions involve creating directories and handling files in the output directory.

```mermaid
sequenceDiagram
    participant ProjectCreator
    participant File
    participant String
    participant FileList
    participant Exception
    participant LinkedTransferQueue

    ProjectCreator->>String: Get inputFile from args
    ProjectCreator->>File: Create inputFile object
    ProjectCreator->>String: Get outputDir from args
    ProjectCreator->>File: Create outputDir object
    ProjectCreator->>File: Create outputDir directories
    
    ProjectCreator->>File: Read contents from inputFile
    alt inputFile exists
        File-->>String: Get contents from inputFile
    else inputFile does not exist
        Exception-->>ProjectCreator: Throw exception
        ProjectCreator->>Exception: Handle exception
    end

    ProjectCreator->>String: Create lines from contents
    alt lines is not empty
        ProjectCreator->>LinkedTransferQueue: Create lines object
        LinkedTransferQueue-->>String: Collect lines to LinkedTransferQueue
        ProjectCreator->>String: Get line from lines
        loop while line is not null
            alt line starts with DIR_MARKER
                ProjectCreator->>File: Create outputDir based on line
                ProjectCreator->>String: Get directory name from line
                ProjectCreator->>File: Create directory in outputDir
            else line starts with FILE_MARKER
                ProjectCreator->>File: Create file based on line
                ProjectCreator->>String: Get file name from line
                ProjectCreator->>FileList: Create fileList object
                FileList-->>String: Collect lines to fileList
                ProjectCreator->>File: Handle file using fileList
            end
            ProjectCreator->>String: Get next line from lines
        end
    else lines is empty
        Note over ProjectCreator: No lines to process
    end
    Note over ProjectCreator: Exception handler block
    alt Exception caught
        Exception-->>ProjectCreator: Store exception object
        ProjectCreator->>Exception: Handle exception
    else No exception caught
        Note over ProjectCreator: No exception occurred
    end

    File->>String: Handle directory name
    File->>String: Handle file name
    Note over ProjectCreator: Helper methods to handle directory and file

    title Sequence diagram for main method

    ProjectCreator->>String: Get inputFile from args
    ProjectCreator->>File: Create inputFile object
    ProjectCreator->>String: Get outputDir from args
    ProjectCreator->>File: Create outputDir object
    ProjectCreator->>File: Create outputDir directories
    ProjectCreator->>File: Read contents from inputFile
    File-->>String: Get contents from inputFile
    ProjectCreator->>String: Create lines from contents
    ProjectCreator->>LinkedTransferQueue: Create lines object
    LinkedTransferQueue-->>String: Collect lines to LinkedTransferQueue
    ProjectCreator->>String: Get line from lines
    ProjectCreator->>File: Create outputDir based on line
    ProjectCreator->>String: Get directory name from line
    ProjectCreator->>File: Create directory in outputDir
    ProjectCreator->>String: Get next line from lines
    ProjectCreator->>File: Create file based on line
    ProjectCreator->>String: Get file name from line
    ProjectCreator->>FileList: Create fileList object
    FileList-->>String: Collect lines to fileList
    ProjectCreator->>File: Handle file using fileList
    ProjectCreator->>String: Get next line from lines
    File->>String: Handle directory name
    File->>String: Handle file name
    Note over ProjectCreator: Helper methods to handle directory and file
    Note over ProjectCreator: Exception handler block
    Exception-->>ProjectCreator: Store exception object
    ProjectCreator->>Exception: Handle exception
    Note over ProjectCreator: No exception occurred
```
### Method: handleFile
```java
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
        builder.append(line).append("\n");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
}
```

### handleFile Overview 

The `handleFile` method, defined in the `com.cloudurable.docgen.extract.ProjectCreator` class, takes in an output directory, a file name, and a queue of lines. 

The method reads lines from the queue until it encounters a line that starts with "```". It discards this line and any subsequent lines until another line starting with "```" is encountered. 

The remaining lines are appended to a `StringBuilder` object, each line separated by a new line character. 

Finally, the method creates a file with the given output directory and file name, and writes the contents of the `StringBuilder` to the file using the `writeFile` method. 

In summary, this method handles a file by processing lines, discarding lines within code block delimiters, and writing the remaining lines to a file.

### handleFile Step by Step  

The `handleFile` method in the `ProjectCreator` class handles a file by extracting relevant content from a queue of lines.

1. The method takes three parameters: `outputDir` (the directory where the output file will be created), `fileName` (the name of the output file), and `lines` (a queue of strings representing the content of the file).

2. The method starts by dequeueing a line from the `lines` queue and assigns it to the variable `line`.

3. Then, in a while loop, it checks whether `line` starts with "```". If it does, the loop breaks. Otherwise, it dequeues the next line and assigns it to `line` again.

4. Next, the method creates a `StringBuilder` object called `builder` to store the extracted content from the lines.

5. Inside another while loop, the method checks whether `line` starts with "```". If it does, the loop breaks. Otherwise, it appends the `line` to the `builder` with a line break.

6. After extracting all the relevant lines, the method creates a `File` object called `outputFile` using `outputDir` and `fileName`.

7. Finally, the method calls a `writeFile` method (not shown here) passing `outputFile` and the content extracted as a string from the `builder`.

(Note: The `writeFile` method is not provided in the provided code snippet, so the specific details of what it does are not known.)

```mermaid
sequenceDiagram
    title UML Sequence Diagram: handleFile Method

    participant OutputDir as "outputDir"
    participant ProjectCreator as "ProjectCreator"
    participant File as "File"
    participant LinkedTransferQueue as "LinkedTransferQueue"
    participant StringBuilder as "StringBuilder"

    OutputDir->>ProjectCreator: handleFile(outputDir, fileName, lines)
    ProjectCreator->>File: constructor(outputDir, fileName)
    ProjectCreator->>LinkedTransferQueue: poll()
    alt line != null
        ProjectCreator-->>LinkedTransferQueue: line
        alt line.startsWith("")
            loop
                ProjectCreator-->>LinkedTransferQueue: poll()
                ProjectCreator--x LinkedTransferQueue: break
            end
        else
            loop line != null
                alt line.startsWith("")
                    ProjectCreator-->>LinkedTransferQueue: line
                    ProjectCreator--x LinkedTransferQueue: break
                else
                    ProjectCreator-->>LinkedTransferQueue: line
                    ProjectCreator-->>StringBuilder: append(line + '\\n')
                    ProjectCreator-->>LinkedTransferQueue: poll()
                end
            end
            ProjectCreator-->>File: constructor(outputDir, fileName)
            ProjectCreator->>File: writeFile(outputFile, builder.toString())
        end
    else
        ProjectCreator-->>File: constructor(outputDir, fileName)
        ProjectCreator-->>File: writeFile(outputFile, "")
    end
```

# com.cloudurable.docgen
![class diagram](./images/com_cloudurable_docgen.png)
## Class: ClassVisitor

**com.cloudurable.docgen.ClassVisitor**
The `ClassVisitor` is a class that extends the `VoidVisitorAdapter` and serves as a visitor for visiting classes, interfaces, and enums.

**Methods:**

- `extractJavaDoc(String code)`: This method extracts the JavaDoc comments from a given code.
- `visit(ClassOrInterfaceDeclaration cls, Void arg)`: This method visits a given class or interface declaration.
- `visitClass(String packageName, String importBody, ClassOrInterfaceDeclaration cls)`: This method visits a class and handles its package name, import body, and class declaration.
- `visitClassType(String packageName, String importBody, JavaItem parent, ClassOrInterfaceDeclaration cls)`: This private method visits a class type and handles its package name, import body, parent, and class declaration.
- `visitField(JavaItem parent, FieldDeclaration field)`: This private method visits a field declaration and handles its parent and field details.
- `visitMethod(JavaItem parent, final MethodDeclaration method)`: This method visits a method declaration and handles its parent and method details.
- `visitEnum(String packageName, String importBody, EnumDeclaration enumD)`: This private method visits an enum declaration and handles its package name, import body, and enum declaration.

**Javadoc for class:**

- `JAVA_DOC_REGEX`: This private static final pattern is used to match and extract Javadoc comments from code.
- `javaItems`: This is a list of `JavaItem` objects that represents the Java elements visited by the `ClassVisitor`.
- `compilationUnit`: This is a reference to the `CompilationUnit` being visited by the `ClassVisitor`.### Method: extractJavaDoc
```java
public String[] extractJavaDoc(String code) {
    // Define the regular expression pattern to match Javadoc comments
    Matcher matcher = JAVA_DOC_REGEX.matcher(code);
    if (matcher.find()) {
        // Extract the Javadoc comment
        String javadoc = matcher.group();
        // Extract the method code
        String methodCode = code.substring(matcher.end());
        return new String[] { javadoc, methodCode };
    } else {
        // No Javadoc found
        return new String[] { "", code };
    }
}
```

### extractJavaDoc Overview 

The `extractJavaDoc` method in the `com.cloudurable.docgen.ClassVisitor` class is used to extract Javadoc comments and method code from a given code input. 

The method first defines a regular expression pattern (`JAVA_DOC_REGEX`) to match Javadoc comments in the code. It then creates a `Matcher` object to search for matches using the pattern.

If a Javadoc comment is found, the method extracts the comment using the `group()` method of the `Matcher` object and assigns it to the `javadoc` variable. It also extracts the method code by using `substring()` with the `end()` method of the `Matcher` object.

Finally, the method returns an array containing the extracted Javadoc comment and method code. If no Javadoc comment is found, it returns an array with an empty string for the Javadoc comment and the original code as the method code.

### extractJavaDoc Step by Step  

The method `extractJavaDoc` is defined in the class `com.cloudurable.docgen.ClassVisitor`. This method takes a string parameter `code` as input.

1. The method begins by defining a regular expression pattern to match Javadoc comments.

2. It creates a `Matcher` object named `matcher` by applying the defined regular expression pattern on the `code` input.

3. It then checks if the `matcher` finds a match by calling the `find()` method. If a match is found:

   a. The method extracts the Javadoc comment by calling the `group()` method on the `matcher` object and stores it in the variable `javadoc`.
   
   b. The method extracts the method code by using the `substring()` method on the `code` input, starting from the end of the Javadoc comment (obtained from `matcher.end()`) and stores it in the variable `methodCode`.

   c. Finally, it returns a string array containing the Javadoc comment and the method code: `new String[] { javadoc, methodCode }`.

4. If no Javadoc comment is found, the method returns a string array containing an empty string (`""`) for the Javadoc comment and the original `code` input.

This method is responsible for extracting the Javadoc comment and method code from the given `code` input. If a Javadoc comment is found, it separates the Javadoc comment from the method code and returns both as separate elements in a string array. If no Javadoc comment is found, it returns the original `code` input as is.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - extractJavaDoc()

    participant classVisitor as ClassVisitor
    participant matcher as Matcher

    classVisitor->matcher: match JavaDoc regex (JAVA_DOC_REGEX)
    note right of matcher: regex matching
    alt Javadoc found
        matcher->classVisitor: get Javadoc comment (group())
        classVisitor->matcher: get method code (substring())
        classVisitor->classVisitor: create String array with Javadoc and method code
    else Javadoc not found
        classVisitor->classVisitor: create empty String array
    end

    classVisitor->>matcher: return String array
```
### Method: visit
```java
@Override
public void visit(ClassOrInterfaceDeclaration cls, Void arg) {
    if (!cls.isInnerClass() && !cls.isStatic()) {
        visitClass(compilationUnit.getPackageDeclaration().map(NodeWithName::getNameAsString).orElse(""), compilationUnit.getImports().stream().map(Node::toString).collect(Collectors.joining("\n")), cls);
    }
    super.visit(cls, arg);
}
```

### visit Overview 

The method `visit` defined in class `com.cloudurable.docgen.ClassVisitor` is used for visiting a `ClassOrInterfaceDeclaration` object. 

Inside the method, it checks if the class or interface being visited is not an inner class and not a static class. If it meets these conditions, it calls the `visitClass` method with the package declaration and the imports of the compilation unit, along with the `ClassOrInterfaceDeclaration` object as parameters.

After that, it calls the `super.visit` method to continue the visitation process of the class or interface.

### visit Step by Step  

The method `visit` in the `ClassVisitor` class is performing the following steps:

1. The method overrides the `visit` method from its base class, providing its own implementation.
2. It takes two parameters: `cls`, which represents the class or interface declaration being visited, and `arg`, which is not used in this method.
3. It begins with an `if` statement to check if the current class is not an inner class and not static. If it passes this condition, the method continues with the following steps.
4. It calls a method named `visitClass` from the same class. This method is provided with three arguments: the package declaration name, a string representation of all the imports in the compilation unit (separated by line breaks), and the `cls` object representing the current class.
5. After visiting the class using the `visitClass` method, it calls the super class's `visit` method, passing it the `cls` object and the `arg` parameter as arguments.

This method is responsible for visiting non-inner and non-static classes within a compilation unit, and then visiting them by calling the `visitClass` method.

```mermaid
sequenceDiagram
    title com.cloudurable.docgen.ClassVisitor.visit()

    participant CV as ClassVisitor
    participant CUI as CompilationUnit
    participant COID as ClassOrInterfaceDeclaration
    participant NWN as NodeWithName
    participant N as Node

    CV->>COID: visit(ClassOrInterfaceDeclaration cls, Void arg)
    alt Check if the class is not an inner class and not static
        COID->>COID: isInnerClass()
        COID->>COID: isStatic()
        COID-->>CV: false

        CV->>CUI: Get package name from CompilationUnit
        CUI->>NWN: getNameAsString()
        NWN-->>CV: package name

        CV->>CUI: Get all imports from CompilationUnit
        CUI->>N: getImports()
        N-->>CV: List of imports (joined with "\n")

        CV->>CV: Call visitClass with package name, imports, and cls
        CV-->>COID: Continue superclass visit
    else
        COID-->>CV: true
    end

```
### Method: visitClass
```java
public void visitClass(String packageName, String importBody, ClassOrInterfaceDeclaration cls) {
    final String[] parts = extractJavaDoc(getBodyDefinition(cls, 200));
    final String javaDoc = parts[0];
    final String code = parts[1];
    final JavaItem javaItem = JavaItem.builder().importBody(importBody).type(cls.isInterface() ? JavaItemType.INTERFACE : JavaItemType.CLASS).name(packageName + "." + cls.getNameAsString()).simpleName(cls.getNameAsString()).definition(getSmallDefinition(code)).javadoc(javaDoc).body(code).build();
    javaItems.add(javaItem);
    cls.getChildNodes().stream().filter(n -> n instanceof ClassOrInterfaceDeclaration).forEach(clsInner -> visitClassType(packageName, importBody, javaItem, (ClassOrInterfaceDeclaration) clsInner));
    cls.getMethods().forEach(method -> visitMethod(javaItem, method));
    cls.getFields().forEach(field -> visitField(javaItem, field));
}
```

### visitClass Overview 

The method `visitClass` defined in the `com.cloudurable.docgen.ClassVisitor` class is used to visit a class or interface and extract relevant information such as package name, import statements, JavaDoc, code body, and other details. 

This method takes three parameters: `packageName` (the name of the package), `importBody` (the import statements), and `cls` (the class or interface declaration). 

Within the method, it extracts the JavaDoc and code body from the class, and creates a `JavaItem` object using the extracted information. This object is then added to a list of `javaItems`. 

The method then recursively calls itself for any inner class or interface declarations found within the `cls` object. It also visits each method and field within the `cls` object by invoking separate methods: `visitMethod` and `visitField`.

### visitClass Step by Step  

The `visitClass` method is defined in the `com.cloudurable.docgen.ClassVisitor` class. It takes three parameters: `packageName`, `importBody`, and `cls` of type `ClassOrInterfaceDeclaration`.

1. The method extracts the JavaDoc and code from the `cls` parameter using the `getBodyDefinition` method with a limit of 200 characters.
2. The extracted JavaDoc and code are then assigned to the `javaDoc` and `code` variables respectively.
3. A new `JavaItem` object is created using the extracted JavaDoc, code, and other values like the `importBody`, class type (`JavaItemType.CLASS` or `JavaItemType.INTERFACE`), full name (package name + class name), simple name (class name), and a small definition of the code.
4. The `JavaItem` object is added to the `javaItems` collection.
5. For each child node `clsInner` in `cls` that is an instance of `ClassOrInterfaceDeclaration`, the `visitClassType` method is called recursively with the `packageName`, `importBody`, `javaItem`, and `clsInner` as parameters.
6. For each method `method` in `cls`, the `visitMethod` method is called with the `javaItem` and `method` as parameters.
7. For each field `field` in `cls`, the `visitField` method is called with the `javaItem` and `field` as parameters.

Overall, the `visitClass` method extracts information from the given `ClassOrInterfaceDeclaration` object, creates a `JavaItem` object with that information, adds it to a collection, and recursively visits any child classes/interfaces, methods, and fields.

```mermaid
sequenceDiagram
    title com.cloudurable.docgen.ClassVisitor - visitClass Method

    participant ClassVisitor
    participant cls
    participant javaItem
    participant method
    participant field

    ClassVisitor->>cls: visitClass(String packageName, String importBody, ClassOrInterfaceDeclaration cls)
    Note right of cls: Extract JavaDoc from cls\nGet parts from getBodyDefinition(cls, 200)\nAssign parts to javaDoc and code

    cls->>javaItem: getSmallDefinition(code)
    Note right of javaItem: Build JavaItem using importBody, type, name, simpleName, definition, javadoc, and code
    javaItem->>javaItems: add(javaItem)

    cls->>cls: getChildNodes()
    cls-->>javaItem: stream(n -> n instanceof ClassOrInterfaceDeclaration)
    Note over javaItem: forEach clsInner -> visitClassType(packageName, importBody, javaItem, clsInner)

    cls->>cls: getMethods()
    cls-->>method: forEach(method -> visitMethod(javaItem, method))

    cls->>cls: getFields()
    cls-->>field: forEach(field -> visitField(javaItem, field))
```
### Method: visitClassType
```java
private void visitClassType(String packageName, String importBody, JavaItem parent, ClassOrInterfaceDeclaration cls) {
    final String[] parts = extractJavaDoc(getBodyDefinition(cls, 200));
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().importBody(importBody).type(JavaItemType.CLASS).name(parent.getName() + "." + cls.getNameAsString()).simpleName(cls.getNameAsString()).definition(getSmallDefinition(code)).javadoc(javaDoc).parent(parent).body(code).build();
    javaItems.add(javaItem);
}
```

### visitClassType Overview 

The method `visitClassType` is part of the `ClassVisitor` class and is responsible for visiting a class type in a package. 

The method takes in the following parameters:

- `packageName` (String): The name of the package that contains the class type.
- `importBody` (String): The import statements for the class type.
- `parent` (JavaItem): The parent JavaItem object that the class type is a child of.
- `cls` (ClassOrInterfaceDeclaration): The class or interface declaration object for the class type.

Inside the method, it extracts the JavaDoc and code body from the class type using the `extractJavaDoc` and `getBodyDefinition` methods respectively. It then creates a new `JavaItem` object using the extracted information and adds it to a collection of `javaItems`.

Overall, the `visitClassType` method extracts the relevant information from a class type and creates a `JavaItem` object to represent it.

### visitClassType Step by Step  

The method `visitClassType` is a private method defined in the `com.cloudurable.docgen.ClassVisitor` class. The method takes the following parameters:
- `packageName`: the name of the package
- `importBody`: the import statement of the class
- `parent`: a JavaItem object that represents the parent class or interface
- `cls`: a ClassOrInterfaceDeclaration object that represents the current class or interface being visited

The method performs the following steps:

1. Extracts the Java documentation and code body using the `extractJavaDoc` method with the `getBodyDefinition` method as a parameter with a limit of 200 characters. The extracted Java documentation is stored in the `javaDoc` variable and the code body is stored in the `code` variable.
2. Creates a new `JavaItem` object using the `JavaItem.builder()` method and sets the various properties of the `JavaItem` object:
   - Sets the import body using the `importBody` parameter.
   - Sets the type of the `JavaItem` as `CLASS`.
   - Sets the name of the `JavaItem` as the concatenation of the parent's name and the current class name.
   - Sets the simple name of the `JavaItem` as the current class name.
   - Sets the definition of the `JavaItem` as a small representation of the code using the `getSmallDefinition` method.
   - Sets the JavaDoc of the `JavaItem` using the `javaDoc` variable.
   - Sets the parent of the `JavaItem` as the `parent` parameter.
   - Sets the body of the `JavaItem` as the `code` variable.
3. Adds the `javaItem` object to a collection named `javaItems`.

```mermaid
sequenceDiagram
    participant ClassVisitor
    participant JavaItem
    participant ClassOrInterfaceDeclaration
    participant String
    participant StringBuilder

    ClassVisitor->>String: visitClassType(packageName, importBody, parent, cls)
    String->>String: extractJavaDoc(getBodyDefinition(cls, 200))
    String-->>ClassVisitor: parts[0]
    String-->JavaItem: parts[1]
    ClassOrInterfaceDeclaration-->JavaItem: getNameAsString()
    JavaItem->>JavaItem: JavaItem.builder()...
    JavaItem-->>JavaItem: parent
    JavaItem-->>JavaItem: body
    JavaItem-->>ClassVisitor: javaItems.add(javaItem)
```
### Method: visitField
```java
private void visitField(JavaItem parent, FieldDeclaration field) {
    final String[] parts = extractJavaDoc(field.toString());
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().type(JavaItemType.FIELD).name(parent.getName() + "." + fieldName(field)).simpleName(fieldName(field)).definition(code).javadoc(javaDoc).parent(parent).build();
    javaItems.add(javaItem);
}
```

### visitField Overview 

The `visitField` method, defined in the `com.cloudurable.docgen.ClassVisitor` class, is responsible for visiting a field declaration in a Java class. 

The method takes two parameters: `parent`, which is an instance of the `JavaItem` class representing the parent object, and `field`, which is a `FieldDeclaration` object representing the field being visited.

Inside the method, the `field` parameter is converted to a string and then passed to the `extractJavaDoc` method, which splits the string into two parts: the JavaDoc documentation and the actual code of the field.

The `JavaItem` class is then used to create a new instance, which represents the field being visited. The type of the `JavaItem` is set to `FIELD`, and the name, simple name, definition, and JavaDoc documentation are all extracted from the `field` parameter. The `parent` object is set as the parent of the new `JavaItem` instance.

Finally, the newly created `JavaItem` instance is added to a collection called `javaItems`.

In summary, the purpose of the `visitField` method is to extract information about a field declaration, such as its JavaDoc documentation and code, and create a `JavaItem` object representing that field. This `JavaItem` object is then added to a collection for further processing.

### visitField Step by Step  

The `visitField` method in the `com.cloudurable.docgen.ClassVisitor` class performs the following steps:

1. Extracts the JavaDoc and code parts from the `field` declaration.
2. Creates a new `JavaItem` object to represent the field.
3. Sets the type of the `JavaItem` to `FIELD`.
4. Sets the name of the `JavaItem` to the concatenation of the parent's name and the field's name.
5. Sets the simple name of the `JavaItem` to the field's name.
6. Sets the definition of the `JavaItem` to the extracted code from the field declaration.
7. Sets the JavaDoc of the `JavaItem` to the extracted JavaDoc from the field declaration.
8. Sets the parent of the `JavaItem` to the `parent` object.
9. Adds the `JavaItem` to the `javaItems` list.

```mermaid
sequenceDiagram
    participant ClassVisitor
    participant JavaItem
    participant FieldDeclaration

    ClassVisitor->>JavaItem: visitField(parent, field)
    JavaItem->>ClassVisitor: type = FIELD
    JavaItem->FieldDeclaration: getName()
    FieldDeclaration->>ClassVisitor: parent.getName()
    FieldDeclaration->>ClassVisitor: fieldName(field)
    ClassVisitor->>JavaItem: build()
    JavaItem->>ClassVisitor: add(javaItem)
```
### Method: visitMethod
```java
public void visitMethod(JavaItem parent, final MethodDeclaration method) {
    NodeList<Modifier> modifiers = method.getModifiers();
    String mods = modifiers.stream().map(Node::toString).map(String::trim).collect(Collectors.joining(" "));
    Type type = method.getType();
    NodeList<Parameter> parameters = method.getParameters();
    String params = parameters.stream().map(Node::toString).map(String::trim).collect(Collectors.joining(", "));
    String definition = String.format("%s %s %s(%s)", mods, type, method.getName(), params);
    NodeList<AnnotationExpr> annotations = method.getAnnotations();
    String[] parts = extractJavaDoc(getBodyDefinition(method, 500));
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().type(JavaItemType.METHOD).name(parent.getName() + "." + method.getName()).simpleName(method.getName().toString()).definition(definition).javadoc(javaDoc).parent(parent).body(code).build();
    javaItems.add(javaItem);
    //System.out.println(item);
}
```

### visitMethod Overview 

The `visitMethod` method is a part of the `com.cloudurable.docgen.ClassVisitor` class and takes in two parameters - `parent` of type `JavaItem` and `method` of type `MethodDeclaration`. 

This method is responsible for visiting and processing a method within a class. It extracts the modifiers, type, name, parameters, and annotations of the method. It then constructs a method definition string using these extracted values.

The method also extracts the javadoc and code body of the method using the `getBodyDefinition` method, limited to a maximum of 500 characters for the code body, in case it is too long. The extracted javadoc and code are stored in the respective variables.

A new `JavaItem` object is created with the relevant information such as the type, name, definition, javadoc, parent, and code body. This `JavaItem` object is added to the `javaItems` list.

The commented out statement `//System.out.println(item);` suggests that there might be debugging or logging statements that were used during development but are currently disabled.

### visitMethod Step by Step  

The `visitMethod` method in the `ClassVisitor` class is responsible for visiting and processing a method declaration in a Java class. Here's a step-by-step description of what this method does:

1. It takes two parameters: `parent`, which is the parent JavaItem object, and `method`, which represents the method declaration being visited.

2. It retrieves and stores the modifiers of the method declaration (e.g., public, private, static) into a NodeList.

3. The modifiers are then transformed into a string representation by joining them together with spaces and trimming each element.

4. It retrieves and stores the return type of the method declaration.

5. It retrieves and stores the parameters of the method declaration into a NodeList.

6. The parameters are then transformed into a string representation by joining them together with commas and trimming each element.

7. It constructs the method definition string by combining the modifiers, return type, method name, and parameters using `String.format`.

8. It retrieves and stores the annotations of the method declaration into a NodeList.

9. It calls the `getBodyDefinition` method to extract the Javadoc and code body of the method. The `getBodyDefinition` method takes the method declaration and an arbitrary length (e.g., 500) to limit the Javadoc extraction.

10. The extracted Javadoc and code body are assigned to separate string variables.

11. It constructs a new `JavaItem` object using the builder pattern. The `JavaItem` represents the method being visited and contains various attributes such as type, name, simple name, definition, Javadoc, parent, and body.

12. The constructed `JavaItem` object is added to a list of `javaItems`.

13. The method ends with a commented out `System.out.println` statement, which could be used for logging or debugging purposes.

Note: Without further context or information about the `ClassVisitor` class or the purpose of the `visitMethod` method, it is difficult to provide a more specific description of its functionality.

```mermaid
sequenceDiagram
    title UML Sequence Diagram for visitMethod Method

    participant ClassVisitor
    participant parent as JavaItem
    participant method as MethodDeclaration
    participant JavaItem

    ClassVisitor->>method: visitMethod(parent, method)
    activate method

    method->>method: getModifiers()
    activate method
    method-->>method: modifiers
    deactivate method

    method->>method: getType()
    activate method
    method-->>method: type
    deactivate method

    method->>method: getParameters()
    activate method
    method-->>method: parameters
    deactivate method

    method->>method: getAnnotations()
    activate method
    method-->>method: annotations
    deactivate method

    method->>method: getBodyDefinition(method, 500)
    activate method
    method-->>method: body definition
    deactivate method

    method->>JavaItem: create new JavaItem()
    activate JavaItem
    JavaItem-->>method: JavaItem object
    deactivate JavaItem

    Note right of method: Retrieve modifiers, type, parameters, and annotations

    method-->>ClassVisitor: add JavaItem to javaItems list

    Note over ClassVisitor: Loop over each method

    Note over ClassVisitor: Show JavaItem for each method

    ClassVisitor->>ClassVisitor: print item

    ClassVisitor->>JavaItem: create new JavaItem object
    activate JavaItem

    Note over ClassVisitor: Add JavaItem to javaItems list

    Note right of ClassVisitor: Return javaItems list

```
### Method: visitEnum
```java
private void visitEnum(String packageName, String importBody, EnumDeclaration enumD) {
    String[] parts = extractJavaDoc(getBodyDefinition(enumD, 200));
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().importBody(importBody).type(JavaItemType.ENUM).name(packageName + "." + enumD.getNameAsString()).simpleName(enumD.getNameAsString()).definition(getSmallDefinition(code)).javadoc(javaDoc).body(code).build();
    javaItems.add(javaItem);
    enumD.getMethods().forEach(method -> visitMethod(javaItem, method));
    enumD.getFields().forEach(field -> visitField(javaItem, field));
}
```

### visitEnum Overview 

The `visitEnum` method in the `com.cloudurable.docgen.ClassVisitor` class is responsible for visiting an enumeration (enum) declaration in a Java class. 

This method takes in three parameters: `packageName` (the name of the package where the enum resides), `importBody` (the import statements needed for the enum), and `enumD` (the enum declaration itself).

Inside the method, the `visitEnum` method extracts the JavaDoc and the code for the enum declaration using the `extractJavaDoc` and `getBodyDefinition` methods. It creates a `JavaItem` object that represents the enum with the extracted information.

This `JavaItem` object is added to a `javaItems` collection. Then, for each method and field in the enum, the `visitMethod` and `visitField` methods are called to further process them.

In summary, the `visitEnum` method extracts information about the enum declaration, creates a `JavaItem` object for the enum, adds it to a collection, and then processes the methods and fields within the enum.

### visitEnum Step by Step  

The `visitEnum` method in the `com.cloudurable.docgen.ClassVisitor` class performs the following steps:

1. It takes three parameters: `packageName`, `importBody`, and `enumD` of type `EnumDeclaration`. These parameters represent the package name, import statements, and the enumeration declaration, respectively.

2. The method calls the `extractJavaDoc` method passing the `getBodyDefinition` of the `enumD` and the value `200` as arguments. This method returns a `String` array with two elements representing the JavaDoc and the code, respectively.

3. The method assigns the first element of the `String` array (JavaDoc) to a variable called `javaDoc`, and the second element (code) to a variable called `code`.

4. The method creates a `JavaItem` object using the `JavaItem.builder()` method. It sets the `importBody` as the import statements, `JavaItemType.ENUM` as the type, `packageName` + "." + `enumD.getNameAsString()` as the name, `enumD.getNameAsString()` as the simple name, a truncated version of the `code` as the definition, `javaDoc` as the JavaDoc, and the `code` as the body. The `build()` method is called to create the `JavaItem` object.

5. The created `javaItem` is added to a collection called `javaItems`.

6. The method iterates through each method in the `enumD` and calls the `visitMethod` method passing the `javaItem` and the method.

7. The method iterates through each field in the `enumD` and calls the `visitField` method passing the `javaItem` and the field.

```mermaid
sequenceDiagram
    participant CV as ClassVisitor
    participant ED as enumD
    participant  JI as javaItem
    participant  M as method
    participant  F as field
    
    CV->>ED: visitEnum(packageName, importBody, enumD)
    CV->>ED: extractJavaDoc(getBodyDefinition(enumD, 200))
    ED-->>CV: parts[0]
    ED-->>CV: parts[1]
    CV->>JI: JavaItem.builder()
    JI-->>CV: javaItem
    CV->>javaItems: add(javaItem)
    ED->>ED.getMethods(): getMethods()
    ED->>ED.getFields(): getFields()
    ED-->>M: forEach(method)
    ED-->>F: forEach(field)
    CV->>M: visitMethod(javaItem, method)
    CV->>F: visitField(javaItem, field)

```
## Class: Main

**com.cloudurable.docgen.Main**
The Main class is a public class that serves as the entry point for a Java program. It contains a single public static method called main, which takes in an array of Strings as its argument. This method is the starting point for the program execution and is automatically invoked when the program is run. The Main class can be used to initialize variables, execute code blocks, or call other methods in order to accomplish the desired functionality of the program.### Method: main
```java
public static void main(String[] args) {
    try {
        final String directoryPath = args.length > 0 ? args[0] : ".";
        final String outputFile = args.length > 1 ? args[1] : "output.csv";
        ExecutorService executorService = Executors.newCachedThreadPool();
        //Java2CSV.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
        //        .run();
        //            DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
        //                    .genBusinessRules();
        DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build().genImageIfMissing();
        final CountDownLatch countDownLatch = new CountDownLatch(3);
        executorService.submit(() -> {
            try {
                DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).useExistingMermaidIfFound(true).inlineMermaid(true).build().genDesignDoc();
            } catch (IOException e) {
                e.printStackTrace();
            }
            countDownLatch.countDown();
        });
        executorService.submit(() -> {
            try {
                //                    DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
                //                            .genImprovements();
            } catch (Exception e) {
                e.printStackTrace();
            }
            countDownLatch.countDown();
        });
        executorService.submit(() -> {
            try {
                //                    DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
                //                            .generateMissingJavaDoc();
            } catch (Exception e) {
                e.printStackTrace();
            }
            countDownLatch.countDown();
        });
        countDownLatch.await(5, TimeUnit.HOURS);
        executorService.shutdown();
    } catch (Exception ex) {
        ex.printStackTrace();
    }
}
```

### main Overview 

The `main` method in the `com.cloudurable.docgen.Main` class is responsible for executing a series of document generation tasks. 

First, it checks if command line arguments are provided to specify the input directory path and output file name. If not provided, it defaults to the current directory and "output.csv" respectively.

Then, it creates an executor service with a cached thread pool.

Next, it calls the `genImageIfMissing` method of the `DocGenerator` class to generate images if they are missing.

After that, it creates a `CountDownLatch` with an initial count of 3 to synchronize the execution of three tasks.

It submits three tasks to the executor service:
1. Task 1: It calls the `genDesignDoc` method of the `DocGenerator` class to generate a design document. It also sets some additional options related to using existing Mermaid diagrams and inlining them.
2. Task 2: It is currently commented out, but it likely calls the `genImprovements` method of the `DocGenerator` class to generate a document on improvements.
3. Task 3: It is also currently commented out, but it likely calls the `generateMissingJavaDoc` method of the `DocGenerator` class to generate missing JavaDoc comments.

After submitting the tasks, the main thread waits for the tasks to complete by calling the `await` method on the `CountDownLatch` with a timeout of 5 hours. If all tasks complete before the timeout or if the timeout is reached, the executor service is shut down.

If any exception occurs during the execution of the method or any of the tasks, it is caught and printed to the standard error stream.

### main Step by Step  

The `main` method in the `com.cloudurable.docgen.Main` class is doing the following steps:

1. It accepts command-line arguments (`args`) which are used for specifying the input directory path and output file.
2. It creates a new `ExecutorService` using the `Executors.newCachedThreadPool()` method.
3. It creates an instance of `DocGenerator` using the `builder` pattern with the input directory path and output file.
4. It calls the `genImageIfMissing` method on the `DocGenerator` instance to generate images if they are missing.
5. It creates a new `CountDownLatch` with an initial count of 3.
6. It submits three tasks to the `executorService` using lambda expressions:
   - The first task calls the `genDesignDoc` method on the `DocGenerator` instance to generate a design document.
   - The second task is commented out and not executed.
   - The third task is also commented out and not executed.
7. It waits for the `countDownLatch` to reach zero or until 5 hours have passed.
8. It shuts down the `executorService`.
9. If any exceptions occur, they are caught and printed to the standard error stream.

```mermaid
sequenceDiagram
  participant Main
  participant ExecutorService
  participant DocGenerator
  
  Note right of Main: A note
  
  Main->ExecutorService: Creating executor service
  
  ExecutorService->>DocGenerator: Submit task 1
  
  ExecutorService->>DocGenerator: Submit task 2
  
  ExecutorService->>DocGenerator: Submit task 3
  
  ExecutorService-->>Main: CountDownLatch.countDown()
  
  Main->>DocGenerator: Generating design document
  
  Main->>DocGenerator: Generating improvements document
  
  Main->>DocGenerator: Generating missing javadocs
  
  Main-->>ExecutorService: CountDownLatch.await()
  
  Main->DocGenerator: Generate images if missing
  
  ExecutorService-->>Main: Shutting down executor service
  
  Note left of Main: Exception handling
  
  Main-->>Main: Print stack trace
  
  Note right of Main: End of main method

```
## Class: JavaItem

**com.cloudurable.docgen.JavaItem**
The JavaItem class represents an item in Java code, such as a class, method, or field. 

The class has several fields such as importBody, body, javadoc, name, simpleName, definition, parent, and type. 

The importBody field stores the import statements for the item, the body stores the actual code of the item, and the javadoc field stores the documentation comments for the item.

The name field stores the fully qualified name of the item, while the simpleName field stores just the simple name (without the package). 

The definition field stores the complete definition of the item, including modifiers, return type (if applicable), and parameters. 

The parent field references the parent item of the current item, if any. 

Finally, the type field stores the type of the item, such as Class, Method, or Field.

Overall, the JavaItem class provides a convenient and flexible way to represent and manipulate various elements of Java code.## Class: DocGenerator

**com.cloudurable.docgen.DocGenerator**
## Class Description: DocGenerator

This class is responsible for processing Java files from a directory and converting them into a CSV format. It utilizes the Builder pattern to set the input directory path and output file name. The class provides various methods for generating documentation and diagrams based on the Java files.

### Methods:
- `extractSequenceDiagram(String mermaidCode)`: This method extracts the sequence diagram from a given mermaid code.
- `chat(String input, String system)`: This method allows for a chat interaction between the user and the system.
- `runMmdc(File input, File output)`: This method runs the mmdc command line tool to convert an input file to the output format.
- `genDesignDoc()`: This method generates a design document based on the input Java files.
- `generateMissingJavaDoc()`: This method generates missing JavaDoc documentation for the input Java files.
- `run()`: This method runs the DocGenerator process.
- `scanDirectory(File directoryPath)`: This method scans a given directory for Java files and returns a list of JavaItem objects.
- `genImageIfMissing()`: This method generates images for the input Java files if they are missing.
- `genImprovements()`: This method generates improvement suggestions for the input Java files.
- `genBusinessRules()`: This method generates business rules based on the input Java files.

### Fields:
- `PRODUCT_MANAGER`: A javadoc description for the role of a software product manager.
- `inputDirectoryPath`: The path to the input directory containing the Java files.
- `outputFile`: The name of the output file.
- `inlineMermaid`: A boolean flag indicating whether to inline the mermaid diagrams in the generated documentation.
- `useExistingMermaidIfFound`: A boolean flag indicating whether to reuse existing mermaid diagrams if found.### Method: extractSequenceDiagram
```java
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

### extractSequenceDiagram Overview 

The `extractSequenceDiagram` method, defined in the `com.cloudurable.docgen.DocGenerator` class, takes a string input `mermaidCode` that represents the Mermaid code for a sequence diagram. 

The method removes the unnecessary parts of the Mermaid code, such as the opening and closing Markdown tags (`"```mermaid`" and `"```"`). It then splits the remaining lines of code into an array.

The method iterates over each line of code and checks if it starts with `"sequenceDiagram"`. If it does, it indicates the start of the sequence diagram code block. The method sets the `foundStart` boolean flag to true and appends the line to the `extractedCode` StringBuilder.

If the `foundStart` flag is true and the line is not empty and starts with a space character, it appends the line to the `extractedCode` StringBuilder. This allows for the extraction of indented lines within the sequence diagram code block.

If the line does not meet the above conditions, it means the end of the sequence diagram code block has been reached. The method appends a new line character to the `extractedCode` StringBuilder.

Finally, the method trims the extracted code and returns it as a string.

In summary, the `extractSequenceDiagram` method extracts the sequence diagram code block from the given Mermaid code and returns it as a string.

### extractSequenceDiagram Step by Step  

The method `extractSequenceDiagram` in the `DocGenerator` class is used to extract the sequence diagram code from a block of Mermaid code.

Here is a step-by-step description of what the method does:

1. It takes a string parameter `mermaidCode` which represents the entire block of Mermaid code.

2. The method removes the initial "```mermaid" and ending "```" from the `mermaidCode` string using the `replace` method.

3. The `mermaidCode` is then split into an array of strings, where each string represents a line of code, using the `split` method.

4. A `StringBuilder` object named `extractedCode` is created to store the extracted sequence diagram code.

5. The variable `foundStart` is initialized to `false`. This variable is used to determine if the starting "sequenceDiagram" line has been found.

6. A loop iterates over each line in the `lines` array.

7. If a line starts with "sequenceDiagram", it means it is the starting line of the sequence diagram. The `foundStart` variable is set to `true` and the line is appended to the `extractedCode` with a new line character.

8. If the `foundStart` variable is `true` and the line is not empty, then it is assumed to be part of the sequence diagram code. If the line starts with a space character, it is appended to the `extractedCode` with a new line character.

9. If the line is not empty, but does not start with a space character, it means it is a new section of the Mermaid code. In this case, a new line character is appended to the `extractedCode`.

10. Finally, the extracted code is returned as a trimmed string.

This method essentially removes any unnecessary code before and after the sequence diagram code and returns only the sequence diagram code itself.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant String
    participant String[]
    participant StringBuilder
    Note right of DocGenerator: A note
    DocGenerator->>String: replace method call
    DocGenerator->>String: replace method call
    String[]->>String[]: split method call
    StringBuilder->>String: append method call
    DocGenerator-->StringBuilder: append method call
    Note left of StringBuilder: Another note
    loop Loop example
        alt Alternative example
            DocGenerator->>String: startsWith method call
        else Option 2
            break when condition is met
                String-->DocGenerator: append method call
            end
        end
        DocGenerator->>StringBuilder: append method call
    end
    DocGenerator->String: toString method call
```
### Method: chat
```java
public static String chat(String input, String system) {
    System.out.println(input);
    final var client = OpenAIClient.builder().validateJson(true).setApiKey(System.getenv("OPENAI_API_KEY")).build();
    final var chatRequest = ChatRequest.builder().addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\\n").replace("\t", "\\t")).build()).addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\\n").replace("\t", "\\t")).build()).build();
    ClientResponse<ChatRequest, ChatResponse> chat = client.chat(chatRequest);
    if (chat.getStatusCode().orElse(666) == 503) {
        for (int i = 0; i < 10; i++) {
            try {
                Thread.sleep(1000);
                System.out.println("System was busy sleeping " + System.currentTimeMillis());
            } catch (InterruptedException e) {
            }
        }
        return chat(input, system);
    } else if (chat.getStatusCode().orElse(666) >= 200 && chat.getStatusCode().orElse(666) <= 299) {
        return chat.getResponse().get().getChoices().get(0).getMessage().getContent();
    } else {
        String errorMessage = String.format("Error handling request input: %s\n system: %s\n status code %d \n status message %s ", input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
        System.err.println(errorMessage);
        return "";
    }
}
```

### chat Overview 

The `chat` method in the `com.cloudurable.docgen.DocGenerator` class is used to initiate a conversation between a system and a user. It takes two parameters `input` and `system` which represent the user's input and the system's response respectively. 

Inside the method, the user input and system response are processed and formatted for the chat request. The method uses the OpenAIClient library to send the chat request and receive a response. 

If the response status code is 503 (indicating a service unavailable), the method will sleep for 1 second and then recursively call itself up to 10 times until a successful response is received. 

If the response status code falls within the success range (200-299), the method returns the content of the first choice in the response. 

If the response status code indicates an error, an error message is printed to the error stream and an empty string is returned.

### chat Step by Step  

The `chat` method in the `DocGenerator` class is responsible for sending a chat request to an OpenAI API and returning the response. Here is a step-by-step description of what the method does:

1. Print the `input` parameter to the console.
2. Build an OpenAIClient instance using the OpenAI API key obtained from the environment variable `OPENAI_API_KEY`.
3. Create a `ChatRequest` object with two messages: one from the system role and one from the user role. The `system` and `input` parameters are used to create the content of these messages. New lines and tabs in the content are replaced appropriately.
4. Send the chat request to the OpenAI API using the `client.chat(chatRequest)` method. The result is stored in a `ClientResponse` object.
5. Check the status code of the response. If the status code is 503 (service unavailable), the method will wait for 10 seconds and then recursively call itself with the same `input` and `system` parameters. This is to handle cases where the OpenAI API is temporarily unavailable.
6. If the status code is between 200 and 299 (success range), extract the content of the first choice in the response and return it as the result.
7. If the status code falls outside the success range, build an error message string with information about the request and the status code. Print the error message to the standard error stream and return an empty string as the result.

Note: The method may be called recursively multiple times in case of a 503 response from the API.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant OpenAIClient
    participant ChatRequest
    participant Message
    participant Role
    participant CompletableFuture
    participant String

    Note right of DocGenerator: chat method
    activate DocGenerator
    DocGenerator->>OpenAIClient: OpenAIClient.builder()
    activate OpenAIClient
    OpenAIClient->>ChatRequest: ChatRequest.builder()
    activate ChatRequest
    ChatRequest->>Message: Message.builder().role(Role.SYSTEM).content(system)
    activate Message
    Message-->>ChatRequest: addMessage(Message)
    ChatRequest->>Message: Message.builder().role(Role.USER).content(input)
    Message-->>ChatRequest: addMessage(Message)
    deactivate Message
    ChatRequest-->>OpenAIClient: build()
    deactivate ChatRequest
    deactivate OpenAIClient
    DocGenerator->>CompletableFuture: client.chatAsync(chatRequest)
    activate CompletableFuture
    CompletableFuture-->>DocGenerator: CompletableFuture~String~
    DocGenerator->>CompletableFuture: thenApply(chat
    CompletableFuture-->>String: output
    deactivate CompletableFuture

```
### Method: runMmdc
```java
public static Result runMmdc(File input, File output) {
    String command = "/opt/homebrew/bin/mmdc -i " + input.toString() + " -o " + output + " -s 2 -b white";
    ExecutorService executorService = Executors.newCachedThreadPool();
    final AtomicReference<StringBuilder> outputRef = new AtomicReference<>(new StringBuilder());
    final AtomicReference<StringBuilder> errorRef = new AtomicReference<>(new StringBuilder());
    final CountDownLatch latch = new CountDownLatch(2);
    try {
        System.out.println(command);
        Process process = Runtime.getRuntime().exec(command);
        executorService.submit(() -> {
            StringBuilder outputBuilder = new StringBuilder();
            BufferedReader reader = new BufferedReader(new InputStreamReader(process.getInputStream()));
            String line;
            while (true) {
                try {
                    if (!((line = reader.readLine()) != null))
                        break;
                } catch (IOException e) {
                    e.printStackTrace();
                    throw new IllegalStateException(e);
                }
                outputBuilder.append(line).append("\n");
                System.out.println(line);
            }
            outputRef.set(outputBuilder);
            latch.countDown();
        });
        executorService.submit(() -> {
            StringBuilder outputBuilder = new StringBuilder();
            BufferedReader reader = new BufferedReader(new InputStreamReader(process.getErrorStream()));
            String line;
            while (true) {
                try {
                    if (!((line = reader.readLine()) != null))
                        break;
                } catch (IOException e) {
                    e.printStackTrace();
                    throw new IllegalStateException(e);
                }
                outputBuilder.append(line).append("\n");
                System.err.println(line);
            }
            errorRef.set(outputBuilder);
            latch.countDown();
        });
        int exitCode = process.waitFor();
        if (latch.await(30, TimeUnit.SECONDS)) {
            executorService.shutdown();
            return new Result(exitCode, outputRef.get().toString(), errorRef.get().toString(), null, true);
        } else {
            executorService.shutdown();
            return new Result(exitCode, outputRef.get().toString(), errorRef.get().toString(), null, false);
        }
    } catch (IOException | InterruptedException e) {
        return new Result(-1, outputRef.get().toString(), errorRef.get().toString(), e, false);
    }
}
```

### runMmdc Overview 

The `runMmdc` method in the `DocGenerator` class is responsible for executing the `mmdc` command-line tool with the given input and output files. It runs the command in a separate process and captures the output and error streams. The method uses an `ExecutorService` to submit two tasks that read the output and error streams respectively. It waits for the command to finish executing and retrieves the exit code. Additionally, the method uses a `CountDownLatch` to synchronize the completion of the two tasks. After the command execution is completed, the method shuts down the `ExecutorService` and returns a `Result` object containing the exit code, output, error message, and any exceptions encountered during the execution. If the latch doesn't count down within 30 seconds, the method returns a `Result` object indicating a timeout occurred.

### runMmdc Step by Step  

The `runMmdc` method in the `DocGenerator` class is responsible for running the `mmdc` command with input and output files. It executes the command as a separate process and captures the command's output and error streams.

Here's a step-by-step description of what the `runMmdc` method does:

1. Constructs the command string using the `input` and `output` file paths.
2. Creates a new `ExecutorService` with a cached thread pool.
3. Initializes two `AtomicReference` objects to hold the output and error messages.
4. Creates a `CountDownLatch` with a count of 2, which will be used to synchronize the completion of the two tasks.
5. Prints the command string for debugging purposes.
6. Executes the command as a new process using `Runtime.getRuntime().exec(command)`.
7. Submits the first task to the executor service, which reads the output stream from the process and appends it to the `outputRef` object.
8. Submits the second task to the executor service, which reads the error stream from the process and appends it to the `errorRef` object.
9. Waits for the process to complete execution and captures its exit code.
10. If both tasks complete within 30 seconds, shuts down the executor service and returns a `Result` object with the exit code, output, error, and indication of success.
11. If the tasks do not complete within 30 seconds, shuts down the executor service and returns a `Result` object with the exit code, output, error, and indication of failure.
12. If an exception occurs during execution, returns a `Result` object with a error code of -1, output, error, and the exception.

Please note that this description assumes you are familiar with concepts like threads, executors, and streams.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant ExecutorService
    participant Runtime
    participant Process
    participant BufferedReader
    participant CountDownLatch
    participant StringBuilder
    participant Result

    Note right of DocGenerator: runMmdc method

    DocGenerator->Runtime: exec(command)
    Note over DocGenerator, Runtime: Start process execution

    Runtime->Process: getRuntime()
    Note over Runtime, Process: Get runtime instance

    Process->Process: exec(command)

    ExecutorService->ExecutorService: newCachedThreadPool()

    DocGenerator->CountDownLatch: CountDownLatch(2)

    Loop ExecutorService Loop example
        DocGenerator->ExecutorService: submit()
        ExecutorService->Anon Function: ()
        Note right of Anon Function: Runnable task 1

        Anon Function->Process: getInputStream()

        Process->BufferedReader: InputStreamReader()

        BufferedReader-->Anon Function: BufferedReader reader

        Note over Anon Function, BufferedReader: Read process's output

        Loop Read process's output
            Anon Function->BufferedReader: readLine()
            Note over Anon Function, BufferedReader: Read next line
            BufferedReader-->Anon Function: line
            Anon Function->StringBuilder: append(line)
            Anon Function->System.out: println(line)
        end

        Anon Function->StringBuilder: set(outputBuilder)

        Anon Function->CountDownLatch: countDown()

        ExecutorService->Anon Function: ()
        Note right of Anon Function: Runnable task 2

        Anon Function->Process: getErrorStream()

        Process->BufferedReader: InputStreamReader()

        BufferedReader-->Anon Function: BufferedReader reader

        Note over Anon Function, BufferedReader: Read process's error

        Loop Read process's error
            Anon Function->BufferedReader: readLine()
            Note over Anon Function, BufferedReader: Read next line
            BufferedReader-->Anon Function: line
            Anon Function->StringBuilder: append(line)
            Anon Function->System.err: println(line)
        end

        Anon Function->StringBuilder: set(outputBuilder)

        Anon Function->CountDownLatch: countDown()

        ExecutorService->Result: await()
        Note over ExecutorService, Result: Wait for tasks to complete

        alt Task completion success
            ExecutorService->ExecutorService: shutdown()
            Result->Result: new Result()
            Result-->DocGenerator: Result object
        else Task completion failure
            ExecutorService->ExecutorService: shutdown()
            Result->Result: new Result()
            Result-->DocGenerator: Result object
        end

    end

    Runtime->Process: waitFor()

    Note over DocGenerator, Runtime: Process execution completed

    Result-->DocGenerator: Result object
```
### Method: genDesignDoc
```java
public void genDesignDoc() throws IOException {
    File outputDir = new File(outputFile).getParentFile();
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateAll(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + ".md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            List<String> classDefs = entry.getValue();
            final StringBuilder markdownBuilder = new StringBuilder();
            File mermaid = new File(outputDir, "mermaid");
            mermaid.mkdirs();
            File images = new File(outputDir, "images");
            images.mkdirs();
            markdownBuilder.append("# " + packageName + "\n");
            try {
                getGenerateUMLClassDiagramForPackage(mermaid, images, packageName, classDefs, markdownBuilder);
            } catch (Exception e) {
                e.printStackTrace();
            }
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class: " + javaClass.getSimpleName()).append("\n");
                markdownBuilder.append("\n**" + javaClass.getName()).append("**\n");
                markdownBuilder.append(generateShortDescriptionForClass(javaItems, javaClass));
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    String briefMethodDescription = briefDescriptionOfMethod(javaClass, javaMethod);
                    String stepByStep = stepByStepMethodDescription(javaClass, javaMethod);
                    String sequenceDiagram = sequenceDiagramGen(mermaid, images, javaClass, javaMethod, stepByStep);
                    markdownBuilder.append(briefMethodDescription).append(stepByStep).append(sequenceDiagram);
                });
            });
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

### genDesignDoc Overview 

The `genDesignDoc` method is used to generate a design document in Markdown format. It takes the following steps:

1. Creates the output directory specified in `outputFile` and its parent directories if they don't exist.
2. Gets the canonical file for the input directory specified in `inputDirectoryPath`.
3. Generates documentation for all files in the input directory and saves it in the output directory. 
4. Scans the input directory for Java files and creates a List of `JavaItem` objects representing each file.
5. Maps each Java file to its package by creating a `Map<String, List<String>>` where the key is the package name and the value is a List of class definitions.
6. Iterates over the packages and for each package:
   - Generates a Markdown file name based on the package name and checks if it already exists in the output directory. If it exists, skips further processing for that package.
   - Creates directories for storing Mermaid UML diagrams and images used in the documentation.
   - Appends the package name as a heading in the Markdown document.
   - Generates a UML class diagram for the package and appends it to the Markdown document.
   - Iterates over the Java classes in the package and for each class:
     - Appends the class name as a sub-heading in the Markdown document, along with its fully qualified name.
     - Generates a short description of the class and appends it to the Markdown document.
     - Iterates over the methods in the class and for each method:
       - Generates a code listing for the method and appends it to the Markdown document.
       - Generates a brief description of the method and appends it to the Markdown document.
       - Generates a step-by-step description of the method and appends it to the Markdown document.
       - Generates a sequence diagram for the method using Mermaid and appends it to the Markdown document.
7. Writes the generated Markdown document for the package to a file in the output directory.
8. If the input directory does not exist or is not a directory, throws an `IllegalStateException`.

### genDesignDoc Step by Step  

The `genDesignDoc` method is responsible for generating a design documentation in Markdown format. Here are the steps it follows:

1. It creates the output directory specified by `outputFile` if it doesn't already exist.
2. It retrieves the canonical file of the input directory specified by `inputDirectoryPath`.
3. If the input directory exists and is a directory, it proceeds with the following steps:
   * It generates documentation for all items in the output directory.
   * It scans the input directory for Java items and stores them in a List.
   * It maps each package name to a list of class definitions using the scanned Java items.
   * For each package in the mapping, it creates a Markdown file named after the package if it doesn't already exist.
   * It creates directories for Mermaid diagrams and images within the output directory.
   * It appends the package name as a heading to the Markdown file.
   * It generates a UML class diagram for the package using the Mermaid and images directories, and appends it to the Markdown file.
   * It iterates over each Java class in the package, appending class-specific information to the Markdown file.
   * For each method in the Java class, it appends a code listing, a brief description, a step-by-step description, and a sequence diagram to the Markdown file.
   * It writes the updated Markdown file to the output directory.
4. If the input directory does not exist or is not a directory, it throws an IllegalStateException.

Overall, the `genDesignDoc` method scans a directory for Java items, generates Markdown documentation for each package and class, and creates UML class diagrams and sequence diagrams for each method.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant List
    participant Map
    participant StringBuilder
    participant IOException
    participant StandardCharsets
    participant IllegalStateException
    participant Exception
    participant File_2
    participant File_3
    participant Files
    
    Note right of DocGenerator: A sequence diagram for the method genDesignDoc
    
    activate DocGenerator
    DocGenerator->>File: Create outputDir
    activate File
    File->>File_2: Create Parent Directory
    activate File_2
    File_2->>outputDir: Make Directory
    deactivate File_2
    deactivate File
    
    DocGenerator->>File: Create dir
    activate File
    File->>File_3: Get Canonical File
    activate File_3
    File_3-->>DocGenerator: dir
    deactivate File_3
    deactivate File
    
    alt Check if dir exists
        DocGenerator->>dir: Check if dir exists
        activate dir
        alt dir exists
            activate DocGenerator
            DocGenerator->>DocGenerator: generateAll
            Note right of DocGenerator: Calls generateAll method
            deactivate DocGenerator
        else
            activate IllegalStateException
            DocGenerator->>IllegalStateException: Throw IllegalStateException
            deactivate IllegalStateException
        end
        deactivate dir
    else
        activate IllegalStateException
        DocGenerator->>IllegalStateException: Throw IllegalStateException
        deactivate IllegalStateException
    end
    
    DocGenerator->>List: Scan directory
    activate List
    List-->>DocGenerator: javaItems
    deactivate List
    
    DocGenerator->>Map: Map package to class defs
    activate Map
    Map-->>DocGenerator: classNameByPackage
    deactivate Map
    
    DocGenerator->>classNameByPackage: Iterate entry set
    activate classNameByPackage
    classNameByPackage-->>DocGenerator: entry
    Note right of DocGenerator: Iterate classNameByPackage
    
    alt Check if markdown file exists
        activate File_3
        DocGenerator->>File_3: Create markdown file for package
        File_3->>outputDir: Output dir, markdownForPackage
        File_3-->>DocGenerator: markdownFileForPackage
        deactivate File_3
        alt Markdown file exists
            activate DocGenerator
            DocGenerator-->>return: Return
            deactivate DocGenerator
        else
            activate List
            DocGenerator->>List: Get class defs
            List-->>DocGenerator: classDefs
            deactivate List
            
            activate StringBuilder
            DocGenerator->>StringBuilder: Create markdown builder
            StringBuilder-->>DocGenerator: markdownBuilder
            deactivate StringBuilder
            
            alt Try generating UML class diagram
                activate StandardCharsets
                DocGenerator->>StandardCharsets: Get UTF-8 encoding
                StandardCharsets->>Files: Write markdown builder to file
                Files->>markdownFileForPackage: Write markdown builder to file
                markdownFileForPackage-->>DocGenerator: Return
                deactivate StandardCharsets
            else
                activate Exception
                DocGenerator->>Exception: Print stack trace
                deactivate Exception
            end

            
            alt Iterate java classes
                activate classNameByPackage
                classNameByPackage->>List: Create class stream
                List-->>classNameByPackage: Stream of java classes
                deactivate classNameByPackage
                Note right of DocGenerator: Iterate java classes
                
                activate StringBuilder
                DocGenerator->>StringBuilder: Append class name
                StringBuilder-->>DocGenerator: markdownBuilder
                deactivate StringBuilder
                
                activate StringBuilder
                DocGenerator->>StringBuilder: Append class details
                StringBuilder-->>DocGenerator: markdownBuilder
                deactivate StringBuilder
                
                alt Iterate java methods
                    activate List
                    DocGenerator->>List: Create method filter
                    List-->>DocGenerator: Stream of java methods
                    deactivate List
                    Note right of DocGenerator: Iterate java methods
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Append method code listing
                    StringBuilder-->>DocGenerator: markdownBuilder
                    deactivate StringBuilder
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Get brief method description
                    StringBuilder-->>DocGenerator: briefMethodDescription
                    deactivate StringBuilder
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Get step-by-step method description
                    StringBuilder-->>DocGenerator: stepByStep
                    deactivate StringBuilder
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Generate sequence diagram
                    StringBuilder-->>DocGenerator: sequenceDiagram
                    deactivate StringBuilder
                    Note right of DocGenerator: Calls sequenceDiagramGen method
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Append method description and sequence diagram
                    StringBuilder-->>DocGenerator: markdownBuilder
                    deactivate StringBuilder
                end
            end
            
            alt Try writing markdown file
                activate Files
                DocGenerator->>Files: Write markdown builder to file
                Files->>markdownFileForPackage: Write markdown builder to file
                markdownFileForPackage-->>DocGenerator: Return
                deactivate Files
            else
                activate RuntimeException
                DocGenerator->>RuntimeException: Throw RuntimeException
                deactivate RuntimeException
            end
        end
    end


```
### Method: sequenceDiagramGen
```java
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    final String imageForMethod = javaMethod.getName().replace(".", "_") + ".png";
    final String mermaidSeqForMethod = javaMethod.getName().replace(".", "_") + ".mmd";
    StringBuilder markdownBuilder = new StringBuilder();
    File mermaidMethodFile = new File(mermaid, mermaidSeqForMethod);
    File pngMethodFile = new File(images, imageForMethod);
    if (useExistingMermaidIfFound) {
        if (mermaidMethodFile.exists()) {
            String mContent = FileUtils.readFile(mermaidMethodFile);
            if (!this.inlineMermaid) {
                markdownBuilder.append("\n![sequence diagram](./images/" + imageForMethod + ")\n\n");
            } else {
                markdownBuilder.append("\n```mermaid\n").append(mContent).append("\n```\n");
            }
            return markdownBuilder.toString();
        }
    }
    String baseMermaidInstruction = "You will create a sequence mermaid diagram for a given method. \n" + "Here's a concise guide for creating Mermaid sequence diagrams:\n" + "Start by defining the sequence diagram using the sequenceDiagram keyword." + "Don't use fully qualified class names instead put the package name in a title \n" + "Define participants using the participant keyword followed by the participant name.\n" + "Use arrows to represent messages between participants.\n" + "Use -> for synchronous messages.\n" + "Use --> for asynchronous messages.\n" + "Use ->> for response messages.\n" + "Use -->> for asynchronous response messages.\n" + "Use the appropriate syntax for each message.\n" + "Use the Note keyword to add notes to the diagram.\n" + "Use Note right of to add a note to the right of a participant.\n" + "Use Note left of to add a note to the left of a participant.\n" + "Use Note over to add a note over two or more participants.\n" + "Use the loop keyword to create loops in the diagram.\n" + "Use the alt and opt keywords to create alternative paths in the diagram.\n" + "Use the title keyword to add a title to the diagram.\n" + "Do not use fully qualified classnames (class name only) for the participants.\n" + "Here's an example of Mermaid code for a sequence diagram:\n" + "sequenceDiagram\n" + "    participant A\n" + "    participant B\n" + "    Note right of A: A note\n" + "    A->>B: Synchronous message\n" + "    B-->A: Asynchronous message\n" + "    B->>A: Response message\n" + "    A-->>B: Asynchronous response message\n" + "    Note left of B: Another note\n" + "    loop Loop example\n" + "        alt Alternative example\n" + "            A->>B: Option 1\n" + "        else Option 2\n" + "            break when the booking process fails\n" + "                API-->Consumer: show failure\n" + "            end\n" + "        end\n" + "        A->>B: Loop message\n" + "    end\n" + "    title Sequence diagram example\n" + "    B->A: A very long message that needs to be broken\n" + "\nAs an software engineer create a UML sequence diagram for ";
    String methodInstruction = String.format("%s this method %s for class %s \nBODY:\n %s \n", baseMermaidInstruction, javaMethod.getSimpleName(), javaClass.getName(), javaMethod.getBody());
    String result = generateSequence(imageForMethod, markdownBuilder, mermaidMethodFile, pngMethodFile, methodInstruction);
    //        if (isBlank(result)) {
    //            methodInstruction = String.format("%s this method %s for class %s \nBODY:\n %s \n",
    //                    baseMermaidInstruction, javaMethod.getSimpleName(), javaClass.getName(), stepByStep);
    //            result = generateSequence(imageForMethod, markdownBuilder, mermaidMethodFile, pngMethodFile, methodInstruction);
    //        }
    return result;
}
```

### sequenceDiagramGen Overview 

The `sequenceDiagramGen` method in the `DocGenerator` class generates a UML sequence diagram for a given method in a Java class. The method takes in several parameters such as the file locations for the mermaid diagram and the generated images, as well as the Java class and Java method for which the diagram is being generated. 

The method first checks if an existing mermaid diagram file exists for the given method. If it does, the method reads the file content and appends the appropriate markdown syntax to include the image in the generated documentation.

If no existing mermaid diagram file is found, the method generates a base instruction for creating a sequence diagram using the Mermaid syntax. It then generates the specific instruction for creating a diagram for the given method by combining the base instruction with the method's name, class name, and its body. The resulting instruction is passed to the `generateSequence` method, which generates the actual sequence diagram and returns the result.

The method also includes commented out code that suggests an alternative approach by using a separate step-by-step instruction provided as input, but it is currently not being used in the implementation.

### sequenceDiagramGen Step by Step  

The `sequenceDiagramGen` method in the `DocGenerator` class is used to generate a UML sequence diagram for a given method in a Java class. Here is a step-by-step description of what the method does:

1. It takes in several parameters: `mermaid` (directory to store mermaid files), `images` (directory to store generated images), `javaClass` (the Java class containing the method), `javaMethod` (the method for which the sequence diagram is generated), and `stepByStep` (a string representing step-by-step instructions).

2. It creates a file name for the mermaid sequence file and the corresponding image file based on the name of the java method.

3. It initializes a `StringBuilder` to store the markdown content.

4. It creates file objects for the mermaid sequence file and the image file.

5. If `useExistingMermaidIfFound` is set to true and the mermaid sequence file already exists, it reads the content of the file.

6. If `inlineMermaid` is set to false, it appends markdown syntax for displaying the generated image in the documentation.

7. If `inlineMermaid` is set to true, it appends markdown syntax for displaying the mermaid content inline in the documentation.

8. If the mermaid sequence file already exists, it returns the markdown content.

9. It creates a base instruction string for creating a mermaid sequence diagram and adds step-by-step instructions for creating the diagram.

10. It appends the method-specific instruction to the base instruction string, including the method name, class name, and method body.

11. It generates the sequence diagram by calling the `generateSequence` method, passing in the image file name, the markdown builder, the mermaid sequence file, the image file, and the method instruction.

12. Finally, it returns the generated markdown content.

Note: The commented code block is not executed in the current implementation.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant JavaItem
    participant StringBuilder
    participant String
    participant File
    participant JavaItem
    participant JavaItem
    participant String
    participant File
    participant File
    participant String

    DocGenerator->File: mermaid
    File->File: mermaidSeqForMethod
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: stepByStep
    File->String: imageForMethod
    File->String: mermaidSeqForMethod
    File->String: imageForMethod
    File->String: mermaidSeqForMethod
    File->String: imageForMethod
    File->String: baseMermaidInstruction
    File->String: methodInstruction
    File->String: result
    File->String: imageForMethod
    File->StringBuilder: markdownBuilder
    File->String: mermaidMethodFile
    File->File: mermaid
    File->File: pngMethodFile
    File->File: images
    File->String: imageForMethod
    File->String: mermaidSeqForMethod
    File->File: mermaid
    File->File: pngMethodFile
    File->String: imageForMethod
    File->StringBuilder: markdownBuilder
    File->File: mermaidMethodFile
    File->File: pngMethodFile
    File->String: methodInstruction
    File->String: result
    File->String: baseMermaidInstruction
    File->JavaItem: javaMethod
    File->StringBuilder: markdownBuilder
    File->File: mermaidMethodFile
    File->File: pngMethodFile
    File->String: methodInstruction
    File->String: result
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getName()
    File->JavaItem: methodInstruction
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getName()
    File->JavaItem: javaMethod.getBody()
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->String: stepByStep
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getSimpleName()
    File->JavaItem: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getSimpleName()
    File->JavaItem: javaClass.getName()
    File->JavaItem: generateSequence
    File->String: imageForMethod
    File->StringBuilder: markdownBuilder
    File->File: mermaidMethodFile
    File->File: pngMethodFile
    File->String: methodInstruction

    Note right of DocGenerator: A note
    DocGenerator->>File: Synchronous message
    File-->DocGenerator: Asynchronous message
    File->>JavaItem: Response message
    JavaItem-->>File: Asynchronous response message
    Note left of JavaItem: Another note

    loop Loop example
        alt Alternative example
            DocGenerator->>File: Option 1
        else Option 2
            break when the booking process fails
                File-->JavaItem: show failure
            end
        end
        DocGenerator->>File: Loop message
    end

    title Sequence diagram example
    File->DocGenerator: A very long message that needs to be broken

```
### Method: generateSequence
```java
private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction) {
    try {
        String error = "";
        String mermaidContent = "";
        for (int i = 0; i < 2; i++) {
            mermaidContent = chat(methodInstruction + error, "output should be in mermaid format");
            if (mermaidContent == null || mermaidContent.isBlank()) {
                mermaidContent = "";
                continue;
            }
            mermaidContent = extractSequenceDiagram(mermaidContent);
            FileUtils.writeFile(mermaidMethodFile, mermaidContent);
            Result result = runMmdc(mermaidMethodFile, pngMethodFile);
            if (result.result != 0 || result.exception != null) {
                error = "\nThis mermaid that you generated has errors \n```mermaid\n" + mermaidContent + "\n```\n Can you fix the " + "mermaid syntax and try again and improve descriptions? " + "please label each line as in  System-->>searchNewsFunc should be System-->>searchNewsFunc: return." + "Also activate and deactivate each participant correctly \nerrors:\n " + result.errors + "\noutput:\n " + result.output;
            } else {
                break;
            }
        }
        if (pngMethodFile.exists()) {
            if (!this.inlineMermaid) {
                markdownBuilder.append("\n![sequence diagram](./images/" + imageForMethod + ")\n\n");
            } else {
                markdownBuilder.append("\n```mermaid\n").append(mermaidContent).append("\n```\n");
            }
            return markdownBuilder.toString();
        }
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
    return "";
}
```

### generateSequence Overview 

The `generateSequence` method in the `com.cloudurable.docgen.DocGenerator` class is responsible for generating a sequence diagram image using Mermaid syntax. 

Here's what the method does:

1. It takes several parameters: `imageForMethod` (used to name the generated image), `markdownBuilder` (a `StringBuilder` to build the markdown content), `mermaidMethodFile` and `pngMethodFile` (file objects to store the Mermaid and PNG files respectively), and `methodInstruction` (a string describing the method's purpose or instruction).

2. It contains a try-catch block to catch any exceptions that may occur during the execution of the method.

3. Inside the try block, a for loop is used to make two attempts to generate a valid Mermaid sequence diagram.

4. Within each iteration of the loop, the `chat` method is called to generate the Mermaid content based on the `methodInstruction` and any previous error messages.

5. If the `mermaidContent` is null or blank, the iteration continues to the next attempt.

6. If the `mermaidContent` is not null or blank, it is extracted as a sequence diagram using the `extractSequenceDiagram` method and written to the `mermaidMethodFile`.

7. The `runMmdc` method is then called to convert the Mermaid file to a PNG file. If the conversion is successful and the result contains no errors or exceptions, the loop is exited.

8. If the conversion fails or an exception occurs, an error message is constructed with the details of the errors and output, and the loop continues to the next attempt.

9. If a PNG file is generated, it is appended to the `markdownBuilder` either as an image link or as a code block depending on the value of the `inlineMermaid` variable.

10. Finally, the generated markdown content is returned as a string.

11. If any exceptions occur during the execution of the method, an empty string is returned.

### generateSequence Step by Step  

The `generateSequence` method is used to generate a sequence diagram for a specified method. It takes in various parameters including an image name, a `StringBuilder` for building the markdown content, files for storing the mermaid and png diagram, and a method instruction string.

The method follows the following steps:
1. Initialize variables for error message and mermaid content.
2. Loop for a maximum of 2 times:
     a. Call `chat` method with the method instruction and error message.
     b. If the returned mermaid content is null or blank, continue to the next iteration of the loop.
     c. Extract the sequence diagram from the mermaid content.
     d. Write the mermaid content to the mermaid file.
     e. Execute the `runMmdc` method to generate the png diagram.
     f. If there is an error in generating the diagram, update the error message with the mermaid syntax error and ask the user to fix it.
     g. If there are no errors, break out of the loop.
3. Check if the png diagram file exists:
     a. If not, return an empty string.
4. If the `inlineMermaid` flag is false, append the markdown syntax for displaying the sequence diagram image.
5. If the `inlineMermaid` flag is true, append the markdown syntax for displaying the mermaid content as code.
6. Return the finalized markdown content.

```mermaid
sequenceDiagram
    title generateSequence()

    participant CB as ClassName
    participant FU as FileUtils
    participant C as Chat
    participant EM as ExtractedMermaid
    participant RM as Result
    participant MB as StringBuilder

    CB->>CB: Initialize error and mermaidContent variables
    CB->>CB: Loop for i=0 to 1
    loop Loop example
        CB->>C: chat with methodInstruction and error
        C-->>EM: mermaidContent
        EM->>CB: Check if mermaidContent is null or blank
        alt mermaidContent is null or blank
            CB->>CB: Continue to the next iteration
        else
            CB->>EM: Extract sequence diagram from mermaidContent
            EM-->>EM: extractedSequenceDiagram

            CB->>FU: Write extractedSequenceDiagram to mermaidMethodFile
            CB->>RM: runMmdc with mermaidMethodFile and pngMethodFile
            alt result.result is not equal to 0 or result.exception is not null
                CB->>CB: Update error message with mermaidContent, result.errors, and result.output
            else
                CB->>CB: Break the loop, exit successfully
            end
        end
    end

    CB->>EM: Check if pngMethodFile exists
    alt pngMethodFile exists
        CB->>MB: Append image tag with imageForMethod
    else
        CB->>MB: Append code fence with mermaidContent
    end

    MB-->>CB: Updated markdownBuilder
    CB-->>CB: Return markdownBuilder.toString()

```
### Method: briefDescriptionOfMethod
```java
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), "output should be in markdown format");
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append(" Overview \n");
            markdownBuilder.append("\n").append(output).append("\n");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```

### briefDescriptionOfMethod Overview 

The `briefDescriptionOfMethod` method is a static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters: `javaClass` and `javaMethod`, both of type `JavaItem`.

This method is primarily used to create a brief description of a given method, based on its body. It uses a `StringBuilder` named `markdownBuilder` to store the generated Markdown content.

Within the method, it calls the `chat` method to generate a description of the method itself, providing information about the method name, class name, and body. This description is expected to be in Markdown format.

If an output is received from the `chat` method and is not blank, the method appends the output to the `markdownBuilder` with appropriate formatting and returns the final Markdown content.

In case of any exception, the method simply prints the stack trace and returns an empty string.

### briefDescriptionOfMethod Step by Step  

The `briefDescriptionOfMethod` method is a static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters, `javaClass` and `javaMethod`, both of type `JavaItem`.

The method first creates a `StringBuilder` named `markdownBuilder` to store the markdown formatted output. It then tries to execute the following code:

1. It creates a string named `output` by formatting a message with the values of `javaMethod.getSimpleName()`, `javaMethod.getName()`, `javaClass.getName()`, and `javaMethod.getBody()`. This message represents the information needed to create the brief description of the method.
2. It then calls the `chat` method with the `output` message and the string "output should be in markdown format" as arguments. The purpose of this method is not mentioned in the given code snippet.
3. If the `output` obtained from the `chat` method is not null and not blank, it appends a markdown heading for the method's name, followed by the `output` to the `markdownBuilder`.
4. Finally, it returns the markdown formatted string stored in the `markdownBuilder`.

If any exception occurs during the execution of the code, it is caught and its stack trace is printed, and an empty string is returned.

```mermaid
sequenceDiagram
    participant "User"
    participant "Software Engineer"
    participant "DocGenerator"

    User->Software Engineer: Request method briefDescriptionOfMethod
    Software Engineer->DocGenerator: Call method briefDescriptionOfMethod
    DocGenerator->JavaItem: Get JavaClass
    DocGenerator->JavaItem: Get JavaMethod
    Note right of DocGenerator: A note about getting JavaClass and JavaMethod
    DocGenerator->DocGenerator: Create StringBuilder
    DocGenerator->Software Engineer: Call method chat
    Note left of DocGenerator: A note about calling chat method
    Software Engineer->DocGenerator: Check output from chat method
    alt Output is not blank
        DocGenerator->DocGenerator: Append method overview to StringBuilder
    else Output is blank
        Note right of Software Engineer: A note about blank output
    end
    DocGenerator->Software Engineer: Return StringBuilder as markdown
    Software Engineer->User: Return markdown

    title UML Sequence Diagram for briefDescriptionOfMethod()
```
### Method: stepByStepMethodDescription
```java
private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a step by step but concise description " + "of this method %s which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n", javaMethod.getSimpleName(), javaClass.getName(), javaMethod.getBody()), "output should be in markdown format");
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append(" Step by Step  \n");
            markdownBuilder.append("\n").append(output).append("\n");
            return markdownBuilder.toString();
        } else {
            return "";
        }
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```

### stepByStepMethodDescription Overview 

The `stepByStepMethodDescription` method is a static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters: `javaClass` of type `JavaItem` and `javaMethod` of type `JavaItem`. 

The purpose of this method is to generate a step-by-step description in Markdown format for the given `javaMethod`, which is defined in the `javaClass`. It does this by creating a `markdownBuilder` StringBuilder and then invoking the `chat` method with the method's body as input. 

If the `output` generated by the `chat` method is not null or empty, the method appends a header and the `output` to the `markdownBuilder` and returns the final Markdown description. Otherwise, it returns an empty string.

If any exception occurs during the execution of the method, it will be caught, printed with the stack trace, and an empty string will be returned.

### stepByStepMethodDescription Step by Step  

The method `stepByStepMethodDescription` in the class `com.cloudurable.docgen.DocGenerator` generates a step-by-step description of a given method.

The method takes two parameters: `javaClass` and `javaMethod`, which are instances of the `JavaItem` class. 

The method begins by creating a `StringBuilder` called `markdownBuilder` to store the generated markdown description.

Inside a try-catch block, the method calls a chat method, passing a formatted string containing the name of the method and the name of the class, along with the method's body. It also includes an instruction to output the result in markdown format.

If the output from the chat method is not null and not empty, the method continues by appending a markdown header with the name of the method to the `markdownBuilder`. It then appends the output obtained from the chat method and returns the generated markdown using the `toString` method of the `markdownBuilder`.

If the output from the chat method is null or empty, the method returns an empty string.

If any exception occurs during the execution of the method, it will be caught, and an empty string will be returned after printing the stack trace.

```mermaid
sequenceDiagram
    title UML Sequence Diagram for stepByStepMethodDescription()
    participant DocGenerator
    participant JavaItem
    participant Exception
    participant StringBuilder
    participant String
    participant chat()
    participant output

    Note over DocGenerator: Create a Step by Step<br>Method Description

    DocGenerator->>StringBuilder: Create markdownBuilder<br>object
    Note right of DocGenerator: StringBuilder markdownBuilder = new StringBuilder() 

    DocGenerator->>chat(): Call chat() method<br>with formatted message<br>and target output
    Note right of DocGenerator: chat(String.format(message,<br>javaMethod, javaClass,<br>javaMethod.getBody()),"output should be<br>in markdown format")

    chat()->>output: Store the output<br>from the chat() method

    DocGenerator->>String: Check if output is not<br>null or blank
    Note right of DocGenerator: if(output != null && !output.isBlank())

    String-->DocGenerator: Return empty string<br>if output is null or blank
    Note left of DocGenerator: return ""

    DocGenerator->>StringBuilder: Append markdown<br>header to markdownBuilder<br>object
    Note right of DocGenerator: markdownBuilder.append("<br>### ").<br>append(javaMethod.getSimpleName()).<br>append(" Step by Step<br>")
    
    DocGenerator->>StringBuilder: Append output<br>to markdownBuilder<br>object
    Note right of DocGenerator: markdownBuilder.append("<br>").<br>append(output).<br>append("<br>")

    StringBuilder-->DocGenerator: Return markdown<br>description from<br>markdownBuilder object
    Note left of DocGenerator: return markdownBuilder.toString()

    alt Exception occurs
        DocGenerator->>Exception: Handle the exception<br>by printing the stack trace
        Note left of DocGenerator: e.printStackTrace()
        
        Exception-->DocGenerator: Return empty string
        Note right of DocGenerator: return ""
    end
```
### Method: mapPackageToClassDefs
```java
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE).filter(javaItem -> javaItem.getParent() == null).filter(javaItem -> !javaItem.getSimpleName().endsWith("Test")).filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests")).filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase")).forEach(javaItem -> {
        String fullyQualifiedName = javaItem.getName();
        System.out.println(javaItem.getSimpleName());
        int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
        String packageName = fullyQualifiedName.substring(0, lastDotIndex);
        List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
        classDefs.add(javaItem.getDefinition() + "\n\t" + String.join("\n\t", javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD).filter(field -> field.getParent() == javaItem).map(field -> {
            String definition = field.getDefinition();
            int index = definition.indexOf('=');
            if (index == -1) {
                return definition;
            } else {
                return definition.substring(0, index);
            }
        }).collect(Collectors.toList()).toArray(new String[0])));
        classNameByPackage.put(packageName, classDefs);
    });
    return classNameByPackage;
}
```

### mapPackageToClassDefs Overview 

The `mapPackageToClassDefs` method in the `com.cloudurable.docgen.DocGenerator` class takes a list of `JavaItem` objects as input and returns a `Map` that maps package names to a list of class definitions.

The method uses a stream to filter the `javaItems` list based on certain conditions. It filters out `JavaItem` objects that are of type `CLASS` or `INTERFACE` and have no parent. It also filters out items whose simple names end with "Test", "Tests", or "TestBase".

For each filtered `JavaItem`, the method extracts its fully qualified name and determines the package name by taking the substring before the last dot. It then retrieves the list of class definitions associated with that package name from the `classNameByPackage` map. If the list doesn't exist, it creates a new empty list.

The method then adds the class definition of the current item, along with the definitions of any fields that belong to the class, to the list. The field definitions are obtained by filtering the `javaItems` list for fields that have the current `JavaItem` as their parent. If a field definition includes an assignment operator "=", only the part before the operator is added to the list.

Finally, the updated list of class definitions is added to the `classNameByPackage` map, with the package name as the key.

After processing all the `JavaItem` objects, the method returns the `classNameByPackage` map.

Overall, the `mapPackageToClassDefs` method extracts information about package names and class definitions from a list of `JavaItem` objects, organizing them in a map based on package names.

### mapPackageToClassDefs Step by Step  

The `mapPackageToClassDefs` method defined in the `com.cloudurable.docgen.DocGenerator` class takes a list of `JavaItem` objects as input. It returns a `Map` that maps package names to a list of class definitions.

Here is a step-by-step explanation of what the method does:

1. Initializes an empty `Map` called `classNameByPackage` to store the mapping of package names to class definitions.
2. Uses a `stream` to iterate through each `JavaItem` object in the `javaItems` list.
3. Filters the `JavaItem` objects based on the criteria specified in the subsequent filter operations:
   a. Filters the `JavaItem` objects to include only those that are either of type `CLASS` or `INTERFACE`.
   b. Filters the `JavaItem` objects to include only those that have no parent (i.e., top-level classes or interfaces).
   c. Filters the `JavaItem` objects to exclude those whose simple name ends with "Test", "Tests", or "TestBase".
4. For each filtered `JavaItem` object, performs the following operations:
   a. Obtains the fully qualified name of the `JavaItem`.
   b. Prints the simple name of the `JavaItem` object.
   c. Extracts the package name from the fully qualified name by finding the last occurrence of a dot and taking a substring.
   d. Retrieves the current list of class definitions for the package name from the `classNameByPackage` map. If there is no such list, creates an empty list.
   e. Adds the current `JavaItem`'s definition along with the definitions of its fields (if they are of type `FIELD` and have the current `JavaItem` as their parent) to the class definitions list.
   f. Updates the `classNameByPackage` map with the updated list of class definitions for the package name.
5. Returns the `classNameByPackage` map.

The method essentially groups the class definitions in the `javaItems` list by their package names, excluding certain classes based on their names, and returns the resulting map.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - mapPackageToClassDefs

    participant DG as DocGenerator


    DG->>DG: mapPackageToClassDefs(javaItems)
    Note over DG: Creates a Map of package names and class definitions

    activate DG

    DG->>DG: Create an empty map classNameByPackage
    DG-->>DG: Returns an empty map

    loop For each javaItem in javaItems
        DG->>DG: Filter by type (Class or Interface)
        DG->>DG: Filter by parent (is null)
        DG->>DG: Filter by names (not ending with Test, Tests, or TestBase)
        DG->>DG: For each matching javaItem
            DG->>DG: Get fully qualified name
            DG->>DG: Get last dot index in name
            DG->>DG: Get package name from name

            Note over DG: Create a list of class definitions for the package

            DG->>DG: Get class definitions for the package
            DG-->>DG: Returns the class definitions (or an empty list)

            loop For each field in javaItem
                DG->>DG: Filter fields by type (Field)
                DG->>DG: Filter fields by parent (javaItem)

                loop For each matching field
                    DG->>DG: Get field definition
                    DG->>DG: Get index of '=' in definition
                    DG->>DG: If index is -1, return the definition as is
                    DG->>DG: If index is not -1, return substring till index
                    DG-->>DG: Returns the field definition
                end
            end

            DG->>DG: Join field definitions
            DG-->>DG: Returns the joined field definitions

            DG->>DG: Add class definition to the list
            DG-->>DG: Adds the class definition to the list
    end

    DG-->>DG: Returns classNameByPackage

    deactivate DG

```
### Method: generateAll
```java
private static void generateAll(File outputDir) throws IOException {
    String all = Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md"))).map(file -> {
        try {
            return Files.readString(file.toPath()) + "\n";
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }).collect(Collectors.joining());
    Files.write(new File(outputDir, "all.md").toPath(), all.getBytes(StandardCharsets.UTF_8));
}
```

### generateAll Overview 

The `generateAll` method in the `DocGenerator` class takes a `File` parameter `outputDir` that represents the directory where the generated Markdown files will be outputted. 

This method reads all the Markdown files (with `.md` extension) from the `outputDir` directory. It then concatenates the contents of all these files into a single `String`, using the `Files.readString` method to read the contents of each file. 

The concatenated `String` is then written to a file named "all.md" in the `outputDir` directory, using the `Files.write` method.

Essentially, this method aims to generate a single Markdown file named "all.md" that contains the contents of all the individual Markdown files present in the `outputDir` directory.

### generateAll Step by Step  

The `generateAll` method in the `DocGenerator` class takes a `File` called `outputDir` as input and generates a single Markdown file containing the contents of all the `.md` files in the specified directory.

Here are the steps involved in the `generateAll` method:

1. It starts by initializing an empty string called `all`.
2. It uses the `listFiles` method on the `outputDir` object to get an array of all the files in the directory. The lambda expression `(dir1, name) -> name.endsWith(".md")` is used as a filter to only include files that have the `.md` extension.
3. It then streams the filtered array of files and performs the following operations for each file:
   - It reads the contents of the file using the `readString` method from the `Files` class and converts it to a String.
   - It appends a new line character to the end of the contents of the file.
   - It returns the resulting string.
   - If any exception occurs during the process, it throws a `RuntimeException` with the original exception as the cause.
4. The resulting strings from each file are collected using the `collect` method with `Collectors.joining()` as the collector. This concatenates all the strings into a single string, `all`.
5. Finally, it writes the `all` string to a new file called "all.md" in the specified `outputDir` using the `write` method from the `Files` class. The string is encoded using UTF-8.

This method effectively combines the contents of all the `.md` files in the `outputDir` directory into a single file called "all.md".

```mermaid
sequenceDiagram
    title UML Sequence Diagram for generateAll method
    
    participant DocGenerator
    participant outputDir
    participant Arrays
    participant File
    participant Files
    participant RuntimeException
    participant StandardCharsets
    
    Note over DocGenerator: Start generateAll
    
    DocGenerator->outputDir: generateAll(outputDir)
    
    Note over DocGenerator: Read files with .md extension
    
    outputDir->Arrays: listFiles((dir1, name) -\> name.endsWith(".md"))
    Arrays-->>outputDir: fileList
    
    Note over DocGenerator: Concatenate file contents
    
    loop for each file in fileList
        outputDir->File: file.toPath()
        File-->>outputDir: filePath
        outputDir->Files: readString(filePath)
        Files-->>outputDir: fileContents
        outputDir->DocGenerator: return fileContents
    end
    
    Note over DocGenerator: Join file contents
    
    DocGenerator->outputDir: collect(joining())
    outputDir-->>DocGenerator: allFileContents
    
    Note over DocGenerator: Write concatenated file contents
    
    DocGenerator->Files: write(file.toPath(), allFileContents.getBytes(StandardCharsets.UTF_8))
    
    Note over DocGenerator: End generateAll
```
### Method: generateAllImprovements
```java
private static void generateAllImprovements(File outputDir) throws IOException {
    String all = Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md"))).map(file -> {
        try {
            return Files.readString(file.toPath()) + "\n";
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }).collect(Collectors.joining());
    Files.write(new File(outputDir, "all-improve.md").toPath(), all.getBytes(StandardCharsets.UTF_8));
}
```

### generateAllImprovements Overview 

The method `generateAllImprovements` in class `com.cloudurable.docgen.DocGenerator` is responsible for consolidating all markdown files (.md) found in the specified `outputDir` directory into a single file named "all-improve.md". 

To achieve this, the method starts by retrieving all files in `outputDir` whose names end with ".md". It then reads the content of each markdown file, concatenates them with a line break between each file's content, and stores the result in the `all` string variable. 

Finally, the method writes the content of the `all` string to a new file named "all-improve.md" in the `outputDir` directory.

### generateAllImprovements Step by Step  

The `generateAllImprovements` method is defined in the `com.cloudurable.docgen.DocGenerator` class and takes a `File` object `outputDir` as a parameter. It's purpose is to generate a single markdown file that contains the content of all the markdown files with a ".md" extension present in the specified `outputDir` directory.

Here is a step-by-step breakdown of how the method works:

1. The method starts by creating a `String` variable `all` and assigns it the value of `Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md")))`.

2. The `outputDir.listFiles()` method returns an array of `File` objects representing the files in the specified directory. In this case, a lambda expression `(dir1, name) -> name.endsWith(".md")` is used as a filter to only include files with the ".md" extension.

3. The `Arrays.stream()` method converts the array of `File` objects into a `Stream<File>`.

4. The `map()` operation is then applied to the `Stream<File>`. Within the lambda expression, `Files.readString(file.toPath())` is used to read the content of each file into a `String` variable. The `file.toPath()` method converts the `File` object to a `Path` object.

5. If an `IOException` occurs during the reading of a file, a `RuntimeException` is thrown.

6. The `map()` operation transforms the `Stream<File>` into a `Stream<String>` containing the content of each file.

7. The `collect()` terminal operation combines all the `String` elements of the `Stream<String>` into a single `String`, using the `Collectors.joining()` method. The `joining()` method concatenates the strings with a line separator.

8. The `Files.write()` method is then called to write the content of the `all` variable to a new file named "all-improve.md" in the specified `outputDir` directory. The `getBytes()` method is used to convert the `String` into bytes using the UTF-8 character encoding.

By the end of the method execution, a new file named "all-improve.md" is created in the `outputDir` directory, containing the concatenated content of all the markdown files with a ".md" extension present in the directory.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant Arrays
    participant Files
    participant RuntimeException
    participant Collectors
    participant StandardCharsets

    Note left of DocGenerator: com.cloudurable.docgen.DocGenerator

    DocGenerator->File: outputDir
    File-->>DocGenerator: outputDir

    DocGenerator->Arrays: outputDir.listFiles(...)
    Arrays-->>DocGenerator: files

    loop For each File
        DocGenerator->Files: file.toPath()
        Files-->>DocGenerator: fileContent

        DocGenerator->RuntimeException: throw new RuntimeException()
        RuntimeException-->>DocGenerator: e

        DocGenerator->DocGenerator: Collect file content
    end

    DocGenerator->Files: write(new File(outputDir, "all-improve.md").toPath(), all.getBytes(StandardCharsets.UTF_8))

    Files-->>DocGenerator: success message

    Note over DocGenerator, Files: Handle success

    Note over DocGenerator: generateAllImprovements method completed successfully.
```
### Method: generateJavaDocAll
```java
private static void generateJavaDocAll(File outputDir) throws IOException {
    String all = Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md"))).map(file -> {
        try {
            return Files.readString(file.toPath()) + "\n";
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }).collect(Collectors.joining());
    Files.write(new File(outputDir, "all-javadoc.md").toPath(), all.getBytes(StandardCharsets.UTF_8));
}
```

### generateJavaDocAll Overview 

The `generateJavaDocAll` method in the `DocGenerator` class generates a single Markdown file containing the content of all the `.md` files found in a given directory. 

First, it searches for all files in the `outputDir` directory that end with the extension `.md`. It then reads the content of each file using the `Files.readString()` method and concatenates them into a single string variable called `all`. Each file's content is separated by a new line character. 

Finally, the `all` string is written to a new file named `all-javadoc.md` in the `outputDir` directory using the `Files.write()` method. The file is encoded in UTF-8.

### generateJavaDocAll Step by Step  

The `generateJavaDocAll` method is defined in the `com.cloudurable.docgen.DocGenerator` class. It takes a `File` parameter called `outputDir` which represents the output directory where the JavaDoc files will be generated.

1. Firstly, the method uses the `outputDir.listFiles` method to get a list of all files in the `outputDir` directory that end with the extension ".md". The `dir1` and `name` parameters of the lambda function are used to filter the files based on their names.

2. The `.map` function is then applied to each file in the list. Inside the lambda function, it reads the content of each file using `Files.readString(file.toPath())` and appends a newline character at the end of the content. The resulting strings are collected into a stream.

3. The collected strings are then concatenated using the `Collectors.joining()` function, which joins the strings together into a single string, where each original string is separated by an empty string.

4. Finally, the resulting string is written to a new file called "all-javadoc.md" in the `outputDir` directory using the `Files.write` method. The content of the string is converted to bytes using the UTF-8 character encoding.

Overall, the `generateJavaDocAll` method reads the content of all JavaDoc files in the specified output directory, concatenates them into a single string, and writes the result to a new file called "all-javadoc.md" in the same output directory.

```mermaid
sequenceDiagram
    title generateJavaDocAll for com.cloudurable.docgen.DocGenerator

    participant   DG as DocGenerator
    participant   F as File
    participant   A as Arrays
    participant  FI as Files
    participant  SC as StandardCharsets
    participant  IOE as IOException
    participant  RE as RuntimeException

    Note right of DG: A note

    DG->>F: listFiles((dir1, name))
    Note right of F: Filter .md files
    loop For each file
        F-->>A: Stream(file)
        A-->>FI: readString(file.toPath())
        Note left of FI: Read file content
        FI->>DG: Return file content
        DG->>SC: UTF_8
        DG->>FI: write(File, content)
        Note left of FI: Write content to file
    end
    DG->>F: Join file contents
    F->>DG: Joined content
    DG->>FI: write(File, all)
    Note right of FI: Write all content
    FI->>DG: Return all content
    DG-->>IOE: IOException
    RE-->>IOE: Rethrow exception

```
### Method: generateMissingJavaDoc
```java
public void generateMissingJavaDoc() throws IOException {
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateJavaDocAll(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("\n");
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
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

### generateMissingJavaDoc Overview 

The `generateMissingJavaDoc` method, defined in the `com.cloudurable.docgen.DocGenerator` class, is responsible for generating missing JavaDoc documentation for classes and methods in a specified input directory. 

Here's a breakdown of what the method does based on its body:

1. It creates an output directory called "javadoc" next to the specified output file.
2. It checks if the specified input directory exists and is a directory.
3. If the input directory is valid, it proceeds with the following steps:
   - Calls the `generateJavaDocAll` method to generate JavaDoc for all classes in the input directory and saves them in the output directory.
   - Scans the input directory using the `scanDirectory` method to get a list of `JavaItem` objects representing classes and methods.
   - Maps the scanned `JavaItem` objects to their respective packages using the `mapPackageToClassDefs` method.
   - For each package, it performs the following actions:
     - Checks if a corresponding Markdown file already exists for the package. If it does, it skips the package and moves to the next one.
     - Creates a Markdown file for the package using the package name.
     - Appends the package name as a header in the Markdown file.
     - Iterates over the classes in the package and checks if each class has a non-blank JavaDoc. If it doesn't, it generates JavaDoc for the class using the `generateJavaDocForClass` method.
     - For each class, it creates a method filter using the `createMethodFilter` method.
     - Iterates over the methods in the class and generates JavaDoc for each method using the `generateMethodJavaDoc` method.
     - Writes the generated Markdown content to the file for the package.
4. If the input directory is not valid, it throws an `IllegalStateException` with a formatted error message.

In summary, the `generateMissingJavaDoc` method generates missing JavaDoc documentation for classes and methods in the specified input directory, creates the corresponding Markdown files, and writes the generated documentation to those files.

### generateMissingJavaDoc Step by Step  

The `generateMissingJavaDoc` method in class `com.cloudurable.docgen.DocGenerator` is used to generate missing JavaDoc for classes and methods in a given input directory.

Here's a step-by-step explanation of what this method does based on its body:

1. It first creates an output directory called "javadoc" in the same location as the specified `outputFile` parameter.
2. It then creates a `File` object for the specified `inputDirectoryPath` and checks if it exists and is a directory.
3. If the directory exists, it proceeds with the following steps:
   a. It calls the `generateJavaDocAll` method to generate JavaDoc for all classes and methods in the `outputDir`.
   b. It scans the specified directory using the `scanDirectory` method to get a list of `JavaItem` objects.
   c. It maps the `JavaItem` objects to a map of class names grouped by package using the `mapPackageToClassDefs` method.
   d. It iterates over the entries in the `classNameByPackage` map using a stream.
   e. For each entry, it retrieves the package name and generates a Markdown file name for the package.
   f. If the Markdown file for the package already exists, it skips the generation process for that package.
   g. Otherwise, it creates a `StringBuilder` object to build the Markdown content and appends the package name as a header.
   h. It then creates a stream of classes from the `javaItems` list that belong to the current package name.
   i. For each class, it checks if its JavaDoc is missing or blank, and if so, generates JavaDoc for the class using the `generateJavaDocForClass` method.
   j. It then creates a stream of methods for the current class using the `createMethodFilter` method.
   k. For each method, it generates JavaDoc using the `generateMethodJavaDoc` method and appends it to the `markdownBuilder`.
   l. After processing all classes and methods, it writes the generated Markdown content to the corresponding Markdown file for the package.
4. If the specified directory does not exist or is not a directory, it throws an `IllegalStateException`.

That's a concise description of what the `generateMissingJavaDoc` method does based on its body.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant FileOutputDir
    participant FileOutputDirParent
    participant FileParentDir
    participant List
    participant JavaItem
    participant FileOutputDirMarkdown
    participant Files
    participant StandardCharsets
    participant IOException
    participant StringBuilder
    participant FileOutputDirToPath
    
    Note left of DocGenerator: generateMissingJavaDoc()
    DocGenerator->>File: create instance
    FileOutputDir->>FileOutputDirParent: get parent directory
    FileParentDir->>File: get canonical file
    File->>File: check if exists
    File->>File: check if directory
    FileOutputDir-->File: create directory
    Note right of FileOutputDir: Create output directory
    FileParentDirToPath-->File: check if exists or is directory
    FileParentDirToPath-->File: check if exists or is directory
    FileParentDirToPath-->File: check if exists or is directory
    Note left of FileParentDir: Check directory existence
    DocGenerator->>FileOutputDir: create directory
    DocGenerator->>List: scan directory
    List->>JavaItem: add java item
    List->>JavaItem: add java item
    List->>JavaItem: add java item
    Note left of List: Scan directory
    JavaItem->>List: create list
    JavaItem->>JavaItem: get class definitions
    Note left of JavaItem: Get class definitions
    DocGenerator-->>JavaItem: map package to class definitions
    JavaItem->>JavaItem: add entry
    JavaItem->>JavaItem: add entry
    JavaItem->>FileOutputDirMarkdown: get markdown file for package
    FileOutputDirMarkdown->>File: check if exists
    File->>DocGenerator: return if file exists
    FileOutputDirMarkdown->>File: check if exists
    FileOutputDirMarkdown->>File: check if exists
    DocGenerator->>StringBuilder: create markdown builder
    StringBuilder-->StringBuilder: append package name
    StringBuilder-->StringBuilder: append markdown
    StringBuilder-->StringBuilder: append class javadoc
    StringBuilder-->StringBuilder: append method javadoc
    Note right of StringBuilder: Create markdown for package
    DocGenerator->>Files: write markdown file
    Files-->Files: write markdown file
    Files-->IOException: handle exception
    IOException-->RuntimeException: throw exception
    DocGenerator-->IllegalStateException: throw exception
```
### Method: generateMethodJavaDoc
```java
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("\n");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n CLASS JAVADOC: %s \n", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format");
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append("\n\n");
                markdownBuilder.append("\n```java\n").append(output).append("\n```\n");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### generateMethodJavaDoc Overview 

The `generateMethodJavaDoc` method is a static method defined in the `DocGenerator` class. It takes in several parameters, including a `StringBuilder` to build the markdown output, a `JavaItem` representing the class being documented, a string representing the class-level javadoc, and a `JavaItem` representing the method being documented.

The method first checks if the `javaMethod` has a javadoc defined. If not, it appends a markdown header indicating that javadoc is missing for the method. It then attempts to generate the javadoc by calling a `chat` method with a formatted string describing the method and its body.

If the `chat` method returns non-null and non-blank output, the method appends a markdown header for the method name and wraps the output in a code block.

If an exception occurs during the process, it prints the stack trace.

Overall, the `generateMethodJavaDoc` method handles the generation of javadoc for a specific method, taking into account whether the method already has javadoc defined or not.

### generateMethodJavaDoc Step by Step  

The `generateMethodJavaDoc` method is a private static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes in several parameters: `markdownBuilder` (a StringBuilder object for building markdown content), `javaClass` (a JavaItem object representing a Java class), `classJavaDoc` (a String representing the JavaDoc for the class), and `javaMethod` (a JavaItem object representing a Java method).

The purpose of this method is to generate JavaDoc for a method if it doesn't already have one. It checks if the JavaMethod object's `javadoc` field is null or blank. If it is, then it appends a heading for the method's JavaDoc to the `markdownBuilder`. It then uses the `chat` method to prompt the developer to add JavaDoc for the method based on its body and class JavaDoc. The developer is asked to describe what the method is doing based on its body, which is provided in the prompt. The prompt also includes the method's name, class name, and class JavaDoc.

If the developer provides a non-null and non-blank response, the method appends a subheading for the method's name to the `markdownBuilder`, followed by a code block containing the generated JavaDoc (contained in the `output` variable).

If an exception occurs during the process, it is caught and printed to the console.

This method assumes that there is a `chat` method available for generating user prompts and collecting responses.

```mermaid
sequenceDiagram
    title UML Sequence Diagram for generateMethodJavaDoc method

    participant DocGenerator
    participant JavaItem
    participant StringBuilder
    participant Exception

    Note over DocGenerator: Define generateMethodJavaDoc method

    DocGenerator->JavaItem: Call generateMethodJavaDoc method
    alt javaMethod.getJavadoc isBlank
        StringBuilder->StringBuilder.append: Append Method JavaDoc heading to the markdownBuilder
        Note right of DocGenerator: Call chat method
        DocGenerator->>Exception: Handle Exception
    else
        StringBuilder->StringBuilder.append: Append Method JavaDoc heading to the markdownBuilder
        Note right of DocGenerator: Call chat method
        alt output isNotBlank
            StringBuilder->StringBuilder.append: Append Method heading to the markdownBuilder
            StringBuilder->StringBuilder.append: Append Java code block to the markdownBuilder
        else
            Note right of DocGenerator: Handle Exception
            DocGenerator->>Exception: Handle Exception
        end
    end
```
### Method: createMethodFilter
```java
private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass) {
    return javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.METHOD).filter(javaMethod -> javaMethod.getParent().equals(javaClass)).filter(javaMethod -> {
        if (javaMethod.getDefinition().contains("public static")) {
            return true;
        }
        return !javaMethod.getSimpleName().startsWith("get");
    }).filter(javaMethod -> !javaMethod.getSimpleName().startsWith("set")).filter(javaMethod -> !javaMethod.getSimpleName().equals("toString")).filter(javaMethod -> !javaMethod.getSimpleName().equals("hashCode")).filter(javaMethod -> !javaMethod.getSimpleName().equals("equals")).filter(javaMethod -> !javaMethod.getSimpleName().equals("builder")).filter(javaMethod -> javaMethod.getBody().lines().count() > 5);
}
```

### createMethodFilter Overview 

The `createMethodFilter` method in the `com.cloudurable.docgen.DocGenerator` class is used to filter a list of `JavaItem` objects and return a filtered stream of `JavaItem` objects that represent methods. 

The method takes two parameters: `javaItems`, which is a list of `JavaItem` objects, and `javaClass`, which is a `JavaItem` object representing a specific Java class.

The method uses the `javaItems.stream()` method to convert the list into a stream of `JavaItem` objects. It then applies a series of filters using the `filter()` method on the stream. 

The first filter checks if the `JavaItem` object represents a method by comparing its `getType()` to `JavaItemType.METHOD`.

The second filter checks if the parent of the `JavaItem` object is equal to the `javaClass` object. This ensures that the method belongs to the specific class we are interested in.

The subsequent filters filter out methods based on certain conditions. These conditions include checking if the method definition contains the string "public static", if the method name does not start with "get", if the method name does not start with "set", and if the method name is not equal to "toString", "hashCode", "equals", or "builder". 

The final filter checks if the number of lines in the method body is greater than 5, using the `javaMethod.getBody().lines().count() > 5` expression.

Overall, the `createMethodFilter` method is responsible for filtering a list of `JavaItem` objects based on certain criteria related to methods and returning a stream of filtered `JavaItem` objects.

### createMethodFilter Step by Step  

The `createMethodFilter` method in the `DocGenerator` class is used to filter a list of `JavaItem` objects based on certain conditions. Here is a step-by-step description of what it does:

1. Takes in two parameters: `javaItems`, a list of `JavaItem` objects, and `javaClass`, a single `JavaItem` object representing a Java class.

2. Converts the `javaItems` list into a stream using the `stream()` method.

3. Filters the stream using several conditions:
   - Only includes `JavaItem` objects of type "METHOD" (`javaItem.getType() == JavaItemType.METHOD`).
   - Only includes `JavaItem` objects whose parent is equal to `javaClass` (`javaMethod.getParent().equals(javaClass)`).
   - Excludes `JavaItem` objects whose definition contains the string "public static".
   - Excludes `JavaItem` objects whose simple name starts with "get".
   - Excludes `JavaItem` objects whose simple name starts with "set".
   - Excludes `JavaItem` objects whose simple name is equal to "toString".
   - Excludes `JavaItem` objects whose simple name is equal to "hashCode".
   - Excludes `JavaItem` objects whose simple name is equal to "equals".
   - Excludes `JavaItem` objects whose simple name is equal to "builder".
   - Only includes `JavaItem` objects whose body contains more than 5 lines (`javaMethod.getBody().lines().count() > 5`).

4. Returns the filtered stream of `JavaItem` objects as the method's result.

Note: The method returns a stream, which can be further processed or collected into a different data structure if needed.

```mermaid
sequenceDiagram
    title UML Sequence Diagram: createMethodFilter(com.cloudurable.docgen.DocGenerator)

    participant javaItems
    participant javaClass
    participant javaItem
    participant javaMethod

    javaItems->>javaItems: List<JavaItem>
    javaClass->>javaClass: JavaItem
    javaItem->>javaItem: JavaItem
    javaMethod->>javaMethod: JavaMethod

    rect rgb(192, 255, 192)
        loop For each JavaItem in javaItems
            javaItem-->>javaItem: JavaItem.getType() == JavaItemType.METHOD
            javaMethod-->>javaItem: JavaItem.getParent().equals(javaClass)
            javaItem-->>javaMethod: filter
        end
    end

    javaItems-->>javaItems: Stream<JavaItem>
    javaMethod-->>javaMethod: javaMethod.getDefinition().contains("public static")

    alt Check javaMethod.getSimpleName()
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().startsWith("get")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().startsWith("set")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("toString")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("hashCode")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("equals")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("builder")
    else
        javaMethod-->>javaMethod: break when booking process fails
        javaMethod-->>javaMethod: API-->Consumer: show failure
    end

    javaMethod->>javaMethod: javaMethod.getBody().lines().count() > 5

    javaMethod-->>javaItems: Filtered Stream<JavaItem>
```
### Method: generateJavaDocForClass
```java
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("\n\n");
    markdownBuilder.append("\n**" + javaClass.getName()).append("**\n");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "\nDEFINITION:\n %s \n" + "\nMETHODS:\n%s\nFIELDS:\n%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format");
        markdownBuilder.append("\n\n```java\n").append(classJavadocTmp).append("\n```\n\n");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
}
```

### generateJavaDocForClass Overview 

The `generateJavaDocForClass` method in the `DocGenerator` class is responsible for generating JavaDoc documentation for a given class. It takes a list of `JavaItem` objects, a `StringBuilder` for constructing the markdown output, the `javaClass` that needs documentation, and a temporary string for storing the generated JavaDoc.

First, it obtains the methods and fields of the `javaClass` by calling the `getJavaMethodsForClass` and `getFieldsForClass` methods.

Then, it appends a header to the `markdownBuilder` to indicate that this section is for the class JavaDocs.

Next, it constructs a directive string by formatting the class definition, JavaDoc, methods, and fields. This directive is the message sent to a chatbot called `chat`, which returns the output in JavaDoc format. The generated JavaDoc is stored in the `classJavadocTmp` string.

Finally, it appends the generated JavaDoc to the `markdownBuilder` and returns the `classJavadocTmp` string.

### generateJavaDocForClass Step by Step  

The `generateJavaDocForClass` method is a method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes the following parameters:
- `javaItems`, a list of `JavaItem` objects
- `markdownBuilder`, a `StringBuilder` object used to build the markdown output
- `javaClass`, a `JavaItem` object representing the class for which the JavaDoc is being generated
- `classJavadocTmp`, a string representing the temporary JavaDoc for the class

The method performs the following steps:

1. Get the list of Java methods for the given `javaClass` using the `getJavaMethodsForClass` method.
2. Get the fields for the given `javaClass` using the `getFieldsForClass` method.
3. Append the class title to the markdown output using the `javaClass.getSimpleName()` method.
4. Append the class name to the markdown output using the `javaClass.getName()` method.
5. Try to generate the JavaDoc for the class by formatting a directive string with the class definition, class JavaDoc, methods, and fields.
6. Use the `chat` method to process the directive and get the formatted JavaDoc.
7. Append the formatted JavaDoc to the markdown output.
8. Catch any exception that occurs during the JavaDoc generation process and print the stack trace.
9. Return the updated `classJavadocTmp` string.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant JavaItem
    participant StringBuilder
    Note over DocGenerator: createDocGenerator()
    Note over JavaItem: createJavaItems()
    Note over StringBuilder: createStringBuilder()
    DocGenerator ->> JavaItem: getJavaMethodsForClass(javaClass, javaItems)
    JavaItem ->> JavaItem: filter methods
    JavaItem ->> StringBuilder: append("## CLASS JAVADOCS " + javaClass.getSimpleName())
    JavaItem ->> StringBuilder: append("

    JavaItem ->> DocGenerator: getFieldsForClass(javaClass, javaItems)
    Note over DocGenerator: createFields()
    DocGenerator ->> DocGenerator: filter fields
    DocGenerator ->> StringBuilder: append("



    DocGenerator ->> StringBuilder: append("






    DocGenerator ->> JavaItem: getDefinition()
    JavaItem -->> DocGenerator: definition
    DocGenerator ->> JavaItem: getJavadoc()
    JavaItem -->> DocGenerator: javadoc
    Note over DocGenerator: createDirective()
    Note over DocGenerator: createChat()
    DocGenerator ->> DocGenerator: chat(directive, "output should be in JavaDoc format")
    Note over DocGenerator: handleException(e)
    DocGenerator -->> JavaItem: classJavadocTmp
    opt classJavadocTmp is not null
        DocGenerator ->> JavaItem: getName()
        JavaItem -->> DocGenerator: name
        DocGenerator ->> StringBuilder: append("## CLASS JAVADOCS " + javaClass.getSimpleName())
        DocGenerator ->> StringBuilder: append("

        DocGenerator ->> StringBuilder: append("

    end
    DocGenerator ->> DocGenerator: return classJavadocTmp
```
### Method: generateShortDescriptionForClass
```java
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write a short description for this class" + "\nCLASS DEFINITION:\n %s \n" + "\nMETHODS:\n%s\nFIELDS:\n%s\nJAVADOC FOR CLASS\n%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format");
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```

### generateShortDescriptionForClass Overview 

The `generateShortDescriptionForClass` method, defined in the `com.cloudurable.docgen.DocGenerator` class, generates a short description for a given Java class. It takes in a list of `JavaItem` objects representing all the Java items (such as classes, methods, and fields) in a project, as well as a `javaClass` object representing the specific class for which the short description is to be generated.

Within the method, it first retrieves all the methods and fields associated with the `javaClass` by calling the `getJavaMethodsForClass` and `getFieldsForClass` methods. It then creates a directive string that includes the class definition, methods, fields, and the javadoc for the class. The directive also requests that the output should be in markdown format.

Next, it calls the `chat` method, passing in the directive and a specific message indicating that the output should be in markdown format. The `chat` method is responsible for processing the directive and generating the desired output.

Finally, the method returns the output generated by the `chat` method, or an empty string if an exception occurs.

Note: The specific implementation details of the `chat` method are not provided in the given code and may influence the actual behavior of the `generateShortDescriptionForClass` method.

### generateShortDescriptionForClass Step by Step  

The `generateShortDescriptionForClass` method, defined in the `com.cloudurable.docgen.DocGenerator` class, takes two parameters: `javaItems`, which is a list of `JavaItem` objects, and `javaClass`, which is a `JavaItem` object representing the class for which the short description is to be generated.

The method starts by calling two helper methods: `getJavaMethodsForClass` and `getFieldsForClass` to retrieve the methods and fields for the given `javaClass` from the `javaItems` list. 

Next, the method constructs a directive string that includes placeholders for the class definition, methods, fields, and Javadoc for the class. The placeholders are replaced with the actual values using `String.format`.

The directive string is then passed as an input to a `chat` method along with the directive "output should be in markdown format". The purpose of this method is not clear from the given code, but it seems to be performing some sort of conversion or transformation on the directive string.

The output from the `chat` method is stored in the `output` variable, and if it is not `null`, it is returned as the result. Otherwise, an empty string is returned.

If an exception occurs during the execution of the `chat` method, the exception stack trace is printed, and an empty string is returned.

```mermaid
sequenceDiagram
    title generateShortDescriptionForClass for class DocGenerator

    participant DocGenerator
    participant JavaItem
    participant List
    participant String
    participant Exception
    participant chat

    Note right of DocGenerator: A short description is being generated
    activate DocGenerator
    DocGenerator->>JavaItem: getJavaMethodsForClass(javaClass, javaItems)
    activate JavaItem
    JavaItem-->>DocGenerator: methods
    deactivate JavaItem
    
    DocGenerator->>JavaItem: getFieldsForClass(javaClass, javaItems)
    activate JavaItem
    JavaItem-->>DocGenerator: fields
    deactivate JavaItem
    
    activate String
    DocGenerator-->>String: String.format()
    Note right of String: formatted data
    deactivate String
    
    activate chat
    DocGenerator->>chat: chat(directive, "output should be in markdown format")
    deactivate chat

    Note right of DocGenerator: Exception handling
    activate Exception
    DocGenerator-->>Exception: Exception is caught
    deactivate Exception
    
    activate String
    DocGenerator->>String: return output
    String-->>DocGenerator: output
    deactivate String
    
    Note right of DocGenerator: Return the generated short description

```
### Method: run
```java
public void run() throws IOException {
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        List<JavaItem> javaItems = scanDirectory(dir);
        List<List<String>> lines = javaItems.stream().map(JavaItem::row).collect(Collectors.toList());
        try (CSVWriter writer = new CSVWriter(new FileWriter(outputFile))) {
            writer.writeNext(JavaItem.headers().toArray(new String[0]));
            for (List<String> line : lines) {
                writer.writeNext(line.toArray(new String[0]));
            }
        }
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```

### run Overview 

The `run` method in the `DocGenerator` class is responsible for scanning a directory and writing the contents of the scanned files to a CSV output file. 

First, it checks if the input directory specified by `inputDirectoryPath` exists and is a directory. 

If the directory exists, it proceeds to scan the directory using the `scanDirectory` method, which returns a list of `JavaItem` objects. 

Then, it converts the `JavaItem` objects into a list of rows (`List<List<String>>`) using the `row` method. 

Next, it writes the headers of the CSV file by calling `writer.writeNext(JavaItem.headers().toArray(new String[0]))`. 

It then writes each row to the CSV file by iterating over the lines and calling `writer.writeNext(line.toArray(new String[0]))`. 

Finally, if the input directory does not exist or is not a directory, it throws an `IllegalStateException` with an appropriate error message.

### run Step by Step  

The `run()` method in the `com.cloudurable.docgen.DocGenerator` class performs the following steps:

1. It creates a `File` object `dir` using the `inputDirectoryPath` and gets its canonical representation.
2. It checks if the directory exists and if it is indeed a directory.
3. If the directory exists and is a directory, it proceeds with the following steps:
   - It calls the `scanDirectory()` method, passing the `dir` as the argument, which returns a list of `JavaItem` objects.
   - It uses a stream to convert each `JavaItem` object to a list of strings using the `row()` method, and collects all these lists in a new list.
   - It creates a new `CSVWriter` object, passing a `FileWriter` object for the `outputFile`.
   - It writes the headers of the CSV file by calling the `writeNext()` method of the `CSVWriter` with the converted array of strings from `JavaItem.headers()`.
   - It iterates over each list in the `lines` list, and for each list, it writes its elements as a new line in the CSV file using the `writeNext()` method of the `CSVWriter`.
   - Finally, it closes the `CSVWriter` using the try-with-resources statement to ensure proper resource cleanup.
4. If the directory does not exist or is not a directory, it throws an `IllegalStateException` with a formatted message indicating the error.

Please note that some parts of the code, such as the `scanDirectory()` method and the `JavaItem` class, are not included in the provided code snippet, so their specific functionalities are not described here.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - run() method in com.cloudurable.docgen.DocGenerator
    participant Gen as DocGenerator
    participant File
    participant JavaItems
    participant Lines
    participant Writer
    
    Gen->>File: Create instance of File
    activate File
    File-->>Gen: Return File instance
    
    Gen->>File: Call getCanonicalFile()
    File-->>Gen: Return canonical file
    
    Gen->>File: Check if directory exists
    File-->>Gen: Return true if directory exists
    
    Gen->>File: Check if directory is a directory
    File-->>Gen: Return true if directory is a directory
    
    alt Directory exists and is a directory
        Gen->>JavaItems: Call scanDirectory(dir)
        activate JavaItems
        JavaItems-->>Gen: Return List of JavaItems
        deactivate JavaItems
        
        Gen->>Lines: Convert javaItems to lines
        activate Lines
        Lines-->>Gen: Return List of lines
        deactivate Lines
        
        Gen->>Writer: Create instance of CSVWriter
        activate Writer
        Writer-->>Gen: Return CSVWriter instance
        deactivate Writer
        
        Gen->>Writer: Call writeNext(headers.toArray())
        activate Writer
        Writer-->>Gen: Success
        deactivate Writer
        
        loop For each line in lines
            Gen->>Writer: Call writeNext(line.toArray())
            activate Writer
            Writer-->>Gen: Success
            deactivate Writer
        end
    else Directory does not exist or is not a directory
        Gen-->>Gen: Throw IllegalStateException
    end

```
### Method: scanDirectory
```java
public List<JavaItem> scanDirectory(File directoryPath) throws IOException {
    final List<JavaItem> javaItems = new ArrayList<>(32);
    try (Stream<Path> walk = Files.walk(directoryPath.toPath())) {
        walk.filter(Files::isRegularFile).filter(p -> p.toString().endsWith(".java")).forEach(p -> parseFile(p.toFile(), javaItems));
    }
    return javaItems;
}
```

### scanDirectory Overview 

The `scanDirectory` method in the `DocGenerator` class is used to scan a given directory for Java files (.java) and retrieve a list of `JavaItem` objects corresponding to each Java file found. 

The method takes a `File` object representing the directory path as an argument. Inside the method, the directory is recursively scanned using the `Files.walk` utility method.

For each file found in the directory, the method filters out non-regular files and only keeps files with a .java extension. These filtered files are then processed by invoking the `parseFile` method, passing the file object and the `javaItems` list as arguments.

After all files have been processed, the method returns the `javaItems` list, which contains the `JavaItem` objects parsed from the Java files in the directory.

### scanDirectory Step by Step  

The `scanDirectory` method is defined in the `com.cloudurable.docgen.DocGenerator` class. It takes a `File` object called `directoryPath` as a parameter.

1. Create an empty `List` called `javaItems` with an initial capacity of 32.

2. Use a try-with-resources block to create a `Stream<Path>` called `walk`, which uses the `Files.walk` method to recursively traverse the `directoryPath` and obtain a stream of all its file paths.

3. Apply two consecutive filters to the stream: `filter(Files::isRegularFile)` and `filter(p -> p.toString().endsWith(".java"))`. These filters ensure that only regular files ending with the ".java" extension are selected.

4. For each filtered file path `p`, execute the `parseFile` method, passing in `p.toFile()` as a `File` object and the `javaItems` list.

5. Finally, return the `javaItems` list containing the parsed Java items.

```mermaid
sequenceDiagram

title UML Sequence Diagram: scanDirectory Method

participant CN as ClassName
participant FL as Files
participant JI as JavaItem
participant SP as Stream<Path>

CN->>CN: Initialize an empty list of JavaItems
CN-->>FL: Files.walk(directoryPath.toPath())
FL-->>SP: Stream<Path>

SP->>SP: Filter for regular files with ".java" extension
SP->>CN: For each filtered path, call parseFile with javaItems

CN-->>CN: Return the list of javaItems
```

### Method: parseFile
```java
private void parseFile(File file, List<JavaItem> javaItems) {
    try {
        final ClassVisitor cv = new ClassVisitor();
        javaItems.addAll(cv.run(file));
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

### parseFile Overview 

The `parseFile` method is a private method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters: `file`, which is a `File` object representing the file to be parsed, and `javaItems`, which is a list of `JavaItem` objects.

In this method, the file is passed to an instance of the `ClassVisitor` class. The `cv.run(file)` method is called, which likely performs some analysis or processing on the file. The result of this analysis is then added to the `javaItems` list using the `addAll` method.

If any exception occurs during the file parsing or analysis, the method catches the exception and prints the stack trace using `e.printStackTrace()`. This is done to ensure that any errors or exceptions are logged for debugging or troubleshooting purposes.

### parseFile Step by Step  

The `parseFile` method defined in the `DocGenerator` class of the `com.cloudurable.docgen` package performs the following steps:

1. It takes two parameters: `file` of type `File`, representing the file to be parsed, and `javaItems` of type `List<JavaItem>`, which is a list of JavaItems.

2. It starts by creating an instance of the `ClassVisitor` class, called `cv`.

3. It then invokes the `run` method of the `cv` object and passes the `file` as an argument.

4. The `run` method in the `ClassVisitor` class processes the `file` and returns a list of `JavaItems`.

5. The `addAll` method is called on the `javaItems` list, adding all the `JavaItems` returned by the `run` method to the existing items in the list.

6. If any exception occurs during the execution of the method, it will be caught in a catch block.

7. The caught exception will be printed using the `printStackTrace` method, allowing the exception details to be displayed in the console.

Note: The `parseFile` method has a `private` access modifier, so it is not accessible outside the `DocGenerator` class.

```mermaid
sequenceDiagram
    title Sequence Diagram for parseFile method

    participant DocGen as DocGenerator
    participant F  as File
    participant  JI as List~JavaItem~
    participant  CV as ClassVisitor
    participant  E as Exception

    Note over DocGen: Create DocGenerator instance
    activate DocGen
    Note over F: Create File instance
    activate F
    Note over JI: Create List<JavaItem> instance
    activate JI

    DocGen->>CV: Create ClassVisitor instance
    activate CV

    DocGen->>CV: Call cv.run(file)
    CV->>F: Read file
    activate F
    F-->>CV: Return file content
    deactivate F

    CV->>JI: Run class visitor on file
    activate JI
    JI-->>CV: Return list of JavaItems
    deactivate JI

    DocGen->>JI: Add JavaItems to list
    deactivate JI

    Note over DocGen: Error handling
    DocGen->>E: Exception e
    activate E
    E-->>DocGen: Print stack trace
    deactivate E

    Note over JI: List of parsed JavaItems

    Note over DocGen: End of parseFile method
    deactivate DocGen

```
### Method: genImageIfMissing
```java
public void genImageIfMissing() {
    File outputDir = new File(this.outputFile).getParentFile();
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    if (files != null) {
        List<File> imageFiles = Arrays.stream(files).map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png"))).collect(Collectors.toList());
        imageFiles.forEach(imageFile -> {
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            String mermaidContent = FileUtils.readFile(mermaidFile);
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                for (int i = 0; i < 3; i++) {
                    if (!error.isBlank()) {
                        try {
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file");
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    Result result = runMmdc(mermaidFile, imageFile);
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        error = "This mermaid that you generated has errors \n```mermaid\n" + mermaidContent + "\n```\n Can you fix the " + "mermaid syntax and try again and improve descriptions? " + "please label each line as in  System-->>searchNewsFunc should be System-->>searchNewsFunc: return." + "Also activate and deactivate each participant correctly \nerrors:\n " + result.errors + "\noutput:\n " + result.output;
                    }
                }
            }
        });
    }
}
```

### genImageIfMissing Overview 

The `genImageIfMissing` method in the `DocGenerator` class is responsible for generating images if they are missing based on the Mermaid diagrams present in the specified output directory. 

Here is a brief overview of what the method does:

1. It retrieves the parent directory of the specified output file, and creates the `mermaidDir` and `imagesDir` directories within it.
2. It retrieves all the files with the ".mmd" extension from the `mermaidDir`.
3. For each "mmd" file, it creates a corresponding image file with the same name but with ".png" extension in the `imagesDir`.
4. It then checks if the last modified timestamp of the mermaid file is greater than the last modified timestamp of the image file.
5. If the image file needs to be regenerated, it reads the content of the mermaid file and attempts to fix any errors in the mermaid syntax.
6. It then runs a command line tool called `runMmdc` passing the mermaid file and the image file as arguments.
7. It checks the result of the command execution, if it is successful, it prints a success message, otherwise it prints an error message containing the details of the errors encountered during generation and the output of the command.

This method ensures that the images corresponding to the Mermaid diagrams in the output directory are kept up-to-date and properly generated.

### genImageIfMissing Step by Step  

The `genImageIfMissing` method in the `com.cloudurable.docgen.DocGenerator` class performs the following steps:

1. It first retrieves the parent directory of the specified output file.
2. It creates two directories within the output directory: `mermaid` and `images`.
3. It retrieves a list of files in the `mermaid` directory that have a `.mmd` file extension.
4. If the list is not empty, it proceeds to the next steps; otherwise, it exits.
5. It maps each file in the list to a corresponding image file in the `images` directory with a `.png` file extension.
6. It iterates over the list of image files and performs the following actions for each file:
    - It extracts the corresponding mermaid file from the `mermaid` directory.
    - It reads the content of the mermaid file.
    - If the last modified timestamp of the mermaid file is greater than that of the image file, it proceeds with the regeneration process.
    - It attempts to regenerate the image file up to three times, handling any exceptions that occur during the process.
    - If the regeneration is successful (resulting in a non-zero exit code), it prints a success message.
    - If the regeneration fails, it constructs an error message containing the mermaid content, any errors encountered, and the resulting output.
7. The method then continues to the next image file in the list, repeating the process.
8. Once all image files have been processed, the method completes.

Please note that additional methods, such as `chat`, `extractSequenceDiagram`, and `runMmdc`, are referenced within the method, but their implementations are not included in the provided code snippet.

```mermaid
sequenceDiagram
    title com.cloudurable.docgen.DocGenerator.genImageIfMissing()

    participant DG as DocGenerator
    participant FU as FileUtils
    participant C as Chat
    participant API as ExternalAPI
    participant CONSUMER as ImageConsumer

    DG->>FU: Get parent directory of outputFile
    FU-->>DG: outputDir

    DG->>FU: Create a directory named "mermaid" in outputDir
    FU-->>DG: mermaidDir

    DG->>FU: Create a directory named "images" in outputDir
    FU-->>DG: imagesDir

    DG->>FU: List all files in mermaidDir with ".mmd" extension
    FU-->>DG: files

    alt files is not null
        DG->>DG: Create a list of image files corresponding to mermaid files
        Note over DG: Replace .mmd with .png in each filename
        DG-->>DG: imageFiles

        DG->>imageFiles: Iterate over the imageFiles
        loop for each imageFile
            DG->>FU: Get corresponding mermaid file
            FU-->>DG: mermaidFile

            DG->>FU: Read content from mermaidFile
            FU-->>DG: mermaidContent

            DG->>FU: Check if mermaidFile is newer than imageFile
            FU-->>DG: isNewer

            alt isNewer is true
                DG->>C: chat with error message
                Note over DG: "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file"
                DG-->>C: "output should be in mermaid format"
                C-->>DG: mermaidContent

                DG->>DG: Extract sequence diagram from mermaidContent
                DG-->>DG: extractedSequenceDiagram

                DG->>FU: Write extractedSequenceDiagram to mermaidFile
                FU-->>DG: success
            else
                Note over DG: The image file is up-to-date. No need to regenerate.
            end

            DG->>API: Run mmdc to convert mermaidFile to imageFile
            API-->>CONSUMER: Result
            CONSUMER-->>DG: Result
            DG-->>imageFiles: Iterate to the next imageFile
        end

        Note over DG: All image files have been processed
    else
        Note over DG: No files with ".mmd" extension found in the mermaid directory.
    end

```
### Method: genImprovements
```java
public void genImprovements() throws Exception {
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateAllImprovements(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("\n");
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("\n");
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    generateMarkdownContentForMethod("Improvements", "As an software engineer writing docs list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    generateMarkdownContentForMethod("Bugs", "As an software engineer writing docs list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    generateMarkdownContentForMethod("Coding Style", "As an software engineer who is an expert of programming style and best " + "practices list any issues you see you see", methodMarkdownBuilder, javaClass, javaMethod);
                    try {
                        final var output = chat("Summarize these into a single list with " + "one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown");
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

### genImprovements Overview 

The `genImprovements` method defined in the `DocGenerator` class is responsible for generating improvement documentation. 

Here's a breakdown of what the method does:

1. It creates a directory named "improve" under the parent directory of the specified output file.
2. It checks if the input directory exists and is a valid directory.
3. It generates all the improvements and stores them in the output directory.
4. It scans the input directory and retrieves a list of Java items (classes, methods, etc.).
5. It maps the class names to their respective packages.
6. For each package, it creates a markdown file with the package name followed by "-improve.md" in the output directory, if the file doesn't already exist.
7. It creates a markdown content builder and adds headers for the package and class names.
8. It generates markdown content for improvements, bugs, and coding style using the `generateMarkdownContentForMethod` method.
9. It tries to use a chat function to summarize the generated markdown content into a single list with a header level 2 called "improvements", and appends the result to the markdown builder.
10. If the chat function call fails, it appends the markdown content directly to the builder.
11. Finally, it writes the generated markdown content to the markdown file for each package.

Overall, this method generates improvement documentation by scanning the input directory, analyzing the Java items, and organizing the findings into markdown files for each package.

### genImprovements Step by Step  

The `genImprovements` method in the `DocGenerator` class is used to generate markdown files that contain information about code improvements in a Java project. Here is a step-by-step description of what this method does:

1. It creates a directory called "improve" inside the parent directory of the `outputFile` specified.
2. It checks if the `inputDirectoryPath` exists and is a directory.
3. If the directory exists, it proceeds to the next steps.
4. It calls the `generateAllImprovements` method to generate improvements for the entire project and saves them in the `outputDir` directory.
5. It scans the `inputDirectoryPath` and retrieves a list of Java items (classes, interfaces, etc.).
6. It maps the Java items to their respective packages (grouping classes by package name).
7. It iterates over the entries of the `classNameByPackage` map.
8. For each package, it creates a markdown file named `<packageName>_improve.md` inside the `outputDir` directory, but only if the markdown file does not already exist.
9. It appends a heading to the markdown file, indicating the package name.
10. It creates a stream of classes for the current package.
11. It iterates over the classes and appends a sub-heading for each class to the markdown file.
12. It creates a method filter for the current class to filter out and iterate over its methods.
13. It iterates over the methods and performs the following steps for each method:
  a. It generates a code listing in Java for the method and appends it to the markdown file.
  b. It initializes a `methodMarkdownBuilder` to store the markdown content for the method.
  c. It generates markdown content for the "Improvements" section of the method.
  d. It generates markdown content for the "Bugs" section of the method.
  e. It generates markdown content for the "Coding Style" section of the method.
  f. It calls a `chat` method to summarize the markdown content and add it to the `markdownBuilder`.
  g. If the `chat` method returns a non-empty output, it prints the output to the console and appends it to the `markdownBuilder`.
  h. If an exception occurs in the `chat` method, it appends the `methodMarkdownBuilder` to the `markdownBuilder`.
14. After all methods have been processed, it writes the `markdownBuilder` content to the markdown file for the package.
15. Any exceptions that occur during the process are caught and rethrown as RuntimeExceptions.
16. If the `inputDirectoryPath` does not exist or is not a directory, it throws an IllegalStateException.

Note: The specific implementation details of some of the methods called within `genImprovements` are not provided, but their purpose is described in the steps above.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant List
    participant Map
    participant StringBuilder
    participant Files
    participant IOException

    Note right of DocGenerator: A note

    DocGenerator->File: outputDir.mkdirs()
    File->File: new File(outputFile).getParentFile()
    File->File: "improve"
    File->File: outputDir
    note right of File: outputDir created
    File->File: outputDir.mkdirs()

    DocGenerator->File: new File(inputDirectoryPath).getCanonicalFile()
    File->File: dir.exists()
    File->File: dir.isDirectory()

    alt Directory exists and is a directory
        DocGenerator->DocGenerator: generateAllImprovements(outputDir)

        DocGenerator->DocGenerator: scanDirectory(dir)
        DocGenerator->List: javaItems

        DocGenerator->DocGenerator: mapPackageToClassDefs(javaItems)
        DocGenerator->Map: classNameByPackage

        classNameByPackage->classNameByPackage: entrySet()
        classNameByPackage->classNameByPackage: stream()

        classNameByPackage->Map: entry.getKey()
        classNameByPackage->Map: entry.getValue()
        note right of classNameByPackage: Iterate through package names

        classNameByPackage->DocGenerator: packageName
        classNameByPackage->String: packageName.replace(".", "_")
        classNameByPackage->String: "-improve.md"
        classNameByPackage->File: markdownFileForPackage

        classNameByPackage->File: markdownFileForPackage.exists()
        alt File already exists
            classNameByPackage->classNameByPackage: return
        else File does not exist
            classNameByPackage->StringBuilder: markdownBuilder
            classNameByPackage->StringBuilder: append("# Package ").append(packageName)
            classNameByPackage->StringBuilder: createClassStream(javaItems, packageName)
            classNameByPackage->forEach: javaClass

            classNameByPackage->StringBuilder: markdownBuilder
            classNameByPackage->StringBuilder: append("## Class ").append(javaClass.getSimpleName())

            classNameByPackage->StringBuilder: createMethodFilter(javaItems, javaClass)
            classNameByPackage->forEach: javaMethod

            classNameByPackage->DocGenerator: methodCodeListingJava(markdownBuilder, javaMethod)
            classNameByPackage->StringBuilder: methodMarkdownBuilder

            classNameByPackage->StringBuilder: generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod)
            classNameByPackage->StringBuilder: generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod)
            classNameByPackage->StringBuilder: generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert of programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod)
            classNameByPackage->DocGenerator: chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown")

            alt Output not blank
                classNameByPackage->System.out: println(output)
                classNameByPackage->StringBuilder: append(output)
            else Output is blank
                classNameByPackage->StringBuilder: append(methodMarkdownBuilder)
            end

        end

        classNameByPackage->Files: Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8))

    else Directory does not exist or is not a directory
        DocGenerator->Exception: throw new IllegalStateException
    end
```
### Method: genBusinessRules
```java
public void genBusinessRules() throws Exception {
    File outputDir = new File(new File(outputFile).getParentFile(), "biz");
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateAll(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-biz.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("\n");
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("\n");
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    //generateMarkdownContentForMethod("Business Rules",PRODUCT_MANAGER + "As an product manager writing docs listing any business rules if found in a table " +
                    //        "with headers business rule and another header description",  markdownBuilder, javaClass, javaMethod);
                    generateMarkdownContentForMethod("Concepts", PRODUCT_MANAGER + "As an product manager writing docs list any business concepts or domain objects found in this code", markdownBuilder, javaClass, javaMethod);
                });
            });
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

### genBusinessRules Overview 

The `genBusinessRules` method in the `DocGenerator` class is responsible for generating business rule documentation for a given input directory of Java code files. 

It creates a directory named "biz" within the parent directory of the `outputFile` argument. If the input directory exists and is a directory, it proceeds with generating the documentation. 

First, it generates all the documentation within the output directory. Then, it scans the input directory and retrieves a list of `JavaItem` objects. It maps the class names to their respective packages. 

For each package, it creates a markdown file in the output directory. The markdown file has a heading with the package name. 

Within each package, it iterates over each class and creates a heading for the class. For each class, it filters the `javaItems` list to get the relevant methods. It then generates markdown content for each method using the `generateMarkdownContentForMethod` method. 

Finally, it writes the constructed markdown content to the respective markdown file in the output directory. If any error occurs during the writing process, it throws a `RuntimeException`.

If the input directory does not exist or is not a directory, it throws an `IllegalStateException`.

### genBusinessRules Step by Step  

The `genBusinessRules` method in the `DocGenerator` class is used to generate documentation for business rules in the specified input directory.

1. Create an output directory named "biz" inside the parent directory of the specified output file.
2. Check if the specified input directory exists and is a directory.
3. Generate documentation for all files in the output directory.
4. Scan the input directory and retrieve a list of Java items.
5. Map each Java item to its respective package.
6. Iterate over each package and generate documentation for the classes and methods inside.
   - Create a Markdown file for the package.
   - Append the package name as the header of the Markdown file.
   - Iterate over each class in the package and generate documentation for its methods.
     - Append the class name as a subheader in the Markdown file.
     - Iterate over each method in the class and generate documentation for it.
7. Write the generated Markdown content to the Markdown file for the package.
8. If the specified input directory does not exist or is not a directory, throw an exception.

```mermaid
sequenceDiagram
    title com.your.package.ClassName.genBusinessRules()

    participant CB as ClassName
    participant FU as FileUtils
    participant JI as JavaItem
    participant MS as Map<String, List<String>>
    participant FL as Files
    participant J as JavaClass
    participant JM as JavaMethod
    participant MC as MarkdownContent

    CB->>FU: Create 'biz' directory as outputDir
    CB-->>FU: outputDir

    CB->>FU: Get canonical file for inputDirectoryPath
    FU-->>CB: dir

    alt Check if the directory exists and is a directory
        CB->>CB: generateAll(outputDir)
        CB->>CB: scanDirectory(dir)
        CB-->>JI: List<JavaItem> javaItems

        CB->>CB: mapPackageToClassDefs(javaItems)
        CB-->>MS: Map<String, List<String>> classNameByPackage

        MS->>MS: Iterate over entries
        MS->>CB: packageName
        MS->>CB: markdownForPackage

        CB->>FU: Check if markdownFileForPackage exists
        FU-->>CB: markdownFileForPackageExists

        alt markdownFileForPackage does not exist
            CB->>CB: Create markdown content for package
            CB->>FU: Write markdown content to markdownFileForPackage
            FU-->>FL: Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8))
        else
            Note over CB: Markdown file already exists, skip.
        end

        Note over CB: Continue iteration over packages
    else
        Note over CB: Throw an IllegalStateException
        CB-->>CB: throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir))
    end

```
### Method: generateContentForMethod
```java
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n JAVADOC FOR CLASS: \n %s \n", direction, javaMethod.getSimpleName(), javaClass.getName(), javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system);
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("\n");
            markdownBuilder.append("\n").append(output).append("\n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

### generateContentForMethod Overview 

The method `generateContentForMethod` is a static method that takes several parameters including `title`, `direction`, `markdownBuilder`, `javaClass`, `javaMethod`, and `outputFormat`. 

This method is responsible for generating the content for a specific method. It does this by formatting a user string with information about the method, class, and body, along with the javadoc for the class. It also formats a system string indicating the desired output format. 

The method then calls the `chat` method with the user and system strings to generate an output string. It tries this up to three times, breaking the loop if a non-blank output is received.

If a non-blank output is obtained, the method appends the method's name, title, and output to the provided `markdownBuilder`. 

If any exception occurs during the execution of the method, it will be printed to the standard error stream.

### generateContentForMethod Step by Step  

## Method `generateContentForMethod` Description:

The `generateContentForMethod` method, defined in the `com.cloudurable.docgen.DocGenerator` class, is responsible for generating content for a given method based on its body. 

#### Parameters:
- `title` (`String`): the title of the content.
- `direction` (`String`): the direction of the content.
- `markdownBuilder` (`StringBuilder`): the builder to store the generated content in markdown format.
- `javaClass` (`JavaItem`): the class that contains the method.
- `javaMethod` (`JavaItem`): the method for which the content is being generated.
- `outputFormat` (`String`): the desired output format of the content.

#### Steps:

1. Start by initializing an empty string `output`.

2. Execute a loop for 3 iterations.
   - Inside the loop, create a formatted string `user` using the `direction`, `javaMethod`'s name, `javaClass`'s name, `javaMethod`'s body, and `javaClass`'s javadoc.
   - Also, create a formatted string `system` indicating the desired `outputFormat`.
   - Pass the `user` and `system` strings to a `chat` method to obtain an `output` string.
   - Break the loop if the `output` string is not blank.

3. If the `output` string is not blank, append the method's title and `output` to the `markdownBuilder`.

4. If any exception occurs, print the stack trace.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - generateContentForMethod

    participant DocGenerator
    participant StringBuilder
    participant JavaItem
    participant String
    participant Exception
    participant chat

    activate DocGenerator
    activate StringBuilder
    activate JavaItem
    activate String
    activate Exception
    activate chat

    DocGenerator->>String: generateContentForMethod(title, direction, markdownBuilder, javaClass, javaMethod, outputFormat)
    String->>StringBuilder: append(user)
    StringBuilder->>String: format(user, direction, javaMethod, javaClass)
    String->>DocGenerator: chat(user, system)
    DocGenerator->>String: format(system, outputFormat)
    String->>StringBuilder: append(system)

    alt output is not blank
        DocGenerator-->>boolean: isBlank(output)
        boolean-->>DocGenerator: false
        DocGenerator->>StringBuilder: append("return")

    else output is blank
        DocGenerator-->>boolean: isBlank(output)
        boolean-->>DocGenerator: true
        loop for i=0 to 2
            alt Exception occurred
                DocGenerator->>Exception: catch(Exception ex)
            else No exception
                DocGenerator-->>StringBuilder: append("exception occurred")
            end
        end
        DocGenerator->>StringBuilder: append("return")

    end

    deactivate Exception
    docGenerator->>Exception: e.printStackTrace()

    deactivate chat
    deactivate String
    deactivate StringBuilder
    deactivate JavaItem
    deactivate DocGenerator
```


# com.cloudurable.docgen.extract
![class diagram](./images/com_cloudurable_docgen_extract.png)
## Class: FileUtils

**com.cloudurable.docgen.extract.FileUtils**
# FileUtils

This is a utility class that provides methods for reading and writing files.

## Methods

- `public static String readFile(java.io.File file)`: 
  This method reads the content of the specified file and returns it as a string. It takes a `File` object as a parameter.

- `public static void writeFile(java.io.File file, String content)`: 
  This method writes the specified content to the specified file. It takes a `File` object and a string content as parameters.

## Fields

There are no public fields in this class.

The `FileUtils` class is a helpful utility for handling file operations efficiently. It provides convenient methods for reading and writing files, making it easier for software engineers to handle file-related tasks in their applications.### Method: readFile
```java
public static String readFile(java.io.File file) {
    try {
        return java.nio.file.Files.readString(file.toPath());
    } catch (java.io.IOException e) {
        throw new RuntimeException(e);
    }
}
```

### readFile Overview 

The `readFile` method, defined in the `com.cloudurable.docgen.extract.FileUtils` class, is a static method that takes a `java.io.File` parameter. 

This method reads the contents of the given file using the `java.nio.file.Files` class and returns the content as a string. 

If an `IOException` occurs during the reading process, it is caught and rethrown as a `RuntimeException`.

### readFile Step by Step  

The `readFile` method in the `FileUtils` class is used to read the content of a file and return it as a string. 

Here are the steps performed by the method:

1. The method takes a file object (`java.io.File`) as the input parameter.

2. It uses the `java.nio.file.Files.readString()` method to read the content of the file and store it as a string.

3. If there is an exception (`java.io.IOException`) thrown during the file reading process, it is caught.

4. If an exception is caught, a new `RuntimeException` is thrown, wrapping the original exception.

5. The method returns the content of the file as a string.

Note: This method assumes that the file exists and is accessible. If any issues occur during the file reading process, a `RuntimeException` is thrown.

```mermaid
sequenceDiagram
    title UML sequence diagram for readFile method

    participant FileUtils
    participant File
    participant IOException
    participant RuntimeException
    participant Files

    activate FileUtils
    activate File

    Note right of FileUtils: readFile(file)

    FileUtils-->>File: toPath()
    activate Files

    FileUtils->>File: readString()
    activate IOException

    alt File exists
        File-->>Files: readString(Path)
        Files-->>FileUtils: string content
    else File does not exist
        IOException-->>FileUtils: exception
        activate RuntimeException
        RuntimeException->>FileUtils: exception
    end

    deactivate Files
    deactivate IOException
    deactivate File
    deactivate FileUtils
```
### Method: writeFile
```java
public static void writeFile(java.io.File file, String content) {
    try {
        java.nio.file.Files.writeString(file.toPath(), content);
    } catch (java.io.IOException e) {
        throw new RuntimeException(e);
    }
}
```

### writeFile Overview 

The `writeFile` method in the `FileUtils` class is a utility method that writes content to a file. 

It takes in two parameters - `file` of type `java.io.File` and `content` of type `String`, representing the file to write to and the content to be written, respectively.

Inside the method, it uses the `java.nio.file.Files.writeString()` method to write the content to the specified file's path. If there is any error during the writing process, it catches the `java.io.IOException` and throws a `RuntimeException`, which wraps the original exception.

Overall, this method simplifies the process of writing content to a file efficiently and handles any potential IOExceptions that may occur.

### writeFile Step by Step  

The `writeFile` method in the `FileUtils` class is a static method that writes the given content to the specified file.

1. The method takes two parameters: a `java.io.File` object representing the file to write to, and a `String` object representing the content to write.

2. Inside the method, the `Files.writeString()` method from the `java.nio.file` package is used to write the content to the file.

3. The `writeString()` method requires the file path as a `java.nio.file.Path` object. This is obtained by calling the `toPath()` method on the `File` object.

4. If any `IOException` occurs during the write operation, it is caught and rethrown as a `RuntimeException`.

Note: This method assumes that the file already exists and has appropriate write permissions.

```mermaid
sequenceDiagram
  title UML Sequence Diagram: writeFile method in com.cloudurable.docgen.extract.FileUtils class

  participant FileUtils
  participant Files
  participant File

  Note left of FileUtils: Create instance of \nFileUtils class

  FileUtils->FileUtils: writeFile(file, content)

  Note over FileUtils: Write content \nto file

  FileUtils->Files: writeString(file.toPath(), content)

  Note over Files: Write content \nto file path

  Files->File: toPath()

  Note right of File: Get file path

  File-->>Files: file path

  Files-->>FileUtils: content written \nto file

  Note over FileUtils: Handling exception \nin case of error

  alt Error Handling
    FileUtils-->>FileUtils: throw RuntimeException(e)
  end
```
## Class: MarkdownCreator

**com.cloudurable.docgen.extract.MarkdownCreator**
#### CLASS DEFINITION:
The `MarkdownCreator` class is a public class that is responsible for creating markdown files. It contains utility methods to extract file extensions, walk through directories, and perform various operations related to markdown file creation.

#### METHODS:
- `public static void main(String[] args)`: The main method of the `MarkdownCreator` class, which is the starting point of the application execution.
- `public static String extractExt(String fileName)`: A method that takes a file name as input and returns its extension as a String.
- `private static void walkDir(File dir, FileVisitor fileVisitor)`: A private method that walks through the provided directory and performs actions specified by the `fileVisitor`.

#### FIELDS:
- `private static final Set<String> allowedExtensions`: A set of allowed file extensions that the `MarkdownCreator` supports. Only files with these extensions will be processed.
- `private static final Map<String, String> extToLang`: A mapping of file extensions to their corresponding programming languages. This mapping is used when generating markdown files.
- `private static final Set<String> ignoreDirectories`: A set of directories to be ignored when traversing the directory structure. Files within these directories will not be processed.

#### JAVADOC FOR CLASS:
The `MarkdownCreator` class is used for creating markdown files. It provides methods to extract file extensions, traverse directories, and perform operations related to markdown file creation. The class also contains a set of allowed file extensions, a mapping of file extensions to programming languages, and a set of directories to be ignored during traversal.### Method: main
```java
public static void main(String[] args) {
    try {
        final var rootDir = args.length > 0 ? new File(args[0]) : new File(".");
        final var outputFile = args.length > 1 ? new File(args[1]) : new File("target/output.md");
        final var visitor = new MarkdownCreator.FileVisitor() {

            private final StringBuilder builder = new StringBuilder();

            @Override
            public void visitFile(File file) {
                builder.append("\n## FILE ").append(file).append("\n\n");
                var fileType = extToLang.getOrDefault(extractExt(file.getName()), "");
                builder.append("```").append(fileType).append("\n").append(readFile(file)).append("\n```\n");
            }

            @Override
            public void visitDir(File dir) {
                builder.append("\n## DIR ").append(dir).append("\n\n");
            }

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
```

### main Overview 

The `main` method in the `MarkdownCreator` class is responsible for creating a Markdown document based on the files and directories present in a given directory. 

The method takes two optional arguments: `args[0]` which represents the root directory path, and `args[1]` which represents the output file path. If no arguments are provided, the default values are the current directory and a file named "target/output.md" respectively.

The method initializes a `MarkdownCreator.FileVisitor` object, which is an inner class. This visitor class overrides the `visitFile` and `visitDir` methods of the `FileVisitor` interface to process individual files and directories in the root directory.

For each file encountered, the visitor appends a Markdown section with the file name, file type (determined based on its extension), and the contents of the file. The file content is read using the `readFile` method.

For each directory encountered, the visitor appends a Markdown section with the directory name.

After traversing the entire directory tree, the visitor's `toString` method is called, which returns the accumulated Markdown text.

Finally, the generated Markdown text is written to the specified output file using the `writeFile` method. If any exception occurs during the process, it is caught and the stack trace is printed.

Overall, the method extracts documentation from files and directories in a given directory and generates a Markdown document as output.

### main Step by Step  

The `main` method is a static method in the `MarkdownCreator` class that serves as the entry point for the program. It takes in command-line arguments, specifically the root directory path and the output file path, as parameters.

In the method, it first checks if the root directory path and output file path are provided as command-line arguments. If they are not provided, it uses the default values of the current directory and the file "target/output.md" respectively.

Next, it creates an instance of a custom implementation of the `FileVisitor` interface defined within the `MarkdownCreator` class. This implementation overrides the `visitFile` and `visitDir` methods to append information about visited files and directories respectively to a `StringBuilder`.

Then, it invokes the `walkDir` method passing the root directory and the custom `FileVisitor` instance as arguments. The `walkDir` method recursively visits all files and directories in the root directory, and for each file it calls the `visitFile` method of the custom `FileVisitor` instance, and for each directory it calls the `visitDir` method.

After the `walkDir` method completes, the `toString` method of the custom `FileVisitor` instance is invoked to get the constructed Markdown content as a string. This Markdown content is then written to the output file using the `writeFile` method.

If any exception occurs during the execution of the program, the exception is caught and its stack trace is printed to the standard output.

```mermaid
sequenceDiagram
    participant com.cloudurable.docgen.extract.MarkdownCreator
    participant File
    participant StringBuilder
    participant FileVisitor
    participant FileVisitorBuilder
    participant walkDir
    participant rootDir
    participant outputFile
    participant visitor
    participant extToLang
    participant extractExt
    participant readFile
    participant writeFile
    
    Note right of com.cloudurable.docgen.extract.MarkdownCreator: main method
    
    com.cloudurable.docgen.extract.MarkdownCreator->>rootDir: Create rootDir object
    
    com.cloudurable.docgen.extract.MarkdownCreator->>outputFile: Create outputFile object
    
    Note right of com.cloudurable.docgen.extract.MarkdownCreator: FileVisitor implementation
    
    com.cloudurable.docgen.extract.MarkdownCreator->>visitor: Create visitor object
    
    com.cloudurable.docgen.extract.MarkdownCreator->>walkDir: Invoke walkDir
    
    walkDir->>rootDir: Process rootDir
    
    walkDir-->>rootDir: Successful processing
    
    walkDir->>visitor: Invoke visitDir
    
    visitor->>dir: Process dir
    
    visitor-->>visitor: Update builder
    
    walkDir->>visitor: Invoke visitFile
    
    visitor->>file: Process file
    
    visitor-->>visitor: Update builder
    
    visitor-->>visitor: Update fileType
    
    visitor->>file: Invoke extractExt
    
    extractExt-->>file: Get file name
    
    Note right of extractExt: Get file extension
    
    extractExt-->>extToLang: Get language mapping
    
    Note right of extToLang: Mapping of file extensions to programming languages
    
    visitor-->>file: Invoke readFile
    
    readFile-->>file: Read file contents
    
    visitor-->>visitor: Append file contents to builder
    
    visitor-->>outputFile: Invoke writeFile
    
    writeFile-->>outputFile: Write contents to file
    
    com.cloudurable.docgen.extract.MarkdownCreator->>visitor: Get visitor contents
    
    com.cloudurable.docgen.extract.MarkdownCreator-->>outputFile: Write visitor contents to outputFile
    
    Note right of com.cloudurable.docgen.extract.MarkdownCreator: Exception handling
    
    com.cloudurable.docgen.extract.MarkdownCreator-->>Exception: Print stack trace
```
### Method: extractExt
```java
public static String extractExt(String fileName) {
    int indexOfLastDot = fileName.lastIndexOf('.');
    if (indexOfLastDot == -1) {
        return fileName;
    }
    return fileName.substring(indexOfLastDot + 1);
}
```

### extractExt Overview 

The `extractExt` method in the `MarkdownCreator` class is responsible for extracting the file extension from a given `fileName`. 

It first checks if the `indexOfLastDot` variable, which represents the position of the last dot in the `fileName`, is -1. If it is, this indicates that there is no dot in the `fileName` and therefore no extension. In this case, the method simply returns the `fileName` as it is.

If the `indexOfLastDot` is not -1, it means that there is at least one dot in the `fileName`. In this case, the method uses the `substring` method to extract the substring starting from the position immediately after the last dot up to the end of the `fileName`. This substring represents the file extension, which is then returned by the method.

Overall, the `extractExt` method allows you to easily determine the file extension from a given `fileName` by extracting the text that comes after the last dot in the `fileName`.

### extractExt Step by Step  

The `extractExt` method declared in the `com.cloudurable.docgen.extract.MarkdownCreator` class is used to extract the file extension from a given file name.

Here is a step-by-step explanation of the method:

1. The method `extractExt` takes a `fileName` as an argument.
2. It first initializes an integer variable `indexOfLastDot` to store the position of the last occurrence of a dot ('.') character in the `fileName` string.
3. The `lastIndexOf` method is called on the `fileName` string, passing the dot ('.') character as a parameter. This method returns the index of the last occurrence of the dot ('.') character in the `fileName` string. If no dot is found, it returns -1.
4. The method then checks if the value of `indexOfLastDot` is -1, indicating that no dot was found in the `fileName` string.
5. If `indexOfLastDot` is -1, it means that there is no file extension in the `fileName`, so the method simply returns the `fileName` as it is.
6. If `indexOfLastDot` is not -1, it means that a dot was found in the `fileName` string.
7. The `substring` method is called on the `fileName` string, passing `indexOfLastDot + 1` as the starting position. This extracts the portion of the `fileName` string starting from the character immediately following the dot ('.') and returns it as a new string.
8. The extracted portion is then returned as the result of the `extractExt` method, representing the file extension of the `fileName`.

In summary, the `extractExt` method extracts the file extension from a given file name by finding the last occurrence of a dot ('.') character in the file name and returning the portion of the string that follows the dot. If no dot is present, it returns the original file name as it is.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - extractExt Method

    participant MarkdownCreator

    Note right of MarkdownCreator: Input: fileName
    MarkdownCreator ->> MarkdownCreator: extractExt(fileName)
    alt Index found
        MarkdownCreator ->> MarkdownCreator: lastIndexOf('.')
        MarkdownCreator ->> MarkdownCreator: fileName.lastIndexOf('.')
        MarkdownCreator ->> MarkdownCreator: indexOfLastDot
    else Index not found
        MarkdownCreator ->> MarkdownCreator: return fileName
    end
    MarkdownCreator ->> MarkdownCreator: fileName.substring(indexOfLastDot + 1)
    MarkdownCreator -->> MarkdownCreator: Output: extension
```
### Method: walkDir
```java
private static void walkDir(File dir, FileVisitor fileVisitor) {
    fileVisitor.visitDir(dir);
    var files = dir.listFiles(pathname -> {
        if (pathname.isDirectory() && !pathname.getName().startsWith(".") && !ignoreDirectories.contains(pathname.getName())) {
            walkDir(pathname, fileVisitor);
            return false;
        }
        final var ext = extractExt(pathname.getName());
        return allowedExtensions.contains(ext);
    });
    if (files != null && files.length > 0) {
        Arrays.stream(files).forEach(fileVisitor::visitFile);
    }
}
```

### walkDir Overview 

The `walkDir` method is used to recursively traverse a directory and its subdirectories, while performing certain actions on each file and directory visited. 

The method takes two parameters: `dir`, which is the directory to be traversed, and `fileVisitor`, which is an object that implements the `FileVisitor` interface. 

Within the method, the `fileVisitor.visitDir()` method is called to perform some action on each directory visited. 

The method then gets a list of files in the current directory by calling `dir.listFiles()`. It filters out directories that start with "." and directories that are included in the `ignoreDirectories` list. For non-ignored directories, it recursively invokes `walkDir()` on each subdirectory. 

For each file, the method checks if its extension is included in the `allowedExtensions` list by calling the `extractExt()` method. If the extension is allowed, the `fileVisitor.visitFile()` method is called to perform some action on the file. 

Finally, if there are any files in the directory, the method uses `Arrays.stream()` to iterate over the files and calls `fileVisitor.visitFile()` on each file.

### walkDir Step by Step  

1. The `walkDir` method is a private static method in the `MarkdownCreator` class, located in the `com.cloudurable.docgen.extract` package.

2. The `walkDir` method takes two parameters: a `File` object named `dir` and a `FileVisitor` object named `fileVisitor`. 

3. The method starts by calling the `visitDir` method of the `fileVisitor` object, passing the `dir` parameter. This indicates that the directory is being visited.

4. The method then declares a variable named `files` and assigns it the result of calling the `listFiles` method on the `dir` object. The `listFiles` method takes a lambda expression as a parameter.

5. Inside the lambda expression, there is an if statement that checks if the current `pathname` is a directory and if its name does not start with a dot (.) and if it is not present in the `ignoreDirectories` collection. If the conditions are met, the `walkDir` method is recursively called with the `pathname` and `fileVisitor` parameters, and returns false.

6. If the conditions in the previous step are not met, the `extractExt` method is called, passing the `pathname`'s name. The result is stored in a variable named `ext`.

7. Finally, the method checks if the `allowedExtensions` collection contains the `ext` value. If it does, true is returned by the lambda expression, indicating that the `pathname` should be included in the `files` array.

8. After the `listFiles` method call, the method checks if the `files` variable is not null and if its length is greater than 0.

9. If the conditions in the previous step are met, the method uses the `Arrays.stream` method to create a stream from the `files` array. It then calls the `visitFile` method of the `fileVisitor` object for each file in the stream.

10. The `visitFile` method indicates that the file is being visited.

11. The `walkDir` method is recursive, meaning it will continue to delve into subdirectories and visit files until all files and directories have been processed.

```mermaid
sequenceDiagram
    title Sequence Diagram for walkDir

    participant FileVisitor
    participant walkDir

    FileVisitor ->>+ walkDir: visitDir(dir)
    alt Check if dir has files
        walkDir ->> walkDir: Get files in dir
        alt Check if file is directory
            walkDir ->> walkDir: Recursively call walkDir()
        else
            walkDir ->>+ FileVisitor: visitFile(file)
            FileVisitor -->>- walkDir: File visited
        end
    end
```
## Class: ProjectCreator

**com.cloudurable.docgen.extract.ProjectCreator**
# ProjectCreator Class

The `ProjectCreator` class is a public class that is used to create and manage projects. It contains several methods and fields that are essential for project creation.

## Methods

- `public static void main(String[] args)`: This method is the entry point for the project. It takes an array of strings as arguments and is responsible for executing the project creation logic.

- `private static void handleFile(File outputDir, String fileName, LinkedTransferQueue<String> lines)`: This method is a helper method that handles individual files during the project creation process. It takes the output directory, the file name, and a queue of lines as parameters and performs the necessary actions.

## Fields

- `private static final String DIR_MARKER = "## DIR "`: This field is a marker used to identify directories within the project. It is used during the project creation process to determine the structure of the project.

- `private static final String FILE_MARKER = "## FILE "`: This field is a marker used to identify files within the project. It is used during the project creation process to determine which files need to be created and populated.

Note: The class does not have any public constructor as it is designed to be used as a utility class for project creation.### Method: main
```java
public static void main(String[] args) {
    try {
        final var inputFile = args.length > 0 ? new File(args[0]) : new File("./target/output.md");
        final var outputDir = args.length > 1 ? new File(args[1]) : new File("target/project_out");
        outputDir.mkdirs();
        final var contents = readFile(inputFile);
        final var lines = contents.lines().collect(Collectors.toCollection(LinkedTransferQueue::new));
        var line = lines.poll();
        while (line != null) {
            if (line.startsWith(DIR_MARKER)) {
                handleDir(outputDir, line.substring(DIR_MARKER.length() + 1));
            } else if (line.startsWith(FILE_MARKER)) {
                handleFile(outputDir, line.substring(FILE_MARKER.length() + 1), lines);
            }
            line = lines.poll();
        }
    } catch (Exception ex) {
        ex.printStackTrace();
    }
}
```

### main Overview 

The `main` method in the `com.cloudurable.docgen.extract.ProjectCreator` class is the entry point for the software program. It takes in command line arguments, reads an input file (or uses a default file if no input is provided), creates an output directory (or uses a default directory if no output is provided), and processes the contents of the input file to generate a project structure in the output directory.

The method reads the contents of the input file line by line and performs different actions based on the content of each line. If a line starts with a specific marker indicating that it represents a directory, the method creates the corresponding directory in the output directory. If a line starts with a different marker indicating that it represents a file, the method creates the corresponding file in the output directory and writes the remaining lines in the input file as the content of the file.

Any exceptions that occur during the execution of the method are caught and printed to the standard error stream.

### main Step by Step  

The `main` method in the `com.cloudurable.docgen.extract.ProjectCreator` class performs the following steps:

1. It receives command line arguments in the `args` array.

2. It checks if an input file path is provided as the first argument. If yes, it assigns the provided file path to the `inputFile` variable. Otherwise, it assigns the default file path "./target/output.md".

3. It checks if an output directory path is provided as the second argument. If yes, it assigns the provided directory path to the `outputDir` variable. Otherwise, it assigns the default directory path "target/project_out".

4. It creates the output directory and its parent directories if they do not exist.

5. It reads the contents of the input file using the `readFile` method.

6. It converts the contents of the file into a stream of lines using the `lines` method.

7. It creates a `LinkedTransferQueue` to store the lines of the file.

8. It retrieves the first line from the queue using the `poll` method and assigns it to the `line` variable.

9. It enters a loop and continues processing lines until there are no more lines in the queue.

10. Inside the loop, it checks if the current line starts with a specific marker (DIR_MARKER). If yes, it calls the `handleDir` method, passing the output directory and the substring of the line after the marker as arguments.

11. If the line starts with a different marker (FILE_MARKER), it calls the `handleFile` method, passing the output directory, the substring of the line after the marker, and the lines queue as arguments.

12. After processing a line, it retrieves the next line from the queue using the `poll` method and assigns it to the `line` variable.

13. If an exception occurs during the execution of any step, it catches the exception, prints the stack trace, and continues to the next step.

This method is responsible for reading the input file, parsing its lines, and performing actions based on specific markers found in each line. The actions involve creating directories and handling files in the output directory.

```mermaid
sequenceDiagram
    participant ProjectCreator
    participant File
    participant String
    participant FileList
    participant Exception
    participant LinkedTransferQueue

    ProjectCreator->>String: Get inputFile from args
    ProjectCreator->>File: Create inputFile object
    ProjectCreator->>String: Get outputDir from args
    ProjectCreator->>File: Create outputDir object
    ProjectCreator->>File: Create outputDir directories
    
    ProjectCreator->>File: Read contents from inputFile
    alt inputFile exists
        File-->>String: Get contents from inputFile
    else inputFile does not exist
        Exception-->>ProjectCreator: Throw exception
        ProjectCreator->>Exception: Handle exception
    end

    ProjectCreator->>String: Create lines from contents
    alt lines is not empty
        ProjectCreator->>LinkedTransferQueue: Create lines object
        LinkedTransferQueue-->>String: Collect lines to LinkedTransferQueue
        ProjectCreator->>String: Get line from lines
        loop while line is not null
            alt line starts with DIR_MARKER
                ProjectCreator->>File: Create outputDir based on line
                ProjectCreator->>String: Get directory name from line
                ProjectCreator->>File: Create directory in outputDir
            else line starts with FILE_MARKER
                ProjectCreator->>File: Create file based on line
                ProjectCreator->>String: Get file name from line
                ProjectCreator->>FileList: Create fileList object
                FileList-->>String: Collect lines to fileList
                ProjectCreator->>File: Handle file using fileList
            end
            ProjectCreator->>String: Get next line from lines
        end
    else lines is empty
        Note over ProjectCreator: No lines to process
    end
    Note over ProjectCreator: Exception handler block
    alt Exception caught
        Exception-->>ProjectCreator: Store exception object
        ProjectCreator->>Exception: Handle exception
    else No exception caught
        Note over ProjectCreator: No exception occurred
    end

    File->>String: Handle directory name
    File->>String: Handle file name
    Note over ProjectCreator: Helper methods to handle directory and file

    title Sequence diagram for main method

    ProjectCreator->>String: Get inputFile from args
    ProjectCreator->>File: Create inputFile object
    ProjectCreator->>String: Get outputDir from args
    ProjectCreator->>File: Create outputDir object
    ProjectCreator->>File: Create outputDir directories
    ProjectCreator->>File: Read contents from inputFile
    File-->>String: Get contents from inputFile
    ProjectCreator->>String: Create lines from contents
    ProjectCreator->>LinkedTransferQueue: Create lines object
    LinkedTransferQueue-->>String: Collect lines to LinkedTransferQueue
    ProjectCreator->>String: Get line from lines
    ProjectCreator->>File: Create outputDir based on line
    ProjectCreator->>String: Get directory name from line
    ProjectCreator->>File: Create directory in outputDir
    ProjectCreator->>String: Get next line from lines
    ProjectCreator->>File: Create file based on line
    ProjectCreator->>String: Get file name from line
    ProjectCreator->>FileList: Create fileList object
    FileList-->>String: Collect lines to fileList
    ProjectCreator->>File: Handle file using fileList
    ProjectCreator->>String: Get next line from lines
    File->>String: Handle directory name
    File->>String: Handle file name
    Note over ProjectCreator: Helper methods to handle directory and file
    Note over ProjectCreator: Exception handler block
    Exception-->>ProjectCreator: Store exception object
    ProjectCreator->>Exception: Handle exception
    Note over ProjectCreator: No exception occurred
```
### Method: handleFile
```java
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
        builder.append(line).append("\n");
        line = lines.poll();
    }
    File outputFile = new File(outputDir, fileName);
    writeFile(outputFile, builder.toString());
}
```

### handleFile Overview 

The `handleFile` method, defined in the `com.cloudurable.docgen.extract.ProjectCreator` class, takes in an output directory, a file name, and a queue of lines. 

The method reads lines from the queue until it encounters a line that starts with "```". It discards this line and any subsequent lines until another line starting with "```" is encountered. 

The remaining lines are appended to a `StringBuilder` object, each line separated by a new line character. 

Finally, the method creates a file with the given output directory and file name, and writes the contents of the `StringBuilder` to the file using the `writeFile` method. 

In summary, this method handles a file by processing lines, discarding lines within code block delimiters, and writing the remaining lines to a file.

### handleFile Step by Step  

The `handleFile` method in the `ProjectCreator` class handles a file by extracting relevant content from a queue of lines.

1. The method takes three parameters: `outputDir` (the directory where the output file will be created), `fileName` (the name of the output file), and `lines` (a queue of strings representing the content of the file).

2. The method starts by dequeueing a line from the `lines` queue and assigns it to the variable `line`.

3. Then, in a while loop, it checks whether `line` starts with "```". If it does, the loop breaks. Otherwise, it dequeues the next line and assigns it to `line` again.

4. Next, the method creates a `StringBuilder` object called `builder` to store the extracted content from the lines.

5. Inside another while loop, the method checks whether `line` starts with "```". If it does, the loop breaks. Otherwise, it appends the `line` to the `builder` with a line break.

6. After extracting all the relevant lines, the method creates a `File` object called `outputFile` using `outputDir` and `fileName`.

7. Finally, the method calls a `writeFile` method (not shown here) passing `outputFile` and the content extracted as a string from the `builder`.

(Note: The `writeFile` method is not provided in the provided code snippet, so the specific details of what it does are not known.)

```mermaid
sequenceDiagram
    title UML Sequence Diagram: handleFile Method

    participant OutputDir as "outputDir"
    participant ProjectCreator as "ProjectCreator"
    participant File as "File"
    participant LinkedTransferQueue as "LinkedTransferQueue"
    participant StringBuilder as "StringBuilder"

    OutputDir->>ProjectCreator: handleFile(outputDir, fileName, lines)
    ProjectCreator->>File: constructor(outputDir, fileName)
    ProjectCreator->>LinkedTransferQueue: poll()
    alt line != null
        ProjectCreator-->>LinkedTransferQueue: line
        alt line.startsWith("")
            loop
                ProjectCreator-->>LinkedTransferQueue: poll()
                ProjectCreator--x LinkedTransferQueue: break
            end
        else
            loop line != null
                alt line.startsWith("")
                    ProjectCreator-->>LinkedTransferQueue: line
                    ProjectCreator--x LinkedTransferQueue: break
                else
                    ProjectCreator-->>LinkedTransferQueue: line
                    ProjectCreator-->>StringBuilder: append(line + '\\n')
                    ProjectCreator-->>LinkedTransferQueue: poll()
                end
            end
            ProjectCreator-->>File: constructor(outputDir, fileName)
            ProjectCreator->>File: writeFile(outputFile, builder.toString())
        end
    else
        ProjectCreator-->>File: constructor(outputDir, fileName)
        ProjectCreator-->>File: writeFile(outputFile, "")
    end
```

# com.cloudurable.docgen
![class diagram](./images/com_cloudurable_docgen.png)
## Class: ClassVisitor

**com.cloudurable.docgen.ClassVisitor**
The `ClassVisitor` is a class that extends the `VoidVisitorAdapter` and serves as a visitor for visiting classes, interfaces, and enums.

**Methods:**

- `extractJavaDoc(String code)`: This method extracts the JavaDoc comments from a given code.
- `visit(ClassOrInterfaceDeclaration cls, Void arg)`: This method visits a given class or interface declaration.
- `visitClass(String packageName, String importBody, ClassOrInterfaceDeclaration cls)`: This method visits a class and handles its package name, import body, and class declaration.
- `visitClassType(String packageName, String importBody, JavaItem parent, ClassOrInterfaceDeclaration cls)`: This private method visits a class type and handles its package name, import body, parent, and class declaration.
- `visitField(JavaItem parent, FieldDeclaration field)`: This private method visits a field declaration and handles its parent and field details.
- `visitMethod(JavaItem parent, final MethodDeclaration method)`: This method visits a method declaration and handles its parent and method details.
- `visitEnum(String packageName, String importBody, EnumDeclaration enumD)`: This private method visits an enum declaration and handles its package name, import body, and enum declaration.

**Javadoc for class:**

- `JAVA_DOC_REGEX`: This private static final pattern is used to match and extract Javadoc comments from code.
- `javaItems`: This is a list of `JavaItem` objects that represents the Java elements visited by the `ClassVisitor`.
- `compilationUnit`: This is a reference to the `CompilationUnit` being visited by the `ClassVisitor`.### Method: extractJavaDoc
```java
public String[] extractJavaDoc(String code) {
    // Define the regular expression pattern to match Javadoc comments
    Matcher matcher = JAVA_DOC_REGEX.matcher(code);
    if (matcher.find()) {
        // Extract the Javadoc comment
        String javadoc = matcher.group();
        // Extract the method code
        String methodCode = code.substring(matcher.end());
        return new String[] { javadoc, methodCode };
    } else {
        // No Javadoc found
        return new String[] { "", code };
    }
}
```

### extractJavaDoc Overview 

The `extractJavaDoc` method in the `com.cloudurable.docgen.ClassVisitor` class is used to extract Javadoc comments and method code from a given code input. 

The method first defines a regular expression pattern (`JAVA_DOC_REGEX`) to match Javadoc comments in the code. It then creates a `Matcher` object to search for matches using the pattern.

If a Javadoc comment is found, the method extracts the comment using the `group()` method of the `Matcher` object and assigns it to the `javadoc` variable. It also extracts the method code by using `substring()` with the `end()` method of the `Matcher` object.

Finally, the method returns an array containing the extracted Javadoc comment and method code. If no Javadoc comment is found, it returns an array with an empty string for the Javadoc comment and the original code as the method code.

### extractJavaDoc Step by Step  

The method `extractJavaDoc` is defined in the class `com.cloudurable.docgen.ClassVisitor`. This method takes a string parameter `code` as input.

1. The method begins by defining a regular expression pattern to match Javadoc comments.

2. It creates a `Matcher` object named `matcher` by applying the defined regular expression pattern on the `code` input.

3. It then checks if the `matcher` finds a match by calling the `find()` method. If a match is found:

   a. The method extracts the Javadoc comment by calling the `group()` method on the `matcher` object and stores it in the variable `javadoc`.
   
   b. The method extracts the method code by using the `substring()` method on the `code` input, starting from the end of the Javadoc comment (obtained from `matcher.end()`) and stores it in the variable `methodCode`.

   c. Finally, it returns a string array containing the Javadoc comment and the method code: `new String[] { javadoc, methodCode }`.

4. If no Javadoc comment is found, the method returns a string array containing an empty string (`""`) for the Javadoc comment and the original `code` input.

This method is responsible for extracting the Javadoc comment and method code from the given `code` input. If a Javadoc comment is found, it separates the Javadoc comment from the method code and returns both as separate elements in a string array. If no Javadoc comment is found, it returns the original `code` input as is.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - extractJavaDoc()

    participant classVisitor as ClassVisitor
    participant matcher as Matcher

    classVisitor->matcher: match JavaDoc regex (JAVA_DOC_REGEX)
    note right of matcher: regex matching
    alt Javadoc found
        matcher->classVisitor: get Javadoc comment (group())
        classVisitor->matcher: get method code (substring())
        classVisitor->classVisitor: create String array with Javadoc and method code
    else Javadoc not found
        classVisitor->classVisitor: create empty String array
    end

    classVisitor->>matcher: return String array
```
### Method: visit
```java
@Override
public void visit(ClassOrInterfaceDeclaration cls, Void arg) {
    if (!cls.isInnerClass() && !cls.isStatic()) {
        visitClass(compilationUnit.getPackageDeclaration().map(NodeWithName::getNameAsString).orElse(""), compilationUnit.getImports().stream().map(Node::toString).collect(Collectors.joining("\n")), cls);
    }
    super.visit(cls, arg);
}
```

### visit Overview 

The method `visit` defined in class `com.cloudurable.docgen.ClassVisitor` is used for visiting a `ClassOrInterfaceDeclaration` object. 

Inside the method, it checks if the class or interface being visited is not an inner class and not a static class. If it meets these conditions, it calls the `visitClass` method with the package declaration and the imports of the compilation unit, along with the `ClassOrInterfaceDeclaration` object as parameters.

After that, it calls the `super.visit` method to continue the visitation process of the class or interface.

### visit Step by Step  

The method `visit` in the `ClassVisitor` class is performing the following steps:

1. The method overrides the `visit` method from its base class, providing its own implementation.
2. It takes two parameters: `cls`, which represents the class or interface declaration being visited, and `arg`, which is not used in this method.
3. It begins with an `if` statement to check if the current class is not an inner class and not static. If it passes this condition, the method continues with the following steps.
4. It calls a method named `visitClass` from the same class. This method is provided with three arguments: the package declaration name, a string representation of all the imports in the compilation unit (separated by line breaks), and the `cls` object representing the current class.
5. After visiting the class using the `visitClass` method, it calls the super class's `visit` method, passing it the `cls` object and the `arg` parameter as arguments.

This method is responsible for visiting non-inner and non-static classes within a compilation unit, and then visiting them by calling the `visitClass` method.

```mermaid
sequenceDiagram
    title com.cloudurable.docgen.ClassVisitor.visit()

    participant CV as ClassVisitor
    participant CUI as CompilationUnit
    participant COID as ClassOrInterfaceDeclaration
    participant NWN as NodeWithName
    participant N as Node

    CV->>COID: visit(ClassOrInterfaceDeclaration cls, Void arg)
    alt Check if the class is not an inner class and not static
        COID->>COID: isInnerClass()
        COID->>COID: isStatic()
        COID-->>CV: false

        CV->>CUI: Get package name from CompilationUnit
        CUI->>NWN: getNameAsString()
        NWN-->>CV: package name

        CV->>CUI: Get all imports from CompilationUnit
        CUI->>N: getImports()
        N-->>CV: List of imports (joined with "\n")

        CV->>CV: Call visitClass with package name, imports, and cls
        CV-->>COID: Continue superclass visit
    else
        COID-->>CV: true
    end

```
### Method: visitClass
```java
public void visitClass(String packageName, String importBody, ClassOrInterfaceDeclaration cls) {
    final String[] parts = extractJavaDoc(getBodyDefinition(cls, 200));
    final String javaDoc = parts[0];
    final String code = parts[1];
    final JavaItem javaItem = JavaItem.builder().importBody(importBody).type(cls.isInterface() ? JavaItemType.INTERFACE : JavaItemType.CLASS).name(packageName + "." + cls.getNameAsString()).simpleName(cls.getNameAsString()).definition(getSmallDefinition(code)).javadoc(javaDoc).body(code).build();
    javaItems.add(javaItem);
    cls.getChildNodes().stream().filter(n -> n instanceof ClassOrInterfaceDeclaration).forEach(clsInner -> visitClassType(packageName, importBody, javaItem, (ClassOrInterfaceDeclaration) clsInner));
    cls.getMethods().forEach(method -> visitMethod(javaItem, method));
    cls.getFields().forEach(field -> visitField(javaItem, field));
}
```

### visitClass Overview 

The method `visitClass` defined in the `com.cloudurable.docgen.ClassVisitor` class is used to visit a class or interface and extract relevant information such as package name, import statements, JavaDoc, code body, and other details. 

This method takes three parameters: `packageName` (the name of the package), `importBody` (the import statements), and `cls` (the class or interface declaration). 

Within the method, it extracts the JavaDoc and code body from the class, and creates a `JavaItem` object using the extracted information. This object is then added to a list of `javaItems`. 

The method then recursively calls itself for any inner class or interface declarations found within the `cls` object. It also visits each method and field within the `cls` object by invoking separate methods: `visitMethod` and `visitField`.

### visitClass Step by Step  

The `visitClass` method is defined in the `com.cloudurable.docgen.ClassVisitor` class. It takes three parameters: `packageName`, `importBody`, and `cls` of type `ClassOrInterfaceDeclaration`.

1. The method extracts the JavaDoc and code from the `cls` parameter using the `getBodyDefinition` method with a limit of 200 characters.
2. The extracted JavaDoc and code are then assigned to the `javaDoc` and `code` variables respectively.
3. A new `JavaItem` object is created using the extracted JavaDoc, code, and other values like the `importBody`, class type (`JavaItemType.CLASS` or `JavaItemType.INTERFACE`), full name (package name + class name), simple name (class name), and a small definition of the code.
4. The `JavaItem` object is added to the `javaItems` collection.
5. For each child node `clsInner` in `cls` that is an instance of `ClassOrInterfaceDeclaration`, the `visitClassType` method is called recursively with the `packageName`, `importBody`, `javaItem`, and `clsInner` as parameters.
6. For each method `method` in `cls`, the `visitMethod` method is called with the `javaItem` and `method` as parameters.
7. For each field `field` in `cls`, the `visitField` method is called with the `javaItem` and `field` as parameters.

Overall, the `visitClass` method extracts information from the given `ClassOrInterfaceDeclaration` object, creates a `JavaItem` object with that information, adds it to a collection, and recursively visits any child classes/interfaces, methods, and fields.

```mermaid
sequenceDiagram
    title com.cloudurable.docgen.ClassVisitor - visitClass Method

    participant ClassVisitor
    participant cls
    participant javaItem
    participant method
    participant field

    ClassVisitor->>cls: visitClass(String packageName, String importBody, ClassOrInterfaceDeclaration cls)
    Note right of cls: Extract JavaDoc from cls\nGet parts from getBodyDefinition(cls, 200)\nAssign parts to javaDoc and code

    cls->>javaItem: getSmallDefinition(code)
    Note right of javaItem: Build JavaItem using importBody, type, name, simpleName, definition, javadoc, and code
    javaItem->>javaItems: add(javaItem)

    cls->>cls: getChildNodes()
    cls-->>javaItem: stream(n -> n instanceof ClassOrInterfaceDeclaration)
    Note over javaItem: forEach clsInner -> visitClassType(packageName, importBody, javaItem, clsInner)

    cls->>cls: getMethods()
    cls-->>method: forEach(method -> visitMethod(javaItem, method))

    cls->>cls: getFields()
    cls-->>field: forEach(field -> visitField(javaItem, field))
```
### Method: visitClassType
```java
private void visitClassType(String packageName, String importBody, JavaItem parent, ClassOrInterfaceDeclaration cls) {
    final String[] parts = extractJavaDoc(getBodyDefinition(cls, 200));
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().importBody(importBody).type(JavaItemType.CLASS).name(parent.getName() + "." + cls.getNameAsString()).simpleName(cls.getNameAsString()).definition(getSmallDefinition(code)).javadoc(javaDoc).parent(parent).body(code).build();
    javaItems.add(javaItem);
}
```

### visitClassType Overview 

The method `visitClassType` is part of the `ClassVisitor` class and is responsible for visiting a class type in a package. 

The method takes in the following parameters:

- `packageName` (String): The name of the package that contains the class type.
- `importBody` (String): The import statements for the class type.
- `parent` (JavaItem): The parent JavaItem object that the class type is a child of.
- `cls` (ClassOrInterfaceDeclaration): The class or interface declaration object for the class type.

Inside the method, it extracts the JavaDoc and code body from the class type using the `extractJavaDoc` and `getBodyDefinition` methods respectively. It then creates a new `JavaItem` object using the extracted information and adds it to a collection of `javaItems`.

Overall, the `visitClassType` method extracts the relevant information from a class type and creates a `JavaItem` object to represent it.

### visitClassType Step by Step  

The method `visitClassType` is a private method defined in the `com.cloudurable.docgen.ClassVisitor` class. The method takes the following parameters:
- `packageName`: the name of the package
- `importBody`: the import statement of the class
- `parent`: a JavaItem object that represents the parent class or interface
- `cls`: a ClassOrInterfaceDeclaration object that represents the current class or interface being visited

The method performs the following steps:

1. Extracts the Java documentation and code body using the `extractJavaDoc` method with the `getBodyDefinition` method as a parameter with a limit of 200 characters. The extracted Java documentation is stored in the `javaDoc` variable and the code body is stored in the `code` variable.
2. Creates a new `JavaItem` object using the `JavaItem.builder()` method and sets the various properties of the `JavaItem` object:
   - Sets the import body using the `importBody` parameter.
   - Sets the type of the `JavaItem` as `CLASS`.
   - Sets the name of the `JavaItem` as the concatenation of the parent's name and the current class name.
   - Sets the simple name of the `JavaItem` as the current class name.
   - Sets the definition of the `JavaItem` as a small representation of the code using the `getSmallDefinition` method.
   - Sets the JavaDoc of the `JavaItem` using the `javaDoc` variable.
   - Sets the parent of the `JavaItem` as the `parent` parameter.
   - Sets the body of the `JavaItem` as the `code` variable.
3. Adds the `javaItem` object to a collection named `javaItems`.

```mermaid
sequenceDiagram
    participant ClassVisitor
    participant JavaItem
    participant ClassOrInterfaceDeclaration
    participant String
    participant StringBuilder

    ClassVisitor->>String: visitClassType(packageName, importBody, parent, cls)
    String->>String: extractJavaDoc(getBodyDefinition(cls, 200))
    String-->>ClassVisitor: parts[0]
    String-->JavaItem: parts[1]
    ClassOrInterfaceDeclaration-->JavaItem: getNameAsString()
    JavaItem->>JavaItem: JavaItem.builder()...
    JavaItem-->>JavaItem: parent
    JavaItem-->>JavaItem: body
    JavaItem-->>ClassVisitor: javaItems.add(javaItem)
```
### Method: visitField
```java
private void visitField(JavaItem parent, FieldDeclaration field) {
    final String[] parts = extractJavaDoc(field.toString());
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().type(JavaItemType.FIELD).name(parent.getName() + "." + fieldName(field)).simpleName(fieldName(field)).definition(code).javadoc(javaDoc).parent(parent).build();
    javaItems.add(javaItem);
}
```

### visitField Overview 

The `visitField` method, defined in the `com.cloudurable.docgen.ClassVisitor` class, is responsible for visiting a field declaration in a Java class. 

The method takes two parameters: `parent`, which is an instance of the `JavaItem` class representing the parent object, and `field`, which is a `FieldDeclaration` object representing the field being visited.

Inside the method, the `field` parameter is converted to a string and then passed to the `extractJavaDoc` method, which splits the string into two parts: the JavaDoc documentation and the actual code of the field.

The `JavaItem` class is then used to create a new instance, which represents the field being visited. The type of the `JavaItem` is set to `FIELD`, and the name, simple name, definition, and JavaDoc documentation are all extracted from the `field` parameter. The `parent` object is set as the parent of the new `JavaItem` instance.

Finally, the newly created `JavaItem` instance is added to a collection called `javaItems`.

In summary, the purpose of the `visitField` method is to extract information about a field declaration, such as its JavaDoc documentation and code, and create a `JavaItem` object representing that field. This `JavaItem` object is then added to a collection for further processing.

### visitField Step by Step  

The `visitField` method in the `com.cloudurable.docgen.ClassVisitor` class performs the following steps:

1. Extracts the JavaDoc and code parts from the `field` declaration.
2. Creates a new `JavaItem` object to represent the field.
3. Sets the type of the `JavaItem` to `FIELD`.
4. Sets the name of the `JavaItem` to the concatenation of the parent's name and the field's name.
5. Sets the simple name of the `JavaItem` to the field's name.
6. Sets the definition of the `JavaItem` to the extracted code from the field declaration.
7. Sets the JavaDoc of the `JavaItem` to the extracted JavaDoc from the field declaration.
8. Sets the parent of the `JavaItem` to the `parent` object.
9. Adds the `JavaItem` to the `javaItems` list.

```mermaid
sequenceDiagram
    participant ClassVisitor
    participant JavaItem
    participant FieldDeclaration

    ClassVisitor->>JavaItem: visitField(parent, field)
    JavaItem->>ClassVisitor: type = FIELD
    JavaItem->FieldDeclaration: getName()
    FieldDeclaration->>ClassVisitor: parent.getName()
    FieldDeclaration->>ClassVisitor: fieldName(field)
    ClassVisitor->>JavaItem: build()
    JavaItem->>ClassVisitor: add(javaItem)
```
### Method: visitMethod
```java
public void visitMethod(JavaItem parent, final MethodDeclaration method) {
    NodeList<Modifier> modifiers = method.getModifiers();
    String mods = modifiers.stream().map(Node::toString).map(String::trim).collect(Collectors.joining(" "));
    Type type = method.getType();
    NodeList<Parameter> parameters = method.getParameters();
    String params = parameters.stream().map(Node::toString).map(String::trim).collect(Collectors.joining(", "));
    String definition = String.format("%s %s %s(%s)", mods, type, method.getName(), params);
    NodeList<AnnotationExpr> annotations = method.getAnnotations();
    String[] parts = extractJavaDoc(getBodyDefinition(method, 500));
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().type(JavaItemType.METHOD).name(parent.getName() + "." + method.getName()).simpleName(method.getName().toString()).definition(definition).javadoc(javaDoc).parent(parent).body(code).build();
    javaItems.add(javaItem);
    //System.out.println(item);
}
```

### visitMethod Overview 

The `visitMethod` method is a part of the `com.cloudurable.docgen.ClassVisitor` class and takes in two parameters - `parent` of type `JavaItem` and `method` of type `MethodDeclaration`. 

This method is responsible for visiting and processing a method within a class. It extracts the modifiers, type, name, parameters, and annotations of the method. It then constructs a method definition string using these extracted values.

The method also extracts the javadoc and code body of the method using the `getBodyDefinition` method, limited to a maximum of 500 characters for the code body, in case it is too long. The extracted javadoc and code are stored in the respective variables.

A new `JavaItem` object is created with the relevant information such as the type, name, definition, javadoc, parent, and code body. This `JavaItem` object is added to the `javaItems` list.

The commented out statement `//System.out.println(item);` suggests that there might be debugging or logging statements that were used during development but are currently disabled.

### visitMethod Step by Step  

The `visitMethod` method in the `ClassVisitor` class is responsible for visiting and processing a method declaration in a Java class. Here's a step-by-step description of what this method does:

1. It takes two parameters: `parent`, which is the parent JavaItem object, and `method`, which represents the method declaration being visited.

2. It retrieves and stores the modifiers of the method declaration (e.g., public, private, static) into a NodeList.

3. The modifiers are then transformed into a string representation by joining them together with spaces and trimming each element.

4. It retrieves and stores the return type of the method declaration.

5. It retrieves and stores the parameters of the method declaration into a NodeList.

6. The parameters are then transformed into a string representation by joining them together with commas and trimming each element.

7. It constructs the method definition string by combining the modifiers, return type, method name, and parameters using `String.format`.

8. It retrieves and stores the annotations of the method declaration into a NodeList.

9. It calls the `getBodyDefinition` method to extract the Javadoc and code body of the method. The `getBodyDefinition` method takes the method declaration and an arbitrary length (e.g., 500) to limit the Javadoc extraction.

10. The extracted Javadoc and code body are assigned to separate string variables.

11. It constructs a new `JavaItem` object using the builder pattern. The `JavaItem` represents the method being visited and contains various attributes such as type, name, simple name, definition, Javadoc, parent, and body.

12. The constructed `JavaItem` object is added to a list of `javaItems`.

13. The method ends with a commented out `System.out.println` statement, which could be used for logging or debugging purposes.

Note: Without further context or information about the `ClassVisitor` class or the purpose of the `visitMethod` method, it is difficult to provide a more specific description of its functionality.

```mermaid
sequenceDiagram
    title UML Sequence Diagram for visitMethod Method

    participant ClassVisitor
    participant parent as JavaItem
    participant method as MethodDeclaration
    participant JavaItem

    ClassVisitor->>method: visitMethod(parent, method)
    activate method

    method->>method: getModifiers()
    activate method
    method-->>method: modifiers
    deactivate method

    method->>method: getType()
    activate method
    method-->>method: type
    deactivate method

    method->>method: getParameters()
    activate method
    method-->>method: parameters
    deactivate method

    method->>method: getAnnotations()
    activate method
    method-->>method: annotations
    deactivate method

    method->>method: getBodyDefinition(method, 500)
    activate method
    method-->>method: body definition
    deactivate method

    method->>JavaItem: create new JavaItem()
    activate JavaItem
    JavaItem-->>method: JavaItem object
    deactivate JavaItem

    Note right of method: Retrieve modifiers, type, parameters, and annotations

    method-->>ClassVisitor: add JavaItem to javaItems list

    Note over ClassVisitor: Loop over each method

    Note over ClassVisitor: Show JavaItem for each method

    ClassVisitor->>ClassVisitor: print item

    ClassVisitor->>JavaItem: create new JavaItem object
    activate JavaItem

    Note over ClassVisitor: Add JavaItem to javaItems list

    Note right of ClassVisitor: Return javaItems list

```
### Method: visitEnum
```java
private void visitEnum(String packageName, String importBody, EnumDeclaration enumD) {
    String[] parts = extractJavaDoc(getBodyDefinition(enumD, 200));
    final String javaDoc = parts[0];
    final String code = parts[1];
    JavaItem javaItem = JavaItem.builder().importBody(importBody).type(JavaItemType.ENUM).name(packageName + "." + enumD.getNameAsString()).simpleName(enumD.getNameAsString()).definition(getSmallDefinition(code)).javadoc(javaDoc).body(code).build();
    javaItems.add(javaItem);
    enumD.getMethods().forEach(method -> visitMethod(javaItem, method));
    enumD.getFields().forEach(field -> visitField(javaItem, field));
}
```

### visitEnum Overview 

The `visitEnum` method in the `com.cloudurable.docgen.ClassVisitor` class is responsible for visiting an enumeration (enum) declaration in a Java class. 

This method takes in three parameters: `packageName` (the name of the package where the enum resides), `importBody` (the import statements needed for the enum), and `enumD` (the enum declaration itself).

Inside the method, the `visitEnum` method extracts the JavaDoc and the code for the enum declaration using the `extractJavaDoc` and `getBodyDefinition` methods. It creates a `JavaItem` object that represents the enum with the extracted information.

This `JavaItem` object is added to a `javaItems` collection. Then, for each method and field in the enum, the `visitMethod` and `visitField` methods are called to further process them.

In summary, the `visitEnum` method extracts information about the enum declaration, creates a `JavaItem` object for the enum, adds it to a collection, and then processes the methods and fields within the enum.

### visitEnum Step by Step  

The `visitEnum` method in the `com.cloudurable.docgen.ClassVisitor` class performs the following steps:

1. It takes three parameters: `packageName`, `importBody`, and `enumD` of type `EnumDeclaration`. These parameters represent the package name, import statements, and the enumeration declaration, respectively.

2. The method calls the `extractJavaDoc` method passing the `getBodyDefinition` of the `enumD` and the value `200` as arguments. This method returns a `String` array with two elements representing the JavaDoc and the code, respectively.

3. The method assigns the first element of the `String` array (JavaDoc) to a variable called `javaDoc`, and the second element (code) to a variable called `code`.

4. The method creates a `JavaItem` object using the `JavaItem.builder()` method. It sets the `importBody` as the import statements, `JavaItemType.ENUM` as the type, `packageName` + "." + `enumD.getNameAsString()` as the name, `enumD.getNameAsString()` as the simple name, a truncated version of the `code` as the definition, `javaDoc` as the JavaDoc, and the `code` as the body. The `build()` method is called to create the `JavaItem` object.

5. The created `javaItem` is added to a collection called `javaItems`.

6. The method iterates through each method in the `enumD` and calls the `visitMethod` method passing the `javaItem` and the method.

7. The method iterates through each field in the `enumD` and calls the `visitField` method passing the `javaItem` and the field.

```mermaid
sequenceDiagram
    participant CV as ClassVisitor
    participant ED as enumD
    participant  JI as javaItem
    participant  M as method
    participant  F as field
    
    CV->>ED: visitEnum(packageName, importBody, enumD)
    CV->>ED: extractJavaDoc(getBodyDefinition(enumD, 200))
    ED-->>CV: parts[0]
    ED-->>CV: parts[1]
    CV->>JI: JavaItem.builder()
    JI-->>CV: javaItem
    CV->>javaItems: add(javaItem)
    ED->>ED.getMethods(): getMethods()
    ED->>ED.getFields(): getFields()
    ED-->>M: forEach(method)
    ED-->>F: forEach(field)
    CV->>M: visitMethod(javaItem, method)
    CV->>F: visitField(javaItem, field)

```
## Class: Main

**com.cloudurable.docgen.Main**
The Main class is a public class that serves as the entry point for a Java program. It contains a single public static method called main, which takes in an array of Strings as its argument. This method is the starting point for the program execution and is automatically invoked when the program is run. The Main class can be used to initialize variables, execute code blocks, or call other methods in order to accomplish the desired functionality of the program.### Method: main
```java
public static void main(String[] args) {
    try {
        final String directoryPath = args.length > 0 ? args[0] : ".";
        final String outputFile = args.length > 1 ? args[1] : "output.csv";
        ExecutorService executorService = Executors.newCachedThreadPool();
        //Java2CSV.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
        //        .run();
        //            DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
        //                    .genBusinessRules();
        DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build().genImageIfMissing();
        final CountDownLatch countDownLatch = new CountDownLatch(3);
        executorService.submit(() -> {
            try {
                DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).useExistingMermaidIfFound(true).inlineMermaid(true).build().genDesignDoc();
            } catch (IOException e) {
                e.printStackTrace();
            }
            countDownLatch.countDown();
        });
        executorService.submit(() -> {
            try {
                //                    DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
                //                            .genImprovements();
            } catch (Exception e) {
                e.printStackTrace();
            }
            countDownLatch.countDown();
        });
        executorService.submit(() -> {
            try {
                //                    DocGenerator.builder().inputDirectoryPath(directoryPath).outputFile(outputFile).build()
                //                            .generateMissingJavaDoc();
            } catch (Exception e) {
                e.printStackTrace();
            }
            countDownLatch.countDown();
        });
        countDownLatch.await(5, TimeUnit.HOURS);
        executorService.shutdown();
    } catch (Exception ex) {
        ex.printStackTrace();
    }
}
```

### main Overview 

The `main` method in the `com.cloudurable.docgen.Main` class is responsible for executing a series of document generation tasks. 

First, it checks if command line arguments are provided to specify the input directory path and output file name. If not provided, it defaults to the current directory and "output.csv" respectively.

Then, it creates an executor service with a cached thread pool.

Next, it calls the `genImageIfMissing` method of the `DocGenerator` class to generate images if they are missing.

After that, it creates a `CountDownLatch` with an initial count of 3 to synchronize the execution of three tasks.

It submits three tasks to the executor service:
1. Task 1: It calls the `genDesignDoc` method of the `DocGenerator` class to generate a design document. It also sets some additional options related to using existing Mermaid diagrams and inlining them.
2. Task 2: It is currently commented out, but it likely calls the `genImprovements` method of the `DocGenerator` class to generate a document on improvements.
3. Task 3: It is also currently commented out, but it likely calls the `generateMissingJavaDoc` method of the `DocGenerator` class to generate missing JavaDoc comments.

After submitting the tasks, the main thread waits for the tasks to complete by calling the `await` method on the `CountDownLatch` with a timeout of 5 hours. If all tasks complete before the timeout or if the timeout is reached, the executor service is shut down.

If any exception occurs during the execution of the method or any of the tasks, it is caught and printed to the standard error stream.

### main Step by Step  

The `main` method in the `com.cloudurable.docgen.Main` class is doing the following steps:

1. It accepts command-line arguments (`args`) which are used for specifying the input directory path and output file.
2. It creates a new `ExecutorService` using the `Executors.newCachedThreadPool()` method.
3. It creates an instance of `DocGenerator` using the `builder` pattern with the input directory path and output file.
4. It calls the `genImageIfMissing` method on the `DocGenerator` instance to generate images if they are missing.
5. It creates a new `CountDownLatch` with an initial count of 3.
6. It submits three tasks to the `executorService` using lambda expressions:
   - The first task calls the `genDesignDoc` method on the `DocGenerator` instance to generate a design document.
   - The second task is commented out and not executed.
   - The third task is also commented out and not executed.
7. It waits for the `countDownLatch` to reach zero or until 5 hours have passed.
8. It shuts down the `executorService`.
9. If any exceptions occur, they are caught and printed to the standard error stream.

```mermaid
sequenceDiagram
  participant Main
  participant ExecutorService
  participant DocGenerator
  
  Note right of Main: A note
  
  Main->ExecutorService: Creating executor service
  
  ExecutorService->>DocGenerator: Submit task 1
  
  ExecutorService->>DocGenerator: Submit task 2
  
  ExecutorService->>DocGenerator: Submit task 3
  
  ExecutorService-->>Main: CountDownLatch.countDown()
  
  Main->>DocGenerator: Generating design document
  
  Main->>DocGenerator: Generating improvements document
  
  Main->>DocGenerator: Generating missing javadocs
  
  Main-->>ExecutorService: CountDownLatch.await()
  
  Main->DocGenerator: Generate images if missing
  
  ExecutorService-->>Main: Shutting down executor service
  
  Note left of Main: Exception handling
  
  Main-->>Main: Print stack trace
  
  Note right of Main: End of main method

```
## Class: JavaItem

**com.cloudurable.docgen.JavaItem**
The JavaItem class represents an item in Java code, such as a class, method, or field. 

The class has several fields such as importBody, body, javadoc, name, simpleName, definition, parent, and type. 

The importBody field stores the import statements for the item, the body stores the actual code of the item, and the javadoc field stores the documentation comments for the item.

The name field stores the fully qualified name of the item, while the simpleName field stores just the simple name (without the package). 

The definition field stores the complete definition of the item, including modifiers, return type (if applicable), and parameters. 

The parent field references the parent item of the current item, if any. 

Finally, the type field stores the type of the item, such as Class, Method, or Field.

Overall, the JavaItem class provides a convenient and flexible way to represent and manipulate various elements of Java code.## Class: DocGenerator

**com.cloudurable.docgen.DocGenerator**
## Class Description: DocGenerator

This class is responsible for processing Java files from a directory and converting them into a CSV format. It utilizes the Builder pattern to set the input directory path and output file name. The class provides various methods for generating documentation and diagrams based on the Java files.

### Methods:
- `extractSequenceDiagram(String mermaidCode)`: This method extracts the sequence diagram from a given mermaid code.
- `chat(String input, String system)`: This method allows for a chat interaction between the user and the system.
- `runMmdc(File input, File output)`: This method runs the mmdc command line tool to convert an input file to the output format.
- `genDesignDoc()`: This method generates a design document based on the input Java files.
- `generateMissingJavaDoc()`: This method generates missing JavaDoc documentation for the input Java files.
- `run()`: This method runs the DocGenerator process.
- `scanDirectory(File directoryPath)`: This method scans a given directory for Java files and returns a list of JavaItem objects.
- `genImageIfMissing()`: This method generates images for the input Java files if they are missing.
- `genImprovements()`: This method generates improvement suggestions for the input Java files.
- `genBusinessRules()`: This method generates business rules based on the input Java files.

### Fields:
- `PRODUCT_MANAGER`: A javadoc description for the role of a software product manager.
- `inputDirectoryPath`: The path to the input directory containing the Java files.
- `outputFile`: The name of the output file.
- `inlineMermaid`: A boolean flag indicating whether to inline the mermaid diagrams in the generated documentation.
- `useExistingMermaidIfFound`: A boolean flag indicating whether to reuse existing mermaid diagrams if found.### Method: extractSequenceDiagram
```java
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

### extractSequenceDiagram Overview 

The `extractSequenceDiagram` method, defined in the `com.cloudurable.docgen.DocGenerator` class, takes a string input `mermaidCode` that represents the Mermaid code for a sequence diagram. 

The method removes the unnecessary parts of the Mermaid code, such as the opening and closing Markdown tags (`"```mermaid`" and `"```"`). It then splits the remaining lines of code into an array.

The method iterates over each line of code and checks if it starts with `"sequenceDiagram"`. If it does, it indicates the start of the sequence diagram code block. The method sets the `foundStart` boolean flag to true and appends the line to the `extractedCode` StringBuilder.

If the `foundStart` flag is true and the line is not empty and starts with a space character, it appends the line to the `extractedCode` StringBuilder. This allows for the extraction of indented lines within the sequence diagram code block.

If the line does not meet the above conditions, it means the end of the sequence diagram code block has been reached. The method appends a new line character to the `extractedCode` StringBuilder.

Finally, the method trims the extracted code and returns it as a string.

In summary, the `extractSequenceDiagram` method extracts the sequence diagram code block from the given Mermaid code and returns it as a string.

### extractSequenceDiagram Step by Step  

The method `extractSequenceDiagram` in the `DocGenerator` class is used to extract the sequence diagram code from a block of Mermaid code.

Here is a step-by-step description of what the method does:

1. It takes a string parameter `mermaidCode` which represents the entire block of Mermaid code.

2. The method removes the initial "```mermaid" and ending "```" from the `mermaidCode` string using the `replace` method.

3. The `mermaidCode` is then split into an array of strings, where each string represents a line of code, using the `split` method.

4. A `StringBuilder` object named `extractedCode` is created to store the extracted sequence diagram code.

5. The variable `foundStart` is initialized to `false`. This variable is used to determine if the starting "sequenceDiagram" line has been found.

6. A loop iterates over each line in the `lines` array.

7. If a line starts with "sequenceDiagram", it means it is the starting line of the sequence diagram. The `foundStart` variable is set to `true` and the line is appended to the `extractedCode` with a new line character.

8. If the `foundStart` variable is `true` and the line is not empty, then it is assumed to be part of the sequence diagram code. If the line starts with a space character, it is appended to the `extractedCode` with a new line character.

9. If the line is not empty, but does not start with a space character, it means it is a new section of the Mermaid code. In this case, a new line character is appended to the `extractedCode`.

10. Finally, the extracted code is returned as a trimmed string.

This method essentially removes any unnecessary code before and after the sequence diagram code and returns only the sequence diagram code itself.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant String
    participant String[]
    participant StringBuilder
    Note right of DocGenerator: A note
    DocGenerator->>String: replace method call
    DocGenerator->>String: replace method call
    String[]->>String[]: split method call
    StringBuilder->>String: append method call
    DocGenerator-->StringBuilder: append method call
    Note left of StringBuilder: Another note
    loop Loop example
        alt Alternative example
            DocGenerator->>String: startsWith method call
        else Option 2
            break when condition is met
                String-->DocGenerator: append method call
            end
        end
        DocGenerator->>StringBuilder: append method call
    end
    DocGenerator->String: toString method call
```
### Method: chat
```java
public static String chat(String input, String system) {
    System.out.println(input);
    final var client = OpenAIClient.builder().validateJson(true).setApiKey(System.getenv("OPENAI_API_KEY")).build();
    final var chatRequest = ChatRequest.builder().addMessage(Message.builder().role(Role.SYSTEM).content(system.replace("\n", "\\n").replace("\t", "\\t")).build()).addMessage(Message.builder().role(Role.USER).content(input.replace("\n", "\\n").replace("\t", "\\t")).build()).build();
    ClientResponse<ChatRequest, ChatResponse> chat = client.chat(chatRequest);
    if (chat.getStatusCode().orElse(666) == 503) {
        for (int i = 0; i < 10; i++) {
            try {
                Thread.sleep(1000);
                System.out.println("System was busy sleeping " + System.currentTimeMillis());
            } catch (InterruptedException e) {
            }
        }
        return chat(input, system);
    } else if (chat.getStatusCode().orElse(666) >= 200 && chat.getStatusCode().orElse(666) <= 299) {
        return chat.getResponse().get().getChoices().get(0).getMessage().getContent();
    } else {
        String errorMessage = String.format("Error handling request input: %s\n system: %s\n status code %d \n status message %s ", input, system, chat.getStatusCode().orElse(666), chat.getStatusMessage().orElse(""));
        System.err.println(errorMessage);
        return "";
    }
}
```

### chat Overview 

The `chat` method in the `com.cloudurable.docgen.DocGenerator` class is used to initiate a conversation between a system and a user. It takes two parameters `input` and `system` which represent the user's input and the system's response respectively. 

Inside the method, the user input and system response are processed and formatted for the chat request. The method uses the OpenAIClient library to send the chat request and receive a response. 

If the response status code is 503 (indicating a service unavailable), the method will sleep for 1 second and then recursively call itself up to 10 times until a successful response is received. 

If the response status code falls within the success range (200-299), the method returns the content of the first choice in the response. 

If the response status code indicates an error, an error message is printed to the error stream and an empty string is returned.

### chat Step by Step  

The `chat` method in the `DocGenerator` class is responsible for sending a chat request to an OpenAI API and returning the response. Here is a step-by-step description of what the method does:

1. Print the `input` parameter to the console.
2. Build an OpenAIClient instance using the OpenAI API key obtained from the environment variable `OPENAI_API_KEY`.
3. Create a `ChatRequest` object with two messages: one from the system role and one from the user role. The `system` and `input` parameters are used to create the content of these messages. New lines and tabs in the content are replaced appropriately.
4. Send the chat request to the OpenAI API using the `client.chat(chatRequest)` method. The result is stored in a `ClientResponse` object.
5. Check the status code of the response. If the status code is 503 (service unavailable), the method will wait for 10 seconds and then recursively call itself with the same `input` and `system` parameters. This is to handle cases where the OpenAI API is temporarily unavailable.
6. If the status code is between 200 and 299 (success range), extract the content of the first choice in the response and return it as the result.
7. If the status code falls outside the success range, build an error message string with information about the request and the status code. Print the error message to the standard error stream and return an empty string as the result.

Note: The method may be called recursively multiple times in case of a 503 response from the API.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant OpenAIClient
    participant ChatRequest
    participant Message
    participant Role
    participant CompletableFuture
    participant String

    Note right of DocGenerator: chat method
    activate DocGenerator
    DocGenerator->>OpenAIClient: OpenAIClient.builder()
    activate OpenAIClient
    OpenAIClient->>ChatRequest: ChatRequest.builder()
    activate ChatRequest
    ChatRequest->>Message: Message.builder().role(Role.SYSTEM).content(system)
    activate Message
    Message-->>ChatRequest: addMessage(Message)
    ChatRequest->>Message: Message.builder().role(Role.USER).content(input)
    Message-->>ChatRequest: addMessage(Message)
    deactivate Message
    ChatRequest-->>OpenAIClient: build()
    deactivate ChatRequest
    deactivate OpenAIClient
    DocGenerator->>CompletableFuture: client.chatAsync(chatRequest)
    activate CompletableFuture
    CompletableFuture-->>DocGenerator: CompletableFuture~String~
    DocGenerator->>CompletableFuture: thenApply(chat
    CompletableFuture-->>String: output
    deactivate CompletableFuture

```
### Method: runMmdc
```java
public static Result runMmdc(File input, File output) {
    String command = "/opt/homebrew/bin/mmdc -i " + input.toString() + " -o " + output + " -s 2 -b white";
    ExecutorService executorService = Executors.newCachedThreadPool();
    final AtomicReference<StringBuilder> outputRef = new AtomicReference<>(new StringBuilder());
    final AtomicReference<StringBuilder> errorRef = new AtomicReference<>(new StringBuilder());
    final CountDownLatch latch = new CountDownLatch(2);
    try {
        System.out.println(command);
        Process process = Runtime.getRuntime().exec(command);
        executorService.submit(() -> {
            StringBuilder outputBuilder = new StringBuilder();
            BufferedReader reader = new BufferedReader(new InputStreamReader(process.getInputStream()));
            String line;
            while (true) {
                try {
                    if (!((line = reader.readLine()) != null))
                        break;
                } catch (IOException e) {
                    e.printStackTrace();
                    throw new IllegalStateException(e);
                }
                outputBuilder.append(line).append("\n");
                System.out.println(line);
            }
            outputRef.set(outputBuilder);
            latch.countDown();
        });
        executorService.submit(() -> {
            StringBuilder outputBuilder = new StringBuilder();
            BufferedReader reader = new BufferedReader(new InputStreamReader(process.getErrorStream()));
            String line;
            while (true) {
                try {
                    if (!((line = reader.readLine()) != null))
                        break;
                } catch (IOException e) {
                    e.printStackTrace();
                    throw new IllegalStateException(e);
                }
                outputBuilder.append(line).append("\n");
                System.err.println(line);
            }
            errorRef.set(outputBuilder);
            latch.countDown();
        });
        int exitCode = process.waitFor();
        if (latch.await(30, TimeUnit.SECONDS)) {
            executorService.shutdown();
            return new Result(exitCode, outputRef.get().toString(), errorRef.get().toString(), null, true);
        } else {
            executorService.shutdown();
            return new Result(exitCode, outputRef.get().toString(), errorRef.get().toString(), null, false);
        }
    } catch (IOException | InterruptedException e) {
        return new Result(-1, outputRef.get().toString(), errorRef.get().toString(), e, false);
    }
}
```

### runMmdc Overview 

The `runMmdc` method in the `DocGenerator` class is responsible for executing the `mmdc` command-line tool with the given input and output files. It runs the command in a separate process and captures the output and error streams. The method uses an `ExecutorService` to submit two tasks that read the output and error streams respectively. It waits for the command to finish executing and retrieves the exit code. Additionally, the method uses a `CountDownLatch` to synchronize the completion of the two tasks. After the command execution is completed, the method shuts down the `ExecutorService` and returns a `Result` object containing the exit code, output, error message, and any exceptions encountered during the execution. If the latch doesn't count down within 30 seconds, the method returns a `Result` object indicating a timeout occurred.

### runMmdc Step by Step  

The `runMmdc` method in the `DocGenerator` class is responsible for running the `mmdc` command with input and output files. It executes the command as a separate process and captures the command's output and error streams.

Here's a step-by-step description of what the `runMmdc` method does:

1. Constructs the command string using the `input` and `output` file paths.
2. Creates a new `ExecutorService` with a cached thread pool.
3. Initializes two `AtomicReference` objects to hold the output and error messages.
4. Creates a `CountDownLatch` with a count of 2, which will be used to synchronize the completion of the two tasks.
5. Prints the command string for debugging purposes.
6. Executes the command as a new process using `Runtime.getRuntime().exec(command)`.
7. Submits the first task to the executor service, which reads the output stream from the process and appends it to the `outputRef` object.
8. Submits the second task to the executor service, which reads the error stream from the process and appends it to the `errorRef` object.
9. Waits for the process to complete execution and captures its exit code.
10. If both tasks complete within 30 seconds, shuts down the executor service and returns a `Result` object with the exit code, output, error, and indication of success.
11. If the tasks do not complete within 30 seconds, shuts down the executor service and returns a `Result` object with the exit code, output, error, and indication of failure.
12. If an exception occurs during execution, returns a `Result` object with a error code of -1, output, error, and the exception.

Please note that this description assumes you are familiar with concepts like threads, executors, and streams.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant ExecutorService
    participant Runtime
    participant Process
    participant BufferedReader
    participant CountDownLatch
    participant StringBuilder
    participant Result

    Note right of DocGenerator: runMmdc method

    DocGenerator->Runtime: exec(command)
    Note over DocGenerator, Runtime: Start process execution

    Runtime->Process: getRuntime()
    Note over Runtime, Process: Get runtime instance

    Process->Process: exec(command)

    ExecutorService->ExecutorService: newCachedThreadPool()

    DocGenerator->CountDownLatch: CountDownLatch(2)

    Loop ExecutorService Loop example
        DocGenerator->ExecutorService: submit()
        ExecutorService->Anon Function: ()
        Note right of Anon Function: Runnable task 1

        Anon Function->Process: getInputStream()

        Process->BufferedReader: InputStreamReader()

        BufferedReader-->Anon Function: BufferedReader reader

        Note over Anon Function, BufferedReader: Read process's output

        Loop Read process's output
            Anon Function->BufferedReader: readLine()
            Note over Anon Function, BufferedReader: Read next line
            BufferedReader-->Anon Function: line
            Anon Function->StringBuilder: append(line)
            Anon Function->System.out: println(line)
        end

        Anon Function->StringBuilder: set(outputBuilder)

        Anon Function->CountDownLatch: countDown()

        ExecutorService->Anon Function: ()
        Note right of Anon Function: Runnable task 2

        Anon Function->Process: getErrorStream()

        Process->BufferedReader: InputStreamReader()

        BufferedReader-->Anon Function: BufferedReader reader

        Note over Anon Function, BufferedReader: Read process's error

        Loop Read process's error
            Anon Function->BufferedReader: readLine()
            Note over Anon Function, BufferedReader: Read next line
            BufferedReader-->Anon Function: line
            Anon Function->StringBuilder: append(line)
            Anon Function->System.err: println(line)
        end

        Anon Function->StringBuilder: set(outputBuilder)

        Anon Function->CountDownLatch: countDown()

        ExecutorService->Result: await()
        Note over ExecutorService, Result: Wait for tasks to complete

        alt Task completion success
            ExecutorService->ExecutorService: shutdown()
            Result->Result: new Result()
            Result-->DocGenerator: Result object
        else Task completion failure
            ExecutorService->ExecutorService: shutdown()
            Result->Result: new Result()
            Result-->DocGenerator: Result object
        end

    end

    Runtime->Process: waitFor()

    Note over DocGenerator, Runtime: Process execution completed

    Result-->DocGenerator: Result object
```
### Method: genDesignDoc
```java
public void genDesignDoc() throws IOException {
    File outputDir = new File(outputFile).getParentFile();
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateAll(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + ".md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            List<String> classDefs = entry.getValue();
            final StringBuilder markdownBuilder = new StringBuilder();
            File mermaid = new File(outputDir, "mermaid");
            mermaid.mkdirs();
            File images = new File(outputDir, "images");
            images.mkdirs();
            markdownBuilder.append("# " + packageName + "\n");
            try {
                getGenerateUMLClassDiagramForPackage(mermaid, images, packageName, classDefs, markdownBuilder);
            } catch (Exception e) {
                e.printStackTrace();
            }
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class: " + javaClass.getSimpleName()).append("\n");
                markdownBuilder.append("\n**" + javaClass.getName()).append("**\n");
                markdownBuilder.append(generateShortDescriptionForClass(javaItems, javaClass));
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    String briefMethodDescription = briefDescriptionOfMethod(javaClass, javaMethod);
                    String stepByStep = stepByStepMethodDescription(javaClass, javaMethod);
                    String sequenceDiagram = sequenceDiagramGen(mermaid, images, javaClass, javaMethod, stepByStep);
                    markdownBuilder.append(briefMethodDescription).append(stepByStep).append(sequenceDiagram);
                });
            });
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

### genDesignDoc Overview 

The `genDesignDoc` method is used to generate a design document in Markdown format. It takes the following steps:

1. Creates the output directory specified in `outputFile` and its parent directories if they don't exist.
2. Gets the canonical file for the input directory specified in `inputDirectoryPath`.
3. Generates documentation for all files in the input directory and saves it in the output directory. 
4. Scans the input directory for Java files and creates a List of `JavaItem` objects representing each file.
5. Maps each Java file to its package by creating a `Map<String, List<String>>` where the key is the package name and the value is a List of class definitions.
6. Iterates over the packages and for each package:
   - Generates a Markdown file name based on the package name and checks if it already exists in the output directory. If it exists, skips further processing for that package.
   - Creates directories for storing Mermaid UML diagrams and images used in the documentation.
   - Appends the package name as a heading in the Markdown document.
   - Generates a UML class diagram for the package and appends it to the Markdown document.
   - Iterates over the Java classes in the package and for each class:
     - Appends the class name as a sub-heading in the Markdown document, along with its fully qualified name.
     - Generates a short description of the class and appends it to the Markdown document.
     - Iterates over the methods in the class and for each method:
       - Generates a code listing for the method and appends it to the Markdown document.
       - Generates a brief description of the method and appends it to the Markdown document.
       - Generates a step-by-step description of the method and appends it to the Markdown document.
       - Generates a sequence diagram for the method using Mermaid and appends it to the Markdown document.
7. Writes the generated Markdown document for the package to a file in the output directory.
8. If the input directory does not exist or is not a directory, throws an `IllegalStateException`.

### genDesignDoc Step by Step  

The `genDesignDoc` method is responsible for generating a design documentation in Markdown format. Here are the steps it follows:

1. It creates the output directory specified by `outputFile` if it doesn't already exist.
2. It retrieves the canonical file of the input directory specified by `inputDirectoryPath`.
3. If the input directory exists and is a directory, it proceeds with the following steps:
   * It generates documentation for all items in the output directory.
   * It scans the input directory for Java items and stores them in a List.
   * It maps each package name to a list of class definitions using the scanned Java items.
   * For each package in the mapping, it creates a Markdown file named after the package if it doesn't already exist.
   * It creates directories for Mermaid diagrams and images within the output directory.
   * It appends the package name as a heading to the Markdown file.
   * It generates a UML class diagram for the package using the Mermaid and images directories, and appends it to the Markdown file.
   * It iterates over each Java class in the package, appending class-specific information to the Markdown file.
   * For each method in the Java class, it appends a code listing, a brief description, a step-by-step description, and a sequence diagram to the Markdown file.
   * It writes the updated Markdown file to the output directory.
4. If the input directory does not exist or is not a directory, it throws an IllegalStateException.

Overall, the `genDesignDoc` method scans a directory for Java items, generates Markdown documentation for each package and class, and creates UML class diagrams and sequence diagrams for each method.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant List
    participant Map
    participant StringBuilder
    participant IOException
    participant StandardCharsets
    participant IllegalStateException
    participant Exception
    participant File_2
    participant File_3
    participant Files
    
    Note right of DocGenerator: A sequence diagram for the method genDesignDoc
    
    activate DocGenerator
    DocGenerator->>File: Create outputDir
    activate File
    File->>File_2: Create Parent Directory
    activate File_2
    File_2->>outputDir: Make Directory
    deactivate File_2
    deactivate File
    
    DocGenerator->>File: Create dir
    activate File
    File->>File_3: Get Canonical File
    activate File_3
    File_3-->>DocGenerator: dir
    deactivate File_3
    deactivate File
    
    alt Check if dir exists
        DocGenerator->>dir: Check if dir exists
        activate dir
        alt dir exists
            activate DocGenerator
            DocGenerator->>DocGenerator: generateAll
            Note right of DocGenerator: Calls generateAll method
            deactivate DocGenerator
        else
            activate IllegalStateException
            DocGenerator->>IllegalStateException: Throw IllegalStateException
            deactivate IllegalStateException
        end
        deactivate dir
    else
        activate IllegalStateException
        DocGenerator->>IllegalStateException: Throw IllegalStateException
        deactivate IllegalStateException
    end
    
    DocGenerator->>List: Scan directory
    activate List
    List-->>DocGenerator: javaItems
    deactivate List
    
    DocGenerator->>Map: Map package to class defs
    activate Map
    Map-->>DocGenerator: classNameByPackage
    deactivate Map
    
    DocGenerator->>classNameByPackage: Iterate entry set
    activate classNameByPackage
    classNameByPackage-->>DocGenerator: entry
    Note right of DocGenerator: Iterate classNameByPackage
    
    alt Check if markdown file exists
        activate File_3
        DocGenerator->>File_3: Create markdown file for package
        File_3->>outputDir: Output dir, markdownForPackage
        File_3-->>DocGenerator: markdownFileForPackage
        deactivate File_3
        alt Markdown file exists
            activate DocGenerator
            DocGenerator-->>return: Return
            deactivate DocGenerator
        else
            activate List
            DocGenerator->>List: Get class defs
            List-->>DocGenerator: classDefs
            deactivate List
            
            activate StringBuilder
            DocGenerator->>StringBuilder: Create markdown builder
            StringBuilder-->>DocGenerator: markdownBuilder
            deactivate StringBuilder
            
            alt Try generating UML class diagram
                activate StandardCharsets
                DocGenerator->>StandardCharsets: Get UTF-8 encoding
                StandardCharsets->>Files: Write markdown builder to file
                Files->>markdownFileForPackage: Write markdown builder to file
                markdownFileForPackage-->>DocGenerator: Return
                deactivate StandardCharsets
            else
                activate Exception
                DocGenerator->>Exception: Print stack trace
                deactivate Exception
            end

            
            alt Iterate java classes
                activate classNameByPackage
                classNameByPackage->>List: Create class stream
                List-->>classNameByPackage: Stream of java classes
                deactivate classNameByPackage
                Note right of DocGenerator: Iterate java classes
                
                activate StringBuilder
                DocGenerator->>StringBuilder: Append class name
                StringBuilder-->>DocGenerator: markdownBuilder
                deactivate StringBuilder
                
                activate StringBuilder
                DocGenerator->>StringBuilder: Append class details
                StringBuilder-->>DocGenerator: markdownBuilder
                deactivate StringBuilder
                
                alt Iterate java methods
                    activate List
                    DocGenerator->>List: Create method filter
                    List-->>DocGenerator: Stream of java methods
                    deactivate List
                    Note right of DocGenerator: Iterate java methods
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Append method code listing
                    StringBuilder-->>DocGenerator: markdownBuilder
                    deactivate StringBuilder
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Get brief method description
                    StringBuilder-->>DocGenerator: briefMethodDescription
                    deactivate StringBuilder
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Get step-by-step method description
                    StringBuilder-->>DocGenerator: stepByStep
                    deactivate StringBuilder
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Generate sequence diagram
                    StringBuilder-->>DocGenerator: sequenceDiagram
                    deactivate StringBuilder
                    Note right of DocGenerator: Calls sequenceDiagramGen method
                    
                    activate StringBuilder
                    DocGenerator->>StringBuilder: Append method description and sequence diagram
                    StringBuilder-->>DocGenerator: markdownBuilder
                    deactivate StringBuilder
                end
            end
            
            alt Try writing markdown file
                activate Files
                DocGenerator->>Files: Write markdown builder to file
                Files->>markdownFileForPackage: Write markdown builder to file
                markdownFileForPackage-->>DocGenerator: Return
                deactivate Files
            else
                activate RuntimeException
                DocGenerator->>RuntimeException: Throw RuntimeException
                deactivate RuntimeException
            end
        end
    end


```
### Method: sequenceDiagramGen
```java
private String sequenceDiagramGen(File mermaid, File images, JavaItem javaClass, JavaItem javaMethod, String stepByStep) {
    final String imageForMethod = javaMethod.getName().replace(".", "_") + ".png";
    final String mermaidSeqForMethod = javaMethod.getName().replace(".", "_") + ".mmd";
    StringBuilder markdownBuilder = new StringBuilder();
    File mermaidMethodFile = new File(mermaid, mermaidSeqForMethod);
    File pngMethodFile = new File(images, imageForMethod);
    if (useExistingMermaidIfFound) {
        if (mermaidMethodFile.exists()) {
            String mContent = FileUtils.readFile(mermaidMethodFile);
            if (!this.inlineMermaid) {
                markdownBuilder.append("\n![sequence diagram](./images/" + imageForMethod + ")\n\n");
            } else {
                markdownBuilder.append("\n```mermaid\n").append(mContent).append("\n```\n");
            }
            return markdownBuilder.toString();
        }
    }
    String baseMermaidInstruction = "You will create a sequence mermaid diagram for a given method. \n" + "Here's a concise guide for creating Mermaid sequence diagrams:\n" + "Start by defining the sequence diagram using the sequenceDiagram keyword." + "Don't use fully qualified class names instead put the package name in a title \n" + "Define participants using the participant keyword followed by the participant name.\n" + "Use arrows to represent messages between participants.\n" + "Use -> for synchronous messages.\n" + "Use --> for asynchronous messages.\n" + "Use ->> for response messages.\n" + "Use -->> for asynchronous response messages.\n" + "Use the appropriate syntax for each message.\n" + "Use the Note keyword to add notes to the diagram.\n" + "Use Note right of to add a note to the right of a participant.\n" + "Use Note left of to add a note to the left of a participant.\n" + "Use Note over to add a note over two or more participants.\n" + "Use the loop keyword to create loops in the diagram.\n" + "Use the alt and opt keywords to create alternative paths in the diagram.\n" + "Use the title keyword to add a title to the diagram.\n" + "Do not use fully qualified classnames (class name only) for the participants.\n" + "Here's an example of Mermaid code for a sequence diagram:\n" + "sequenceDiagram\n" + "    participant A\n" + "    participant B\n" + "    Note right of A: A note\n" + "    A->>B: Synchronous message\n" + "    B-->A: Asynchronous message\n" + "    B->>A: Response message\n" + "    A-->>B: Asynchronous response message\n" + "    Note left of B: Another note\n" + "    loop Loop example\n" + "        alt Alternative example\n" + "            A->>B: Option 1\n" + "        else Option 2\n" + "            break when the booking process fails\n" + "                API-->Consumer: show failure\n" + "            end\n" + "        end\n" + "        A->>B: Loop message\n" + "    end\n" + "    title Sequence diagram example\n" + "    B->A: A very long message that needs to be broken\n" + "\nAs an software engineer create a UML sequence diagram for ";
    String methodInstruction = String.format("%s this method %s for class %s \nBODY:\n %s \n", baseMermaidInstruction, javaMethod.getSimpleName(), javaClass.getName(), javaMethod.getBody());
    String result = generateSequence(imageForMethod, markdownBuilder, mermaidMethodFile, pngMethodFile, methodInstruction);
    //        if (isBlank(result)) {
    //            methodInstruction = String.format("%s this method %s for class %s \nBODY:\n %s \n",
    //                    baseMermaidInstruction, javaMethod.getSimpleName(), javaClass.getName(), stepByStep);
    //            result = generateSequence(imageForMethod, markdownBuilder, mermaidMethodFile, pngMethodFile, methodInstruction);
    //        }
    return result;
}
```

### sequenceDiagramGen Overview 

The `sequenceDiagramGen` method in the `DocGenerator` class generates a UML sequence diagram for a given method in a Java class. The method takes in several parameters such as the file locations for the mermaid diagram and the generated images, as well as the Java class and Java method for which the diagram is being generated. 

The method first checks if an existing mermaid diagram file exists for the given method. If it does, the method reads the file content and appends the appropriate markdown syntax to include the image in the generated documentation.

If no existing mermaid diagram file is found, the method generates a base instruction for creating a sequence diagram using the Mermaid syntax. It then generates the specific instruction for creating a diagram for the given method by combining the base instruction with the method's name, class name, and its body. The resulting instruction is passed to the `generateSequence` method, which generates the actual sequence diagram and returns the result.

The method also includes commented out code that suggests an alternative approach by using a separate step-by-step instruction provided as input, but it is currently not being used in the implementation.

### sequenceDiagramGen Step by Step  

The `sequenceDiagramGen` method in the `DocGenerator` class is used to generate a UML sequence diagram for a given method in a Java class. Here is a step-by-step description of what the method does:

1. It takes in several parameters: `mermaid` (directory to store mermaid files), `images` (directory to store generated images), `javaClass` (the Java class containing the method), `javaMethod` (the method for which the sequence diagram is generated), and `stepByStep` (a string representing step-by-step instructions).

2. It creates a file name for the mermaid sequence file and the corresponding image file based on the name of the java method.

3. It initializes a `StringBuilder` to store the markdown content.

4. It creates file objects for the mermaid sequence file and the image file.

5. If `useExistingMermaidIfFound` is set to true and the mermaid sequence file already exists, it reads the content of the file.

6. If `inlineMermaid` is set to false, it appends markdown syntax for displaying the generated image in the documentation.

7. If `inlineMermaid` is set to true, it appends markdown syntax for displaying the mermaid content inline in the documentation.

8. If the mermaid sequence file already exists, it returns the markdown content.

9. It creates a base instruction string for creating a mermaid sequence diagram and adds step-by-step instructions for creating the diagram.

10. It appends the method-specific instruction to the base instruction string, including the method name, class name, and method body.

11. It generates the sequence diagram by calling the `generateSequence` method, passing in the image file name, the markdown builder, the mermaid sequence file, the image file, and the method instruction.

12. Finally, it returns the generated markdown content.

Note: The commented code block is not executed in the current implementation.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant JavaItem
    participant StringBuilder
    participant String
    participant File
    participant JavaItem
    participant JavaItem
    participant String
    participant File
    participant File
    participant String

    DocGenerator->File: mermaid
    File->File: mermaidSeqForMethod
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: stepByStep
    File->String: imageForMethod
    File->String: mermaidSeqForMethod
    File->String: imageForMethod
    File->String: mermaidSeqForMethod
    File->String: imageForMethod
    File->String: baseMermaidInstruction
    File->String: methodInstruction
    File->String: result
    File->String: imageForMethod
    File->StringBuilder: markdownBuilder
    File->String: mermaidMethodFile
    File->File: mermaid
    File->File: pngMethodFile
    File->File: images
    File->String: imageForMethod
    File->String: mermaidSeqForMethod
    File->File: mermaid
    File->File: pngMethodFile
    File->String: imageForMethod
    File->StringBuilder: markdownBuilder
    File->File: mermaidMethodFile
    File->File: pngMethodFile
    File->String: methodInstruction
    File->String: result
    File->String: baseMermaidInstruction
    File->JavaItem: javaMethod
    File->StringBuilder: markdownBuilder
    File->File: mermaidMethodFile
    File->File: pngMethodFile
    File->String: methodInstruction
    File->String: result
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getName()
    File->JavaItem: methodInstruction
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getName()
    File->JavaItem: javaMethod.getBody()
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->String: stepByStep
    File->String: baseMermaidInstruction
    File->String: javaMethod.getSimpleName()
    File->JavaItem: javaClass
    File->JavaItem: javaMethod
    File->String: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getSimpleName()
    File->JavaItem: javaClass.getName()
    File->JavaItem: javaMethod
    File->JavaItem: javaMethod.getSimpleName()
    File->JavaItem: javaClass.getName()
    File->JavaItem: generateSequence
    File->String: imageForMethod
    File->StringBuilder: markdownBuilder
    File->File: mermaidMethodFile
    File->File: pngMethodFile
    File->String: methodInstruction

    Note right of DocGenerator: A note
    DocGenerator->>File: Synchronous message
    File-->DocGenerator: Asynchronous message
    File->>JavaItem: Response message
    JavaItem-->>File: Asynchronous response message
    Note left of JavaItem: Another note

    loop Loop example
        alt Alternative example
            DocGenerator->>File: Option 1
        else Option 2
            break when the booking process fails
                File-->JavaItem: show failure
            end
        end
        DocGenerator->>File: Loop message
    end

    title Sequence diagram example
    File->DocGenerator: A very long message that needs to be broken

```
### Method: generateSequence
```java
private String generateSequence(String imageForMethod, StringBuilder markdownBuilder, File mermaidMethodFile, File pngMethodFile, String methodInstruction) {
    try {
        String error = "";
        String mermaidContent = "";
        for (int i = 0; i < 2; i++) {
            mermaidContent = chat(methodInstruction + error, "output should be in mermaid format");
            if (mermaidContent == null || mermaidContent.isBlank()) {
                mermaidContent = "";
                continue;
            }
            mermaidContent = extractSequenceDiagram(mermaidContent);
            FileUtils.writeFile(mermaidMethodFile, mermaidContent);
            Result result = runMmdc(mermaidMethodFile, pngMethodFile);
            if (result.result != 0 || result.exception != null) {
                error = "\nThis mermaid that you generated has errors \n```mermaid\n" + mermaidContent + "\n```\n Can you fix the " + "mermaid syntax and try again and improve descriptions? " + "please label each line as in  System-->>searchNewsFunc should be System-->>searchNewsFunc: return." + "Also activate and deactivate each participant correctly \nerrors:\n " + result.errors + "\noutput:\n " + result.output;
            } else {
                break;
            }
        }
        if (pngMethodFile.exists()) {
            if (!this.inlineMermaid) {
                markdownBuilder.append("\n![sequence diagram](./images/" + imageForMethod + ")\n\n");
            } else {
                markdownBuilder.append("\n```mermaid\n").append(mermaidContent).append("\n```\n");
            }
            return markdownBuilder.toString();
        }
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
    return "";
}
```

### generateSequence Overview 

The `generateSequence` method in the `com.cloudurable.docgen.DocGenerator` class is responsible for generating a sequence diagram image using Mermaid syntax. 

Here's what the method does:

1. It takes several parameters: `imageForMethod` (used to name the generated image), `markdownBuilder` (a `StringBuilder` to build the markdown content), `mermaidMethodFile` and `pngMethodFile` (file objects to store the Mermaid and PNG files respectively), and `methodInstruction` (a string describing the method's purpose or instruction).

2. It contains a try-catch block to catch any exceptions that may occur during the execution of the method.

3. Inside the try block, a for loop is used to make two attempts to generate a valid Mermaid sequence diagram.

4. Within each iteration of the loop, the `chat` method is called to generate the Mermaid content based on the `methodInstruction` and any previous error messages.

5. If the `mermaidContent` is null or blank, the iteration continues to the next attempt.

6. If the `mermaidContent` is not null or blank, it is extracted as a sequence diagram using the `extractSequenceDiagram` method and written to the `mermaidMethodFile`.

7. The `runMmdc` method is then called to convert the Mermaid file to a PNG file. If the conversion is successful and the result contains no errors or exceptions, the loop is exited.

8. If the conversion fails or an exception occurs, an error message is constructed with the details of the errors and output, and the loop continues to the next attempt.

9. If a PNG file is generated, it is appended to the `markdownBuilder` either as an image link or as a code block depending on the value of the `inlineMermaid` variable.

10. Finally, the generated markdown content is returned as a string.

11. If any exceptions occur during the execution of the method, an empty string is returned.

### generateSequence Step by Step  

The `generateSequence` method is used to generate a sequence diagram for a specified method. It takes in various parameters including an image name, a `StringBuilder` for building the markdown content, files for storing the mermaid and png diagram, and a method instruction string.

The method follows the following steps:
1. Initialize variables for error message and mermaid content.
2. Loop for a maximum of 2 times:
     a. Call `chat` method with the method instruction and error message.
     b. If the returned mermaid content is null or blank, continue to the next iteration of the loop.
     c. Extract the sequence diagram from the mermaid content.
     d. Write the mermaid content to the mermaid file.
     e. Execute the `runMmdc` method to generate the png diagram.
     f. If there is an error in generating the diagram, update the error message with the mermaid syntax error and ask the user to fix it.
     g. If there are no errors, break out of the loop.
3. Check if the png diagram file exists:
     a. If not, return an empty string.
4. If the `inlineMermaid` flag is false, append the markdown syntax for displaying the sequence diagram image.
5. If the `inlineMermaid` flag is true, append the markdown syntax for displaying the mermaid content as code.
6. Return the finalized markdown content.

```mermaid
sequenceDiagram
    participant DocGenerator as "Doc Generator"
    participant FileUtils as "File Utils"
    participant Result as "Result"
    participant markdownBuilder as "Markdown Builder"
    participant System as "System"
    participant searchNewsFunc as "searchNewsFunc"

    Note right of DocGenerator: A note

    DocGenerator->>FileUtils: writeFile
    DocGenerator->>Result: runMmdc
    Result-->>DocGenerator: Result

    alt Mermaid content is blank
        DocGenerator->>DocGenerator: continue
    else Mermaid content is not blank
        FileUtils->>FileUtils: writeFile
        FileUtils-->>DocGenerator: File written
        Result->>Result: result != 0 or exception != null
        alt Result has errors or exception
            DocGenerator-->>DocGenerator: Add error message
            DocGenerator-->>DocGenerator: Retry
        else Result is successful
            Result-->>DocGenerator: Result
        end
    end

    alt pngMethodFile exists
        alt inlineMermaid is false
            DocGenerator->>markdownBuilder: append image
        else inlineMermaid is true
            DocGenerator->>markdownBuilder: append mermaidContent
        end
    else pngMethodFile does not exist
        Note over DocGenerator, FileUtils, Result: File does not exist
    end

    System-->>searchNewsFunc: return

    %% Descriptions
    participant DocGenerator as "Document Generator"
    participant FileUtils as "File Utils"
    participant Result as "Result"
    participant markdownBuilder as "Markdown Builder"
    participant System as "System"
    participant searchNewsFunc as "Search News Function"

    DocGenerator->>FileUtils: Write file using write-file function
    DocGenerator->>Result: Run Mmdc (Mermaid Compiler) using result function
    Note right of DocGenerator: Diagram generation
    Result-->>DocGenerator: Returns the result to DocGenerator

    alt Mermaid content is blank
        DocGenerator->>DocGenerator: Continue without generating diagram
    else Mermaid content is not blank
        FileUtils->>FileUtils: Write file using write-file function
        FileUtils-->>DocGenerator: File is written successfully
        Result->>Result: Check if result has errors or exceptions
        alt Result has errors or exception
            DocGenerator-->>DocGenerator: Add error message and retry
        else Result is successful
            Result-->>DocGenerator: Return the result
        end
    end

    alt pngMethodFile exists
        alt inlineMermaid is false
            DocGenerator->>markdownBuilder: Append the diagram as an image
        else inlineMermaid is true
            DocGenerator->>markdownBuilder: Append the mermaid content
        end
    else pngMethodFile does not exist
        Note over DocGenerator, FileUtils, Result: File does not exist
    end

    System-->>searchNewsFunc: Return from searchNewsFunc
```
### Method: briefDescriptionOfMethod
```java
private static String briefDescriptionOfMethod(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a brief description " + "of what this method does, method = %s (%s) which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody()), "output should be in markdown format");
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append(" Overview \n");
            markdownBuilder.append("\n").append(output).append("\n");
        }
        return markdownBuilder.toString();
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```

### briefDescriptionOfMethod Overview 

The `briefDescriptionOfMethod` method is a static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters: `javaClass` and `javaMethod`, both of type `JavaItem`.

This method is primarily used to create a brief description of a given method, based on its body. It uses a `StringBuilder` named `markdownBuilder` to store the generated Markdown content.

Within the method, it calls the `chat` method to generate a description of the method itself, providing information about the method name, class name, and body. This description is expected to be in Markdown format.

If an output is received from the `chat` method and is not blank, the method appends the output to the `markdownBuilder` with appropriate formatting and returns the final Markdown content.

In case of any exception, the method simply prints the stack trace and returns an empty string.

### briefDescriptionOfMethod Step by Step  

The `briefDescriptionOfMethod` method is a static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters, `javaClass` and `javaMethod`, both of type `JavaItem`.

The method first creates a `StringBuilder` named `markdownBuilder` to store the markdown formatted output. It then tries to execute the following code:

1. It creates a string named `output` by formatting a message with the values of `javaMethod.getSimpleName()`, `javaMethod.getName()`, `javaClass.getName()`, and `javaMethod.getBody()`. This message represents the information needed to create the brief description of the method.
2. It then calls the `chat` method with the `output` message and the string "output should be in markdown format" as arguments. The purpose of this method is not mentioned in the given code snippet.
3. If the `output` obtained from the `chat` method is not null and not blank, it appends a markdown heading for the method's name, followed by the `output` to the `markdownBuilder`.
4. Finally, it returns the markdown formatted string stored in the `markdownBuilder`.

If any exception occurs during the execution of the code, it is caught and its stack trace is printed, and an empty string is returned.

```mermaid
sequenceDiagram
    participant "User"
    participant "Software Engineer"
    participant "DocGenerator"

    User->Software Engineer: Request method briefDescriptionOfMethod
    Software Engineer->DocGenerator: Call method briefDescriptionOfMethod
    DocGenerator->JavaItem: Get JavaClass
    DocGenerator->JavaItem: Get JavaMethod
    Note right of DocGenerator: A note about getting JavaClass and JavaMethod
    DocGenerator->DocGenerator: Create StringBuilder
    DocGenerator->Software Engineer: Call method chat
    Note left of DocGenerator: A note about calling chat method
    Software Engineer->DocGenerator: Check output from chat method
    alt Output is not blank
        DocGenerator->DocGenerator: Append method overview to StringBuilder
    else Output is blank
        Note right of Software Engineer: A note about blank output
    end
    DocGenerator->Software Engineer: Return StringBuilder as markdown
    Software Engineer->User: Return markdown

    title UML Sequence Diagram for briefDescriptionOfMethod()
```
### Method: stepByStepMethodDescription
```java
private static String stepByStepMethodDescription(JavaItem javaClass, JavaItem javaMethod) {
    StringBuilder markdownBuilder = new StringBuilder();
    try {
        String output = chat(String.format("As an software engineer writing docs create a step by step but concise description " + "of this method %s which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n", javaMethod.getSimpleName(), javaClass.getName(), javaMethod.getBody()), "output should be in markdown format");
        if (output != null && !output.isBlank()) {
            markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append(" Step by Step  \n");
            markdownBuilder.append("\n").append(output).append("\n");
            return markdownBuilder.toString();
        } else {
            return "";
        }
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```

### stepByStepMethodDescription Overview 

The `stepByStepMethodDescription` method is a static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters: `javaClass` of type `JavaItem` and `javaMethod` of type `JavaItem`. 

The purpose of this method is to generate a step-by-step description in Markdown format for the given `javaMethod`, which is defined in the `javaClass`. It does this by creating a `markdownBuilder` StringBuilder and then invoking the `chat` method with the method's body as input. 

If the `output` generated by the `chat` method is not null or empty, the method appends a header and the `output` to the `markdownBuilder` and returns the final Markdown description. Otherwise, it returns an empty string.

If any exception occurs during the execution of the method, it will be caught, printed with the stack trace, and an empty string will be returned.

### stepByStepMethodDescription Step by Step  

The method `stepByStepMethodDescription` in the class `com.cloudurable.docgen.DocGenerator` generates a step-by-step description of a given method.

The method takes two parameters: `javaClass` and `javaMethod`, which are instances of the `JavaItem` class. 

The method begins by creating a `StringBuilder` called `markdownBuilder` to store the generated markdown description.

Inside a try-catch block, the method calls a chat method, passing a formatted string containing the name of the method and the name of the class, along with the method's body. It also includes an instruction to output the result in markdown format.

If the output from the chat method is not null and not empty, the method continues by appending a markdown header with the name of the method to the `markdownBuilder`. It then appends the output obtained from the chat method and returns the generated markdown using the `toString` method of the `markdownBuilder`.

If the output from the chat method is null or empty, the method returns an empty string.

If any exception occurs during the execution of the method, it will be caught, and an empty string will be returned after printing the stack trace.

```mermaid
sequenceDiagram
    title UML Sequence Diagram for stepByStepMethodDescription()
    participant DocGenerator
    participant JavaItem
    participant Exception
    participant StringBuilder
    participant String
    participant chat()
    participant output

    Note over DocGenerator: Create a Step by Step<br>Method Description

    DocGenerator->>StringBuilder: Create markdownBuilder<br>object
    Note right of DocGenerator: StringBuilder markdownBuilder = new StringBuilder() 

    DocGenerator->>chat(): Call chat() method<br>with formatted message<br>and target output
    Note right of DocGenerator: chat(String.format(message,<br>javaMethod, javaClass,<br>javaMethod.getBody()),"output should be<br>in markdown format")

    chat()->>output: Store the output<br>from the chat() method

    DocGenerator->>String: Check if output is not<br>null or blank
    Note right of DocGenerator: if(output != null && !output.isBlank())

    String-->DocGenerator: Return empty string<br>if output is null or blank
    Note left of DocGenerator: return ""

    DocGenerator->>StringBuilder: Append markdown<br>header to markdownBuilder<br>object
    Note right of DocGenerator: markdownBuilder.append("<br>### ").<br>append(javaMethod.getSimpleName()).<br>append(" Step by Step<br>")
    
    DocGenerator->>StringBuilder: Append output<br>to markdownBuilder<br>object
    Note right of DocGenerator: markdownBuilder.append("<br>").<br>append(output).<br>append("<br>")

    StringBuilder-->DocGenerator: Return markdown<br>description from<br>markdownBuilder object
    Note left of DocGenerator: return markdownBuilder.toString()

    alt Exception occurs
        DocGenerator->>Exception: Handle the exception<br>by printing the stack trace
        Note left of DocGenerator: e.printStackTrace()
        
        Exception-->DocGenerator: Return empty string
        Note right of DocGenerator: return ""
    end
```
### Method: mapPackageToClassDefs
```java
private static Map<String, List<String>> mapPackageToClassDefs(List<JavaItem> javaItems) {
    Map<String, List<String>> classNameByPackage = new HashMap<>();
    javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.CLASS || javaItem.getType() == JavaItemType.INTERFACE).filter(javaItem -> javaItem.getParent() == null).filter(javaItem -> !javaItem.getSimpleName().endsWith("Test")).filter(javaItem -> !javaItem.getSimpleName().endsWith("Tests")).filter(javaItem -> !javaItem.getSimpleName().endsWith("TestBase")).forEach(javaItem -> {
        String fullyQualifiedName = javaItem.getName();
        System.out.println(javaItem.getSimpleName());
        int lastDotIndex = fullyQualifiedName.lastIndexOf('.');
        String packageName = fullyQualifiedName.substring(0, lastDotIndex);
        List<String> classDefs = classNameByPackage.getOrDefault(packageName, new ArrayList<>());
        classDefs.add(javaItem.getDefinition() + "\n\t" + String.join("\n\t", javaItems.stream().filter(field -> field.getType() == JavaItemType.FIELD).filter(field -> field.getParent() == javaItem).map(field -> {
            String definition = field.getDefinition();
            int index = definition.indexOf('=');
            if (index == -1) {
                return definition;
            } else {
                return definition.substring(0, index);
            }
        }).collect(Collectors.toList()).toArray(new String[0])));
        classNameByPackage.put(packageName, classDefs);
    });
    return classNameByPackage;
}
```

### mapPackageToClassDefs Overview 

The `mapPackageToClassDefs` method in the `com.cloudurable.docgen.DocGenerator` class takes a list of `JavaItem` objects as input and returns a `Map` that maps package names to a list of class definitions.

The method uses a stream to filter the `javaItems` list based on certain conditions. It filters out `JavaItem` objects that are of type `CLASS` or `INTERFACE` and have no parent. It also filters out items whose simple names end with "Test", "Tests", or "TestBase".

For each filtered `JavaItem`, the method extracts its fully qualified name and determines the package name by taking the substring before the last dot. It then retrieves the list of class definitions associated with that package name from the `classNameByPackage` map. If the list doesn't exist, it creates a new empty list.

The method then adds the class definition of the current item, along with the definitions of any fields that belong to the class, to the list. The field definitions are obtained by filtering the `javaItems` list for fields that have the current `JavaItem` as their parent. If a field definition includes an assignment operator "=", only the part before the operator is added to the list.

Finally, the updated list of class definitions is added to the `classNameByPackage` map, with the package name as the key.

After processing all the `JavaItem` objects, the method returns the `classNameByPackage` map.

Overall, the `mapPackageToClassDefs` method extracts information about package names and class definitions from a list of `JavaItem` objects, organizing them in a map based on package names.

### mapPackageToClassDefs Step by Step  

The `mapPackageToClassDefs` method defined in the `com.cloudurable.docgen.DocGenerator` class takes a list of `JavaItem` objects as input. It returns a `Map` that maps package names to a list of class definitions.

Here is a step-by-step explanation of what the method does:

1. Initializes an empty `Map` called `classNameByPackage` to store the mapping of package names to class definitions.
2. Uses a `stream` to iterate through each `JavaItem` object in the `javaItems` list.
3. Filters the `JavaItem` objects based on the criteria specified in the subsequent filter operations:
   a. Filters the `JavaItem` objects to include only those that are either of type `CLASS` or `INTERFACE`.
   b. Filters the `JavaItem` objects to include only those that have no parent (i.e., top-level classes or interfaces).
   c. Filters the `JavaItem` objects to exclude those whose simple name ends with "Test", "Tests", or "TestBase".
4. For each filtered `JavaItem` object, performs the following operations:
   a. Obtains the fully qualified name of the `JavaItem`.
   b. Prints the simple name of the `JavaItem` object.
   c. Extracts the package name from the fully qualified name by finding the last occurrence of a dot and taking a substring.
   d. Retrieves the current list of class definitions for the package name from the `classNameByPackage` map. If there is no such list, creates an empty list.
   e. Adds the current `JavaItem`'s definition along with the definitions of its fields (if they are of type `FIELD` and have the current `JavaItem` as their parent) to the class definitions list.
   f. Updates the `classNameByPackage` map with the updated list of class definitions for the package name.
5. Returns the `classNameByPackage` map.

The method essentially groups the class definitions in the `javaItems` list by their package names, excluding certain classes based on their names, and returns the resulting map.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - mapPackageToClassDefs

    participant DG as DocGenerator


    DG->>DG: mapPackageToClassDefs(javaItems)
    Note over DG: Creates a Map of package names and class definitions

    activate DG

    DG->>DG: Create an empty map classNameByPackage
    DG-->>DG: Returns an empty map

    loop For each javaItem in javaItems
        DG->>DG: Filter by type (Class or Interface)
        DG->>DG: Filter by parent (is null)
        DG->>DG: Filter by names (not ending with Test, Tests, or TestBase)
        DG->>DG: For each matching javaItem
            DG->>DG: Get fully qualified name
            DG->>DG: Get last dot index in name
            DG->>DG: Get package name from name

            Note over DG: Create a list of class definitions for the package

            DG->>DG: Get class definitions for the package
            DG-->>DG: Returns the class definitions (or an empty list)

            loop For each field in javaItem
                DG->>DG: Filter fields by type (Field)
                DG->>DG: Filter fields by parent (javaItem)

                loop For each matching field
                    DG->>DG: Get field definition
                    DG->>DG: Get index of '=' in definition
                    DG->>DG: If index is -1, return the definition as is
                    DG->>DG: If index is not -1, return substring till index
                    DG-->>DG: Returns the field definition
                end
            end

            DG->>DG: Join field definitions
            DG-->>DG: Returns the joined field definitions

            DG->>DG: Add class definition to the list
            DG-->>DG: Adds the class definition to the list
    end

    DG-->>DG: Returns classNameByPackage

    deactivate DG

```
### Method: generateAll
```java
private static void generateAll(File outputDir) throws IOException {
    String all = Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md"))).map(file -> {
        try {
            return Files.readString(file.toPath()) + "\n";
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }).collect(Collectors.joining());
    Files.write(new File(outputDir, "all.md").toPath(), all.getBytes(StandardCharsets.UTF_8));
}
```

### generateAll Overview 

The `generateAll` method in the `DocGenerator` class takes a `File` parameter `outputDir` that represents the directory where the generated Markdown files will be outputted. 

This method reads all the Markdown files (with `.md` extension) from the `outputDir` directory. It then concatenates the contents of all these files into a single `String`, using the `Files.readString` method to read the contents of each file. 

The concatenated `String` is then written to a file named "all.md" in the `outputDir` directory, using the `Files.write` method.

Essentially, this method aims to generate a single Markdown file named "all.md" that contains the contents of all the individual Markdown files present in the `outputDir` directory.

### generateAll Step by Step  

The `generateAll` method in the `DocGenerator` class takes a `File` called `outputDir` as input and generates a single Markdown file containing the contents of all the `.md` files in the specified directory.

Here are the steps involved in the `generateAll` method:

1. It starts by initializing an empty string called `all`.
2. It uses the `listFiles` method on the `outputDir` object to get an array of all the files in the directory. The lambda expression `(dir1, name) -> name.endsWith(".md")` is used as a filter to only include files that have the `.md` extension.
3. It then streams the filtered array of files and performs the following operations for each file:
   - It reads the contents of the file using the `readString` method from the `Files` class and converts it to a String.
   - It appends a new line character to the end of the contents of the file.
   - It returns the resulting string.
   - If any exception occurs during the process, it throws a `RuntimeException` with the original exception as the cause.
4. The resulting strings from each file are collected using the `collect` method with `Collectors.joining()` as the collector. This concatenates all the strings into a single string, `all`.
5. Finally, it writes the `all` string to a new file called "all.md" in the specified `outputDir` using the `write` method from the `Files` class. The string is encoded using UTF-8.

This method effectively combines the contents of all the `.md` files in the `outputDir` directory into a single file called "all.md".

```mermaid
sequenceDiagram
    title UML Sequence Diagram for generateAll method
    
    participant DocGenerator
    participant outputDir
    participant Arrays
    participant File
    participant Files
    participant RuntimeException
    participant StandardCharsets
    
    Note over DocGenerator: Start generateAll
    
    DocGenerator->outputDir: generateAll(outputDir)
    
    Note over DocGenerator: Read files with .md extension
    
    outputDir->Arrays: listFiles((dir1, name) -\> name.endsWith(".md"))
    Arrays-->>outputDir: fileList
    
    Note over DocGenerator: Concatenate file contents
    
    loop for each file in fileList
        outputDir->File: file.toPath()
        File-->>outputDir: filePath
        outputDir->Files: readString(filePath)
        Files-->>outputDir: fileContents
        outputDir->DocGenerator: return fileContents
    end
    
    Note over DocGenerator: Join file contents
    
    DocGenerator->outputDir: collect(joining())
    outputDir-->>DocGenerator: allFileContents
    
    Note over DocGenerator: Write concatenated file contents
    
    DocGenerator->Files: write(file.toPath(), allFileContents.getBytes(StandardCharsets.UTF_8))
    
    Note over DocGenerator: End generateAll
```
### Method: generateAllImprovements
```java
private static void generateAllImprovements(File outputDir) throws IOException {
    String all = Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md"))).map(file -> {
        try {
            return Files.readString(file.toPath()) + "\n";
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }).collect(Collectors.joining());
    Files.write(new File(outputDir, "all-improve.md").toPath(), all.getBytes(StandardCharsets.UTF_8));
}
```

### generateAllImprovements Overview 

The method `generateAllImprovements` in class `com.cloudurable.docgen.DocGenerator` is responsible for consolidating all markdown files (.md) found in the specified `outputDir` directory into a single file named "all-improve.md". 

To achieve this, the method starts by retrieving all files in `outputDir` whose names end with ".md". It then reads the content of each markdown file, concatenates them with a line break between each file's content, and stores the result in the `all` string variable. 

Finally, the method writes the content of the `all` string to a new file named "all-improve.md" in the `outputDir` directory.

### generateAllImprovements Step by Step  

The `generateAllImprovements` method is defined in the `com.cloudurable.docgen.DocGenerator` class and takes a `File` object `outputDir` as a parameter. It's purpose is to generate a single markdown file that contains the content of all the markdown files with a ".md" extension present in the specified `outputDir` directory.

Here is a step-by-step breakdown of how the method works:

1. The method starts by creating a `String` variable `all` and assigns it the value of `Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md")))`.

2. The `outputDir.listFiles()` method returns an array of `File` objects representing the files in the specified directory. In this case, a lambda expression `(dir1, name) -> name.endsWith(".md")` is used as a filter to only include files with the ".md" extension.

3. The `Arrays.stream()` method converts the array of `File` objects into a `Stream<File>`.

4. The `map()` operation is then applied to the `Stream<File>`. Within the lambda expression, `Files.readString(file.toPath())` is used to read the content of each file into a `String` variable. The `file.toPath()` method converts the `File` object to a `Path` object.

5. If an `IOException` occurs during the reading of a file, a `RuntimeException` is thrown.

6. The `map()` operation transforms the `Stream<File>` into a `Stream<String>` containing the content of each file.

7. The `collect()` terminal operation combines all the `String` elements of the `Stream<String>` into a single `String`, using the `Collectors.joining()` method. The `joining()` method concatenates the strings with a line separator.

8. The `Files.write()` method is then called to write the content of the `all` variable to a new file named "all-improve.md" in the specified `outputDir` directory. The `getBytes()` method is used to convert the `String` into bytes using the UTF-8 character encoding.

By the end of the method execution, a new file named "all-improve.md" is created in the `outputDir` directory, containing the concatenated content of all the markdown files with a ".md" extension present in the directory.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant Arrays
    participant Files
    participant RuntimeException
    participant Collectors
    participant StandardCharsets

    Note left of DocGenerator: com.cloudurable.docgen.DocGenerator

    DocGenerator->File: outputDir
    File-->>DocGenerator: outputDir

    DocGenerator->Arrays: outputDir.listFiles(...)
    Arrays-->>DocGenerator: files

    loop For each File
        DocGenerator->Files: file.toPath()
        Files-->>DocGenerator: fileContent

        DocGenerator->RuntimeException: throw new RuntimeException()
        RuntimeException-->>DocGenerator: e

        DocGenerator->DocGenerator: Collect file content
    end

    DocGenerator->Files: write(new File(outputDir, "all-improve.md").toPath(), all.getBytes(StandardCharsets.UTF_8))

    Files-->>DocGenerator: success message

    Note over DocGenerator, Files: Handle success

    Note over DocGenerator: generateAllImprovements method completed successfully.
```
### Method: generateJavaDocAll
```java
private static void generateJavaDocAll(File outputDir) throws IOException {
    String all = Arrays.stream(outputDir.listFiles((dir1, name) -> name.endsWith(".md"))).map(file -> {
        try {
            return Files.readString(file.toPath()) + "\n";
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }).collect(Collectors.joining());
    Files.write(new File(outputDir, "all-javadoc.md").toPath(), all.getBytes(StandardCharsets.UTF_8));
}
```

### generateJavaDocAll Overview 

The `generateJavaDocAll` method in the `DocGenerator` class generates a single Markdown file containing the content of all the `.md` files found in a given directory. 

First, it searches for all files in the `outputDir` directory that end with the extension `.md`. It then reads the content of each file using the `Files.readString()` method and concatenates them into a single string variable called `all`. Each file's content is separated by a new line character. 

Finally, the `all` string is written to a new file named `all-javadoc.md` in the `outputDir` directory using the `Files.write()` method. The file is encoded in UTF-8.

### generateJavaDocAll Step by Step  

The `generateJavaDocAll` method is defined in the `com.cloudurable.docgen.DocGenerator` class. It takes a `File` parameter called `outputDir` which represents the output directory where the JavaDoc files will be generated.

1. Firstly, the method uses the `outputDir.listFiles` method to get a list of all files in the `outputDir` directory that end with the extension ".md". The `dir1` and `name` parameters of the lambda function are used to filter the files based on their names.

2. The `.map` function is then applied to each file in the list. Inside the lambda function, it reads the content of each file using `Files.readString(file.toPath())` and appends a newline character at the end of the content. The resulting strings are collected into a stream.

3. The collected strings are then concatenated using the `Collectors.joining()` function, which joins the strings together into a single string, where each original string is separated by an empty string.

4. Finally, the resulting string is written to a new file called "all-javadoc.md" in the `outputDir` directory using the `Files.write` method. The content of the string is converted to bytes using the UTF-8 character encoding.

Overall, the `generateJavaDocAll` method reads the content of all JavaDoc files in the specified output directory, concatenates them into a single string, and writes the result to a new file called "all-javadoc.md" in the same output directory.

```mermaid
sequenceDiagram
    title generateJavaDocAll for com.cloudurable.docgen.DocGenerator

    participant   DG as DocGenerator
    participant   F as File
    participant   A as Arrays
    participant  FI as Files
    participant  SC as StandardCharsets
    participant  IOE as IOException
    participant  RE as RuntimeException

    Note right of DG: A note

    DG->>F: listFiles((dir1, name))
    Note right of F: Filter .md files
    loop For each file
        F-->>A: Stream(file)
        A-->>FI: readString(file.toPath())
        Note left of FI: Read file content
        FI->>DG: Return file content
        DG->>SC: UTF_8
        DG->>FI: write(File, content)
        Note left of FI: Write content to file
    end
    DG->>F: Join file contents
    F->>DG: Joined content
    DG->>FI: write(File, all)
    Note right of FI: Write all content
    FI->>DG: Return all content
    DG-->>IOE: IOException
    RE-->>IOE: Rethrow exception

```
### Method: generateMissingJavaDoc
```java
public void generateMissingJavaDoc() throws IOException {
    File outputDir = new File(new File(outputFile).getParentFile(), "javadoc");
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateJavaDocAll(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-javadoc.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# ").append(packageName).append("\n");
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                var classJavadocTmp = javaClass.getJavadoc();
                if (classJavadocTmp == null || classJavadocTmp.isBlank()) {
                    classJavadocTmp = generateJavaDocForClass(javaItems, markdownBuilder, javaClass, classJavadocTmp);
                }
                final var classJavaDoc = classJavadocTmp;
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    generateMethodJavaDoc(markdownBuilder, javaClass, classJavaDoc, javaMethod);
                });
            });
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

### generateMissingJavaDoc Overview 

The `generateMissingJavaDoc` method, defined in the `com.cloudurable.docgen.DocGenerator` class, is responsible for generating missing JavaDoc documentation for classes and methods in a specified input directory. 

Here's a breakdown of what the method does based on its body:

1. It creates an output directory called "javadoc" next to the specified output file.
2. It checks if the specified input directory exists and is a directory.
3. If the input directory is valid, it proceeds with the following steps:
   - Calls the `generateJavaDocAll` method to generate JavaDoc for all classes in the input directory and saves them in the output directory.
   - Scans the input directory using the `scanDirectory` method to get a list of `JavaItem` objects representing classes and methods.
   - Maps the scanned `JavaItem` objects to their respective packages using the `mapPackageToClassDefs` method.
   - For each package, it performs the following actions:
     - Checks if a corresponding Markdown file already exists for the package. If it does, it skips the package and moves to the next one.
     - Creates a Markdown file for the package using the package name.
     - Appends the package name as a header in the Markdown file.
     - Iterates over the classes in the package and checks if each class has a non-blank JavaDoc. If it doesn't, it generates JavaDoc for the class using the `generateJavaDocForClass` method.
     - For each class, it creates a method filter using the `createMethodFilter` method.
     - Iterates over the methods in the class and generates JavaDoc for each method using the `generateMethodJavaDoc` method.
     - Writes the generated Markdown content to the file for the package.
4. If the input directory is not valid, it throws an `IllegalStateException` with a formatted error message.

In summary, the `generateMissingJavaDoc` method generates missing JavaDoc documentation for classes and methods in the specified input directory, creates the corresponding Markdown files, and writes the generated documentation to those files.

### generateMissingJavaDoc Step by Step  

The `generateMissingJavaDoc` method in class `com.cloudurable.docgen.DocGenerator` is used to generate missing JavaDoc for classes and methods in a given input directory.

Here's a step-by-step explanation of what this method does based on its body:

1. It first creates an output directory called "javadoc" in the same location as the specified `outputFile` parameter.
2. It then creates a `File` object for the specified `inputDirectoryPath` and checks if it exists and is a directory.
3. If the directory exists, it proceeds with the following steps:
   a. It calls the `generateJavaDocAll` method to generate JavaDoc for all classes and methods in the `outputDir`.
   b. It scans the specified directory using the `scanDirectory` method to get a list of `JavaItem` objects.
   c. It maps the `JavaItem` objects to a map of class names grouped by package using the `mapPackageToClassDefs` method.
   d. It iterates over the entries in the `classNameByPackage` map using a stream.
   e. For each entry, it retrieves the package name and generates a Markdown file name for the package.
   f. If the Markdown file for the package already exists, it skips the generation process for that package.
   g. Otherwise, it creates a `StringBuilder` object to build the Markdown content and appends the package name as a header.
   h. It then creates a stream of classes from the `javaItems` list that belong to the current package name.
   i. For each class, it checks if its JavaDoc is missing or blank, and if so, generates JavaDoc for the class using the `generateJavaDocForClass` method.
   j. It then creates a stream of methods for the current class using the `createMethodFilter` method.
   k. For each method, it generates JavaDoc using the `generateMethodJavaDoc` method and appends it to the `markdownBuilder`.
   l. After processing all classes and methods, it writes the generated Markdown content to the corresponding Markdown file for the package.
4. If the specified directory does not exist or is not a directory, it throws an `IllegalStateException`.

That's a concise description of what the `generateMissingJavaDoc` method does based on its body.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant FileOutputDir
    participant FileOutputDirParent
    participant FileParentDir
    participant List
    participant JavaItem
    participant FileOutputDirMarkdown
    participant Files
    participant StandardCharsets
    participant IOException
    participant StringBuilder
    participant FileOutputDirToPath
    
    Note left of DocGenerator: generateMissingJavaDoc()
    DocGenerator->>File: create instance
    FileOutputDir->>FileOutputDirParent: get parent directory
    FileParentDir->>File: get canonical file
    File->>File: check if exists
    File->>File: check if directory
    FileOutputDir-->File: create directory
    Note right of FileOutputDir: Create output directory
    FileParentDirToPath-->File: check if exists or is directory
    FileParentDirToPath-->File: check if exists or is directory
    FileParentDirToPath-->File: check if exists or is directory
    Note left of FileParentDir: Check directory existence
    DocGenerator->>FileOutputDir: create directory
    DocGenerator->>List: scan directory
    List->>JavaItem: add java item
    List->>JavaItem: add java item
    List->>JavaItem: add java item
    Note left of List: Scan directory
    JavaItem->>List: create list
    JavaItem->>JavaItem: get class definitions
    Note left of JavaItem: Get class definitions
    DocGenerator-->>JavaItem: map package to class definitions
    JavaItem->>JavaItem: add entry
    JavaItem->>JavaItem: add entry
    JavaItem->>FileOutputDirMarkdown: get markdown file for package
    FileOutputDirMarkdown->>File: check if exists
    File->>DocGenerator: return if file exists
    FileOutputDirMarkdown->>File: check if exists
    FileOutputDirMarkdown->>File: check if exists
    DocGenerator->>StringBuilder: create markdown builder
    StringBuilder-->StringBuilder: append package name
    StringBuilder-->StringBuilder: append markdown
    StringBuilder-->StringBuilder: append class javadoc
    StringBuilder-->StringBuilder: append method javadoc
    Note right of StringBuilder: Create markdown for package
    DocGenerator->>Files: write markdown file
    Files-->Files: write markdown file
    Files-->IOException: handle exception
    IOException-->RuntimeException: throw exception
    DocGenerator-->IllegalStateException: throw exception
```
### Method: generateMethodJavaDoc
```java
private static void generateMethodJavaDoc(StringBuilder markdownBuilder, JavaItem javaClass, String classJavaDoc, JavaItem javaMethod) {
    if (javaMethod.getJavadoc() == null || javaMethod.getJavadoc().isBlank()) {
        markdownBuilder.append("## METHOD JAVADOC " + javaMethod.getDefinition()).append("\n");
        try {
            String output = chat(String.format("As an software engineer add a Java Docs for this method  " + " method = %s (%s) which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n CLASS JAVADOC: %s \n", javaMethod.getSimpleName(), javaMethod.getName(), javaClass.getName(), javaMethod.getBody(), classJavaDoc), "output should be in JavaDoc format");
            if (output != null && !output.isBlank()) {
                markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append("\n\n");
                markdownBuilder.append("\n```java\n").append(output).append("\n```\n");
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

### generateMethodJavaDoc Overview 

The `generateMethodJavaDoc` method is a static method defined in the `DocGenerator` class. It takes in several parameters, including a `StringBuilder` to build the markdown output, a `JavaItem` representing the class being documented, a string representing the class-level javadoc, and a `JavaItem` representing the method being documented.

The method first checks if the `javaMethod` has a javadoc defined. If not, it appends a markdown header indicating that javadoc is missing for the method. It then attempts to generate the javadoc by calling a `chat` method with a formatted string describing the method and its body.

If the `chat` method returns non-null and non-blank output, the method appends a markdown header for the method name and wraps the output in a code block.

If an exception occurs during the process, it prints the stack trace.

Overall, the `generateMethodJavaDoc` method handles the generation of javadoc for a specific method, taking into account whether the method already has javadoc defined or not.

### generateMethodJavaDoc Step by Step  

The `generateMethodJavaDoc` method is a private static method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes in several parameters: `markdownBuilder` (a StringBuilder object for building markdown content), `javaClass` (a JavaItem object representing a Java class), `classJavaDoc` (a String representing the JavaDoc for the class), and `javaMethod` (a JavaItem object representing a Java method).

The purpose of this method is to generate JavaDoc for a method if it doesn't already have one. It checks if the JavaMethod object's `javadoc` field is null or blank. If it is, then it appends a heading for the method's JavaDoc to the `markdownBuilder`. It then uses the `chat` method to prompt the developer to add JavaDoc for the method based on its body and class JavaDoc. The developer is asked to describe what the method is doing based on its body, which is provided in the prompt. The prompt also includes the method's name, class name, and class JavaDoc.

If the developer provides a non-null and non-blank response, the method appends a subheading for the method's name to the `markdownBuilder`, followed by a code block containing the generated JavaDoc (contained in the `output` variable).

If an exception occurs during the process, it is caught and printed to the console.

This method assumes that there is a `chat` method available for generating user prompts and collecting responses.

```mermaid
sequenceDiagram
    title UML Sequence Diagram for generateMethodJavaDoc method

    participant DocGenerator
    participant JavaItem
    participant StringBuilder
    participant Exception

    Note over DocGenerator: Define generateMethodJavaDoc method

    DocGenerator->JavaItem: Call generateMethodJavaDoc method
    alt javaMethod.getJavadoc isBlank
        StringBuilder->StringBuilder.append: Append Method JavaDoc heading to the markdownBuilder
        Note right of DocGenerator: Call chat method
        DocGenerator->>Exception: Handle Exception
    else
        StringBuilder->StringBuilder.append: Append Method JavaDoc heading to the markdownBuilder
        Note right of DocGenerator: Call chat method
        alt output isNotBlank
            StringBuilder->StringBuilder.append: Append Method heading to the markdownBuilder
            StringBuilder->StringBuilder.append: Append Java code block to the markdownBuilder
        else
            Note right of DocGenerator: Handle Exception
            DocGenerator->>Exception: Handle Exception
        end
    end
```
### Method: createMethodFilter
```java
private static Stream<JavaItem> createMethodFilter(List<JavaItem> javaItems, JavaItem javaClass) {
    return javaItems.stream().filter(javaItem -> javaItem.getType() == JavaItemType.METHOD).filter(javaMethod -> javaMethod.getParent().equals(javaClass)).filter(javaMethod -> {
        if (javaMethod.getDefinition().contains("public static")) {
            return true;
        }
        return !javaMethod.getSimpleName().startsWith("get");
    }).filter(javaMethod -> !javaMethod.getSimpleName().startsWith("set")).filter(javaMethod -> !javaMethod.getSimpleName().equals("toString")).filter(javaMethod -> !javaMethod.getSimpleName().equals("hashCode")).filter(javaMethod -> !javaMethod.getSimpleName().equals("equals")).filter(javaMethod -> !javaMethod.getSimpleName().equals("builder")).filter(javaMethod -> javaMethod.getBody().lines().count() > 5);
}
```

### createMethodFilter Overview 

The `createMethodFilter` method in the `com.cloudurable.docgen.DocGenerator` class is used to filter a list of `JavaItem` objects and return a filtered stream of `JavaItem` objects that represent methods. 

The method takes two parameters: `javaItems`, which is a list of `JavaItem` objects, and `javaClass`, which is a `JavaItem` object representing a specific Java class.

The method uses the `javaItems.stream()` method to convert the list into a stream of `JavaItem` objects. It then applies a series of filters using the `filter()` method on the stream. 

The first filter checks if the `JavaItem` object represents a method by comparing its `getType()` to `JavaItemType.METHOD`.

The second filter checks if the parent of the `JavaItem` object is equal to the `javaClass` object. This ensures that the method belongs to the specific class we are interested in.

The subsequent filters filter out methods based on certain conditions. These conditions include checking if the method definition contains the string "public static", if the method name does not start with "get", if the method name does not start with "set", and if the method name is not equal to "toString", "hashCode", "equals", or "builder". 

The final filter checks if the number of lines in the method body is greater than 5, using the `javaMethod.getBody().lines().count() > 5` expression.

Overall, the `createMethodFilter` method is responsible for filtering a list of `JavaItem` objects based on certain criteria related to methods and returning a stream of filtered `JavaItem` objects.

### createMethodFilter Step by Step  

The `createMethodFilter` method in the `DocGenerator` class is used to filter a list of `JavaItem` objects based on certain conditions. Here is a step-by-step description of what it does:

1. Takes in two parameters: `javaItems`, a list of `JavaItem` objects, and `javaClass`, a single `JavaItem` object representing a Java class.

2. Converts the `javaItems` list into a stream using the `stream()` method.

3. Filters the stream using several conditions:
   - Only includes `JavaItem` objects of type "METHOD" (`javaItem.getType() == JavaItemType.METHOD`).
   - Only includes `JavaItem` objects whose parent is equal to `javaClass` (`javaMethod.getParent().equals(javaClass)`).
   - Excludes `JavaItem` objects whose definition contains the string "public static".
   - Excludes `JavaItem` objects whose simple name starts with "get".
   - Excludes `JavaItem` objects whose simple name starts with "set".
   - Excludes `JavaItem` objects whose simple name is equal to "toString".
   - Excludes `JavaItem` objects whose simple name is equal to "hashCode".
   - Excludes `JavaItem` objects whose simple name is equal to "equals".
   - Excludes `JavaItem` objects whose simple name is equal to "builder".
   - Only includes `JavaItem` objects whose body contains more than 5 lines (`javaMethod.getBody().lines().count() > 5`).

4. Returns the filtered stream of `JavaItem` objects as the method's result.

Note: The method returns a stream, which can be further processed or collected into a different data structure if needed.

```mermaid
sequenceDiagram
    title UML Sequence Diagram: createMethodFilter(com.cloudurable.docgen.DocGenerator)

    participant javaItems
    participant javaClass
    participant javaItem
    participant javaMethod

    javaItems->>javaItems: List<JavaItem>
    javaClass->>javaClass: JavaItem
    javaItem->>javaItem: JavaItem
    javaMethod->>javaMethod: JavaMethod

    rect rgb(192, 255, 192)
        loop For each JavaItem in javaItems
            javaItem-->>javaItem: JavaItem.getType() == JavaItemType.METHOD
            javaMethod-->>javaItem: JavaItem.getParent().equals(javaClass)
            javaItem-->>javaMethod: filter
        end
    end

    javaItems-->>javaItems: Stream<JavaItem>
    javaMethod-->>javaMethod: javaMethod.getDefinition().contains("public static")

    alt Check javaMethod.getSimpleName()
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().startsWith("get")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().startsWith("set")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("toString")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("hashCode")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("equals")
        javaMethod-->>javaMethod: !javaMethod.getSimpleName().equals("builder")
    else
        javaMethod-->>javaMethod: break when booking process fails
        javaMethod-->>javaMethod: API-->Consumer: show failure
    end

    javaMethod->>javaMethod: javaMethod.getBody().lines().count() > 5

    javaMethod-->>javaItems: Filtered Stream<JavaItem>
```
### Method: generateJavaDocForClass
```java
private String generateJavaDocForClass(List<JavaItem> javaItems, StringBuilder markdownBuilder, JavaItem javaClass, String classJavadocTmp) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    markdownBuilder.append("## CLASS JAVADOCS " + javaClass.getSimpleName()).append("\n\n");
    markdownBuilder.append("\n**" + javaClass.getName()).append("**\n");
    try {
        final var directive = String.format("As an software engineer write the missing Java Docs for this class" + "\nDEFINITION:\n %s \n" + "\nMETHODS:\n%s\nFIELDS:\n%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields);
        classJavadocTmp = chat(directive, "output should be in JavaDoc format");
        markdownBuilder.append("\n\n```java\n").append(classJavadocTmp).append("\n```\n\n");
    } catch (Exception e) {
        e.printStackTrace();
    }
    return classJavadocTmp;
}
```

### generateJavaDocForClass Overview 

The `generateJavaDocForClass` method in the `DocGenerator` class is responsible for generating JavaDoc documentation for a given class. It takes a list of `JavaItem` objects, a `StringBuilder` for constructing the markdown output, the `javaClass` that needs documentation, and a temporary string for storing the generated JavaDoc.

First, it obtains the methods and fields of the `javaClass` by calling the `getJavaMethodsForClass` and `getFieldsForClass` methods.

Then, it appends a header to the `markdownBuilder` to indicate that this section is for the class JavaDocs.

Next, it constructs a directive string by formatting the class definition, JavaDoc, methods, and fields. This directive is the message sent to a chatbot called `chat`, which returns the output in JavaDoc format. The generated JavaDoc is stored in the `classJavadocTmp` string.

Finally, it appends the generated JavaDoc to the `markdownBuilder` and returns the `classJavadocTmp` string.

### generateJavaDocForClass Step by Step  

The `generateJavaDocForClass` method is a method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes the following parameters:
- `javaItems`, a list of `JavaItem` objects
- `markdownBuilder`, a `StringBuilder` object used to build the markdown output
- `javaClass`, a `JavaItem` object representing the class for which the JavaDoc is being generated
- `classJavadocTmp`, a string representing the temporary JavaDoc for the class

The method performs the following steps:

1. Get the list of Java methods for the given `javaClass` using the `getJavaMethodsForClass` method.
2. Get the fields for the given `javaClass` using the `getFieldsForClass` method.
3. Append the class title to the markdown output using the `javaClass.getSimpleName()` method.
4. Append the class name to the markdown output using the `javaClass.getName()` method.
5. Try to generate the JavaDoc for the class by formatting a directive string with the class definition, class JavaDoc, methods, and fields.
6. Use the `chat` method to process the directive and get the formatted JavaDoc.
7. Append the formatted JavaDoc to the markdown output.
8. Catch any exception that occurs during the JavaDoc generation process and print the stack trace.
9. Return the updated `classJavadocTmp` string.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant JavaItem
    participant StringBuilder
    Note over DocGenerator: createDocGenerator()
    Note over JavaItem: createJavaItems()
    Note over StringBuilder: createStringBuilder()
    DocGenerator ->> JavaItem: getJavaMethodsForClass(javaClass, javaItems)
    JavaItem ->> JavaItem: filter methods
    JavaItem ->> StringBuilder: append("## CLASS JAVADOCS " + javaClass.getSimpleName())
    JavaItem ->> StringBuilder: append("

    JavaItem ->> DocGenerator: getFieldsForClass(javaClass, javaItems)
    Note over DocGenerator: createFields()
    DocGenerator ->> DocGenerator: filter fields
    DocGenerator ->> StringBuilder: append("



    DocGenerator ->> StringBuilder: append("






    DocGenerator ->> JavaItem: getDefinition()
    JavaItem -->> DocGenerator: definition
    DocGenerator ->> JavaItem: getJavadoc()
    JavaItem -->> DocGenerator: javadoc
    Note over DocGenerator: createDirective()
    Note over DocGenerator: createChat()
    DocGenerator ->> DocGenerator: chat(directive, "output should be in JavaDoc format")
    Note over DocGenerator: handleException(e)
    DocGenerator -->> JavaItem: classJavadocTmp
    opt classJavadocTmp is not null
        DocGenerator ->> JavaItem: getName()
        JavaItem -->> DocGenerator: name
        DocGenerator ->> StringBuilder: append("## CLASS JAVADOCS " + javaClass.getSimpleName())
        DocGenerator ->> StringBuilder: append("

        DocGenerator ->> StringBuilder: append("

    end
    DocGenerator ->> DocGenerator: return classJavadocTmp
```
### Method: generateShortDescriptionForClass
```java
private String generateShortDescriptionForClass(List<JavaItem> javaItems, JavaItem javaClass) {
    final var methods = getJavaMethodsForClass(javaClass, javaItems);
    final var fields = getFieldsForClass(javaClass, javaItems);
    final var directive = String.format("As an software engineer write a short description for this class" + "\nCLASS DEFINITION:\n %s \n" + "\nMETHODS:\n%s\nFIELDS:\n%s\nJAVADOC FOR CLASS\n%s", javaClass.getDefinition(), javaClass.getJavadoc(), methods, fields, javaClass.getJavadoc());
    try {
        String output = chat(directive, "output should be in markdown format");
        return output == null ? "" : output;
    } catch (Exception e) {
        e.printStackTrace();
        return "";
    }
}
```

### generateShortDescriptionForClass Overview 

The `generateShortDescriptionForClass` method, defined in the `com.cloudurable.docgen.DocGenerator` class, generates a short description for a given Java class. It takes in a list of `JavaItem` objects representing all the Java items (such as classes, methods, and fields) in a project, as well as a `javaClass` object representing the specific class for which the short description is to be generated.

Within the method, it first retrieves all the methods and fields associated with the `javaClass` by calling the `getJavaMethodsForClass` and `getFieldsForClass` methods. It then creates a directive string that includes the class definition, methods, fields, and the javadoc for the class. The directive also requests that the output should be in markdown format.

Next, it calls the `chat` method, passing in the directive and a specific message indicating that the output should be in markdown format. The `chat` method is responsible for processing the directive and generating the desired output.

Finally, the method returns the output generated by the `chat` method, or an empty string if an exception occurs.

Note: The specific implementation details of the `chat` method are not provided in the given code and may influence the actual behavior of the `generateShortDescriptionForClass` method.

### generateShortDescriptionForClass Step by Step  

The `generateShortDescriptionForClass` method, defined in the `com.cloudurable.docgen.DocGenerator` class, takes two parameters: `javaItems`, which is a list of `JavaItem` objects, and `javaClass`, which is a `JavaItem` object representing the class for which the short description is to be generated.

The method starts by calling two helper methods: `getJavaMethodsForClass` and `getFieldsForClass` to retrieve the methods and fields for the given `javaClass` from the `javaItems` list. 

Next, the method constructs a directive string that includes placeholders for the class definition, methods, fields, and Javadoc for the class. The placeholders are replaced with the actual values using `String.format`.

The directive string is then passed as an input to a `chat` method along with the directive "output should be in markdown format". The purpose of this method is not clear from the given code, but it seems to be performing some sort of conversion or transformation on the directive string.

The output from the `chat` method is stored in the `output` variable, and if it is not `null`, it is returned as the result. Otherwise, an empty string is returned.

If an exception occurs during the execution of the `chat` method, the exception stack trace is printed, and an empty string is returned.

```mermaid
sequenceDiagram
    title generateShortDescriptionForClass for class DocGenerator

    participant DocGenerator
    participant JavaItem
    participant List
    participant String
    participant Exception
    participant chat

    Note right of DocGenerator: A short description is being generated
    activate DocGenerator
    DocGenerator->>JavaItem: getJavaMethodsForClass(javaClass, javaItems)
    activate JavaItem
    JavaItem-->>DocGenerator: methods
    deactivate JavaItem
    
    DocGenerator->>JavaItem: getFieldsForClass(javaClass, javaItems)
    activate JavaItem
    JavaItem-->>DocGenerator: fields
    deactivate JavaItem
    
    activate String
    DocGenerator-->>String: String.format()
    Note right of String: formatted data
    deactivate String
    
    activate chat
    DocGenerator->>chat: chat(directive, "output should be in markdown format")
    deactivate chat

    Note right of DocGenerator: Exception handling
    activate Exception
    DocGenerator-->>Exception: Exception is caught
    deactivate Exception
    
    activate String
    DocGenerator->>String: return output
    String-->>DocGenerator: output
    deactivate String
    
    Note right of DocGenerator: Return the generated short description

```
### Method: run
```java
public void run() throws IOException {
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        List<JavaItem> javaItems = scanDirectory(dir);
        List<List<String>> lines = javaItems.stream().map(JavaItem::row).collect(Collectors.toList());
        try (CSVWriter writer = new CSVWriter(new FileWriter(outputFile))) {
            writer.writeNext(JavaItem.headers().toArray(new String[0]));
            for (List<String> line : lines) {
                writer.writeNext(line.toArray(new String[0]));
            }
        }
    } else {
        throw new IllegalStateException(String.format("Directory does not exist %s or is not a directory", dir));
    }
}
```

### run Overview 

The `run` method in the `DocGenerator` class is responsible for scanning a directory and writing the contents of the scanned files to a CSV output file. 

First, it checks if the input directory specified by `inputDirectoryPath` exists and is a directory. 

If the directory exists, it proceeds to scan the directory using the `scanDirectory` method, which returns a list of `JavaItem` objects. 

Then, it converts the `JavaItem` objects into a list of rows (`List<List<String>>`) using the `row` method. 

Next, it writes the headers of the CSV file by calling `writer.writeNext(JavaItem.headers().toArray(new String[0]))`. 

It then writes each row to the CSV file by iterating over the lines and calling `writer.writeNext(line.toArray(new String[0]))`. 

Finally, if the input directory does not exist or is not a directory, it throws an `IllegalStateException` with an appropriate error message.

### run Step by Step  

The `run()` method in the `com.cloudurable.docgen.DocGenerator` class performs the following steps:

1. It creates a `File` object `dir` using the `inputDirectoryPath` and gets its canonical representation.
2. It checks if the directory exists and if it is indeed a directory.
3. If the directory exists and is a directory, it proceeds with the following steps:
   - It calls the `scanDirectory()` method, passing the `dir` as the argument, which returns a list of `JavaItem` objects.
   - It uses a stream to convert each `JavaItem` object to a list of strings using the `row()` method, and collects all these lists in a new list.
   - It creates a new `CSVWriter` object, passing a `FileWriter` object for the `outputFile`.
   - It writes the headers of the CSV file by calling the `writeNext()` method of the `CSVWriter` with the converted array of strings from `JavaItem.headers()`.
   - It iterates over each list in the `lines` list, and for each list, it writes its elements as a new line in the CSV file using the `writeNext()` method of the `CSVWriter`.
   - Finally, it closes the `CSVWriter` using the try-with-resources statement to ensure proper resource cleanup.
4. If the directory does not exist or is not a directory, it throws an `IllegalStateException` with a formatted message indicating the error.

Please note that some parts of the code, such as the `scanDirectory()` method and the `JavaItem` class, are not included in the provided code snippet, so their specific functionalities are not described here.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - run() method in com.cloudurable.docgen.DocGenerator
    participant Gen as DocGenerator
    participant File
    participant JavaItems
    participant Lines
    participant Writer
    
    Gen->>File: Create instance of File
    activate File
    File-->>Gen: Return File instance
    
    Gen->>File: Call getCanonicalFile()
    File-->>Gen: Return canonical file
    
    Gen->>File: Check if directory exists
    File-->>Gen: Return true if directory exists
    
    Gen->>File: Check if directory is a directory
    File-->>Gen: Return true if directory is a directory
    
    alt Directory exists and is a directory
        Gen->>JavaItems: Call scanDirectory(dir)
        activate JavaItems
        JavaItems-->>Gen: Return List of JavaItems
        deactivate JavaItems
        
        Gen->>Lines: Convert javaItems to lines
        activate Lines
        Lines-->>Gen: Return List of lines
        deactivate Lines
        
        Gen->>Writer: Create instance of CSVWriter
        activate Writer
        Writer-->>Gen: Return CSVWriter instance
        deactivate Writer
        
        Gen->>Writer: Call writeNext(headers.toArray())
        activate Writer
        Writer-->>Gen: Success
        deactivate Writer
        
        loop For each line in lines
            Gen->>Writer: Call writeNext(line.toArray())
            activate Writer
            Writer-->>Gen: Success
            deactivate Writer
        end
    else Directory does not exist or is not a directory
        Gen-->>Gen: Throw IllegalStateException
    end

```
### Method: scanDirectory
```java
public List<JavaItem> scanDirectory(File directoryPath) throws IOException {
    final List<JavaItem> javaItems = new ArrayList<>(32);
    try (Stream<Path> walk = Files.walk(directoryPath.toPath())) {
        walk.filter(Files::isRegularFile).filter(p -> p.toString().endsWith(".java")).forEach(p -> parseFile(p.toFile(), javaItems));
    }
    return javaItems;
}
```

### scanDirectory Overview 

The `scanDirectory` method in the `DocGenerator` class is used to scan a given directory for Java files (.java) and retrieve a list of `JavaItem` objects corresponding to each Java file found. 

The method takes a `File` object representing the directory path as an argument. Inside the method, the directory is recursively scanned using the `Files.walk` utility method.

For each file found in the directory, the method filters out non-regular files and only keeps files with a .java extension. These filtered files are then processed by invoking the `parseFile` method, passing the file object and the `javaItems` list as arguments.

After all files have been processed, the method returns the `javaItems` list, which contains the `JavaItem` objects parsed from the Java files in the directory.

### scanDirectory Step by Step  

The `scanDirectory` method is defined in the `com.cloudurable.docgen.DocGenerator` class. It takes a `File` object called `directoryPath` as a parameter.

1. Create an empty `List` called `javaItems` with an initial capacity of 32.

2. Use a try-with-resources block to create a `Stream<Path>` called `walk`, which uses the `Files.walk` method to recursively traverse the `directoryPath` and obtain a stream of all its file paths.

3. Apply two consecutive filters to the stream: `filter(Files::isRegularFile)` and `filter(p -> p.toString().endsWith(".java"))`. These filters ensure that only regular files ending with the ".java" extension are selected.

4. For each filtered file path `p`, execute the `parseFile` method, passing in `p.toFile()` as a `File` object and the `javaItems` list.

5. Finally, return the `javaItems` list containing the parsed Java items.

```mermaid
sequenceDiagram

    title UML Sequence Diagram: scanDirectory Method

    participant DocGenerator
    participant File
    participant List
    participant JavaItem
    participant IOException
    participant ArrayList
    participant Stream
    participant Path
    participant Files

    Note over DocGenerator: Create scanDirectory method

    DocGenerator->>File: directoryPath (File directoryPath)
    activate File

    Note over DocGenerator, File: Initialize javaItems = new ArrayList<>(32)

    DocGenerator->>ArrayList: javaItems (javaItems)
    activate ArrayList

    DocGenerator->>Stream: walk (Files.walk(directoryPath.toPath()))
    activate Stream

    Stream->>Path: Convert directoryPath to Path
    activate Path

    Path->>Files: Walk directoryPath
    activate Files

    Note over Stream, Files: Filter regular files and files with .java extension

    loop Files walk
        Files->>Files: Filter regular files
        alt Files filter pass
            Files-->>Stream: Return filtered files
        else Files filter fail
            break
        end
    end

    Files->>Files: Filter files with .java extension
    alt Files filter pass
        Files-->>Stream: Return filtered .java files
    else Files filter fail
        break
    end

    Stream->>Path: Return filtered .java files as Path
    activate Path

    Path->>File: Convert Path to File
    activate File

    DocGenerator->>JavaItem: parseFile(p.toFile(), javaItems)
    activate JavaItem

    JavaItem-->>DocGenerator: Return parsed java item to javaItems
    deactivate JavaItem

    File-->>Path: Return parsed java item to javaItems
    deactivate File

    Path-->>Stream: Return parsed java item to javaItems
    deactivate Path

    DocGenerator->>IOException: Handle IOException
    activate IOException

    Note over DocGenerator, IOException: Handle any IOException during scanning

    IOException-->>DocGenerator: Return javaItems or exception message
    deactivate IOException

    DocGenerator-->>List: Return javaItems
    deactivate DocGenerator
    deactivate List

    Note over DocGenerator, List: Return javaItems
```
### Method: parseFile
```java
private void parseFile(File file, List<JavaItem> javaItems) {
    try {
        final ClassVisitor cv = new ClassVisitor();
        javaItems.addAll(cv.run(file));
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

### parseFile Overview 

The `parseFile` method is a private method defined in the `com.cloudurable.docgen.DocGenerator` class. It takes two parameters: `file`, which is a `File` object representing the file to be parsed, and `javaItems`, which is a list of `JavaItem` objects.

In this method, the file is passed to an instance of the `ClassVisitor` class. The `cv.run(file)` method is called, which likely performs some analysis or processing on the file. The result of this analysis is then added to the `javaItems` list using the `addAll` method.

If any exception occurs during the file parsing or analysis, the method catches the exception and prints the stack trace using `e.printStackTrace()`. This is done to ensure that any errors or exceptions are logged for debugging or troubleshooting purposes.

### parseFile Step by Step  

The `parseFile` method defined in the `DocGenerator` class of the `com.cloudurable.docgen` package performs the following steps:

1. It takes two parameters: `file` of type `File`, representing the file to be parsed, and `javaItems` of type `List<JavaItem>`, which is a list of JavaItems.

2. It starts by creating an instance of the `ClassVisitor` class, called `cv`.

3. It then invokes the `run` method of the `cv` object and passes the `file` as an argument.

4. The `run` method in the `ClassVisitor` class processes the `file` and returns a list of `JavaItems`.

5. The `addAll` method is called on the `javaItems` list, adding all the `JavaItems` returned by the `run` method to the existing items in the list.

6. If any exception occurs during the execution of the method, it will be caught in a catch block.

7. The caught exception will be printed using the `printStackTrace` method, allowing the exception details to be displayed in the console.

Note: The `parseFile` method has a `private` access modifier, so it is not accessible outside the `DocGenerator` class.

```mermaid
sequenceDiagram
    title Sequence Diagram for parseFile method

    participant DocGen as DocGenerator
    participant F  as File
    participant  JI as List~JavaItem~
    participant  CV as ClassVisitor
    participant  E as Exception

    Note over DocGen: Create DocGenerator instance
    activate DocGen
    Note over F: Create File instance
    activate F
    Note over JI: Create List<JavaItem> instance
    activate JI

    DocGen->>CV: Create ClassVisitor instance
    activate CV

    DocGen->>CV: Call cv.run(file)
    CV->>F: Read file
    activate F
    F-->>CV: Return file content
    deactivate F

    CV->>JI: Run class visitor on file
    activate JI
    JI-->>CV: Return list of JavaItems
    deactivate JI

    DocGen->>JI: Add JavaItems to list
    deactivate JI

    Note over DocGen: Error handling
    DocGen->>E: Exception e
    activate E
    E-->>DocGen: Print stack trace
    deactivate E

    Note over JI: List of parsed JavaItems

    Note over DocGen: End of parseFile method
    deactivate DocGen

```
### Method: genImageIfMissing
```java
public void genImageIfMissing() {
    File outputDir = new File(this.outputFile).getParentFile();
    File mermaidDir = new File(outputDir, "mermaid");
    File imagesDir = new File(outputDir, "images");
    var files = mermaidDir.listFiles((dir, name) -> name.endsWith(".mmd"));
    if (files != null) {
        List<File> imageFiles = Arrays.stream(files).map(file -> new File(imagesDir, file.getName().replace(".mmd", ".png"))).collect(Collectors.toList());
        imageFiles.forEach(imageFile -> {
            File mermaidFile = new File(mermaidDir, imageFile.getName().replace(".png", ".mmd"));
            String mermaidContent = FileUtils.readFile(mermaidFile);
            if (mermaidFile.lastModified() > imageFile.lastModified()) {
                System.out.println("Regenerating " + imageFile);
                String error = "";
                for (int i = 0; i < 3; i++) {
                    if (!error.isBlank()) {
                        try {
                            mermaidContent = chat(error, "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file");
                            mermaidContent = extractSequenceDiagram(mermaidContent);
                            System.out.println(mermaidContent);
                            FileUtils.writeFile(mermaidFile, mermaidContent);
                        } catch (Exception e) {
                            e.printStackTrace();
                        }
                    }
                    Result result = runMmdc(mermaidFile, imageFile);
                    if (result.result == 0) {
                        System.out.println("SUCCESS! ###################################################");
                        break;
                    } else {
                        error = "This mermaid that you generated has errors \n```mermaid\n" + mermaidContent + "\n```\n Can you fix the " + "mermaid syntax and try again and improve descriptions? " + "please label each line as in  System-->>searchNewsFunc should be System-->>searchNewsFunc: return." + "Also activate and deactivate each participant correctly \nerrors:\n " + result.errors + "\noutput:\n " + result.output;
                    }
                }
            }
        });
    }
}
```

### genImageIfMissing Overview 

The `genImageIfMissing` method in the `DocGenerator` class is responsible for generating images if they are missing based on the Mermaid diagrams present in the specified output directory. 

Here is a brief overview of what the method does:

1. It retrieves the parent directory of the specified output file, and creates the `mermaidDir` and `imagesDir` directories within it.
2. It retrieves all the files with the ".mmd" extension from the `mermaidDir`.
3. For each "mmd" file, it creates a corresponding image file with the same name but with ".png" extension in the `imagesDir`.
4. It then checks if the last modified timestamp of the mermaid file is greater than the last modified timestamp of the image file.
5. If the image file needs to be regenerated, it reads the content of the mermaid file and attempts to fix any errors in the mermaid syntax.
6. It then runs a command line tool called `runMmdc` passing the mermaid file and the image file as arguments.
7. It checks the result of the command execution, if it is successful, it prints a success message, otherwise it prints an error message containing the details of the errors encountered during generation and the output of the command.

This method ensures that the images corresponding to the Mermaid diagrams in the output directory are kept up-to-date and properly generated.

### genImageIfMissing Step by Step  

The `genImageIfMissing` method in the `com.cloudurable.docgen.DocGenerator` class performs the following steps:

1. It first retrieves the parent directory of the specified output file.
2. It creates two directories within the output directory: `mermaid` and `images`.
3. It retrieves a list of files in the `mermaid` directory that have a `.mmd` file extension.
4. If the list is not empty, it proceeds to the next steps; otherwise, it exits.
5. It maps each file in the list to a corresponding image file in the `images` directory with a `.png` file extension.
6. It iterates over the list of image files and performs the following actions for each file:
    - It extracts the corresponding mermaid file from the `mermaid` directory.
    - It reads the content of the mermaid file.
    - If the last modified timestamp of the mermaid file is greater than that of the image file, it proceeds with the regeneration process.
    - It attempts to regenerate the image file up to three times, handling any exceptions that occur during the process.
    - If the regeneration is successful (resulting in a non-zero exit code), it prints a success message.
    - If the regeneration fails, it constructs an error message containing the mermaid content, any errors encountered, and the resulting output.
7. The method then continues to the next image file in the list, repeating the process.
8. Once all image files have been processed, the method completes.

Please note that additional methods, such as `chat`, `extractSequenceDiagram`, and `runMmdc`, are referenced within the method, but their implementations are not included in the provided code snippet.

```mermaid
sequenceDiagram
    title com.cloudurable.docgen.DocGenerator.genImageIfMissing()

    participant DG as DocGenerator
    participant FU as FileUtils
    participant C as Chat
    participant API as ExternalAPI
    participant CONSUMER as ImageConsumer

    DG->>FU: Get parent directory of outputFile
    FU-->>DG: outputDir

    DG->>FU: Create a directory named "mermaid" in outputDir
    FU-->>DG: mermaidDir

    DG->>FU: Create a directory named "images" in outputDir
    FU-->>DG: imagesDir

    DG->>FU: List all files in mermaidDir with ".mmd" extension
    FU-->>DG: files

    alt files is not null
        DG->>DG: Create a list of image files corresponding to mermaid files
        Note over DG: Replace .mmd with .png in each filename
        DG-->>DG: imageFiles

        DG->>imageFiles: Iterate over the imageFiles
        loop for each imageFile
            DG->>FU: Get corresponding mermaid file
            FU-->>DG: mermaidFile

            DG->>FU: Read content from mermaidFile
            FU-->>DG: mermaidContent

            DG->>FU: Check if mermaidFile is newer than imageFile
            FU-->>DG: isNewer

            alt isNewer is true
                DG->>C: chat with error message
                Note over DG: "output format is a mermaid sequence diagram. Do not put any other content in the response beside the fixed mermaid file"
                DG-->>C: "output should be in mermaid format"
                C-->>DG: mermaidContent

                DG->>DG: Extract sequence diagram from mermaidContent
                DG-->>DG: extractedSequenceDiagram

                DG->>FU: Write extractedSequenceDiagram to mermaidFile
                FU-->>DG: success
            else
                Note over DG: The image file is up-to-date. No need to regenerate.
            end

            DG->>API: Run mmdc to convert mermaidFile to imageFile
            API-->>CONSUMER: Result
            CONSUMER-->>DG: Result
            DG-->>imageFiles: Iterate to the next imageFile
        end

        Note over DG: All image files have been processed
    else
        Note over DG: No files with ".mmd" extension found in the mermaid directory.
    end

```
### Method: genImprovements
```java
public void genImprovements() throws Exception {
    File outputDir = new File(new File(outputFile).getParentFile(), "improve");
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateAllImprovements(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-improve.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("\n");
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("\n");
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    final StringBuilder methodMarkdownBuilder = new StringBuilder();
                    generateMarkdownContentForMethod("Improvements", "As an software engineer writing docs list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod);
                    generateMarkdownContentForMethod("Bugs", "As an software engineer writing docs list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod);
                    generateMarkdownContentForMethod("Coding Style", "As an software engineer who is an expert of programming style and best " + "practices list any issues you see you see", methodMarkdownBuilder, javaClass, javaMethod);
                    try {
                        final var output = chat("Summarize these into a single list with " + "one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown");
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

### genImprovements Overview 

The `genImprovements` method defined in the `DocGenerator` class is responsible for generating improvement documentation. 

Here's a breakdown of what the method does:

1. It creates a directory named "improve" under the parent directory of the specified output file.
2. It checks if the input directory exists and is a valid directory.
3. It generates all the improvements and stores them in the output directory.
4. It scans the input directory and retrieves a list of Java items (classes, methods, etc.).
5. It maps the class names to their respective packages.
6. For each package, it creates a markdown file with the package name followed by "-improve.md" in the output directory, if the file doesn't already exist.
7. It creates a markdown content builder and adds headers for the package and class names.
8. It generates markdown content for improvements, bugs, and coding style using the `generateMarkdownContentForMethod` method.
9. It tries to use a chat function to summarize the generated markdown content into a single list with a header level 2 called "improvements", and appends the result to the markdown builder.
10. If the chat function call fails, it appends the markdown content directly to the builder.
11. Finally, it writes the generated markdown content to the markdown file for each package.

Overall, this method generates improvement documentation by scanning the input directory, analyzing the Java items, and organizing the findings into markdown files for each package.

### genImprovements Step by Step  

The `genImprovements` method in the `DocGenerator` class is used to generate markdown files that contain information about code improvements in a Java project. Here is a step-by-step description of what this method does:

1. It creates a directory called "improve" inside the parent directory of the `outputFile` specified.
2. It checks if the `inputDirectoryPath` exists and is a directory.
3. If the directory exists, it proceeds to the next steps.
4. It calls the `generateAllImprovements` method to generate improvements for the entire project and saves them in the `outputDir` directory.
5. It scans the `inputDirectoryPath` and retrieves a list of Java items (classes, interfaces, etc.).
6. It maps the Java items to their respective packages (grouping classes by package name).
7. It iterates over the entries of the `classNameByPackage` map.
8. For each package, it creates a markdown file named `<packageName>_improve.md` inside the `outputDir` directory, but only if the markdown file does not already exist.
9. It appends a heading to the markdown file, indicating the package name.
10. It creates a stream of classes for the current package.
11. It iterates over the classes and appends a sub-heading for each class to the markdown file.
12. It creates a method filter for the current class to filter out and iterate over its methods.
13. It iterates over the methods and performs the following steps for each method:
  a. It generates a code listing in Java for the method and appends it to the markdown file.
  b. It initializes a `methodMarkdownBuilder` to store the markdown content for the method.
  c. It generates markdown content for the "Improvements" section of the method.
  d. It generates markdown content for the "Bugs" section of the method.
  e. It generates markdown content for the "Coding Style" section of the method.
  f. It calls a `chat` method to summarize the markdown content and add it to the `markdownBuilder`.
  g. If the `chat` method returns a non-empty output, it prints the output to the console and appends it to the `markdownBuilder`.
  h. If an exception occurs in the `chat` method, it appends the `methodMarkdownBuilder` to the `markdownBuilder`.
14. After all methods have been processed, it writes the `markdownBuilder` content to the markdown file for the package.
15. Any exceptions that occur during the process are caught and rethrown as RuntimeExceptions.
16. If the `inputDirectoryPath` does not exist or is not a directory, it throws an IllegalStateException.

Note: The specific implementation details of some of the methods called within `genImprovements` are not provided, but their purpose is described in the steps above.

```mermaid
sequenceDiagram
    participant DocGenerator
    participant File
    participant List
    participant Map
    participant StringBuilder
    participant Files
    participant IOException

    Note right of DocGenerator: A note

    DocGenerator->File: outputDir.mkdirs()
    File->File: new File(outputFile).getParentFile()
    File->File: "improve"
    File->File: outputDir
    note right of File: outputDir created
    File->File: outputDir.mkdirs()

    DocGenerator->File: new File(inputDirectoryPath).getCanonicalFile()
    File->File: dir.exists()
    File->File: dir.isDirectory()

    alt Directory exists and is a directory
        DocGenerator->DocGenerator: generateAllImprovements(outputDir)

        DocGenerator->DocGenerator: scanDirectory(dir)
        DocGenerator->List: javaItems

        DocGenerator->DocGenerator: mapPackageToClassDefs(javaItems)
        DocGenerator->Map: classNameByPackage

        classNameByPackage->classNameByPackage: entrySet()
        classNameByPackage->classNameByPackage: stream()

        classNameByPackage->Map: entry.getKey()
        classNameByPackage->Map: entry.getValue()
        note right of classNameByPackage: Iterate through package names

        classNameByPackage->DocGenerator: packageName
        classNameByPackage->String: packageName.replace(".", "_")
        classNameByPackage->String: "-improve.md"
        classNameByPackage->File: markdownFileForPackage

        classNameByPackage->File: markdownFileForPackage.exists()
        alt File already exists
            classNameByPackage->classNameByPackage: return
        else File does not exist
            classNameByPackage->StringBuilder: markdownBuilder
            classNameByPackage->StringBuilder: append("# Package ").append(packageName)
            classNameByPackage->StringBuilder: createClassStream(javaItems, packageName)
            classNameByPackage->forEach: javaClass

            classNameByPackage->StringBuilder: markdownBuilder
            classNameByPackage->StringBuilder: append("## Class ").append(javaClass.getSimpleName())

            classNameByPackage->StringBuilder: createMethodFilter(javaItems, javaClass)
            classNameByPackage->forEach: javaMethod

            classNameByPackage->DocGenerator: methodCodeListingJava(markdownBuilder, javaMethod)
            classNameByPackage->StringBuilder: methodMarkdownBuilder

            classNameByPackage->StringBuilder: generateMarkdownContentForMethod("Improvements", "As a software engineer writing docs, list areas of improvements", methodMarkdownBuilder, javaClass, javaMethod)
            classNameByPackage->StringBuilder: generateMarkdownContentForMethod("Bugs", "As a software engineer writing docs, list any bugs or issues you see", methodMarkdownBuilder, javaClass, javaMethod)
            classNameByPackage->StringBuilder: generateMarkdownContentForMethod("Coding Style", "As a software engineer who is an expert of programming style and best practices, list any issues you see", methodMarkdownBuilder, javaClass, javaMethod)
            classNameByPackage->DocGenerator: chat("Summarize these into a single list with one header level 2 called improvements: " + methodMarkdownBuilder, "output should be markdown")

            alt Output not blank
                classNameByPackage->System.out: println(output)
                classNameByPackage->StringBuilder: append(output)
            else Output is blank
                classNameByPackage->StringBuilder: append(methodMarkdownBuilder)
            end

        end

        classNameByPackage->Files: Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8))

    else Directory does not exist or is not a directory
        DocGenerator->Exception: throw new IllegalStateException
    end
```
### Method: genBusinessRules
```java
public void genBusinessRules() throws Exception {
    File outputDir = new File(new File(outputFile).getParentFile(), "biz");
    outputDir.mkdirs();
    File dir = new File(inputDirectoryPath).getCanonicalFile();
    if (dir.exists() && dir.isDirectory()) {
        generateAll(outputDir);
        List<JavaItem> javaItems = scanDirectory(dir);
        Map<String, List<String>> classNameByPackage = mapPackageToClassDefs(javaItems);
        classNameByPackage.entrySet().stream().forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-biz.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append("\n");
            createClassStream(javaItems, packageName).forEach(javaClass -> {
                markdownBuilder.append("## Class ").append(javaClass.getSimpleName()).append("\n");
                createMethodFilter(javaItems, javaClass).forEach(javaMethod -> {
                    methodCodeListingJava(markdownBuilder, javaMethod);
                    //generateMarkdownContentForMethod("Business Rules",PRODUCT_MANAGER + "As an product manager writing docs listing any business rules if found in a table " +
                    //        "with headers business rule and another header description",  markdownBuilder, javaClass, javaMethod);
                    generateMarkdownContentForMethod("Concepts", PRODUCT_MANAGER + "As an product manager writing docs list any business concepts or domain objects found in this code", markdownBuilder, javaClass, javaMethod);
                });
            });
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

### genBusinessRules Overview 

The `genBusinessRules` method in the `DocGenerator` class is responsible for generating business rule documentation for a given input directory of Java code files. 

It creates a directory named "biz" within the parent directory of the `outputFile` argument. If the input directory exists and is a directory, it proceeds with generating the documentation. 

First, it generates all the documentation within the output directory. Then, it scans the input directory and retrieves a list of `JavaItem` objects. It maps the class names to their respective packages. 

For each package, it creates a markdown file in the output directory. The markdown file has a heading with the package name. 

Within each package, it iterates over each class and creates a heading for the class. For each class, it filters the `javaItems` list to get the relevant methods. It then generates markdown content for each method using the `generateMarkdownContentForMethod` method. 

Finally, it writes the constructed markdown content to the respective markdown file in the output directory. If any error occurs during the writing process, it throws a `RuntimeException`.

If the input directory does not exist or is not a directory, it throws an `IllegalStateException`.

### genBusinessRules Step by Step  

The `genBusinessRules` method in the `DocGenerator` class is used to generate documentation for business rules in the specified input directory.

1. Create an output directory named "biz" inside the parent directory of the specified output file.
2. Check if the specified input directory exists and is a directory.
3. Generate documentation for all files in the output directory.
4. Scan the input directory and retrieve a list of Java items.
5. Map each Java item to its respective package.
6. Iterate over each package and generate documentation for the classes and methods inside.
   - Create a Markdown file for the package.
   - Append the package name as the header of the Markdown file.
   - Iterate over each class in the package and generate documentation for its methods.
     - Append the class name as a subheader in the Markdown file.
     - Iterate over each method in the class and generate documentation for it.
7. Write the generated Markdown content to the Markdown file for the package.
8. If the specified input directory does not exist or is not a directory, throw an exception.

```mermaid
sequenceDiagram
    title genBusinessRules Method

    participant DocGenerator as DocGenerator
    participant File as File
    participant List as List
    participant Map as Map
    participant StringBuilder as StringBuilder
    participant Files as Files
    participant IOException as IOException
    participant IllegalStateException as IllegalStateException

    Note over DocGenerator: Caller

    DocGenerator->>File: new File(String, String)
    File->>File: getCanonicalFile()
    File-->>DocGenerator: File

    DocGenerator->>File: exists()
    File-->>DocGenerator: boolean

    DocGenerator->>File: isDirectory()
    File-->>DocGenerator: boolean

    Note over DocGenerator, IllegalStateException: Directory exists?

    alt Directory exists
        DocGenerator->>File: mkdirs()

        DocGenerator->>File: new File(String, String)
        File->>File: getParentFile()
        File->>File: getCanonicalFile()
        File->>File: mkdirs()

        DocGenerator->>File: mkdirs()

        DocGenerator->>File: new File(String, String)
        File->>File: getParentFile()
        File->>File: getCanonicalFile()

        DocGenerator->>File: exists()
        File-->>DocGenerator: boolean

        DocGenerator->>List: scanDirectory(File)
        List-->>DocGenerator: List<JavaItem>

        DocGenerator->>Map: mapPackageToClassDefs(List<JavaItem>)
        Map-->>DocGenerator: Map<String, List<String>>

        Map->>Map: entrySet()
        Map-->>Map: Stream<Map.Entry<String, List<String>>>

        Map->>Map: forEach(entry -> {
            final String packageName = entry.getKey();
            final String markdownForPackage = packageName.replace(".", "_") + "-biz.md";
            File markdownFileForPackage = new File(outputDir, markdownForPackage);
            if (markdownFileForPackage.exists()) {
                return;
            }
            final StringBuilder markdownBuilder = new StringBuilder();
            markdownBuilder.append("# Package ").append(packageName).append(" createClassStream(javaItems, packageName).forEach(javaClass -> { markdownBuilder.append(\"## Class \").append(javaClass.getSimpleName()).append(\" createMethodFilter(javaItems, javaClass).forEach(javaMethod -> { methodCodeListingJava(markdownBuilder, javaMethod); generateMarkdownContentForMethod(\"Concepts\", PRODUCT_MANAGER + \"As an product manager writing docs list any business concepts or domain objects found in this code\", markdownBuilder, javaClass, javaMethod); }); }); try { Files.write(markdownFileForPackage.toPath(), markdownBuilder.toString().getBytes(StandardCharsets.UTF_8)); } catch (IOException e) { throw new RuntimeException(e); } });")
            });
        });

        DocGenerator-->>Map: void
        Map-->>DocGenerator: void

        DocGenerator->>IllegalStateException: new IllegalStateException(String)
        IllegalStateException-->>DocGenerator: Exception

    else Directory does not exist
        DocGenerator->>IllegalStateException: new IllegalStateException(String)
        IllegalStateException-->>DocGenerator: Exception

    end

    Note over DocGenerator: Exception handling

    DocGenerator->>Files: write(Path, byte[])
    Files-->>DocGenerator: void

    Note over DocGenerator: End
```
### Method: generateContentForMethod
```java
private static void generateContentForMethod(String title, String direction, StringBuilder markdownBuilder, JavaItem javaClass, JavaItem javaMethod, String outputFormat) {
    try {
        String output = "";
        for (int i = 0; i < 3; i++) {
            try {
                final var user = String.format("%s " + "for this method %s which is defined in class %s is doing based on its BODY" + "\nBODY:\n %s \n JAVADOC FOR CLASS: \n %s \n", direction, javaMethod.getSimpleName(), javaClass.getName(), javaMethod.getBody(), javaClass.getJavadoc());
                final var system = String.format("output should be in %s format", outputFormat);
                output = chat(user, system);
                if (!isBlank(output)) {
                    break;
                }
            } catch (Exception ex) {
                //continue;
            }
        }
        if (!isBlank(output)) {
            markdownBuilder.append("\n").append("### ").append(javaMethod.getSimpleName()).append(" ").append(title).append("\n");
            markdownBuilder.append("\n").append(output).append("\n");
        }
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

### generateContentForMethod Overview 

The method `generateContentForMethod` is a static method that takes several parameters including `title`, `direction`, `markdownBuilder`, `javaClass`, `javaMethod`, and `outputFormat`. 

This method is responsible for generating the content for a specific method. It does this by formatting a user string with information about the method, class, and body, along with the javadoc for the class. It also formats a system string indicating the desired output format. 

The method then calls the `chat` method with the user and system strings to generate an output string. It tries this up to three times, breaking the loop if a non-blank output is received.

If a non-blank output is obtained, the method appends the method's name, title, and output to the provided `markdownBuilder`. 

If any exception occurs during the execution of the method, it will be printed to the standard error stream.

### generateContentForMethod Step by Step  

## Method `generateContentForMethod` Description:

The `generateContentForMethod` method, defined in the `com.cloudurable.docgen.DocGenerator` class, is responsible for generating content for a given method based on its body. 

#### Parameters:
- `title` (`String`): the title of the content.
- `direction` (`String`): the direction of the content.
- `markdownBuilder` (`StringBuilder`): the builder to store the generated content in markdown format.
- `javaClass` (`JavaItem`): the class that contains the method.
- `javaMethod` (`JavaItem`): the method for which the content is being generated.
- `outputFormat` (`String`): the desired output format of the content.

#### Steps:

1. Start by initializing an empty string `output`.

2. Execute a loop for 3 iterations.
   - Inside the loop, create a formatted string `user` using the `direction`, `javaMethod`'s name, `javaClass`'s name, `javaMethod`'s body, and `javaClass`'s javadoc.
   - Also, create a formatted string `system` indicating the desired `outputFormat`.
   - Pass the `user` and `system` strings to a `chat` method to obtain an `output` string.
   - Break the loop if the `output` string is not blank.

3. If the `output` string is not blank, append the method's title and `output` to the `markdownBuilder`.

4. If any exception occurs, print the stack trace.

```mermaid
sequenceDiagram
    title UML Sequence Diagram - generateContentForMethod

    participant DocGenerator
    participant StringBuilder
    participant JavaItem
    participant String
    participant Exception
    participant chat

    activate DocGenerator
    activate StringBuilder
    activate JavaItem
    activate String
    activate Exception
    activate chat

    DocGenerator->>String: generateContentForMethod(title, direction, markdownBuilder, javaClass, javaMethod, outputFormat)
    String->>StringBuilder: append(user)
    StringBuilder->>String: format(user, direction, javaMethod, javaClass)
    String->>DocGenerator: chat(user, system)
    DocGenerator->>String: format(system, outputFormat)
    String->>StringBuilder: append(system)

    alt output is not blank
        DocGenerator-->>boolean: isBlank(output)
        boolean-->>DocGenerator: false
        DocGenerator->>StringBuilder: append("return")

    else output is blank
        DocGenerator-->>boolean: isBlank(output)
        boolean-->>DocGenerator: true
        loop for i=0 to 2
            alt Exception occurred
                DocGenerator->>Exception: catch(Exception ex)
            else No exception
                DocGenerator-->>StringBuilder: append("exception occurred")
            end
        end
        DocGenerator->>StringBuilder: append("return")

    end

    deactivate Exception
    docGenerator->>Exception: e.printStackTrace()

    deactivate chat
    deactivate String
    deactivate StringBuilder
    deactivate JavaItem
    deactivate DocGenerator
```











































