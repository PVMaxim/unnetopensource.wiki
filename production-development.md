# Production Deployment

Guide to building and deploying United Wallet for production.

---

## 1. Prerequisites

- **Node.js**: `v18.x` or `v20.x` (LTS recommended)
- **npm**: `v9+` or `yarn`
- **Git**

---

## 2. Environment Configuration

Ensure your production environment variables are properly defined in `.env`:

```bash
cp .env.example .env
```

### Critical Production Settings:
- `UNITED_CONNECT_PROJECT_ID`: Your production WalletConnect / Reown Cloud Project ID from [cloud.reown.com](https://cloud.reown.com).
- `VITE_RPC_SOLANA`: Production Solana RPC endpoint (e.g. Helius, QuickNode, Triton, or private node). The default public endpoint `api.mainnet-beta.solana.com` is strictly rate-limited and blocks browser requests with HTTP 403.
- `VITE_1INCH_API_URL`: Production proxy or backend endpoint with your 1inch API key if utilizing 1inch swaps.
- `VITE_RPC_*` and `VITE_SCANNER_*`: Any private or enterprise node endpoints and scanner APIs for your deployment.

---

## 3. Production Build

To compile and optimize the application:

```bash
npm run build
```

### Production Optimizations Applied by Vite:
- Dead-code elimination and tree-shaking.
- Code-splitting into optimized asynchronous chunks.
- Console log removal and asset minification.
- Compiled production artifacts are emitted to the `public/` directory (configured via `outDir` in `vite.config.js`).

---

## 4. Hosting Options

Because United Wallet is a client-side Single Page Application (SPA), the compiled output from the `public/` directory can be deployed to any static web host or CDN:

### Deploying to Cloudflare Pages

Cloudflare Pages provides global edge distribution with automatic HTTPS and DDoS protection.

#### Option A: GitHub Integration (Recommended)
1. Push your repository to GitHub (`https://github.com/unitednetwork-wallet/United-Network-Wallet`).
2. In the Cloudflare Dashboard, navigate to **Compute (Workers) > Pages**.
3. Select **Connect to Git** and choose the repository.
4. Set Build Settings:
   - **Framework Preset**: `Vite`
   - **Build command**: `npm run build`
   - **Build output directory**: `public`
5. Add your environment variables in the Cloudflare Pages settings.
6. Click **Save and Deploy**.

#### Option B: Direct Upload via Wrangler CLI
```bash
npm run build
npx wrangler pages deploy public --project-name united-network-wallet
```

### Other Static Hosting Providers
You can deploy the contents of the build folder to **Vercel**, **Netlify**, **AWS S3 + CloudFront**, or **Nginx**. Ensure your web server routes all incoming SPA requests to `/index.html`.
