# Check Smart Card Public Keys & Guards

Utility functions (`src/api/check-guards.ts`) for evaluating hardware card status and routing users based on public key state.

---

## 1. Overview

These guards inspect the card's public keys in `store.state.user.publicKeyCard` to determine whether the card is:
- **New** (uninitialized; zero-filled keys).
- **Registered** (initialized with valid non-zero secp256k1 and ed25519 keys).
- **Broken** (inconsistent state where one key is initialized and the other is zero-filled).

The guards direct application routing during authorization in `src/pages/Authorization.vue`.

---

## 2. Exported Functions

### `isCardIsNew(): boolean`
- **Description**: Verifies if both `secp256k1` (66 hex zeros) and `ed25519` (64 hex zeros) public keys are uninitialized.
- **Returns**: `true` if the card is new, requiring seed phrase creation.

### `isCardRegistered(): boolean`
- **Description**: Validates that both `secp256k1` and `ed25519` public keys are non-zero hex strings of valid length (66 and 64 characters respectively).
- **Returns**: `true` if the card has completed registration and is ready for wallet operations.

### `isCardBroken(): boolean`
- **Description**: Detects an inconsistent hardware state where one key is initialized while the other remains zero-filled (e.g., if card initialization was interrupted).
- **Returns**: `true` if keys are mismatched.

### `isTagHash(url: string): boolean`
- **Description**: Validates whether a URL path parameter matches the 134-character hex string format used for NDEF NFC URL authorization.

### `getCardVersion(input: string): cardVersionType | null`
- **Description**: Matches a version string or URL query key against `cardVersionHistory` to resolve the hardware firmware version.

### `getVersionFromUrl(query: object): string | null`
- **Description**: Extracts the card version key matching `/[v][0-9]{1,6}$/` from the route query parameters.

### `checkAndSetVersionFromUrl(query: object): void`
- **Description**: Extracts and commits the card version to the store (`settings/setCardVersion`) when entering the application via an NFC URL tap.

---

## 3. Usage Example

In `src/pages/Authorization.vue`, the guards evaluate the card state following an NFC read:

```typescript
import { useRouter } from 'vue-router';
import { isCardIsNew, isCardRegistered, isCardBroken } from '@/api/check-guards';

const router = useRouter();

function handleCardRouting() {
  if (isCardIsNew()) {
    // New uninitialized card -> route to seed phrase generation
    router.push({ name: 'seed-phrase' });
  } else if (isCardRegistered()) {
    // Fully registered card -> route to main dashboard
    router.push({ name: 'dashboard' });
  } else if (isCardBroken()) {
    // Inconsistent card state -> notify user of broken card state
    throw new Error('Card Error', {
      cause: { errorSubtitle: 'Card public keys are in an invalid or interrupted state.' }
    });
  }
}
```
