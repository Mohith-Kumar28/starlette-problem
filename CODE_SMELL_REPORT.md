# Code smell report

Review of `main` at `1c64601` (2026-12-17). Nothing here has been changed; each item is a suggestion to pick up
(or reject) separately.

Items marked **Verified** were reproduced against the installed package. The rest come from reading the code.
fastapi-problem builds on this package, so most items here apply there too.

## Bugs and behaviour surprises

### 1. Non-standard status codes become a 500 (Verified)

`src/starlette_problem/util.py:8`, called from `src/starlette_problem/handler.py:103`

`convert_status_code` uses `http.HTTPStatus(status_code)`, which raises `ValueError` for codes outside the enum (499,
520, 599, custom 4xx). The handler then fails while handling the `HTTPException`, and the client gets:

```text
500 {"type":"unhandled-exception","title":"Unhandled exception occurred.","detail":"499 is not a valid HTTPStatus"}
```

Suggestion: fall back for unknown codes, for example title `"Unknown Error"` / `http-<code>`, or use
`http.client.responses.get(code)` with a default.

### 2. Handlers registered for a `Problem` subclass are called, then ignored (Verified)

`src/starlette_problem/handler.py:68-76`

The loop runs a matching handler, but `if isinstance(exc, rfc9457.Problem): ret = exc` then overwrites its result. A
handler registered for `NotFoundProblem` that returns a 410 still produces the original 404. The handler's side effects
still happen, which makes this harder to notice.

Suggestion: only fall back to `exc` when no handler produced a response, or check `Problem` first and skip the handler
loop for it. Either way, document which wins.

### 3. `add_exception_handler` mutates the caller's arguments (Verified)

`src/starlette_problem/handler.py:232-242`

`handlers.update(...)` and `post_hooks.insert(0, CorsPostHook(cors))` modify the dict and list passed in. Reusing one
list for two apps (common in tests or multi-app setups) gives:

```text
caller's post_hooks after two calls: ['CorsPostHook', 'CorsPostHook', '<lambda>']
```

Suggestion: copy first (`handlers = {**(handlers or {}), HTTPException: ...}`, `post_hooks = [CorsPostHook(cors),
*(post_hooks or [])]`). fastapi-problem's `new_exception_handler` has the same pattern.

### 4. Handler lookup depends on registration order, not class hierarchy

`src/starlette_problem/handler.py:68-73`

The first `isinstance` match wins, so a handler for a base class registered before a subclass handler shadows it.
Walking `type(exc).__mro__` and looking each class up in `self.handlers` gives the most specific handler, matches how
Starlette itself resolves exception handlers, and is O(depth) instead of O(handlers).

### 5. `StripExtrasPostHook` include/exclude lists mix types

`src/starlette_problem/handler.py:169-201`

`include`/`exclude` are `list[int | str]` holding both status codes and `"type:<name>"` strings. A status code given as
a string (`"404"`, natural when it comes from config or env) never matches, because `response.status_code` is an
`int`. Separate `status_codes: set[int]` and `types: set[str]` parameters (or normalise on construction) would remove
the trap, and sets make the membership checks O(1).

## Performance

### 6. Work done on every error response that could be done once

- `handler.py:57-66`: the fallback problem (or wrapper instance) is constructed on every call, even when a handler or
  the exception itself supplies the result. Build it only when needed.
- `handler.py:136-142`: `CorsPostHook` constructs a `CORSMiddleware` for every response with an `Origin` header,
  re-parsing the configuration each time. Build it once in `__init__`.
- `schemas.py:51-73`: the generic 4XX/5XX example problems are rebuilt and re-marshalled for every operation. They do
  not depend on the operation; build them once before the loop.

## Maintainability

### 7. `OpenAPIJsonResponse` uses GitHub's media type

`src/starlette_problem/schemas.py:17`

`media_type = "application/vnd.github.v3+json"` looks copied from a GitHub example. Use `application/json` or
`application/vnd.oai.openapi+json`.

### 8. Extra problem components carry no schema of their own

`src/starlette_problem/schemas.py:48-49`

Every class in `problems` is registered with `problem_component(problem.__name__)`, so each one is an identical copy of
the base schema under a different name. Either derive fields from the class (its `type_`, `status`, known extras) or
reference `#/components/schemas/Problem` instead of duplicating it.

### 9. Conditional expressions used as statements

`src/starlette_problem/handler.py:206`, `:211`

`self.logger.debug(msg) if self.logger else None` reads as a value but is used for its side effect. A plain `if`
(or defaulting `self.logger` to `logging.getLogger(__name__)` so it is never `None`) is clearer.

### 10. Header workaround waiting on rfc9457

`src/starlette_problem/handler.py:106`, `:113`

`dict(exc.headers) if exc.headers else None` and the `ty: ignore[invalid-argument-type]` exist only because
`rfc9457.Problem` types `headers` as `MutableMapping`. Both can go once rfc9457 accepts `Mapping` (on the NRWL
backlog).

### 11. Generic defaults duplicated with fastapi-problem

`src/starlette_problem/schemas.py:53-73` and fastapi-problem's `customise_openapi` build identical example problems.
A shared helper (ideally in `rfc9457.openapi`) would keep the two in step.

### 12. Small items

- `error.py:1`: docstring says "RFC9547".
- `handler.py:25-30`: `Handler` and `PostHook` use bare `dict` for content; a `ProblemContent = dict[str, t.Any]`
  alias would document intent.
- Positional-or-keyword parameters on `ExceptionHandler`, `StripExtrasPostHook` and `add_exception_handler` (currently
  `noqa: PLR0913, PLR0917`) are on the backlog as a breaking change to make keyword-only.
