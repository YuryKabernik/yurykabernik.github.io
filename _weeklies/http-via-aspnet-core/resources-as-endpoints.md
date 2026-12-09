---
title: "HTTP via ASP.NET Core: Resources as Endpoints"
description: "How ASP.NET Core implements HTTP resources as endpoints that routing matches to requests by URI."
categories:
  - Weeklies
  - HTTP via ASP.NET Core
tags: dotnet http aspnet-core routing endpoint uri resource minimal-api webapi
date: 2026-11-26 00:00:01 +0200
image:
  path: /assets/img/title/http-resource-to-endpoint-routing.png
  alt: Component diagram of HTTP resource addressing concepts and ASP.NET Core Map methods feeding the routing pipeline of UseRouting and UseEndpoints middleware components
---

An HTTP request targets a **resource**. HTTP doesn't constrain what kinds of things can be resources or how they're implemented. Instead, it defines how clients can address them in requests, using abstract URIs as identifiers.

The key design goal of HTTP is to separate a resource's identity from its actual location on the server.

- The client identifies the target resource using an abstract URI in the request;
- The server interprets the request URI to determine the effective target resource and apply the requested operation.

In ASP.NET Core, an **endpoint** is the practical implementation of an HTTP resource: it pairs a request handler with the metadata routing needs to select it. The application registers endpoints at startup and the routing system matches the target URI from the request line against them.

In an explicitly configured request pipeline, routing uses two middleware components:

- `UseRouting` performs the matching step, selecting the best-matching endpoint for the request.
- `UseEndpoints` invokes the handler belonging to the selected endpoint.

Some of the core endpoint types are:

- **Endpoint** - the abstract base class for all endpoints, exposing a display name, metadata, and a request handler delegate;
- **RouteEndpoint** - a sealed class that extends `Endpoint` with a route pattern and an order value that sets route priority.

A **route** pattern describes which request paths can select a route endpoint, and routing uses that pattern along with request details to choose a handler. Some of the core routing types are:

- **RoutePattern** - a sealed class representing a parsed route template, extracting path segments, parameters, and policies from the string pattern;
- **RoutePatternFactory** - a static class with factory methods for creating new route patterns from segments, parameters, and policies;
- **IEndpointRouteBuilder** - an interface for building routes and binding them to request handler delegates from the provided endpoint data sources.

Sealed `WebApplication` and `RouteGroupBuilder` classes both implement `IEndpointRouteBuilder`. These types expose `Map` methods for the frameworks and features enabled at application startup:

- `Map` overloads - a method registering a handler for a route pattern across any HTTP method;
- `MapMethods` overloads - a method registering a handler for a route pattern and a specified set of HTTP methods;
- `MapBlazorHub` overloads - a method mapping the SignalR hub endpoint used by Blazor Server;
- `MapRazorPages` - a method mapping Razor Pages endpoints;
- `MapControllerRoute` - a method mapping a conventional route pattern for MVC controllers;
- `MapStaticAssets` - a method mapping static files with build-time compression and fingerprinting;
- `MapOpenApi` - a method mapping the OpenAPI document endpoint;
- `MapHealthChecks` - a method mapping a health check endpoint;
- and much more...

When were the built-in Map* methods not enough, so you wrote your own IEndpointRouteBuilder extension?

I'd love to hear about your experience! ❤️

For more .NET notes, visit my website: [**{{ site.url | remove: "https://" | remove: "http://" }}**]({{ site.url }})

#dotnet #http #rfc7230 #rfc7231 #webdevelopment #aspnetcore #http-via-aspnet-core
