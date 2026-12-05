---
title: "Richardson Maturity Model: Modern .NET"
description: "A walkthrough of the Richardson Maturity Model for REST APIs, from plain RPC-style POX endpoints to hypermedia controls, mapped onto ASP.NET Core."
date: 2026-12-05 00:00:01 +0200
categories: .NET
tags: dotnet aspnet-core rest richardson-maturity-model http hateoas hypermedia api-design
# image:
#   path: /assets/img/title/richardson-maturity-model.png
#   alt: Richardson Maturity Model levels
---

<!-- DRAFT: outline only. Replace every TODO placeholder with the final content. -->

Intro paragraph: why REST maturity matters for .NET APIs and what this post covers. TODO.

## What is Richardson Maturity Model?

TODO: Define the model, credit Leonard Richardson, and explain that it grades how fully an API uses HTTP and REST constraints in four levels (0 to 3). Source: https://martinfowler.com/articles/richardsonMaturityModel.html

TODO: Note that the levels are a grading scale, not a strict checklist, and that higher is not always better for every API.

## Level 0

TODO: Describe the Swamp of POX: a single URI, one HTTP verb (usually POST), and XML/JSON payloads used as RPC-style messages.

TODO: Show a minimal example request and response.

> Placeholder: Compare HTTP semantics with ASP.NET Core tooling for this level.

## Level 1

TODO: Describe resources: many URIs, each identifying one resource, while still tunnelling every operation through a single verb.

TODO: Show a minimal example with multiple resource URIs.

> Placeholder: Compare HTTP semantics with ASP.NET Core tooling for this level.

## Level 2

TODO: Describe HTTP verbs used by their defined semantics (GET, POST, PUT, PATCH, DELETE), status codes, and caching or safety implications.

TODO: Show a minimal example with verb and status code usage.

> Placeholder: Compare HTTP semantics with ASP.NET Core tooling for this level.

## Level 3

TODO: Describe hypermedia controls (HATEOAS): responses include links that tell the client what it can do next.

TODO: Show a minimal example with links in the response body.

> Placeholder: Compare HTTP semantics with ASP.NET Core tooling for this level.

## Conclusion

TODO: Summarise the levels, when each one is a sensible target, and how the Modern .NET tooling supports them.

## References

- Martin Fowler, "Richardson Maturity Model: steps toward the glory of REST", https://martinfowler.com/articles/richardsonMaturityModel.html
- TODO: Add RFC 9110 (HTTP Semantics) and ASP.NET Core documentation links used in the post.
