# ExpressWorks

### A clear starting point for dependable Node.js APIs.

ExpressWorks is a small, approachable foundation for building HTTP services with
Express. It keeps the request path easy to follow: validate at the edge, run
focused middleware, call a service, and return a predictable response.

Use this guide to get a local service running, understand the example API, and
adapt the conventions to your project.

{% callout type="info" title="What this guide describes" %}
ExpressWorks is a starter-project example. The routes and snippets below show a
recommended structure; connect them to your own database, authentication
provider, and deployment environment before using them in production.
{% /callout %}

---

## At a glance

| Area | Convention |
| --- | --- |
| Runtime | Node.js 20 or newer |
| HTTP layer | Express |
| Module style | ECMAScript modules |
| Validation | Validate incoming data before calling application services |
| Errors | One error-handling middleware at the end of the stack |
| Tests | Exercise routes through HTTP requests, not only helper functions |

## Why ExpressWorks?

An API can be small and still be easy to change. ExpressWorks favors a few
habits that make the next feature less surprising:

- **Keep HTTP concerns at the edge.** Routes translate requests into service
  calls; services own application decisions.
- **Make responses predictable.** Successful responses and errors use a
  consistent JSON shape.
- **Fail clearly.** Invalid input, missing records, and unexpected failures
  should not look alike.
- **Keep configuration outside source code.** Secrets and environment-specific
  values come from the runtime environment.
- **Test the behavior users depend on.** Check status codes, response bodies,
  and important side effects.

{% callout type="tip" title="Start small" %}
You do not need a large framework around ExpressWorks. Begin with a health
route, one feature route, and a test. Add layers only when they make a real
boundary clearer.
{% /callout %}

## Quick start

### Requirements

- Node.js 20+
- npm 10+ (or a compatible package manager)
- Git

{% steps %}

1. **Clone the project.** Replace the example URL with your repository URL.

   ```bash
   git clone https://github.com/your-account/expressworks.git
   cd expressworks
   ```

2. **Install dependencies.**

   ```bash
   npm install
   ```

3. **Create your local configuration.** Copy the example environment file if
   the repository provides one, then set the values your service requires.

   ```bash
   cp .env.example .env
   ```

4. **Start the development server.**

   ```bash
   npm run dev
   ```

5. **Check that the service is responding.**

   ```bash
   curl http://localhost:3000/health
   ```

{% /steps %}

{% callout type="warning" title="Keep secrets out of Git" %}
Do not commit `.env`, access tokens, private keys, or production credentials.
Commit an `.env.example` containing variable names and safe sample values only.
{% /callout %}

## Install with your package manager

The examples use npm, but the same project can be installed with another Node
package manager.

{% tabs %}

### npm

```bash
npm install
npm run dev
```

### pnpm

```bash
pnpm install
pnpm dev
```

### yarn

```bash
yarn install
yarn dev
```

{% /tabs %}

## A typical request

The request moves through a short sequence of responsibilities. Each stage
should either pass a useful value forward or stop with an explicit error.

{% diagram %}

```text
HTTP request
    |
    v
Request ID -> JSON parser -> Authentication -> Route validation
                                              |
                                              v
                                      Application service
                                              |
                                              v
                                      Data repository
                                              |
                         +--------------------+--------------------+
                         |                                         |
                         v                                         v
                    JSON response                         Error middleware
```

{% /diagram %}

### Suggested project layout

```text
src/
  app.js                 # Build the Express application
  server.js              # Start listening on the configured port
  routes/
    health.routes.js     # Liveness and readiness endpoints
    tasks.routes.js      # Task HTTP endpoints
  middleware/
    request-id.js        # Attach a request identifier
    validate.js          # Run request validation
    errors.js            # Convert thrown errors to HTTP responses
  services/
    tasks.service.js     # Application rules for tasks
  repositories/
    tasks.repository.js  # Persistence boundary
  errors/
    app-error.js         # Errors with intentional HTTP status codes
test/
  health.test.js
  tasks.test.js
```

Keep the HTTP app separate from the process entry point. That makes the app
easy to import in tests without opening a network port.

## Create the application

The app factory wires middleware and routes together. `server.js` is the only
place that calls `listen`.

{% code-group %}

### `src/app.js`

