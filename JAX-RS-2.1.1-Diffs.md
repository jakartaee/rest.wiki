## Summary of changes

* Fixed typos and invalid HTML
* Clarify use of `@Provider`

## Actual diff excluding pom

```
diff --git a/jaxrs-api/src/main/java/javax/ws/rs/FormParam.java b/jaxrs-api/src/main/java/javax/ws/rs/FormParam.java
index ed85ac5..de5b182 100644
--- a/jaxrs-api/src/main/java/javax/ws/rs/FormParam.java
+++ b/jaxrs-api/src/main/java/javax/ws/rs/FormParam.java
@@ -35,11 +35,11 @@ import java.lang.annotation.Target;
  * <li>Be a primitive type</li>
  * <li>Have a constructor that accepts a single {@code String} argument</li>
  * <li>Have a static method named {@code valueOf} or {@code fromString}
- * that accepts a single</li>
+ * that accepts a single {@code String} argument (see, for example,
+ * {@link Integer#valueOf(String)})</li>
  * <li>Have a registered implementation of {@link javax.ws.rs.ext.ParamConverterProvider}
  * JAX-RS extension SPI that returns a {@link javax.ws.rs.ext.ParamConverter}
  * instance capable of a "from string" conversion for the type.</li>
- * {@code String} argument (see, for example, {@link Integer#valueOf(String)})</li>
  * <li>Be {@code List<T>}, {@code Set<T>} or
  * {@code SortedSet<T>}, where {@code T} satisfies 2, 3 or 4 above.
  * The resulting collection is read-only.</li>
diff --git a/jaxrs-api/src/main/java/javax/ws/rs/client/ClientRequestFilter.java b/jaxrs-api/src/main/java/javax/ws/rs/client/ClientRequestFilter.java
index 62942f9..bea76af 100644
--- a/jaxrs-api/src/main/java/javax/ws/rs/client/ClientRequestFilter.java
+++ b/jaxrs-api/src/main/java/javax/ws/rs/client/ClientRequestFilter.java
@@ -22,8 +22,8 @@ import java.io.IOException;
  * An extension interface implemented by client request filters.
  *
  * Filters implementing this interface MUST be annotated with
- * {@link javax.ws.rs.ext.Provider &#64;Provider}. This type of filters is supported
- * only as part of the Client API.
+ * {@link javax.ws.rs.ext.Provider &#64;Provider} to be discovered by the JAX-RS
+ * runtime. This type of filters is supported only as part of the Client API.
  *
  * @author Marek Potociar
  * @author Santiago Pericas-Geertsen
diff --git a/jaxrs-api/src/main/java/javax/ws/rs/client/ClientResponseFilter.java b/jaxrs-api/src/main/java/javax/ws/rs/client/ClientResponseFilter.java
index 2b87aa0..dfddc22 100644
--- a/jaxrs-api/src/main/java/javax/ws/rs/client/ClientResponseFilter.java
+++ b/jaxrs-api/src/main/java/javax/ws/rs/client/ClientResponseFilter.java
@@ -22,8 +22,8 @@ import java.io.IOException;
  * An extension interface implemented by client response filters.
  *
  * Filters implementing this interface MUST be annotated with
- * {@link javax.ws.rs.ext.Provider &#64;Provider}. This type of filters is supported
- * only as part of the Client API.
+ * {@link javax.ws.rs.ext.Provider &#64;Provider} to be discovered by the JAX-RS
+ * runtime. This type of filters is supported only as part of the Client API.
  *
  * @author Marek Potociar
  * @author Santiago Pericas-Geertsen
@@ -35,7 +35,7 @@ public interface ClientResponseFilter {
     /**
      * Filter method called after a response has been provided for a request
      * (either by a {@link ClientRequestFilter request filter} or when the
-     * HTTP invocation returns.
+     * HTTP invocation returns).
      *
      * Filters in the filter chain are ordered according to their {@code javax.annotation.Priority}
      * class-level annotation value.
diff --git a/jaxrs-api/src/main/java/javax/ws/rs/container/AsyncResponse.java b/jaxrs-api/src/main/java/javax/ws/rs/container/AsyncResponse.java
index a99c8e9..3b4282d 100644
--- a/jaxrs-api/src/main/java/javax/ws/rs/container/AsyncResponse.java
+++ b/jaxrs-api/src/main/java/javax/ws/rs/container/AsyncResponse.java
@@ -37,7 +37,6 @@ import java.util.concurrent.TimeUnit;
  * <li>resuming the suspended request processing</li>
  * <li>canceling the suspended request processing</li>
  * </ul>
- * </p>
  * <p>
  * Following example demonstrates the use of the {@code AsyncResponse} for asynchronous
  * HTTP request processing:
diff --git a/jaxrs-api/src/main/java/javax/ws/rs/core/Feature.java b/jaxrs-api/src/main/java/javax/ws/rs/core/Feature.java
index 99034d3..bcee655 100644
--- a/jaxrs-api/src/main/java/javax/ws/rs/core/Feature.java
+++ b/jaxrs-api/src/main/java/javax/ws/rs/core/Feature.java
@@ -29,6 +29,12 @@ package javax.ws.rs.core;
  * for the facility or conceptual domain it represents, such as registering additional contract providers,
  * including nested features and/or specifying domain-specific properties.
  * </p>
+ * <p>
+ * Features implementing this interface MAY be annotated with the {@link javax.ws.rs.ext.Provider &#64;Provider}
+ * annotation in order to be discovered by the JAX-RS runtime when scanning for resources and providers.
+ * Please note that this will only work for server side features. Features for the JAX-RS client must
+ * be registered programmatically.
+ * </p>
  *
  * @author Marek Potociar
  * @since 2.0
diff --git a/jaxrs-api/src/main/java/javax/ws/rs/core/Link.java b/jaxrs-api/src/main/java/javax/ws/rs/core/Link.java
index 69435a0..cbb6d54 100644
--- a/jaxrs-api/src/main/java/javax/ws/rs/core/Link.java
+++ b/jaxrs-api/src/main/java/javax/ws/rs/core/Link.java
@@ -32,7 +32,7 @@ import javax.xml.namespace.QName;
 /**
  * <p>Class representing hypermedia links. A hypermedia link may include additional
  * parameters beyond its underlying URI. Parameters such as {@code rel} or {@code type}
- * provide additional meta-data. Links in responses can be <emph>followed</emph> by
+ * provide additional meta-data. Links in responses can be <em>followed</em> by
  * creating an {@link javax.ws.rs.client.Invocation.Builder} or a
  * {@link javax.ws.rs.client.WebTarget}.</p>
  *
```