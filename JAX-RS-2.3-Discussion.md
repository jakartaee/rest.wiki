# About this page
***
_Use this page to discuss proposals for JAX-RS 2.3 API. The main goal of this release is to start deprecation of `@Context` in favor of `@Inject` in preparation for JAX-RS 3.0._
***
# Proposed Changes
* Implementations MUST support `@Inject`.
* Application MAY use `@Inject`.
* Support for `ContextResolver<Jsonb>`
# Open Questions
* Implementations MUST bring a bundled CDI 2.0 implementation? Alternative is that application has choice of CDI 2.0 implementation and JAX-RS implementation MUST provide a CDI 2.0 Extension to support it.