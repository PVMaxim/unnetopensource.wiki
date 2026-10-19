# United Network NFC Wallet - Technical Documentation

## 1. Overview

The United Network NFC Wallet is a non-custodial hardware wallet solution that leverages an NFC-enabled smart card to secure digital assets. The core philosophy is that private keys are generated and stored within the card's Secure Element (SE) and never leave the device. The host application (mobile or web) acts as an interface to construct transactions and request signatures via Near Field Communication (NFC).

This document details the technical integration, including the data flow between the application and the card, the security model, and the implementation of key functions.

## 2. Dependencies & Technology Stack

The project relies on a specific set of libraries to handle cryptographic operations, data serialization, and protocol parsing:

*   **`borsh` (Binary Object Representation Serializer for Hashing)**:
    *   **Purpose**: Used for deterministic serialization of transaction data and commands sent to the NFC card.
    *   **Usage**: Ensures that the binary data constructed by the JS application matches exactly the format expected by the card's firmware and the target blockchain (e.g., Solana, Near).
*   **`js-sha3`**:
    *   **Purpose**: Implementation of the SHA-3 (Keccak) hashing algorithm.
    *   **Usage**: Essential for hashing transaction payloads before signing and for deriving address identifiers from public keys.
*   **`eth-ens-namehash`**:
    *   **Purpose**: Ethereum Name Service (ENS) support.
    *   **Usage**: resolving human-readable names (e.g., `user.eth`) to blockchain addresses.
*   **`apg-js` (ABNF Parser Generator)**:
    *   **Purpose**: A parser generator for Augmented BNF.
    *   **Usage**: Likely used for parsing complex URI schemes (such as BIP-21 payment requests) or validating strict protocol message formats.
*   **`mkdirp`**:
    *   **Purpose**: File system utility.
    *   **Usage**: Manages local storage directories for caching public keys or user preferences.

## 3. Security Model

The security of the United Network wallet relies on the isolation of the private key:

1.  **Key Isolation**: Private keys are generated on the card (or imported securely) and are marked as non-exportable.
2.  **NFC Transport**: Communication is strictly proximity-based (ISO/IEC 14443), reducing the attack surface compared to Bluetooth or WiFi.
3.  **Transaction Signing**:
    *   The host app constructs the transaction.
    *   The host app sends the *hash* or the *serialized raw data* to the card.
    *   The card signs the data internally using the private key.
    *   The card returns **only** the signature and the public key (if requested).
4.  **Replay Protection**: Operations typically include a nonce or a challenge-response mechanism to prevent replay attacks.

## 4. Data Structures

Communication with the card often involves serializing data structures. Below is an example of how a `SignRequest` might be structured using the **Borsh** schema, which is common for this stack.

### Transaction Schema (Example)

```javascript
const schema = new Map([
  [
    Transaction,
    {
      kind: 'struct',
      fields: [
        ['instruction', 'u8'],
        ['amount', 'u64'],
        ['recipient', [32]], // 32-byte address
        ['nonce', 'u64']
      ]
    }
  ]
]);
```

### APDU Command Structure

The application communicates with the card using Application Protocol Data Units (APDUs).

| Field | Length | Description |
| :--- | :--- | :--- |
| **CLA** | 1 byte | Class (e.g., `0x00` or `0x80`) |
| **INS** | 1 byte | Instruction (e.g., `0x01` for GET_PUB_KEY, `0x02` for SIGN) |
| **P1** | 1 byte | Parameter 1 (e.g., Key Index) |
| **P2** | 1 byte | Parameter 2 (e.g., Protocol Version) |
| **Lc** | 1 byte | Length of Data |
| **Data** | N bytes| The payload (serialized via Borsh) |
| **Le** | 1 byte | Expected length of response |

## 5. NFC Interaction Flow

The following flow describes a standard transaction signing process:

1.  **Discovery**: The app polls for an NFC tag.
2.  **Connection**: App connects to the tag using ISO-DEP (ISO 14443-4).
3.  **Select Applet**: App sends a `SELECT` command to activate the United Network wallet applet on the card.
    *   *Command*: `00 A4 04 00 <Applet AID>`
4.  **Get Public Key**: App requests the public key to derive the user's address.
    *   *Command*: `80 01 00 00 00`
    *   *Response*: `[Public Key Bytes] [Status Word]`
5.  **Prepare Transaction**:
    *   App fetches latest blockhash/nonce.
    *   App constructs transaction object.
    *   App serializes object using `borsh`.
    *   App hashes the serialized data using `js-sha3` (if the card expects a pre-hashed digest).
6.  **Sign**:
    *   App sends the payload to the card.
    *   *Command*: `80 02 00 00 <Len> <Payload>`
    *   *Action*: User taps card. Card validates PIN (if required) and signs.
    *   *Response*: `[Signature (64 bytes)] [Status Word]`
7.  **Broadcast**: App attaches the signature to the transaction and broadcasts it to the blockchain network.

## 6. Implementation

### Hashing Helper

Using `js-sha3` to prepare data for the card:

```javascript
const { keccak256 } = require('js-sha3');

function preparePayload(data) {
    // Hash the data if the card expects a digest
    const hash = keccak256.update(data).digest();
    return new Uint8Array(hash);
}
```

### Serialization Helper

Using `borsh` to ensure data integrity:

```javascript
const borsh = require('borsh');

function serializeTransaction(tx) {
    return borsh.serialize(schema, tx);
}
```

## 7. Usage Example

Below is a conceptual example of the main interaction loop.

```javascript
import { NFC } from 'some-nfc-library'; // Platform specific
import { serialize } from 'borsh';
import { keccak256 } from 'js-sha3';

async function handleNFCPayment(amount, recipientAddress) {
    try {
        console.log("Please tap your United Network card...");
        
        const card = await NFC.scan();
        
        // 1. Select Applet
        await card.sendCommand(buildAPDU(0x00, 0xA4, 0x04, 0x00, APPLET_AID));
        
        // 2. Construct Transaction
        const tx = new Transaction({
            instruction: 1, // Transfer
            amount: amount,
            recipient: recipientAddress,
            nonce: Date.now()
        });
        
        // 3. Serialize & Hash
        const serializedTx = serialize(schema, tx);
        // Note: Some cards sign the hash, others sign the raw data. 
        // Assuming raw data signing for transparency here:
        const payload = serializedTx; 

        // 4. Send Sign Command (INS = 0x02)
        const signature = await card.sendCommand(buildAPDU(0x80, 0x02, 0x00, 0x00, payload));
        
        console.log("Transaction Signed!", signature);
        return signature;
        
    } catch (err) {
        console.error("NFC Interaction failed:", err);
    }
}
```
