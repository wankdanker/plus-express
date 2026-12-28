# PlusExpress

PlusExpress is a powerful library that enhances Express.js with:

1. **Type-safe validation** - Validate requests using Zod schemas
2. **Automatic OpenAPI documentation** - Generate OpenAPI/Swagger docs from your routes
3. **Enhanced route definitions** - Cleaner, more intuitive API for defining routes

## Installation

```bash
npm install plus-express
```

PlusExpress has `express` as a peer dependency, so make sure you have it installed:

```bash
npm install express
```

**Note**: Zod is included as a dependency, so you don't need to install it separately. PlusExpress re-exports Zod for your convenience.

## Quick Start

```typescript
import express from 'express';
import { plus, z } from 'plus-express';

// Initialize PlusExpress with an existing Express app
const { app, registry } = plus(express());

// Configure the registry using the builder pattern
registry
  .setInfo({
    title: 'My API',
    version: '1.0.0',
    description: 'My awesome API'
  })
  .addServer({
    url: 'http://localhost:3000',
    description: 'Development server'
  })
  .registerSecurityScheme('ApiKeyAuth', {
    type: 'apiKey',
    in: 'header',
    name: 'X-API-KEY'
  });

// Define routes with validation
app.get({
  path: '/users/:id',
  summary: 'Get a user by ID',
  params: z.object({
    id: z.string().uuid()
  }),
  responses: {
    200: {
      description: 'User retrieved successfully',
      content: {
        'application/json': {
          schema: z.object({
            id: z.string().uuid(),
            name: z.string(),
            email: z.string().email()
          })
        }
      }
    }
  }
}, (req, res) => {
  // TypeScript knows that req.parsed.params.id is a valid UUID string
  const userId = req.parsed.params.id;
  
  // Your route handler logic
  res.json({ id: userId, name: 'John Doe', email: 'john@example.com' });
});

// Generate OpenAPI documentation
app.get('/api-docs.json', (req, res) => {
  res.json(registry.generateOpenAPIDocument());
});

// Start the server
app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```

## Features

### Builder Pattern for Configuration

PlusExpress uses a fluent builder pattern for configuration:

```typescript
// Get the registry from plus
const { app, registry } = plus(express());

// Configure using chainable methods
registry
  .setInfo({
    title: 'My API',
    version: '1.0.0',
    description: 'My awesome API'
  })
  .addServer({
    url: 'http://localhost:3000',
    description: 'Development server'
  })
  .addServer({
    url: 'https://api.example.com',
    description: 'Production server'
  })
  .setDefaultQuerySchema(z.object({
    format: z.enum(['json', 'xml']).optional()
  }))
  .setDefaultHeaderSchema(z.object({
    'x-api-key': z.string().optional()
  }))
  .setDefaultResponses({
    400: {
      description: 'Bad Request',
      content: {
        'application/json': {
          schema: z.object({
            message: z.string(),
            errors: z.array(z.string())
          })
        }
      }
    }
  })
  .registerSecurityScheme('ApiKeyAuth', {
    type: 'apiKey',
    in: 'header',
    name: 'X-API-KEY'
  });
```

### Enhanced Routes with Type Safety

PlusExpress extends Express's route methods with additional signatures that support validation and documentation:

```typescript
// Standard Express route definition
app.get('/users', (req, res) => { /* ... */ });

// PlusExpress route with validation and docs
app.get({
  path: '/users',
  summary: 'Get all users',
  query: z.object({
    limit: z.number().optional(),
    offset: z.number().optional()
  })
}, (req, res) => {
  // TypeScript knows req.parsed.query.limit is a number or undefined
  const { limit, offset } = req.parsed.query;
  
  // Your route handler logic
});

// Alternative syntax with path as first argument
app.get('/users/:id', {
  summary: 'Get a user by ID',
  params: z.object({
    id: z.string()
  })
}, (req, res) => {
  // TypeScript knows req.parsed.params.id is a string
  const userId = req.parsed.params.id;
  
  // Your route handler logic
});
```

### Automatic Request Validation

PlusExpress automatically validates incoming requests against your Zod schemas:

```typescript
app.post({
  path: '/users',
  summary: 'Create a new user',
  body: z.object({
    name: z.string().min(2),
    email: z.string().email(),
    age: z.number().min(18)
  })
}, (req, res) => {
  // req.parsed.body is guaranteed to match the schema
  // If validation fails, an error response is automatically sent

  const { name, email, age } = req.parsed.body;
  
  // Your route handler logic
  res.json({ id: '123', name, email, age });
});
```

