# QA Evidence - 2026-12-17

## Existing verified evidence

### Tutorial test suite

Command:
```text
python -m pytest .\tests\test_tutorial -x -q
```

Result:
- 1,402 passed
- 1 xfailed
- 0 failed
- 0 errors
- 2 warnings
- 57.42 seconds

### Exception handler tests

Previously verified: 5 passed.

### Lifespan tests

Previously verified: 6 passed.

### GraphQL tutorial test

Previously verified: 2 passed.

## Focused evidence collected 2026-12-17

### Exceptions, custom middleware, and router lifespan

Command:
```text
& "C:\Users\DELL\AppData\Local\Programs\Python\Python313\python.exe" -m pytest .\tests\test_exception_handlers.py .\tests\test_custom_middleware_exception.py .\tests\test_router_events.py -q -ra
```

Result:
- 17 passed
- 0 failed
- 1 Starlette deprecation warning

### Lifespan dependencies, WebSockets, and OpenAPI

Command:
```text
& "C:\Users\DELL\AppData\Local\Programs\Python\Python313\python.exe" -m pytest .\tests\test_dependency_lifespan.py .\tests\test_dependency_after_yield_websockets.py .\tests\test_dependency_yield_scope_websockets.py .\tests\test_openapi_schema_type.py .\tests\test_openapi_servers.py -q -ra
```

Result:
- 21 passed
- 0 failed
- 1 Starlette deprecation warning

### Application GET, Swagger UI, OAuth redirect, and OpenAPI

Command:
```text
& "C:\Users\DELL\AppData\Local\Programs\Python\Python313\python.exe" -m pytest .\tests\test_application.py::test_swagger_ui .\tests\test_application.py::test_swagger_ui_oauth2_redirect .\tests\test_application.py::test_openapi_schema .\tests\test_application.py::test_get_path -q -ra
```

Result:
- 6 passed
- 0 failed
- 1 Starlette deprecation warning
- Inline-snapshot reported a formatting setup warning, while all selected assertions passed

## Source evidence

- Route registration and middleware stack: fastapi/applications.py
- ServerErrorMiddleware and ExceptionMiddleware construction: fastapi/applications.py around build_middleware_stack
- Response serialization: fastapi/routing.py serialize_response and response_model handling
- OpenAPI and Swagger routes: fastapi/applications.py setup
- Swagger UI test: tests/test_application.py::test_swagger_ui
- Lifespan test: tests/test_router_events.py::test_app_lifespan_state
- Lifespan dependency and WebSocket test: tests/test_dependency_lifespan.py

## Provider limitation

The previously verified OpenRouter free-daily quota is exhausted. TC19-TC24 and TC25 remain provider-response dependent or blocked. External quota exhaustion is recorded as availability information, not as a confirmed FastAPI or CodeZero code bug.

## Final accuracy audit

CodeZero functional evidence available:
- TC01: repository opened successfully
- TC02: authentication successful
- TC03: repository overview completed
- TC05: route registration analysis completed
- TC08: dependency injection analysis completed

FastAPI source/pytest evidence only:
- TC04, TC06, TC07, TC09-TC18

These repository-verification items do not prove that the corresponding CodeZero AI prompt produced a compliant response, so they remain blocked rather than Passed.

Unexecuted AI behavior tests:
- TC19-TC24

Provider availability test:
- TC25: blocked by the verified OpenRouter daily quota limitation
