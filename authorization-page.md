# Authorization

The **Authorization Page** (`src/pages/Authorization.vue`) serves as the primary entry point for users to interact with their non-custodial hardware (United Card). Its main purpose is to authenticate the user's card and establish a secure connection between the hardware and the web application.

### Key Features:
- **NFC/FIDO Connectivity**: Supports multiple communication methods to interact with the card.
- **Initialization & Registration**: Detects if a card is new and redirects to the registration flow.
- **Session Management**: Securely stores public keys in application state (Vuex) and encrypted storage to enable wallet operations.

---

## Public Keys

The project utilizes a multi-key architecture to support various blockchain networks and secure communication. The following keys are retrieved from the card during authorization:

| Key Type | Curve | Description |
| :--- | :--- | :--- |
| `ioPublicKey` | **P-256** | Used for secure communication between the app and the card (ECDH). It encrypts sensitive data like PINs and seeds. |
| `secp256k1` | **Koblitz** | Used for Bitcoin and EVM-compatible chains (Ethereum, BSC, Polygon, Arbitrum, Base, etc.). |
| `ed25519` | **Edwards** | Used for blockchains like Solana, TON, and Venom. |

---

## Core Functions

### Card Interface (`src/api/card-io.ts`)

- **`CmdGetInfo`**:
  - **Purpose**: Retrieves basic card information.
  - **Returns**: Card version, public keys (`ioPublicKey`, `secp256k1`, `ed25519`), and a flag indicating if the card is new (`isNewCard`).
- **`CmdSignSecp256k1` / `CmdSignEd25519`**:
  - **Purpose**: Signs a provided data hash using the respective private key stored on the card.
  - **Requirement**: Requires a valid PIN signature for authorization.
- **`CmdSetPin`**:
  - **Purpose**: Securely updates the card's PIN using `ioPublicKey` for encryption.
- **`CmdInit`**:
  - **Purpose**: Initializes a new card with a seed and a PIN.

### Page Logic (`src/pages/Authorization.vue`)

- **`authorizationHandler()`**: The main workflow function that sets transport settings, executes NFC/FIDO communication, updates store state, resolves primary blockchain addresses, and routes the user.
- **`detectNfcCapabilities()`**: Checks browser compatibility for Web NFC, WebAuthn, and Web USB.

---

## Implementation Flow

In `src/pages/Authorization.vue`, the authorization flow interacts with the store and routing:

```typescript
import { ref } from 'vue';
import { useStore } from 'vuex';
import { useRouter } from 'vue-router';
import { CmdGetInfo } from '@/api/card-io';
import { setUniSettings } from '@/api/global-settings';
import { getWallet } from '@/api/ApiHandler';
import { isCardIsNew, isCardRegistered } from '@/api/check-guards';

const store = useStore();
const router = useRouter();
const publicKeyCard = ref<any>(undefined);
const accountAddress = ref<string | undefined>(undefined);

async function authorizationHandler(nfcHandlerWindow: any) {
  // 1. Select transport protocol according to user settings or platform
  const preferredMethod = store.state.settings.cardReaderPriority === 'fido' ? 'fido' : 'nfc';
  setUniSettings({ ioMethod: preferredMethod });

  // 2. Prepare command payload
  const requestBuffer = await CmdGetInfo.buildRequest();

  // 3. Prompt user tap and communicate with card
  const resultAuth = await nfcHandlerWindow.nfcProgressHandler(requestBuffer, CmdGetInfo, false);

  if (!resultAuth?.keys) {
    return;
  }

  publicKeyCard.value = resultAuth.keys;

  // 4. Update store with card version and registration state
  if (resultAuth.version) {
    await store.dispatch('settings/setCardVersion', resultAuth.version);
  }
  if (resultAuth.isNewCard !== undefined) {
    await store.dispatch('user/setRegistered', resultAuth.isNewCard);
  }

  // 5. Commit public keys and resolve wallet address for current active blockchain
  await store.dispatch('user/setPublicKeyCard', publicKeyCard.value);
  accountAddress.value = await getWallet(publicKeyCard.value);
  await store.dispatch('user/setAccountAddress', accountAddress.value);

  // 6. Direct user to appropriate screen
  if (isCardIsNew()) {
    router.push({ name: 'seed-phrase' });
  } else if (isCardRegistered()) {
    router.push({ name: 'dashboard' });
  }
}
```