### Accessing Validated Data with req.parsed

PlusExpress adds a `parsed` namespace to the request object that contains all validated data:

```typescript
app.get({
  path: '/users/:id',
  params: z.object({ id: z.string().uuid() }),
  query: z.object({ details: z.boolean().optional() }),
  headers: z.object({ 'x-api-key': z.string() })
}, (req, res) => {
  // Access validated data through the parsed namespace
  const { id } = req.parsed.params;       // Typed as string & UUID
  const { details } = req.parsed.query;   // Typed as boolean | undefined
  const apiKey = req.parsed.headers['x-api-key']; // Typed as string
  
  // Your route handler logic
});
```

This keeps all validated data organized in a single namespace while maintaining compatibility with the original Express properties (`req.body`, `req.params`, etc.).

Headers the schema requires must be present, or the request fails validation; mark the others `.optional()`. Header names are matched case-insensitively, and headers the schema doesn't list are left alone.

### Enhanced Routers

PlusExpress provides a unified `plus()` function that works for both apps and routers:

```typescript
import { plus } from 'plus-express';

// Create a new enhanced router (plus() with no arguments)
const { router, registry } = plus();

// Configure the router's registry
registry.setInfo({
  title: 'User API',
  version: '1.0.0'
});

// Use the enhanced router like the app
router.get({
  path: '/products',
  summary: 'Get all products',
  query: z.object({
    category: z.string().optional()
  })
}, (req, res) => {
  // Your handler logic
});

// Add the router to your app
app.use('/api', router);
```

## Composing Routers

PlusExpress automatically handles router composition, correctly combining OpenAPI specifications from multiple routers and respecting mount paths:

```typescript
// Create multiple routers using the unified plus() function
const { router: usersRouter } = plus();
const { router: productsRouter } = plus();
const { router: adminRouter } = plus();

// Define routes on each router
usersRouter.get('/profile', /* ... */);
productsRouter.get('/catalog', /* ... */);
adminRouter.get('/stats', /* ... */);

// Compose routers with nesting
usersRouter.use('/admin', adminRouter);  // Nested router

// Mount routers at different paths
app.use('/api/v1/users', usersRouter);
app.use('/api/v1/products', productsRouter);

// The OpenAPI documentation will automatically include all routes
// with correct paths:
// - /api/v1/users/profile
// - /api/v1/users/admin/stats
// - /api/v1/products/catalog
```

### How Router Composition Works

PlusExpress uses a smart tracking system to handle router composition:

1. Each `RouterPlus` instance is marked with its registry
2. When a router is mounted (via `app.use()` or `router.use()`), the mount path is registered
3. When generating OpenAPI documentation, all registries are combined
4. Paths are automatically adjusted to include the mount paths

This works with any level of nesting, allowing you to organize your API however you prefer while maintaining correct documentation.

## Error Handling

When validation fails, the middleware skips your route handler and passes an error to Express's error handling (`next(err)`) with a standardized shape:

### Validation Error Format

```typescript
{
  status: 400,
  message: "Validation failed",
  errors: [ // Zod issues
    {
      expected: "string",
      code: "invalid_type",
      path: ["name"],
      message: "Invalid input: expected string, received number"
    }
  ],
  cause: ZodError // the original error
}
```

Without a custom error handler, Express's default handler responds with status 400. Add your own to send the `errors` array to clients.

Only Zod validation failures are reported this way. Any other error thrown while parsing, such as a bug in a `.transform()`, is passed to `next()` unchanged, so Express treats it as a server error (500). To reject a value from a refinement, use `.refine()` or `ctx.addIssue()`, which produce validation errors.

### Custom Error Handling

You can add your own error handler to customize error responses:

```typescript
app.use((err: any, req: express.Request, res: express.Response, next: express.NextFunction) => {
  const status = err.status || 500;
  const message = err.message || 'Internal Server Error';

  // Custom error logging
  console.error(`Error ${status}:`, message);

  res.status(status).json({
    status,
    message,
    errors: err.errors,
    // Add custom fields
    timestamp: new Date().toISOString(),
    path: req.path
  });
});
```

## OpenAPI Documentation

PlusExpress automatically generates OpenAPI documentation based on your route definitions and registry configuration:

```typescript
// Serve OpenAPI documentation
app.get('/api-docs.json', (req, res) => {
  res.json(registry.generateOpenAPIDocument());
});

// Optional: Serve Swagger UI (requires swagger-ui-express)
import swaggerUi from 'swagger-ui-express';

app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(null, {
  swaggerUrl: '/api-docs.json'
}));
```

