---
name: endpoint-declarative
description: Create and convert HTTP endpoints to cloudly-router's declarative Api.add syntax, including isly request/response schemas, identity configuration, context handling, and OpenAPI metadata.
---

# Endpoint Declarative Skill

Use this skill when creating, reviewing, or converting endpoints that use `cloudly-router`.

## Project Shape

Create one router instance and one API instance:

```typescript
import { Router } from "cloudly-router"

export const router = new Router<Context>({
	catch: true,
})
```

```typescript
import { Api } from "cloudly-router"
import { router } from "./router"

export const api = Api.create(router, {
	name: "Example API",
	description: "Example HTTP API",
	tags: [],
})
```

Colocate endpoint declarations in resource/action files, for example:

- `account/fetch.ts`
- `resource/fetch.ts`
- `resource/replace.ts`
- `record/list.ts`
- `record/fetch.ts`
- `record/replace.ts`

Import endpoint modules from a resource index, and import resource indexes from the application entry point. The imports register endpoints as modules are evaluated.

```typescript
// record/index.ts
import "./fetch"
import "./list"
import "./replace"

// index.ts
import "./account"
import "./record"
import "./resource"
import "./status"
```

Do not rely on export values from endpoint files unless the endpoint is intentionally reusable; endpoint modules normally have only a side-effect import.

## Endpoint Declaration

Declare every HTTP endpoint with `api.add(...)`. Export an endpoint only when there is a concrete reuse requirement.

```typescript
import { gracely } from "gracely"
import { isly } from "isly"
import { api } from "../api"
import { Context } from "../Context"
import { model } from "../model"

api.add({
	title: "Fetch Item",
	description: "Fetch an item by its identifier.",
	tags: ["item"],
	method: "GET",
	path: "/item/:id",
	request: {
		parameter: {
			id: isly.string().rename("id").describe("Identifier of the item."),
		},
		identity: Context.Identity.getConfigurations(["admin"]),
	},
	async execute(request, context: Context) {
		const result = await context.items.fetch(request.parameter.id)
		return result
			? { status: 200, body: result }
			: gracely.client.notFound()
	},
	response: {
		status: isly.number("value", 200),
		body: model.Item.type,
	},
})
```

The endpoint object has these required parts:

- `title`: short OpenAPI operation summary.
- `description`: operation description.
- `tags`: one or more API tags.
- `method`: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, or another supported HTTP method.
- `path`: router pattern, for example `/resource/:resourceId`.
- `request`: request validation configuration.
- `execute`: handler receiving the verified request and application context.
- `response`: success status and body/header schemas.

## Request Configuration

Use the section that matches the request source:

```typescript
request: {
	search: {
		page: isly.number("page").optional(),
	},
	parameter: {
		id: isly.string().rename("id").describe("Item identifier."),
	},
	header: {
		accept: isly.string(),
	},
	body: model.Item.type,
	identity: Context.Identity.getConfigurations(["bearer"]),
}
```

Then read verified values from `request.search`, `request.parameter`, `request.header`, `request.body`, and `request.identity`.

Rules:

1. Give every path parameter a matching `:name` segment in `path`.
2. Give path and query validators stable names with `.rename(...)`.
3. Add `.describe(...)` to path and query validators so generated OpenAPI metadata is useful.
4. Prefer a domain isly type such as `model.Period.type` or `model.Item.type` over a generic validator.
5. Use `body: Type.optional()` or omit `body` only when the endpoint deliberately accepts no body.
6. Use `identity: Context.Identity.getConfigurations(...)` for authenticated endpoints.
7. Do not manually verify isly types in `execute`; `api.add(...)` performs request verification before calling it.

## Identity

Create application-specific identity configurations on `Context.Identity`, commonly as `getConfigurations(...)`.

```typescript
identity: Context.Identity.getConfigurations(["admin"])
```

For a permission-bearing identity, pass the required permissions where the application supports them:

```typescript
identity: Context.Identity.getConfigurations(["bearer"], {
	item: { write: true },
})
```

Keep authentication configuration in the context identity module, not in each endpoint.

## Execute and Responses

`execute(request, context)` should contain application behavior and return either:

- a success response object with `status`, optional `header`, and `body`; or
- a `gracely.Error`.

```typescript
async execute(request, context: Context) {
	const result = await context.items.replace(request.parameter.id, request.body)
	return result
		? { status: 200, body: result }
		: gracely.client.notFound()
}
```

Declare the success response shape separately:

```typescript
response: {
	status: isly.number("value", 201),
	header: {
		location: isly.string(),
	},
	body: model.Item.type,
}
```

When multiple success statuses or error response types are intentional, keep the response declaration and return branches consistent with the modeled status and body.

Use existing `gracely` helpers for API errors:

- `gracely.client.notFound()`
- `gracely.client.forbidden(...)`
- `gracely.client.flawedContent(...)`
- `gracely.server.databaseFailure()`
- `gracely.server.internalServerError(...)` only when supported and appropriate

Do not replace domain errors with generic `any`, `unknown`, or ad hoc JSON objects.

## Creating a New Endpoint

