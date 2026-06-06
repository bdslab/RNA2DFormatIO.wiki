# Loading Files
 
All loading operations go through `IOController`, which is a stateful singleton. Acquire the instance once and reuse it:
 
```java
IOController io = IOController.getInstance();
```
 
---
 
## Loading a Single File
 
```java
RNAFile file = io.loadFile(Path.of("structure.bpseq"));
 
System.out.println("Detected format : " + file.getFormat());
System.out.println("Nucleotides     : " + file.getStructure().getSize());
```
 
`loadFile` parses the file, adds it to the internal list, and sets the session's recognized format.
 
> ⚠️ If a file with a **different format** from the already-loaded ones is loaded, an `IllegalArgumentException` is thrown.
 
---
 
## Loading a Directory
 
```java
io.loadDirectory(Path.of("/data/structures/"));
 
List<RNAFile> files = io.getLoadedRNAFiles();
System.out.println("Loaded files  : " + files.size());
System.out.println("Shared format : " + io.getRecognizedFormat());
```
 
The method automatically **ignores**:
- Hidden files (names starting with `.`)
- Files inside subdirectories whose name contains a dot
Subdirectories are **not** visited recursively.
 
All files in the directory must share the same format; the first non-conforming file causes an `IllegalArgumentException`.
 
---
 
## Building an RNAFile Without Registering It
 
To parse a file without adding it to the controller's managed list:
 
```java
RNAFile file = io.getRNAFileOf(Path.of("single_structure.db"));
```
 
Useful for one-off inspection or when mixing files from different sessions.
 
---
 
## Format Detection
 
The format is detected from **file content** via the ANTLR4 parser, not from the file extension. A `.txt` file containing BPSEQ content is correctly recognized as BPSEQ.
 
---
 
## See Also
 
- [Managing Loaded Files](Managing-Loaded-Files)
- [Format Translation](Format-Translation)
- [Exception Handling](Exception-Handling)
- [Home](Home)
 
