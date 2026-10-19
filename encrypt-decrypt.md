---
title: encryptDecrypt
---
## Overview

This module provides a set of utility functions for performing symmetric encryption and decryption using the Advanced Encryption Standard (AES). It is designed to securely handle data by using a pre-derived key and an initialization vector (IV) obtained from globally defined constants.

The key is derived using the PBKDF2 algorithm to enhance security, and both the key and IV are computed only once upon module initialization to optimize performance for subsequent cryptographic operations.

## Dependencies

* **`crypto-js`**: A third-party library used for all cryptographic operations, including AES encryption/decryption and PBKDF2 key derivation.
* **Global Constants**: The module relies on two globally declared constants which must be defined at build time (e.g., via Vite's `define` configuration):
  * `UNITED_CARDS_KEY`: The master key string used for key derivation.
  * `UNITED_CARDS_IV_KEY`: The initialization vector string.

## Data Structures

This module does not define any custom data structures. It primarily operates on primitive `string` types for data and uses `WordArray` objects from `crypto-js` internally.

## Exported Functions

### `encryptData(data: string): string | undefined`

Encrypts a given string using AES.

* **Parameters**:
  * `data: string`: The plaintext string to be encrypted.
* **Returns**: `string | undefined`
  * The encrypted data is represented as a hexadecimal string.
  * Returns `undefined` if the input `data` is falsy (e.g., an empty string, `null`, or `undefined`).

### `decryptData(data: string | null): string | undefined`

Decrypts a given hexadecimal string using AES.

* **Parameters**:
  * `data: string | null`: The hexadecimal string representing the encrypted data.
* **Returns**: `string | undefined`
  * The decrypted plaintext as a UTF-8 string.
  * Returns `undefined` if the input `data` is falsy or if the decryption process fails (e.g., due to malformed data or an incorrect key/IV). Errors during decryption are logged to the console.

## Implementation Details

* **Encryption Algorithm**: AES (Advanced Encryption Standard).
* **Mode of Operation**: CBC (Cipher Block Chaining).
* **Key Derivation**: The encryption key is derived from the global `UNITED_CARDS_KEY` using the PBKDF2 (Password-Based Key Derivation Function 2) algorithm.
  * **Salt**: A static salt (`'salt'`) is used.
  * **Key Size**: 256 bits.
  * **Iterations**: 100.
* **Initialization Vector (IV)**: The IV is parsed from the global `UNITED_CARDS_IV_KEY` constant into a `crypto-js` `WordArray`.
* **Pre-computation**: Both the derived key and the IV are computed once when the module is loaded and are then reused for all subsequent encryption and decryption calls. This improves performance by avoiding repeated and computationally expensive key derivation.
* **Error Handling**: The `decryptData` function includes a `try...catch` block to handle potential errors during decryption. If an error occurs, it is logged to the console, and the function returns `undefined`. It also explicitly checks if the decryption result is an empty string—a possible outcome from `crypto-js` for invalid data—and treats it as a decryption failure.

## Usage Example

The following example demonstrates how to use the `encryptData` and `decryptData` functions.

```typescript
import { encryptData, decryptData } from './encryptDecrypt';

const originalMessage = 'This is a highly confidential message.';
const encryptedHex = encryptData(originalMessage);

if (encryptedHex) {
  console.log('Original Message:', originalMessage);
  console.log('Encrypted (Hex):', encryptedHex);

  // --- 2. Decryption ---

  const decryptedMessage = decryptData(encryptedHex);

  if (decryptedMessage) {
    console.log('Decrypted Message:', decryptedMessage);
    console.log('Verification successful:', originalMessage === decryptedMessage); // Should output: true
  } else {
    console.error('Decryption failed for a valid message.');
  }
} else {
  console.error('Encryption failed.');
}

// --- 3. Decryption Failure Case ---



const malformedData = 'this-is-not-valid-hex-or-encrypted-data';
const failedDecryptionResult = decryptData(malformedData);

if (!failedDecryptionResult) {
  console.log('Correctly handled malformed data during decryption.'); // This should be logged
} else {
  console.error('Decryption unexpectedly succeeded for malformed data.');
}
```