1. Inspect the router and API setup in `router.ts` and `api.ts`.
2. Find the resource barrel index under the matching resource directory.
3. Choose a resource/action filename, such as `record/replace.ts`.
4. Import `api`, `Context`, and the relevant isly/domain types.
5. Declare the route with `api.add(...)`.
6. Define path, search, header, body, and identity inputs.
7. Implement the handler with verified values.
8. Describe the success status and body.
9. Import the endpoint file from the resource barrel.
10. Run the smallest relevant TypeScript/test command.

## Converting `router.add(...)`

Convert imperative routes to declarations instead of wrapping the old handler in `api.add(...)`.

Before:

```typescript
router.add("GET", "/status", async (request, context) => {
	return {
		name: data.name,
		status: data.status,
	}
})
```

After:

```typescript
import { isly } from "isly"
import { api } from "../api"
import { Context } from "../Context"
import * as data from "../package.json"

api.add({
	title: "Fetch API Status",
	description: "Fetch API name and status.",
	tags: ["status"],
	method: "GET",
	path: "/status",
	request: {},
	async execute(request, context: Context) {
		return {
			status: 200,
			body: {
				name: data.name,
				status: data.status,
			},
		}
	},
	response: {
		status: isly.number("value", 200),
		body: isly.object({
			name: isly.string(),
			status: isly.string(),
		}),
	},
})
```

The conversion must preserve behavior while moving validation and metadata out of the imperative handler:

1. Replace the `router.add(...)`/`router` import with `api.add(...)`/`api`.
2. Add `title`, `description`, `tags`, `method`, and `path`.
3. Move path/query/header/body parsing and validation into `request`.
4. Move authentication into `request.identity`.
5. Change the handler to `execute(request, context)`.
6. Return success objects with `status` and `body`.
7. Replace ad hoc error handling with `gracely.Error` values.
8. Define the success response `status` and `body` isly types.
9. Add or verify the endpoint module's barrel import.

Do not leave an imperative fallback route for the same method and path.

## Naming Conventions

Follow neutral naming conventions:

- `title`: human-readable operation summary, for example `"Fetch Record for Period"`.
- `description`: concise explanation of the operation.
- `tags`: resource-oriented lowercase tags, for example `"record"`, `"resource"`, `"account"`, or `"status"`.
- filename: resource and operation, for example `fetch.ts`, `list.ts`, `replace.ts`, or `create.ts`.
- path: noun-oriented and colon-prefixed path arguments, for example `/record/:resourceId/:period`.

Keep `title`, `description`, and `tags` stable and descriptive because they feed generated API documentation.

## RESTful Endpoint Filenames

Name endpoint files after the operation on a REST resource, not after implementation helpers or router functions. Put files in a directory named after the resource hierarchy.

```text
<resource>/<operation>.ts
<resource>/<subresource>/<operation>.ts
```

Use one operation per file so module imports and endpoint registration remain predictable.

| Filename | HTTP purpose | Typical method and shape |
|---|---|---|
| `fetch.ts` | Fetch one existing resource identified by path parameters. | `GET /resource/:resourceId` |
| `list.ts` | Fetch a collection or list of resources. | `GET /resource` or `GET /parent/:parentId/resource` |
| `create.ts` | Create a new resource. | `POST /resource` |
| `replace.ts` | Create or completely replace a resource at a known path. | `PUT /resource/:resourceId` |
| `modify.ts` | Apply a partial change to an existing resource. | `PATCH /resource/:resourceId` |
| `remove.ts` | Delete an existing resource. | `DELETE /resource/:resourceId` |

Additional names are allowed only for operations that cannot be described by fetch/list/create/replace/modify/remove. In that case, use a stable verb that describes the domain operation and document why it cannot use a standard REST operation.

```text
resource/fetch.ts
resource/list.ts
resource/create.ts
resource/replace.ts
resource/modify.ts
resource/remove.ts
```

For nested resources, repeat the resource hierarchy and place the operation file under the final resource:

```text
resource/child/fetch.ts
resource/child/list.ts
resource/child/replace.ts
```

Examples of purpose-to-method naming:

- `GET /account/:accountId` belongs in `account/fetch.ts`.
- `GET /account/:accountId/record` belongs in `account/record/list.ts`.
- `GET /account/:accountId/record/:recordId` belongs in `account/record/fetch.ts`.
- `POST /account/:accountId/record` belongs in `account/record/create.ts`.
- `PUT /account/:accountId/record/:recordId` belongs in `account/record/replace.ts`.
- `PATCH /account/:accountId/record/:recordId` belongs in `account/record/modify.ts`.
- `DELETE /account/:accountId/record/:recordId` belongs in `account/record/remove.ts`.

Resource directories correspond to the URL nouns; operation filenames correspond to the HTTP semantics. The `index.ts` file in each resource directory is only a barrel that imports the operation modules.

```typescript
// record/index.ts
import "./fetch"
import "./list"
import "./create"
import "./replace"
import "./modify"
import "./remove"
```

Do not name files after HTTP methods (`get.ts`, `post.ts`, or `put.ts`) or generic functions (`handler.ts` or `route.ts`). Keep method selection in `api.add({ method, path, ... })`.
