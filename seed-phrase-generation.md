# Seed Phrase Generation

Process and functions for generating 12-word mnemonic phrases and deriving the master seed to initialize the hardware security card in the United Non-Custodial Wallet.

---

## Core Functions (`src/api/mnemonic.ts`)

The wallet uses two functions to handle mnemonic phrases and seed derivation using `ethers.HDNodeWallet`:

### `generateMnemonic(): string[]`

Generates a new random 12-word mnemonic phrase.

- **Description**: Uses `ethers.HDNodeWallet.createRandom(undefined, "m/44'/396'/0'/0/0")` to generate a 12-word BIP-39 mnemonic.
- **Parameters**: None.
- **Returns**: `string[]` — An array of 12 English words.
- **Throws**: `UniError("INTERNAL_ERROR", "Failed to generate mnemonic")` if wallet creation fails or word count is not 12.

### `deriveSeedFromMnemonic(phrase: string): string`

Derives the 32-byte private key from a 12-word mnemonic phrase.

- **Description**: Derives an HD wallet node at path `m/44'/396'/0'/0/0` using `ethers.HDNodeWallet.fromPhrase(phrase, undefined, derivationPath)`. It extracts `wallet.privateKey.toLowerCase()`, validates the 32-byte hex format (`/^0x[a-f0-9]{64}$/`), and strips the `0x` prefix.
- **Parameters**:
  - `phrase`: `string` — The space-separated 12-word mnemonic string.
- **Returns**: `string` — A 64-character hexadecimal string representing the 32-byte private key (seed) without the `0x` prefix.
- **Throws**: `UniError("INVALID_ARGUMENT", "Invalid mnemonic")` if phrase validation fails; `UniError("INTERNAL_ERROR", ...)` if seed formatting fails.

---

## Wallet Implementation Flow

In `src/pages/SeedPhrase.vue`, seed phrase generation and hardware card initialization are integrated into the onboarding flow:

```typescript
import { ref, computed } from 'vue';
import { useStore } from 'vuex';
import { useRouter } from 'vue-router';
import { generateMnemonic, deriveSeedFromMnemonic } from '@/api/mnemonic';
import { CmdInit } from '@/api/card-io';

const store = useStore();
const router = useRouter();

// 1. Generate mnemonic on setup and save in Vuex state
const seedPhrasesArray = ref<string[]>(generateMnemonic());
await store.dispatch('user/setSeedPhrase', seedPhrasesArray.value);

// 2. Derive 32-byte hex seed (private key) for card initialization
const seedPhrasesString = computed(() => seedPhrasesArray.value.join(' '));
const seedPhrasesDerive = computed(() => {
  if (seedPhrasesArray.value.length === 12) {
    return deriveSeedFromMnemonic(seedPhrasesString.value);
  }
  return undefined;
});

// 3. Write seed and user PIN to card secure element via CmdInit
async function writeSeedToCard(pin: string, nfcHandler: any) {
  if (!seedPhrasesDerive.value) {
    throw new Error('Seed derivation failed');
  }

  const signRequestPrepare = await CmdInit.buildRequest({
    seed: seedPhrasesDerive.value, // 64-character hex string
    keys: store.state.user.publicKeyCard,
    pin,
  });

  const result = await nfcHandler.nfcProgressHandler(signRequestPrepare, CmdInit, false);

  if (result?.errorCode === 0 && result?.keys?.ed25519) {
    // 4. Verify that card public keys match session or safely clear stale state
    await isTheSamePublicKey(result.keys);
    await store.dispatch('user/setPublicKeyCard', result.keys);
    if (result.keys.ioPublicKey) {
      await store.dispatch('user/setPinPublicKey', result.keys.ioPublicKey);
    }
    await store.dispatch('user/setRegistered', true);
    await store.dispatch('user/resetSeedPhrase');
    router.push({ name: 'dashboard' });
  }
}
```

---

## UI Safeguards and Clipboard Handling

- **Browser Translation Prevention**: Mnemonic word tags enforce `translate="no"` attributes to stop automated browser translation engines from corrupting BIP-39 mnemonic terminology.
- **Copy to Clipboard**: `copyToClip` copies the space-separated string (`seedPhrasesString.value`) using `navigator.clipboard.writeText`.
- **Text Selection Protection**: The word grid applies `user-select: none; -webkit-user-select: none;` styles to prevent accidental selection and clipboard tampering.
