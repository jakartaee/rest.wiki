# Release Schedule

## Latest Release ##
* **[JAX-RS 2.1.6](https://github.com/eclipse-ee4j/jaxrs-api/milestone/12)** - PUBLISHED - 2019-09-5 - JAX-RS 2.1.5 plus bug changes for Jakarta EE 8 release.

## Further Plan ##
**The information below is _preliminary_ and _subject to ongoing change_!**
* **JAX-RS 2.2** - IN PROGRESS - (Q1 2019) - More or less JAX-RS 2.1.5 plus Java SE Bootstrap API; Package namespace `jakarta.ws.rs` - *Will follow ASAP once Jakarta EE 8 is delivered.*
* **JAX-RS 2.3** - PLANNED - (Q2 2019) - _Deprecating_ `@Context`: Implementors MUST provide CDI; applications MAY use CDI. Support for `ContextResolver<Jsonb>`.
* **JAX-RS 2.4** - PLANNED - (TBD) - JPMS, Java 9+
* **JAX-RS 3.0** - PLANNED (Q4 2019) - _Removing_ `@Context`: Applications MUST use CDI
* **JAX-RS 3.1** - PLANNED (TBD) - Support for Flow API, _possibly_ NIO

If you think there is an _essential_ target missing, please [file an issue](https://github.com/eclipse-ee4j/jaxrs-api/issues/new).

To learn about the current state, please check for open issues per milestone [open issues per milestone](https://github.com/eclipse-ee4j/jaxrs-api/milestones?state=open) in the tracker.