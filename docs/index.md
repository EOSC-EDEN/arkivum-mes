# Arkivum Metadata Extraction Service (MES)

The Metadata Extraction Service will provide file metadata extraction through the Arkivum EDEN Wrapper, aligned with the EDEN MES specification as far as practicable.

!!! note "Under development"
    The standalone Arkivum MES is not yet available. The planned service location is `<wrapper-base-url>/mes`. This is a future service route, not a currently callable API.

## Current functionality

Arkivum already uses Apache Tika to detect file media types and select appropriate metadata extractors. For example, image files may provide EXIF metadata. Some metadata extraction is already accessible through the [Data Quality Assessment service](https://eosc-eden.github.io/arkivum-dqa/).

Existing DQA metadata extraction remains available while the separate MES is developed.

## Planned functionality

The standalone service will use format identification to guide the selection and execution of appropriate metadata extraction tools. It will return available extracted metadata to the user through the Wrapper. Language and character-encoding identification are also planned.

- [Planned extraction workflow](explanation/development.md)
- [Service access and availability](reference/service-access.md)
- [EDEN MES specification](specification.md)
