<div align="center">

# ✦ Fancy

**A free vanity address generator for Telegram Wallet.**
It runs on your GPU right in the browser — no server, no sign-up, open source.

<table>
<tr>
<td align="center" width="50%">

### 💻 Computer
**[⬇ Download Fancy.html](../../releases/latest/download/Fancy.html)**

Download and open in Chrome or Edge.<br>Fastest — your PC's GPU does the work.

</td>
<td align="center" width="50%">

### 📱 Phone
**[🌐 Open the site](https://erechi.github.io/fancy/)**

Open the link in Chrome (Android)<br>or Safari (iPhone). Nothing to download.

</td>
</tr>
</table>

[Русский](README.md) · [What's new](CHANGELOG.md#english) · [Telegram channel](https://t.me/blackwrites) · [How to use](#how-to-use) · [Security](#security--privacy) · [How it works](#how-it-works)

<img src="docs/en/home.png" alt="Fancy main screen" width="860">

</div>

---

## What it is

A regular Telegram Wallet address is 48 random characters. Fancy finds one that contains **your word**:

| Mode | Example |
|---|---|
| At the end | `UQDJX1JURnv_PXgFgqZ9C8MCWxHq-nYOKVb_wsd1xcjb`**`GRAM`** |
| Digits + end | `UQAJlhPcIbjWyI5zWuQNH2HFfmKFo9Y9vQwT`**`4097`****`GRAM`** — 4 random digits before your text, much faster |
| Any positions | `UQAJlhPcIbjWyI5zWuQN`**`DOOM`**`H2HFfmKFo9Y9vQwTwd8a`**`KING`** — up to 16 characters anywhere |

- **Your GPU does the work** — hundreds of thousands of candidates per second via WebGPU, right in a browser tab. No suitable GPU? The CPU takes over (WebAssembly on all cores): slower, but works on any device.
- **See the wait time instantly** — while you type, Fancy shows how long it will take on *your* device.
- **All 24 words are created on your device.** Nobody else has them — not a server, not the author.
- **Free.** You only pay the network to activate the wallet: send **0.1 GRAM** to the new address, the fee is ≈ 0.001 GRAM and the rest stays in your wallet.

## How to use

1. **On a computer:** download [**`Fancy.html`**](../../releases/latest/download/Fancy.html) and double-click it to open in a recent **Chrome** or **Edge**.
   **On a phone:** open [**erechi.github.io/fancy**](https://erechi.github.io/fancy/) in Chrome (Android) or Safari (iPhone, iOS 26+).
2. Fancy checks your GPU and measures its speed (up to 30 s on first launch). No suitable GPU — it switches to the CPU by itself.
3. Type your text: **at the end**, **"Digits + end"** (your last characters with 4 random digits before them — thousands of times faster than fixing those 4 digits) — or pick **"Any positions"** and type characters straight into the address cells. The left card shows the expected wait right away.
4. Press **"Start search"**. On a computer you can minimize the window; keep the tab open. On a phone keep the tab in front — the screen stays on by itself. You'll hear a signal when it's found.
5. **"Set up the wallet"** → write down **all 24 words** in order, on paper.
6. Send **0.1 GRAM** to the found address from any wallet and press **"Switch the key to my 24 words"**.
7. Telegram → **Wallet** → **"Import wallet"** → enter the 24 words. Done.

> **Tip:** start with short text (3–4 characters). You can practice on testnet: "Advanced" → "Network" → Testnet.

<p align="center">
  <img src="docs/en/search.png" alt="Search in progress" width="49%">
  <img src="docs/en/found.png" alt="Address found" width="49%">
</p>

## How long it takes

The search is random: half of the searches finish before the median, 1 in 20 takes about 4× longer. Each exact-case character multiplies the time by 64, any-case by ~32.

Median on an **RTX 5070 Ti** at the recommended load (~370k phrases/s):

| Chars | Any case | Exact case |
|:-:|:-:|:-:|
| 3 | under a second | under a second |
| 4 | ~2 s | ~30 s |
| 5 | ~1 min | ~35 min |
| 6 | ~35 min | ~36 h |
| 7 | ~18 h | ~3 months |
| 8 | ~3–4 weeks | years |

**A phone** is dozens of times slower: roughly a minute for 4 characters, half an hour to an hour for 5, a day or more for 6.

Your device will differ — Fancy measures its speed and recalculates.

## Requirements

- **A browser with WebGPU:** Chrome or Edge 113+ on Windows, macOS or Linux; on a phone — Chrome on Android 12+ or Safari on iOS 26+ (recent Firefox if WebGPU is enabled).
- **A GPU — preferably.** Without WebGPU Fancy switches to the CPU by itself. To choose manually: "Compute on" → GPU / CPU. The CPU is dozens of times slower: about 11k phrases/s on a Ryzen 7 9800X3D vs 500k on an RTX 5070 Ti.
- **Internet** is only needed for the key-switch step (balance check and sending the transaction).
- **Adjustable load:** 25 / 50 / 75 / 100 %. Default is 75 % on a computer and 50 % on a phone — quieter and cooler, only slightly slower.

## Security & privacy

- **No server.** Fancy is a single HTML file; everything runs in your browser tab. The phone version is the very same release file served by GitHub Pages as a static page — your phone does the computing.
- **What goes over the network:** only during setup and only to public `toncenter.com` — the address (balance check) and the signed deploy + key-switch transaction. Words and private keys are never sent.
- **No other connections:** a Content-Security-Policy in the file restricts network access to `toncenter.com`.
- **Results are cross-checked:** before searching, the GPU and CPU compute the same phrases — any mismatch disables the GPU. Every hit is recomputed on the CPU.
- **The key is switched on-chain:** afterwards words 1–12 alone can sign nothing — a property of the contract, not a promise. The transaction is visible in any explorer.
- **Where the words live:** in your browser's `localStorage` until you delete the record. After importing into Wallet, delete it with "Delete".

### Verify the file

1. **Checksum.** The release contains `Fancy.html.sha256`:
   ```bash
   # Windows (PowerShell)
   Get-FileHash Fancy.html -Algorithm SHA256
   # macOS / Linux
   shasum -a 256 Fancy.html
   ```
2. **Built from this code.** Releases are built by GitHub Actions ([`.github/workflows/release.yml`](.github/workflows/release.yml)); the build log prints the same checksum.
3. **Build it yourself** (below) and compare.

Found a vulnerability? See [SECURITY.md](SECURITY.md).

## How it works

Telegram Wallet uses the [**WalletTg**](https://github.com/ton-blockchain/tg-wallet-contract) contract, whose key can be switched while the address stays the same. The 24-word phrase has two halves:

| Words | Source | Role |
|---|---|---|
| 1–12 | found by the search | BIP39 → PBKDF2-HMAC-SHA512 (2048) → SLIP-10 ed25519 `m/44'/607'/0'` → public key → WalletTg trampoline stateInit → **address** |
| 13–24 | created by your browser | the wallet's new key |

1. **Search.** Each GPU thread takes 128 bits of random entropy, builds 12 BIP39 words, runs PBKDF2 (≈4,100 SHA-512 blocks), SLIP-10, ed25519 and the address, and matches the pattern. Shader: [`src/miner/vanity.wgsl`](src/miner/vanity.wgsl).
2. **Activation.** One external message: `stateInit` (deploy) + `ChangePublicKeyRequestE` (`0xFBBA99C8`) signed by the words 1–12 key, with a `KEY_ROTATION` proof signed by the words 13–24 key.
3. **Import.** From the 24 words Telegram Wallet restores both the address (words 1–12) and the key (words 13–24).

The real activation fee is about 0.0007 GRAM (measured against the live contract bytecode in an emulator); 0.1 GRAM leaves a safe margin and the rest stays in the wallet.

## Build from source

Requires [Node.js](https://nodejs.org) 22+.

```bash
git clone <this repository URL>
cd fancy
npm ci
npm test          # cross-check against reference libraries + emulator with the live contract
npm run build     # → dist/index.html (this is Fancy.html)
```

Dev mode: `npm run dev` → http://127.0.0.1:5178.

## Repository layout

```
src/
  main.js              UI: home, live card, search, result, wallet setup
  style.css            styles
  ui/i18n.js           RU / EN strings
  core/fast.js         BIP39, PBKDF2, SLIP-10, ed25519, WalletTg address, patterns
  core/wallet.js       "deploy + switch key" message, toncenter client
  miner/vanity.wgsl    WebGPU shader: the whole search pipeline on the GPU
  miner/sha512-unrolled.js  unrolled SHA-512 for the PBKDF2 hot loop
  miner/fe-unrolled.js unrolled ed25519 field arithmetic
  miner/gpu.js         shader driver, GPU ↔ CPU self-test, load control
  cpu/pbkdf2-wasm.js   PBKDF2-SHA512 in WebAssembly (module built by a generator, no compilers)
  cpu/worker.js        CPU-mode worker thread
  cpu/cpu.js           worker pool, load = share of cores
test/
  derive.test.js       keys and addresses vs @scure/bip39, micro-key-producer, @ton/core
  sandbox.test.js      @ton/sandbox emulator with the live WalletTg bytecode (config-123.json)
.github/workflows/     checks and automated release
docs/                  README screenshots (docs/en — English UI)
scripts/screenshots.mjs  re-captures the screenshots from the built site
```

## Disclaimer

Fancy is not affiliated with Telegram. Telegram Wallet is a product of its respective owner. The software is provided "as is", without warranty (see [LICENSE](LICENSE)). You are responsible for keeping your 24 words safe. Start with short text and a small amount.

## Credits

[ton-blockchain/tg-wallet-contract](https://github.com/ton-blockchain/tg-wallet-contract) · [@noble/hashes](https://github.com/paulmillr/noble-hashes) · [@noble/curves](https://github.com/paulmillr/noble-curves) · [@scure/bip39](https://github.com/paulmillr/scure-bip39) · [@ton/core](https://github.com/ton-org/ton-core) · [@ton/sandbox](https://github.com/ton-org/sandbox) · [Vite](https://vitejs.dev)

## Author

**@wtf_black** · Telegram channel: [@blackwrites](https://t.me/blackwrites) — Fancy news and other projects.

## License

[MIT](LICENSE) — free to use, modify and distribute.
