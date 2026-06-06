```java
RNAFile source = io.loadFile(Path.of("structure.bpseq"));
RNAFile translated = translator.translate(source, RNAFormat.DB);
 
System.out.println("New format: " + translated.getFormat());
translated.getContent().forEach(System.out::println);
```
 
---
 
## Querying Available Translations
 
Before translating, check which target formats are compatible with a given source:
 
```java
List<RNAFormat> available = translator.getAvailableTranslations(RNAFormat.BPSEQ);
available.forEach(System.out::println);
```
 
---
 
## Batch Translation
 
Translate all loaded files at once using streams:
 
```java
io.loadDirectory(Path.of("/data/bpseq/"));
 
List<RNAFile> translated = io.getLoadedRNAFiles().stream()
        .map(f -> translator.translate(f, RNAFormat.DB))
        .toList();
```
 
---
 
## See Also
 
- [Supported Formats](Supported-Formats) — format details and constraints
- [Saving Files](Saving-Files) — write translated files to disk
- [Examples](Examples)
- [Home](Home)
 
