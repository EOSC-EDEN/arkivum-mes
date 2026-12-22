# Planned Metadata Extraction Workflow

EDEN separates file format identification, tool selection and metadata extraction into separate steps.  These are performed by using the respective EDEN services: File Format Identification (FFIS), File Format Service (FFS), Metadata Extraction Service (MES)

Arkivum plans to integrate these activities into the existing Arkivum ingest pipeline.

```mermaid
flowchart TD
    A[Input file] --> W[Arkivum EDEN wrapper]
    W --> I[FFIS: identify file format]
    I --> F[FFS: find suitable metadata extraction tools]
    F --> M[MES: execute selected metadata tools]
    M --> E[Collect metadata and return extraction results]
    E --> W
```


## File Format Identification and Selection of Metadata Extraction Tools

The [File Format Identification Service (FFIS)](https://eosc-eden.github.io/arkivum-ffis/) supplies candidate file format identifiers, including PRONOM IDs. 

The File Format Service (FFS) is used as a registry to lookup a file format identifier and determine applicable metadata extraction tools. Tool lookup generally relies on a PRONOM identifier, hence the identification step precedes the lookup and extraction steps.

## Candidate Metadata Extraction Tools

Apache Tika is already used within Arkivum for metadata extraction.  This will be augmented with other tools that may be selected in the EDEN metadata-extraction workflow above and include:

| Tool | Example use |
| --- | --- |
| ExifTool | Embedded image and other file metadata |
| ImageMagick | Image properties |
| ffprobe, MediaInfo | Audio and video properties |
| JHOVE, veraPDF | Format-specific characterisation or validation of applicable files |

These are examples from the development scope, not a confirmed list of tools that will be deployed by Arkivum MES.
