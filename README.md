# SolPulse ⚡

A clean, lightweight, beginner-friendly **Solana Wallet & Portfolio Tracker** built with pure HTML, CSS, and JavaScript.

Built by **Emmanuel Eleje** for the **Superteam Vietnam Build Station: Winter Challenge**.

---

## 🌐 Live Demo & Links

- **Live Website:** [https://github.io](https://github.io)
- **GitHub Profile:** [@elejeemmanuel711-web](https://github.com)

---

## ✨ Features

- **On-Chain SOL Balance Lookup:** Fetches live SOL balances directly from the Solana Mainnet JSON-RPC (`getBalance`) and converts raw lamports into readable SOL.
- **Real-Time USD Valuation:** Fetches live SOL-to-USD market pricing in parallel using `Promise.all` for fast UI loading.
- **Recent Transaction Signatures:** Displays the latest confirmed on-chain transaction signatures (`getSignaturesForAddress`) for any valid Base58 Solana address.
- **Light & Dark Theme Toggle:** Smooth CSS variable theme switching for comfortable viewing in any lighting.
- **One-Click Address Copy & Validation:** Built-in address length validation, empty-wallet states, and instant clipboard copy feedback.

---

## 🛠️ Tech Stack

- **HTML5:** Semantic structure
- **CSS3:** Responsive CSS Grid layout & custom properties (variables)
- **Vanilla JavaScript (ES6+):** Async/await `fetch` calls to Solana JSON-RPC & CoinGecko API
- **Hosting:** GitHub Pages

---

## 🚀 How to Run Locally

1. Clone or download this repository:
   ```bash
   git clone https://github.com
