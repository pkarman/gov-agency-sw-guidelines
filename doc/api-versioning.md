# API versioning and service contracts

Microservice architectures must rely heavily on well-understood API versioning and documented
service contracts, so that microservices can both reliably communicate with one another and remain
loosely coupled.

This document lays out patterns for versioning microservice APIs and how to document them.

For more background, consult the [White House API standards](https://github.com/WhiteHouse/api-standards)
and the [18F API Standards](https://github.com/18F/api-standards).

We assume all new APIs will use JSON.

## API versioning

### Interface

There are three common patterns for exposing API version names in HTTP:

- URL path (e.g. `/v1/foo`)
- Query (e.g. `/foo?version=v1`)
- HTTP request header (e.g. `Accept: application/my-api.v1` or `X-Version: v1`)

While all of these patterns have valid pros/cons, prefer the **URL path pattern**. It makes the most
clear and explicit connection between the public interface, file naming, and code namespacing, and
shows up most clearly in logs.

### Naming

The typical best practice for naming software versions is semantic, using a structured versioning
scheme (`MAJOR.MINOR.PATCH`) to clearly communicate the scope of changes:

- `MAJOR` version for breaking changes (e.g., `v1` to `v2`).
- `MINOR` version for backward-compatible features.
- `PATCH` version for backward-compatible bug fixes.

However, this semantic pattern can pose challenges for consumers of microservice APIs because
changing the version of an API will necessarily require changing the URL paths that consuming code
use. Especially as APIs evolve, the `MINOR` and `PATCH` values may change many times.

Use the `vN` `MAJOR` version name in URL paths as the public interface.

Return the full `MAJOR.MINOR.PATCH` version in API response header `X-Version` so that consumers can
fully understand the current version of the API.

Example:

```
GET /v1/foo/

< 200 OK
< X-Version: 1.2.3
```

## Service contracts

Use the [OpenAPI](https://learn.openapis.org/) standard, version
[3.1.0](https://spec.openapis.org/oas/v3.1.0.html) or newer.

Self-host your OpenAPI documentation at `/.well-known/api-catalog/` per
[RFC 9727](https://datatracker.ietf.org/doc/rfc9727/). This allows any consumer to discover the
documentation given the host name of your API.

### Errors

JSON APIs should follow [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) when returning 4xx
errors.

### Deprecations and warnings

APIs evolve and features change. If your service decides to remove a feature, it should be marked
`deprecated` in the OpenAPI documentation. It is only safe to remove deprecated features at `MAJOR`
version releases.

Use the HTTP response header `Deprecation` to indicate if a consumer has accessed a deprecated API
feature. The value should be the Unix epoch timestamp of when the feature was (or will be)
deprecated.

If you know the date of when the feature will be removed (e.g. the next `MAJOR` release) you should
include that using the `Sunset` response header.

In the case of multiple deprecations, combine them into a comma-delimited list in a single
`Deprecation` header. You should use only one `Sunset` value in the response, the earliest
applicable date.

See [RFC 9745](https://www.rfc-editor.org/rfc/rfc9745.html) for more details.
