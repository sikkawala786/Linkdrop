# LinkDrop Crypto Hub

An autonomous, secure, zero-knowledge ephemeral workspace engine designed to eliminate browser tab bloat and isolate temporary development resources.

## 🚀 Key Engineering Highlights
* **Zero-Knowledge Cryptographic Vault:** Implements client-side `PBKDF2` key derivation and hardware-backed `AES-GCM 256-bit` authenticated encryption via the native Web Crypto API. Plaintext URLs and notes are never stored or exposed to disk.
* **Sub-Millisecond Browser Telemetry:** Integrated real-time performance tracking using the high-precision `Performance.now()` benchmark API to calculate continuous DOM patch times and storage overhead distribution.
* **Offline PWA Autonomy:** Optimized with a customized standalone background Service Worker proxy implementing a cache-first network fallback strategy for complete offline access.
* **Keyboard-Driven Interface:** Built an inline modal command palette query parser (`Ctrl + K`) for high-velocity workspace navigation and macro execution.

## 🛠️ Architecture Stack
* **Frontend Core:** Vanilla Object-Oriented JavaScript (ES6+ Module Pattern)
* **Styling Framework:** Tailwind CSS
* **Security & Core APIs:** Web Crypto API, Performance API, Web Share API, Service Worker Cache Storage API
