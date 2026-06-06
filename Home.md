# RNA2DFormatIO — Wiki
 
**Version:** 0.0.1 | **Java:** 21+ | **Group:** `it.unicam.cs.bdslab`
 
> Java library for reading, writing, and converting RNA secondary structure files. Supports automatic format detection via ANTLR4 and translation across all major formats.
 
---
 
## Quick Navigation
 
| Section | Description |
|---|---|
| [Requirements & Integration](Requirements-and-Integration) | Dependencies, Maven setup |
| [Supported Formats](Supported-Formats) | AAS, BPSEQ, CT, DB, FASTA and variants |
| [Architecture](Architecture) | Package and class overview |
| [Loading Files](Loading-Files) | Single files, directories, standalone parsing |
| [Format Translation](Format-Translation) | Conversion matrix, translate API |
| [Saving Files](Saving-Files) | Output options, statistics, ZIP |
| [Structure Statistics](Structure-Statistics) | Nucleotide and bond analysis |
| [Managing Loaded Files](Managing-Loaded-Files) | List, remove, reset |
| [Exception Handling](Exception-Handling) | Error types and robust patterns |
| [Examples](Examples) | Complete working code examples |
| [Notes & Limitations](Notes-and-Limitations) | Thread safety, edge cases |
 
---
 
## Main Entry Points
 
```java
IOController io = IOController.getInstance();
TranslatorController translator = TranslatorController.getInstance();
```
 
Both are stateful singletons. Call `io.clearAllDataStructures()` between sessions with different formats.
 
---
 
## At a Glance
 
```java
// Load → Translate → Save in three lines
IOController io = IOController.getInstance();
RNAFile source = io.loadFile(Path.of("structure.bpseq"));
RNAFile db = TranslatorController.getInstance().translate(source, RNAFormat.DB);
io.saveFiles(List.of(db), Path.of("/output/"), false, true, "result");
```
 
