---
title: subUtils
---
### Overview

This module provides a collection of guard functions designed to check the state of a user's hardware card by inspecting its public keys. These functions determine whether a card is new (uninitialized), registered (fully initialized), or in a broken state (partially initialized). The state information is read directly from a central Vuex store. Additionally, it includes a utility to validate a specific hash format.

### Dependencies

* **Vuex Store**: The module is tightly coupled with the application's Vuex store, specifically importing `store` from `'../store/index.js'`. It accesses the card's public keys from `store.state.user.publicKeyCard`.

### Data Structures

#### `PublicKeyCard`

An interface that defines the structure for storing the card's public keys.

```typescript
interface PublicKeyCard {
  secp256k1?: string | null;
  ed25519?: string | null;
}
```

* `secp256k1`: An optional string representing the SECP256k1 public key in hexadecimal format. It can be `null`.
* `ed25519`: An optional string representing the Ed25519 public key in hexadecimal format. It can be `null`.

### Exported Functions

#### `isCardIsNew(): boolean`

* **Description**: Checks if the card is new and uninitialized. A card is considered new if both its `secp256k1` and `ed25519` public keys consist entirely of zeros.
* **Parameters**: None.
* **Returns**: `true` if both public keys are zero-filled, indicating a new card. Otherwise, `false`.

#### `isCardRegistered(): boolean`

* **Description**: Checks if the card has been successfully registered and initialized. A registered card must have both `secp256k1` and `ed25519` public keys present as valid, non-zero hexadecimal strings.
* **Parameters**: None.
* **Returns**: `true` if both public keys are valid and not zero-filled. Otherwise, `false`.

#### `isCardBroken(): boolean`

* **Description**: Checks if the card is in an inconsistent or "broken" state. This occurs if one public key is valid and non-zero, while the other is zero-filled, suggesting a partial or failed initialization.
* **Parameters**: None.
* **Returns**: `true` if one key is initialized and the other is zero-filled. Otherwise, `false`.

#### `isTagHash(url: string): boolean`

* **Description**: Validates if a given string conforms to a specific tag hash format, which is defined as a 134-character hexadecimal string.
* **Parameters**:
  * `url` (string): The string to validate.
* **Returns**: `true` if the string is a valid 134-character hex string. Otherwise, `false`.

### Implementation Details

* **State Management**: All card state checks (`isCardIsNew`, `isCardRegistered`, `isCardBroken`) retrieve the `PublicKeyCard` object directly from the global Vuex store at `store.state.user.publicKeyCard`.
* **Regular Expressions**: The module defines several `RegExp` constants at the top level for validating the format of public keys and hashes. This is a performance optimization, as the expressions are compiled only once when the module is loaded.
  * `REGEX_SEC_P256K1_ZERO`: Matches a 66-character zero string.
  * `REGEX_ED25519_ZERO`: Matches a 64-character zero string.
  * `REGEX_SEC_P256K1_HEX`: Matches a 66-character hexadecimal string.
  * `REGEX_ED25519_HEX`: Matches a 64-character hexadecimal string.
  * `REGEX_TAG_HASH`: Matches a 134-character hexadecimal string.
* **Null Safety**: The functions use optional chaining (`?.`) and the nullish coalescing operator (`?? ''`) to safely handle cases where `publicKeyCard` or its keys might be `undefined` or `null`, preventing runtime errors when calling `.test()` on the regular expressions.

### Usage Example

These guard functions can be used within the application, for example in Vue Router navigation guards or inside components, to direct application flow based on the card's state.

```typescript
// In a Vue component or a service file

import { isCardIsNew, isCardRegistered, isCardBroken } from '@/api/checkGuards';
import { store } from '@/store'; // Assuming the store is set up

/**
 * This function demonstrates how to check the card's status.
 * In a real application, the store would be updated by interacting
 * with the hardware card.
 */
function determineCardAction() {
  // The functions read from the Vuex store directly.
  // Example: To check for a new card, you would first ensure
  // the store contains the public keys from the card.
  // e.g., after a card read operation:
  // store.dispatch('user/setPublicKeyCard', {
  //   secp256k1: '000000000000000000000000000000000000000000000000000000000000000000',
  //   ed25519: '0000000000000000000000000000000000000000000000000000000000000000'
  // });

  if (isCardIsNew()) {
    console.log('Card is new. Redirecting to initialization screen.');
    // router.push({ name: 'initialize-card' });
  } else if (isCardRegistered()) {
    console.log('Card is registered. Welcome!');
    // Allow access to the main application features.
  } else if (isCardBroken()) {
    console.error('Card state is inconsistent. Please re-initialize or contact support.');
    // Show an error message to the user.
  } else {
    console.log('Card state is unknown or not yet read.');
    // Prompt user to tap their card.
  }
}

// Call the function to see the result based on the current store state.


determineCardAction();
```