Every `:param` in a route's path, or in the path a router is mounted at, is documented as a path parameter. A parameter the route's `params` schema names is documented from that schema; any other is documented as a required string, which is what Express passes to the handler. So `app.use('/orgs/:org', router)` documents `org` on each of the router's routes, and a route can describe a parameter, or give it a stricter type, by naming it in `params`.

## API Reference

### plus()

The unified `plus()` function works with both Express applications and routers. It automatically detects the type and applies the appropriate enhancements:

```typescript
// Enhance an Express application
const { app, registry } = plus(express());

// Create a new enhanced router
const { router, registry } = plus();

// Enhance an existing router
const existingRouter = express.Router();
const { router, registry } = plus(existingRouter);
```

For those who prefer explicit naming, `plusRouter()` is also available as an alias:

```typescript
import { plusRouter } from 'plus-express';
const { router, registry } = plusRouter();
```

### Registry Methods

The registry provides these chainable configuration methods:

- `setInfo(info)` - Set API title, version, and description
- `addServer(server)` - Add a server to the OpenAPI document
- `setDefaultQuerySchema(schema)` - Set default query schema for all routes
- `setDefaultHeaderSchema(schema)` - Set default header schema for all routes
- `setDefaultResponses(responses)` - Set default responses for all routes
- `registerSecurityScheme(name, scheme)` - Add a security scheme (typed as an OpenAPI security scheme object)
- `generateOpenAPIDocument(config?)` - Generate the OpenAPI document (typed as `OpenAPIDocument`)
- `getRawRegistry()` - Get the underlying OpenAPI registry

### Additional Helper Functions

PlusExpress also exports convenience factory functions:

#### createExpressPlus()

Creates an enhanced Express application, optionally creating a new Express app if none is provided:

```typescript
import { createExpressPlus } from 'plus-express';

// Creates a new Express app automatically
const { app, registry } = createExpressPlus();

// Or enhance an existing app
import express from 'express';
const existingApp = express();
const { app, registry } = createExpressPlus(existingApp);
```

**Note**: This requires Express to be installed as it uses `require('express')` internally when no app is provided.

#### createRouterPlus()

Creates an enhanced Express router:

```typescript
import { createRouterPlus } from 'plus-express';

// Create a new router
const { router, registry } = createRouterPlus();

// Or enhance an existing router
import express from 'express';
const existingRouter = express.Router();
const { router, registry } = createRouterPlus(existingRouter);
```

### TypeScript Support

PlusExpress is written in TypeScript and exports all its types for your use:

```typescript
import {
  // Main types
  ExpressPlusApplication,
  RouterPlus,
  Registry,

  // Configuration types
  ApiOptions,
  OpenAPIConfig,
  EndpointOptions,
  ResponseObject,

  // Request types
  ValidatedRequest,
  TypedExpressHandler,

  // Utility types
  HttpMethod,
  InferZodType,

  // Return types
  ExpressPlusReturn,
  RouterPlusReturn
} from 'plus-express';
```

The `ValidatedRequest` type is particularly useful for adding custom middleware:

```typescript
import { ValidatedRequest, TypedExpressHandler } from 'plus-express';
import { z } from 'plus-express';

// Custom middleware with type safety
const authMiddleware: TypedExpressHandler<
  undefined,  // body
  undefined,  // params
  z.ZodObject<{ token: z.ZodString }>,  // query
  undefined   // headers
> = (req, res, next) => {
  // TypeScript knows req.parsed.query.token is a string
  const token = req.parsed.query.token;

  // Your auth logic
  next();
};
```

## Troubleshooting

### Express peer dependency warning

If you see a peer dependency warning, ensure you have Express installed:

```bash
npm install express
```

PlusExpress supports Express 4.17.1+ and Express 5.x.

### Type errors with Express methods

If you encounter TypeScript errors with Express methods, ensure you have the latest types:

```bash
npm install --save-dev @types/express
```

### Validation not working

Make sure you're accessing validated data through `req.parsed` rather than the original `req.body`, `req.params`, etc.:

```typescript
// ✅ Correct - uses validated data
const { id } = req.parsed.params;

// ❌ Wrong - bypasses validation
const { id } = req.params;
```

Note: PlusExpress does update the original properties for backward compatibility, but using `req.parsed` is recommended for clarity and type safety.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

The repository uses pnpm, pinned in `package.json`. Run `corepack enable pnpm`, then `pnpm install`.

Add an entry for any user-facing change under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

MIT. See [LICENSE](LICENSE).