```js
import express from "express";
import { healthRouter } from "./routes/health.routes.js";
import { tasksRouter } from "./routes/tasks.routes.js";
import { requestId } from "./middleware/request-id.js";
import { errorHandler } from "./middleware/errors.js";

export function createApp() {
  const app = express();

  app.disable("x-powered-by");
  app.use(requestId);
  app.use(express.json({ limit: "100kb" }));

  app.use("/health", healthRouter);
  app.use("/api/v1/tasks", tasksRouter);

  app.use((_req, res) => {
    res.status(404).json({
      error: {
        code: "ROUTE_NOT_FOUND",
        message: "The requested route does not exist.",
      },
    });
  });

  app.use(errorHandler);
  return app;
}
```

### `src/server.js`

```js
import { createApp } from "./app.js";
import { loadConfig } from "./config.js";

const config = loadConfig();
const app = createApp();

app.listen(config.port, () => {
  console.log(`ExpressWorks listening on port ${config.port}`);
});
```

{% /code-group %}

{% callout type="info" title="Middleware order matters" %}
Register parsers and request context before routes. Register the not-found
handler after routes, and the error handler last so it can observe errors from
the whole stack.
{% /callout %}

## Configuration

Read environment variables once, validate them at startup, and pass the
resulting configuration to the parts of the app that need it.

| Variable | Required | Example | Purpose |
| --- | --- | --- | --- |
| `NODE_ENV` | No | `development` | Controls development-only behavior |
| `PORT` | No | `3000` | HTTP port; defaults to `3000` |
| `LOG_LEVEL` | No | `info` | Minimum level written by the logger |
| `DATABASE_URL` | For persistence | `mongodb://localhost:27017/expressworks` | Database connection |
| `CORS_ORIGIN` | For browser clients | `https://app.example.com` | Allowed web client origin |

Do not use a production database URL in a local `.env` file. Keep separate
values for local development, tests, preview environments, and production.

## Example feature: tasks

The sample API models a task with a stable identifier and a small set of fields:

```json
{
  "id": "tsk_01J8T3M5",
  "title": "Write the release notes",
  "completed": false,
  "createdAt": "2026-02-12T10:30:00.000Z"
}
```

### Routes

{% api-reference %}

| Method | Path | Purpose | Success |
| --- | --- | --- | --- |
| `GET` | `/health` | Check whether the process is responding | `200 OK` |
| `GET` | `/api/v1/tasks` | List tasks | `200 OK` |
| `POST` | `/api/v1/tasks` | Create a task | `201 Created` |
| `GET` | `/api/v1/tasks/:taskId` | Read one task | `200 OK` |
| `PATCH` | `/api/v1/tasks/:taskId` | Update task fields | `200 OK` |
| `DELETE` | `/api/v1/tasks/:taskId` | Remove a task | `204 No Content` |

{% /api-reference %}

### Create a task

```http
POST /api/v1/tasks HTTP/1.1
Content-Type: application/json
```

```json
{
  "title": "Review the API proposal"
}
```

Successful creation returns the new task and a `Location` header pointing to
its resource:

```http
HTTP/1.1 201 Created
Location: /api/v1/tasks/tsk_01J8T3M5
Content-Type: application/json
```

```json
{
  "data": {
    "id": "tsk_01J8T3M5",
    "title": "Review the API proposal",
    "completed": false,
    "createdAt": "2026-02-12T10:30:00.000Z"
  }
}
```

### Validate at the boundary

Validate the request before passing it to the service. Reject fields the
endpoint does not understand, and return enough detail for a caller to fix the
request without revealing internal implementation details.

{% code-group %}

### Route

```js
router.post("/", validate(createTaskSchema), async (req, res, next) => {
  try {
    const task = await tasksService.create(req.validatedBody);
    res
      .location(`/api/v1/tasks/${task.id}`)
      .status(201)
      .json({ data: task });
  } catch (error) {
    next(error);
  }
});
```

### Request schema

```js
export const createTaskSchema = {
  title: {
    type: "string",
    required: true,
    minLength: 1,
    maxLength: 160,
  },
};
```

{% /code-group %}

{% callout type="danger" title="Never trust client input" %}
Validation is not a substitute for authorization. Check that the signed-in user
may access or change the requested resource, even when its identifier is hard
to guess.
{% /callout %}

## Error responses

