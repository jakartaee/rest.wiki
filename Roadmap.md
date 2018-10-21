# Release Schedule

## Latest Release ##
* **[JAX-RS 2.1.2](https://github.com/eclipse-ee4j/jaxrs-api/milestone/8)** - PUBLISHED - 2018-10-06 - JAX-RS 2.1.1 plus bug fixes *using `jakarta.*` prefixed [Maven coordinates](https://search.maven.org/search?q=g:jakarta.ws.rs%20a:jakarta.ws.rs-api).

## Further Plan ##
**The information below is _preliminary_ and _subject to ongoing change_!**
* **JAX-RS 2.1.3** - DISCUSSION - (TBA) - [#681](https://github.com/eclipse-ee4j/jaxrs-api/issues/681): [@jansupol](https://github.com/jansupol) requested another re-release of 2.1 due to OSGi problems.
* **JAX-RS 2.2** - IN PROGRESS - (Autumn 2018) - More or less `master` plus Java SE Bootstrap API
* **JAX-RS 2.3** - PLANNED - (Winter 2018) - _Deprecating_ `@Context`: Impementors MUST provide CDI; applications MAY use CDI.
* **JAX-RS 2.4** - PLANNED - (Springtime 2019) - JPMS, Java 9+
* **JAX-RS 3.0** - PLANNED (Summer 2019) - _Removing_ `@Context`: Applications MUST use CDI
* **JAX-RS 3.1** - PLANNED (Autumn 2019) - Support for Flow API, _possibly_ NIO

If you think there is an _essential_ target missing, please [file an issue](https://github.com/eclipse-ee4j/jaxrs-api/issues/new).

To learn about the current state, please check for open issues per milestone [open issues per milestone](https://github.com/eclipse-ee4j/jaxrs-api/milestones?state=open) in the tracker.