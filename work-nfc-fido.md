# Interaction with a Smart Card via NFC and FIDO

Component (`src/components/NFCHandlerWindow.vue`) designed to handle interactions with the United Smart Card via WebNFC or FIDO2 (WebAuthn). It provides a guided user interface for physical card operations and abstracts hardware transport across browsers and mobile webviews.

## Features
- **Multi-Platform Support**: Works in standard web browsers (Chrome, Safari) and embedded mobile application webviews.
- **Hybrid Communication Protocols**: Automatically leverages WebNFC (Android Chrome) or FIDO2/WebAuthn (iOS Safari, mobile app).
- **Chunked Data Transfer**: Handles transaction signing payloads that exceed transport MTU by splitting them into sequential chunks.
- **User Guidance UI**: Renders animated modals instructing the user when to tap and hold the card.
- **Error Handling and Retries**: Automatically retries transient transport errors and handles card communication interruptions.

---

## Exposed Methods

### `nfcProgressHandler(request, expectedSize, longNfc = false)`

#### **Description**
Performs an **atomic single-step NFC/FIDO interaction**, sending a command buffer to the card and parsing the returned response buffer.  
Used for single-command operations, such as querying card info (`CmdGetInfo`) or updating PIN codes (`CmdSetPin`).

#### **Parameters**

| Name | Type | Required | Description |
|------|------|:--------:|-------------|
| `request` | `Uint8Array` | ✅ Yes | The raw command buffer to send to the card. |
| `expectedSize` | `object` | ✅ Yes | The command definition class (e.g., `CmdGetInfo`, `CmdSetPin`) providing `parseResponse(responseBuffer)` and `getExpectedResponseSize()`. |
| `longNfc` | `boolean` | ❌ Optional | Set to `true` if the request payload exceeds 255 bytes and requires fragmented framing (defaults to `false`). |

---

### `nfcProgressChunksHandler(request, pinCodeRequest = null, longNfc = false)`

#### **Description**
Handles **multi-step chunked interactions**.  
Used for blockchain transactions where payloads must be signed sequentially by the card secure element.

#### **Parameters**

| Name | Type | Required | Description |
|------|------|:--------:|-------------|
| `request` | `object` | ✅ Yes | Object containing a `chunks` array where each chunk builds and processes its own card command. |
| `pinCodeRequest` | `string | null` | ❌ Optional | The user's PIN code required for signing operations. |
| `longNfc` | `boolean` | ❌ Optional | Enables long NFC message framing for payloads exceeding 255 bytes (defaults to `false`). |

---

## Props Overview

| Prop | Type | Default | Description |
|:---|:---|:---|:---|
| `isActive` | `Boolean` | `true` | Controls visibility of the NFC prompt modal. Use `v-model:isActive` for two-way state binding. |
| `title` | `String | null` | `null` | Header title displayed in the modal window (falls back to i18n `nfcHandler.touchCard`). |
| `subTitle` | `String | null` | `null` | Instructional text guiding user placement (falls back to i18n `nfcHandler.holdCardSubtitle`). |
| `isLoading` | `Boolean` | `undefined` | Reflects loading state with `update:isLoading` emit. |

---

## Usage Example

Using `NFCHandlerWindow` with `CmdGetInfo` from `src/api/card-io.ts` to read card credentials:

```vue
<template>
  <div>
    <button @click="readCard">Read Card</button>

    <NFCHandlerWindow
      v-model:isActive="nfcIsActive"
      ref="nfcHandler"
      :title="$t('pages.authorization.nfc.title')"
      :subTitle="$t('pages.authorization.nfc.subtitle')"
      @onCancel="isLoading = false"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useStore } from 'vuex';
import NFCHandlerWindow from '@/components/NFCHandlerWindow.vue';
import { CmdGetInfo } from '@/api/card-io';
import { setUniSettings } from '@/api/global-settings';

const store = useStore();
const nfcHandler = ref(null);
const nfcIsActive = ref(false);
const isLoading = ref(false);

async function readCard() {
  isLoading.value = true;

  try {
    // 1. Configure transport protocol based on device settings
    setUniSettings({
      ioMethod: store.state.settings.cardReaderPriority === 'fido' ? 'fido' : 'nfc'
    });

    // 2. Build the CmdGetInfo command request buffer
    const requestData = await CmdGetInfo.buildRequest();

    // 3. Prompt user tap and communicate with card
    const cardInfo = await nfcHandler.value?.nfcProgressHandler(
      requestData,
      CmdGetInfo,
      false
    );

    if (cardInfo?.keys) {
      await store.dispatch('user/setPublicKeyCard', cardInfo.keys);
      if (cardInfo.version) {
        await store.dispatch('settings/setCardVersion', cardInfo.version);
      }
    }
  } catch (error) {
    throw new Error('NFC card communication failed', { cause: error });
  } finally {
    isLoading.value = false;
  }
}
</script>
```

---

## 7. Isolated Hardware Bridge Architecture (`transaction.worker.ts` & `hardware-bridge.ts`)

To protect transaction signing workflows against DOM-level interference and transaction substitution attacks, the application implements the **Hardware Bridge Pattern** (`src/api/hardware-bridge.ts` and `src/workers/transaction.worker.ts`).

### Architecture & Responsibility Separation

```
DOM / UI Layer
     │
     ▼ (PrepareSignParams)
[Hardware Bridge Client: src/api/hardware-bridge.ts]
     │
     ├── 1. BUILD_CARD_PAYLOAD (postMessage)
     │   └──> [Transaction Worker: src/workers/transaction.worker.ts]
     │        ├── Validates 32-byte dataHash format
     │        ├── Builds Secp256k1 or Ed25519 APDU via CmdSign
     │        └── Registers pending session in activeSessions Map
     │
     ├── 2. CARD_TRANSCEIVE_REQUEST
     │   └──> Transceive on Main Thread (NDEFReader / WebAuthn driver)
     │
     └── 3. PROCESS_CARD_RESPONSE
         └──> [Transaction Worker: src/workers/transaction.worker.ts]
              ├── Parses response buffer via signer.parseResponse
              ├── Cryptographic Reconciliation: compares returned public key with expectedPublicKey
              └── Verifies signature via @noble/curves (secp256k1.verify / ed25519.verify)
```

### Key Components

1. **`src/workers/transaction.worker.ts`**:
   - Executes in an isolated thread with zero DOM access.
   - Enforces dataHash validation: strictly asserts 32-byte length (64 hex characters) and curve validity (`secp256k1` or `ed25519`).
   - Reconciles card keys: asserts `cardKey.toLowerCase() === expectedPublicKey.toLowerCase()`.
   - Performs cryptographic signature verification using `@noble/curves/secp256k1` and `@noble/curves/ed25519`.

2. **`src/api/hardware-bridge.ts`**:
   - Manages message exchanges with `transaction.worker.ts` using unique session IDs (`tx_sign_${counter}_${timestamp}`).
   - **`prepareCardSignIsolated(params: PrepareSignParams): Promise<CardTransceivePlan>`**: Generates the APDU command buffer inside the worker.
   - **`processCardResponseIsolated(sessionId: string, rawResponseBytes: Uint8Array, fallbackParams?: PrepareSignParams): Promise<CardSignedResult>`**: Dispatches card response bytes to the worker for validation and signature reconciliation.
   - **`executeCardSigningIsolated(params: ExecuteSignParams): Promise<CardSignedResult>`**: High-level orchestrator executing the full prepare-transceive-reconcile cycle.
   - **Main-Thread Fallback**: If the runtime environment does not support Web Workers, execution falls back directly to `CmdSignSecp256k1` / `CmdSignEd25519`.

