# Arkivum Metadata Extraction Service (MES)

The Arkivum Metadata Extraction Service (MES) will provide metadata extraction from files.  The Arkivum MES will be made available through the Arkivum EDEN Wrapper and aligned with the EOSC EDEN MES specification as far as practicable.

The Arkivum MES is not yet available. 

## Current functionality

Arkivum already uses Apache Tika to detect file media types and select appropriate metadata extractors. For example, image files may provide EXIF metadata. 

This initial support for metadata extraction is already available through the [Arkivum Data Quality Assessment service](https://eosc-eden.github.io/arkivum-dqa/).

## Planned functionality

The Arkivum MES service will use file format identification to guide the selection and execution of appropriate metadata extraction tools. It will return available extracted metadata to the user through the Wrapper. Language and character-encoding identification are also planned.

- [Planned extraction workflow](explanation/development.md)
- [Service access and availability](reference/service-access.md)
- [EDEN MES specification](specification.md)
