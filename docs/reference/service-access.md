# Service access and availability

| Item | Status |
| --- | --- |
| Standalone MES | Under development |
| Planned Wrapper service location | `<wrapper-base-url>/mes` |
| Registration and authentication | Shared Arkivum EDEN Wrapper |
| REST request, status and result contract | To be published after implementation |

The Wrapper is being reorganised to expose its services under separate service-specific paths. The planned MES route is relative to the assigned Wrapper base URL. It is not a promise about the eventual HTTP method, request subpaths or payload.

For account registration and access information, consult the [shared Wrapper documentation](https://github.com/EOSC-EDEN/wp2-arkivum-eden-wrapper).

Meanwhile, users requiring the metadata already supported by Arkivum can use the [DQA service](https://eosc-eden.github.io/arkivum-dqa/) and its existing content extraction option. DQA is not a standalone MES implementation.

Tutorials, request examples, result formats, deployment-specific limits and error handling will be published once the standalone service has been implemented and tested.
