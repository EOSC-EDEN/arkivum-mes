# Planned extraction workflow

EDEN separates file format identification, tool selection and metadata extraction. Arkivum plans to integrate those activities with its existing ingest pipeline.

```mermaid
flowchart TD
    A[Input file] --> I[FFIS: identify file format]
    I --> F[FFS: find suitable extraction tools]
    F --> M[MES: execute selected tools]
    M --> E[Collect extraction results]
    E --> W[Return metadata through the Wrapper]
```

The diagram describes the target workflow, not the current deployed MES.

## Identification and tool selection

The [File Format Identification Service (FFIS)](https://eosc-eden.github.io/arkivum-ffis/) supplies candidate identifiers, including PRONOM IDs. The File Format Service (FFS) is intended to use an available format identifier to determine applicable metadata extraction tools. Tool lookup generally relies on a PRONOM identifier, so identification needs to finish before the dependent extraction step runs.

## Extraction tools

Apache Tika is already used within Arkivum. Examples of other tools that may be selected in an EDEN metadata-extraction workflow include:

| Tool | Example use |
| --- | --- |
| ExifTool | Embedded image and other file metadata |
| ImageMagick | Image properties |
| ffprobe, MediaInfo | Audio and video properties |
| JHOVE, veraPDF | Format-specific characterisation or validation of applicable files |

These are examples from the development scope, not a confirmed list of tools deployed by Arkivum MES.

## Preserving multiple tool results

One design option under consideration is to extend the ingest enrichment service to coordinate FFIS, FFS and MES in order. Another is to retain extracted metadata from each tool in a dedicated system metadata namespace, recording its source and a structured payload such as JSON or XML.

The namespace structure, selection policy, extractor versions, language/encoding reporting and public result contract are still to be established. No new storage schema or deployment arrangement is committed to by this documentation.
