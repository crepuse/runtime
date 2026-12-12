# Errors

`@crepuse/runtime/errors` provides the base structured error class and options used across the crepuse runtime.

---

## Table of Contents

- [Core Concepts](#core-concepts)
- [Type Definitions & Classes](#type-definitions--classes)
    - [RuntimeErrorOptions](#runtimeerroroptions)
    - [RuntimeError](#runtimeerror)
- [Usage Examples](#usage-examples)
    - [Throwing a Structured Error](#throwing-a-structured-error)
    - [Subclassing RuntimeError](#subclassing-runtimeerror)
    - [Inspecting Caught Errors](#inspecting-caught-errors)

---

## Core Concepts

1. **Typed Error Codes**: `RuntimeError<TCode>` parameterizes the `code` property as a string literal or enum type, enabling exhaustive error handling.
2. **Structured Context**: Supports an optional `detail` record for machine-readable diagnostic metadata alongside the human-readable `message`.
3. **Standard Cause Chaining**: Extends the native `Error` class and forwards `options.cause` to `super(message, { cause: options.cause })`.
4. **Automatic Name**: Sets `this.name = new.target.name` so subclasses automatically report their own class name.

---

## Type Definitions & Classes

### RuntimeErrorOptions

Options accepted by the `RuntimeError` constructor, extending the standard `ErrorOptions`:

```typescript
export interface RuntimeErrorOptions extends ErrorOptions {
    /** Optional structured metadata associated with the error */
    detail?: Readonly<Record<string, unknown>>;
}
```

### RuntimeError

Base error class for all runtime errors:

```typescript
export class RuntimeError<TCode extends string = string> extends Error {
    readonly code: TCode;
    readonly detail?: Readonly<Record<string, unknown>>;

    constructor(code: TCode, message: string, options: RuntimeErrorOptions = {});
}
```

- `code`: Machine-readable error code identifying the error category.
- `message`: Human-readable description of the error.
- `options.cause`: Optional underlying error or value that caused this error.
- `options.detail`: Optional read-only key-value record with additional context.

---

## Usage Examples

### Throwing a Structured Error

```typescript
import { RuntimeError } from "@crepuse/runtime/errors";

throw new RuntimeError("CONFIG_INVALID", "Missing required configuration key", {
    detail: { key: "DATABASE_URL" },
});
```

### Subclassing RuntimeError

```typescript
import { RuntimeError, type RuntimeErrorOptions } from "@crepuse/runtime/errors";

type AuthErrorCode = "AUTH_UNAUTHORIZED" | "AUTH_FORBIDDEN";

export class AuthError extends RuntimeError<AuthErrorCode> {
    constructor(code: AuthErrorCode, message: string, options?: RuntimeErrorOptions) {
        super(code, message, options);
    }
}

const err = new AuthError("AUTH_UNAUTHORIZED", "Token expired");
console.log(err.name); // "AuthError"
console.log(err.code); // "AUTH_UNAUTHORIZED"
```

### Inspecting Caught Errors

```typescript
import { RuntimeError } from "@crepuse/runtime/errors";

try {
    // operation that may throw
} catch (error) {
    if (error instanceof RuntimeError) {
        console.error(error.code, error.message, error.detail, error.cause);
    }
}
```
