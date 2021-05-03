# Release Schedule

## Latest Releases ##
* **[JAX-RS 2.1.6](https://github.com/eclipse-ee4j/jaxrs-api/milestone/12?closed=1)** - PUBLISHED - 2019-08-09 - JAX-RS 2.1.5 plus changes for Jakarta EE 8 release.
* **[Jakarta REST 3.0](https://github.com/eclipse-ee4j/jaxrs-api/milestone/6?closed=1)** - PUBLISHED - 2019-11-05 - New package namespace `jakarta.ws.rs` plus non-API changes (i.e. TCK fixes, Javadoc/spec clarifications, etc.).

## Further Plan ##
**The information below is _preliminary_ and _subject to ongoing change_!**
* **Jakarta REST 3.1** - PLANNED - (Q3 2021) - [release page](https://jakarta.ee/specifications/restful-ws/3.1/) - Java SE Bootstrap API. _Deprecating_ `@Context`: Implementors MUST provide CDI; applications MAY use CDI. Support for `ContextResolver<Jsonb>`. Support for Multipart request/responses. Automatic loading of provider extensions.
* **Jakarta REST 3.2** - PLANNED - (TBD) - JPMS, Java 9+, possible type-safe REST client API.
* **Jakarta REST 4.0** - PLANNED (Q4 2021) - _Removing_ `@Context`: Applications MUST use CDI. Likely targeting Jakarta EE 10.
* **Jakarta REST 4.1** - PLANNED (TBD) - Support for Flow API, _possibly_ NIO

If you think there is an _essential_ target missing, please [file an issue](https://github.com/eclipse-ee4j/jaxrs-api/issues/new).

To learn about the current state, please check for open issues per milestone [open issues per milestone](https://github.com/eclipse-ee4j/jaxrs-api/milestones?state=open) in the tracker.