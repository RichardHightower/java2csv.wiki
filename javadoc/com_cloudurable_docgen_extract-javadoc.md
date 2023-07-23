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