Use one response envelope so clients can handle failures consistently.

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "The request contains invalid fields.",
    "details": [
      {
        "field": "title",
        "issue": "must be at most 160 characters"
      }
    ],
    "requestId": "req_01J8T4A2"
  }
}
```

| Status | When to use it |
| --- | --- |
| `400` | The request is malformed or fails validation |
| `401` | Authentication is missing or invalid |
| `403` | The caller is authenticated but not allowed to perform the action |
| `404` | The route or requested resource does not exist |
| `409` | The request conflicts with the current resource state |
| `429` | The caller has exceeded a documented rate limit |
| `500` | An unexpected server failure occurred |

{% callout type="warning" title="Do not leak internals" %}
Log the full error on the server with its request ID. Return a safe message and
a stable error code to the client; do not send stack traces, SQL messages, or
secret values in production responses.
{% /callout %}

## Testing

Test the app through HTTP so the tests cover routing, middleware, status codes,
and response serialization together.

{% tabs %}

### Health check

```js
import { describe, expect, it } from "vitest";
import request from "supertest";
import { createApp } from "../src/app.js";

describe("GET /health", () => {
  it("reports that the service is alive", async () => {
    const response = await request(createApp()).get("/health");

    expect(response.status).toBe(200);
    expect(response.body).toEqual({ status: "ok" });
    expect(response.headers["x-request-id"]).toBeDefined();
  });
});
```

### Invalid task request

```js
it("rejects a task without a title", async () => {
  const response = await request(createApp())
    .post("/api/v1/tasks")
    .send({});

  expect(response.status).toBe(400);
  expect(response.body.error.code).toBe("VALIDATION_FAILED");
});
```

{% /tabs %}

### Test checklist

- Does every route return the documented status code?
- Are invalid and unexpected errors distinguishable?
- Does a missing resource return `404`, not an empty success response?
- Are authorization rules checked for both reads and writes?
- Do tests avoid depending on a developer's local database?
- Are timeouts and external services controlled in the test environment?

## Operational checks

### Health and readiness

Keep liveness and readiness separate when the service has dependencies:

- **Liveness** answers whether the process is alive and able to serve requests.
- **Readiness** answers whether the service is ready to receive production
  traffic, including any required dependency checks.

Do not make liveness fail just because a temporary downstream service is
unavailable; an orchestrator may repeatedly restart a healthy process.

### Logging

Every request should have a request ID. Include it with logs for route start,
important application decisions, and failures. Avoid logging authorization
headers, cookies, passwords, or full request bodies by default.

### Security baseline

- Set explicit body-size limits.
- Allow only the CORS origins the application needs.
- Use TLS at the public edge.
- Keep dependencies current and review security advisories.
- Apply authentication and per-resource authorization where required.
- Use a rate limit on public or expensive endpoints.
- Return generic server errors; retain diagnostic detail in protected logs.

{% callout type="success" title="Production readiness is a process" %}
Before release, verify configuration, database migrations, backups, logs,
monitoring, and rollback steps in the target environment. A successful local
request alone is not a production-readiness check.
{% /callout %}

## Troubleshooting

{% callout type="warning" title="The port is already in use" %}
Set `PORT` to an available local port, or stop the other process using the
configured port. Do not silently start on a different port if scripts or
health checks expect a specific one.
{% /callout %}

{% callout type="info" title="The browser reports a CORS error" %}
Confirm the request is reaching the intended API origin, then check the
configured allow-list. CORS controls which browser origins may read responses;
it is not authentication and does not protect an API from non-browser clients.
{% /callout %}

{% callout type="tip" title="A route returns 404 unexpectedly" %}
Check the mounted router prefix, HTTP method, and route parameter spelling.
Compare the final URL with the route table rather than changing the not-found
handler to return success.
{% /callout %}

## Deployment outline

{% steps %}

1. Run the test suite and a production build in CI.
2. Configure secrets and environment variables in the deployment platform.
3. Apply database migrations as a controlled release step.
4. Start the server with the production command.
5. Wait for readiness before routing traffic to the new instance.
6. Monitor error rate, latency, and dependency health after deployment.

{% /steps %}

Keep the application stateless where possible so instances can be restarted or
scaled safely. Store persistent user data in a database or object store, not in
the process filesystem.

## Contributing

1. Create a focused branch for the change.
2. Add or update tests for behavior that changes.
3. Run linting, tests, and the production build.
4. Document any API contract or configuration changes.
5. Open a pull request with a concise summary and verification notes.

Small, reviewable changes are easier to understand and safer to release.

## License

Add the license that applies to your ExpressWorks repository before publishing
or redistributing this project.
