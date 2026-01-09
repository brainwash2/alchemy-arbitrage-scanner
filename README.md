# ⚡ Arbitrum Flash Arb Scanner (MEV)

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Strategy: Spatial Arbitrage](https://img.shields.io/badge/Strategy-Spatial_Arbitrage-red)
![Network: Arbitrum Mainnet](https://img.shields.io/badge/Network-Arbitrum-blue)

A real-time **MEV (Maximal Extractable Value)** interface that scans 5 Major DEXs on Arbitrum to identify profitable Flash Loan opportunities.

## 🤖 Capabilities
- **Multi-DEX Scanning:** Monitors Uniswap V3, SushiSwap V2, Camelot (Algebra), PancakeSwap V3, and Ramses CL simultaneously.
- **Protocol Agnostic:** Adapts logic for Standard AMMs (V2) vs Concentrated Liquidity (V3/Algebra).
- **Profit Calculation:** Instantly calculates the spread between the lowest ask and highest bid to trigger potential Flash Loans.

## 🛠️ Tech Stack
- **Frontend:** Next.js 15, TailwindCSS, Lucide React
- **Blockchain I/O:** Viem (Low-level RPC interaction)
- **Data Source:** Alchemy Node API (Arbitrum Mainnet)

## 📦 Installation

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/brainwash2/alchemy-arbitrage-scanner.git
    cd alchemy-arbitrage-scanner
    ```

2.  **Install Dependencies**
    ```bash
    npm install --legacy-peer-deps
    ```

3.  **Environment Setup**
    Create `.env.local`:
    ```bash
    NEXT_PUBLIC_ALCHEMY_API_KEY=your_alchemy_key
    ```

4.  **Run Locally**
    ```bash
    npm run dev
    ```

---
*Built as Project #3 of the Web3 Architecture Series.*