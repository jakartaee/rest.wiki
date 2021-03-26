# About this page
***
_Use this page to discuss proposals for Jakarta REST 3.1 API. The main goal of this release is to start deprecation of `@Context` in favor of `@Inject` in preparation for Jakarta REST._
***
# Proposed Changes
* Implementations MUST support `@Inject`.
* Application MAY use `@Inject`.
* Support for `ContextResolver<Jsonb>` - Issue [#742](https://github.com/eclipse-ee4j/jaxrs-api/issues/742)
* Support for `multipart/form-data` - Issue [#418](https://github.com/eclipse-ee4j/jaxrs-api/issues/418) / PR [#948](https://github.com/eclipse-ee4j/jaxrs-api/pull/948)
# Open Questions
* Implementations MUST bring a bundled CDI 2.0 implementation? Alternative is that application has choice of CDI 2.0 implementation and Jakarta REST implementation MUST provide a CDI 2.0 Extension to support it.

(See discussion at https://github.com/eclipse-ee4j/jaxrs-api/issues/930)