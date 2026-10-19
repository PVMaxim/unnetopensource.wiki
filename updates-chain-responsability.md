---
title: updatesChainResponsability
---
## Overview

This module implements a pre-flight check system for the application using the **Chain of Responsibility** design pattern. It defines a series of handlers that are executed sequentially upon application startup. Each handler performs a specific validation or check on the application's state.

The primary purpose is to ensure the application starts in a consistent and valid state, especially after configuration changes (like an updated list of supported blockchains). If a check fails, the handler can take corrective action, such as clearing stale data from the store and redirecting the user to an authorization page, thereby preventing runtime errors and ensuring a smooth user experience. The design is extensible, allowing new checks to be added to the chain with minimal changes to existing code.

## Dependencies

### Internal Modules

- `../api/ApiHandler.js`: Provides `rpcList`, an array of configured RPC providers, which is used to check for configuration updates.
- `../store/index.js`: The central Vuex store instance. Used to access application state (e.g., `store.state.user.selectedToken`) and dispatch actions to modify the state (e.g., `resetToken`).
- `../router/index.js`: The Vue Router instance. Used for programmatic navigation, specifically to redirect the user to the `authorization` route if a check fails.

## Data Structures

### `interface AppContext`

A context object that is passed through the chain of handlers. It is currently an empty interface but can be extended to pass state between different handlers in the future.

```typescript
interface AppContext {}
```

### `interface IHandler`

This interface defines the contract for all handlers in the chain.

- `setNext(handler: IHandler): IHandler`: Links the current handler to the next one in the chain and returns the next handler to allow for fluent chaining.
- `handle(context: AppContext): Promise<AppContext | null>`: Executes the handler's specific check. It returns the `AppContext` to pass to the next handler or `null` to halt the chain's execution.

```typescript
interface IHandler {
  setNext(handler: IHandler): IHandler;
  handle(context: AppContext): Promise<AppContext | null>;
}
```

### `abstract class AbstractAppCheckHandler`

An abstract base class that implements `IHandler`. It provides the default chaining logic. A concrete handler needs only to implement its specific `handle` logic and call `super.handle(context)` to pass control to the next handler.

### `class ProviderCountCheckHandler`

A concrete handler that checks for consistency between the number of configured RPC providers (`rpcList`) and the number of selected tokens stored in the user's state. If a mismatch is detected, it assumes the configuration has changed.

**Action on Failure**:

1. Dispatches `user/resetToken` to clear the user's selected tokens.
2. Dispatches `swap/resetBalances` to clear swap-related balances.
3. Redirects the user to the `authorization` page.
4. Halts the chain by returning `null`.

### `class SanityCheckHandler`

A placeholder handler that demonstrates how to extend the chain. It currently performs no real checks and simply logs its execution to the console before passing control to the next handler.

## Exported Functions

### `async function runApplicationChecks()`

This is the main entry point for the module. It orchestrates the entire check process.

**Implementation Details:**

1. It instantiates all the necessary check handlers (`ProviderCountCheckHandler`, `SanityCheckHandler`).
2. It builds the chain of responsibility by linking the handlers in the desired order of execution using `setNext()`.
3. It initiates the process by calling the `handle()` method on the first handler in the chain with an empty context object.
4. It includes a `try...catch` block to handle any unexpected errors during the execution of the checks.
5. It logs the final status of the checks: success, halted by a handler, or failure due to an error.

## Usage Example

The `runApplicationChecks` function should be called during the application's initialization phase. A suitable place is within the `onMounted` lifecycle hook of the main `App.vue` component or in a global navigation guard in `router/index.js`.

**Example in `App.vue`:**

```vue
<script setup>
import { onMounted } from 'vue';
import { runApplicationChecks } from '@/api/updatesChainResponsability';

onMounted(async () => {
  // Run pre-flight checks before the rest of the app initializes.
  await runApplicationChecks();

  // ... continue with other application setup logic.
});
</script>
```

This ensures that the application's state is validated before the user can interact with it.