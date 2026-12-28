# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [4.0.1] - 2026-12-28

### Fixed

- Every path parameter is now declared in the OpenAPI document. A `:param` the route's `params` schema doesn't name, such as one in a shared prefix or in the path a router is mounted at, used to appear in the path template with no matching parameter, which is invalid OpenAPI and left clients that build requests from the document no way to fill it. It is now documented as a required string; parameters the `params` schema names are documented from the schema, as before. ([#34])
- A router mounted at a path with parameters (`app.use('/orgs/:org', router)`) is documented under `/orgs/{org}/...` instead of the literal `/orgs/:org/...`. ([#34])

## [4.0.0] - 2026-10-28

**Breaking changes:**

- Requests missing a required header now fail validation with a 400.
- Errors other than Zod validation failures thrown while parsing are passed to `next()` unchanged instead of becoming 400s.
- `generateOpenAPIDocument()` and `registerSecurityScheme()` are typed instead of `any`, so code reading into the document may need optional chaining.

Details are in the entries below.

### Changed

- **Breaking:** required headers are now enforced. A request missing a header that the route's header schema (or the default header schema) requires fails validation with a 400, as the OpenAPI document already said. Previously every header was validated as optional, so the handler ran with the header `undefined`. Mark headers that may be absent with `.optional()` or `.default()`. ([#24])
- **Breaking:** only Zod validation failures become 400 "Validation failed" errors. Any other error thrown while parsing, such as a bug in a `.transform()`, is now passed to `next()` unchanged, so Express answers it with a 500 by default. Previously it became a 400 that blamed the client and sent the internal error message as `err.errors`, which is now always an array of Zod issues. Report expected failures from a refinement with `.refine()` or `ctx.addIssue()`; they're still 400s. ([#24])
- **Breaking (types):** `generateOpenAPIDocument()` now returns the `OpenAPIDocument` type (the OpenAPI 3.0 document type from zod-to-openapi) instead of `any`, and `registerSecurityScheme()` takes a `SecuritySchemeObject` instead of `any`. Code that reads into the document may need optional chaining where the OpenAPI types mark a field optional, for example `doc.paths['/users'].get?.summary` and `doc.components?.securitySchemes`. Invalid security scheme objects are now compile errors. Both types are exported. ([#24])
- Header names in header schemas are now matched case-insensitively, so `'X-Api-Key'` finds the incoming `x-api-key`. ([#24])

## [3.1.0] - 2026-10-28

### Added

- The package now includes the MIT `LICENSE` file. ([#21])

### Changed

- `generateOpenAPIDocument()` now throws when two registries in the document (the app's and its mounted routers') define a component with the same name but different contents, such as two different schemas both named `User`. Previously one was kept silently and routes referencing the other were documented wrongly. Identical definitions are still allowed. ([#23])

### Fixed

- Routers mounted with `use()` are now documented when passed after other middleware (`app.use('/api', auth, router)`), inside arrays (`app.use('/api', [router])`), or under an array of paths (`app.use(['/v1', '/v2'], router)`). The `use()` types now accept these forms too. ([#23])
- Security schemes and other components registered on a mounted router's registry are now included in the app's document. ([#23])
- Coerced parameters (`z.coerce.*`) in the query string and headers are now documented as required unless optional or defaulted, and without `nullable: true`. ([#23])

### Security

- Generating the app's OpenAPI document no longer adds the routes of mounted routers to the app's registry again on every call. Apps that generate the document per request, such as a docs endpoint, grew in memory and slowed down with each request ([GHSA-w686-3925-7pp4]). ([#23])

## [3.0.0] - 2026-10-28

**Breaking changes:**

- On validation failures, `err.errors` is now an array of Zod issues instead of a JSON string.
- On Express 5, `req.query` now holds the validated values (for example the number `5` instead of the string `"5"` for a `z.coerce.number()` field), matching Express 4 and `req.parsed.query`.
- The compiled output requires Node.js 16.11 or later.

Details are in the entries below.

### Added

- `AnyZodObject` type, used as the bound for object-schema generics. It accepts strict, loose and catchall object schemas. ([#6])
- `MountInfo` type is now exported. ([#6])
- Releases are published from GitHub Actions with npm provenance, so each version on npm can be traced to the commit and workflow that built it. ([#8])

### Changed

- Upgraded `@asteasolutions/zod-to-openapi` to ^9.1.0 and `zod` to ^4.6.7. ([#6])
- Compiled output now targets ES2022 (previously ES2019), which requires Node.js 16.11 or later. ([#6])

### Removed

- `tsx` is no longer a runtime dependency. It was only used by the demo script. ([#6])

### Fixed

- Routes on routers nested inside other routers (for example `usersRouter.use('/admin', adminRouter)`) now appear in the app's OpenAPI document. This includes routers nested after their parent was mounted. ([#5])
- Validation errors now set `err.errors` to the array of Zod issues, as documented. Since the Zod 4 upgrade it had been a JSON string. If you `JSON.parse`d it, read the array directly instead. The original `ZodError` is now attached as `err.cause`. ([#6])
- Path parameters are now always marked `required: true` in the OpenAPI document, as the spec requires. Coerced schemas such as `z.coerce.number()` were documented as optional. ([#7])
- On Express 5, validated query values are now written back onto `req.query`, as on Express 4. Express 5 re-parses `req.query` on every access, so coerced values and defaults were lost there; only `req.parsed.query` had them. ([#7])
- `ExpressPlusApplication` and `RouterPlus` can be used where Express expects a request handler, so `http.createServer(app)` and supertest's `request(app)` now type-check. ([#6])

## [2.1.1] - 2025-11-19

### Fixed

- `use()` on enhanced apps and routers now accepts error-handling middleware (`(err, req, res, next)`) without type errors.

## [2.1.0] - 2025-11-18

### Added

- README sections on error handling, helper functions, TypeScript support, and troubleshooting.
- `repository`, `bugs` and `homepage` metadata in `package.json`.

## [2.0.2] - 2025-11-18

### Fixed

- `plus()` overloads now correctly infer `ExpressPlusReturn` for Express apps and `RouterPlusReturn` for routers. Previously this could fail with errors like "Property 'app' does not exist on type 'RouterPlusReturn'".

## [2.0.1] - 2025-11-18

No changes; the published package is identical to 2.0.0.

## [2.0.0] - 2025-11-18

### Added

- Unified `plus()` function. `plus(app)` enhances an Express application, `plus(router)` enhances an existing router, and `plus()` creates a new enhanced router.
- `plusRouter` as an alias of `routerPlus`.

## [1.0.0] - 2025-11-18

Initial release.

### Added

- Route methods (`get`, `post`, `put`, `delete`, `patch`, `options`, `head`) accept an options object with Zod schemas for `body`, `params`, `query` and `headers`. Requests are validated, and parsed values are available on `req.parsed`.
- OpenAPI 3.0 document generation from route definitions via `@asteasolutions/zod-to-openapi`.
- Enhanced routers whose routes appear in the app's OpenAPI document under their mount path.
- Chainable registry configuration: `setInfo`, `addServer`, `setDefaultQuerySchema`, `setDefaultHeaderSchema`, `setDefaultResponses`, and `registerSecurityScheme`.
- Supports Zod 4 and Express 4 or 5.

[Unreleased]: https://github.com/wankdanker/plus-express/compare/v4.0.1...HEAD
[4.0.1]: https://github.com/wankdanker/plus-express/compare/v4.0.0...v4.0.1
[4.0.0]: https://github.com/wankdanker/plus-express/compare/v3.1.0...v4.0.0
[3.1.0]: https://github.com/wankdanker/plus-express/compare/v3.0.0...v3.1.0
[3.0.0]: https://github.com/wankdanker/plus-express/compare/v2.1.1...v3.0.0
[2.1.1]: https://github.com/wankdanker/plus-express/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/wankdanker/plus-express/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/wankdanker/plus-express/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/wankdanker/plus-express/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/wankdanker/plus-express/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/wankdanker/plus-express/tree/v1.0.0
[#5]: https://github.com/wankdanker/plus-express/pull/5
[#6]: https://github.com/wankdanker/plus-express/pull/6
[#7]: https://github.com/wankdanker/plus-express/pull/7
[#8]: https://github.com/wankdanker/plus-express/pull/8
[#21]: https://github.com/wankdanker/plus-express/pull/21
[#23]: https://github.com/wankdanker/plus-express/pull/23
[#24]: https://github.com/wankdanker/plus-express/pull/24
[#34]: https://github.com/wankdanker/plus-express/pull/34
[GHSA-w686-3925-7pp4]: https://github.com/wankdanker/plus-express/security/advisories/GHSA-w686-3925-7pp4
