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
