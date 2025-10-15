# 🟧 **BitMint Protocol**

> **Turn Idle Bitcoin into Productive Capital**
> A Bitcoin-backed synthetic asset protocol enabling overcollateralized lending with full BTC exposure and trustless settlement through Stacks.

---

## 📘 **Overview**

**BitMint Protocol** empowers Bitcoin holders to access on-chain liquidity **without selling or transferring ownership** of their BTC.
By locking Bitcoin-backed collateral and minting synthetic stablecoins against it, users maintain exposure to BTC’s upside while gaining immediate access to capital.

The protocol is designed to operate **trustlessly on Stacks**, inheriting **Bitcoin finality** and leveraging **Clarity smart contracts** for deterministic, auditable behavior.

---

## 🏗️ **System Overview**

| Component                   | Description                                                                                  |
| --------------------------- | -------------------------------------------------------------------------------------------- |
| **Collateral Management**   | Users deposit BTC-backed collateral that determines loan eligibility and liquidation risk.   |
| **Loan Engine**             | Issues synthetic stablecoins against BTC collateral with a defined minimum collateral ratio. |
| **Price Oracle**            | Maintains real-time BTC/USD (and STX/USD) prices for collateral valuation.                   |
| **Liquidation System**      | Automatically triggers liquidation when collateral ratios fall below threshold values.       |
| **Administrative Controls** | Restricted functions for initializing, updating ratios, thresholds, and price feeds.         |

The protocol is fully self-contained and parameterized, allowing flexible governance and future extensibility.

---

## 🧩 **Contract Architecture**

```
BitMint.clar
│
├── Constants & Error Codes
│   ├─ Protocol parameters and fixed values
│   └─ Comprehensive error handling structure
│
├── State Variables
│   ├─ Platform-level settings
│   ├─ Protocol metrics (BTC locked, loans issued)
│   └─ Collateralization ratios and fee rates
│
├── Data Maps
│   ├─ loans              → Registry of active and historical loans
│   ├─ user-loans         → Index of user-to-loan relationships
│   └─ collateral-prices  → Price oracle registry for valid assets
│
├── Read-Only Functions
│   ├─ get-loan-details
│   ├─ get-user-loans
│   ├─ get-platform-stats
│   └─ get-valid-assets
│
├── Administrative Functions
│   ├─ initialize-platform
│   ├─ update-collateral-ratio
│   ├─ update-liquidation-threshold
│   └─ update-price-feed
│
└── Core Protocol Operations
    ├─ deposit-collateral
    ├─ request-loan
    ├─ repay-loan
    └─ internal liquidation checks
```

---

## 🔁 **Lifecycle & Data Flow**

1. **Platform Initialization**
   The contract owner initializes the protocol (`initialize-platform`), setting default ratios and enabling operations.

2. **Collateral Deposit**
   Users lock BTC or supported assets using `deposit-collateral`. This updates the total locked BTC metric.

3. **Loan Request**

   * The borrower requests a loan (`request-loan`) with desired collateral and loan amount.
   * The protocol checks:

     * Platform status
     * Valid BTC price feed
     * Sufficient collateral ratio
   * On approval, the loan is registered and indexed under the borrower’s principal.

4. **Interest Accrual & Repayment**

   * Interest accrues per block based on a fixed rate.
   * Borrowers can fully repay using `repay-loan`, which releases their collateral and updates protocol totals.

5. **Liquidation Check (Internal)**

   * When BTC prices drop or collateral ratios decline, `check-liquidation` evaluates whether the position should be liquidated.
   * On breach, `liquidate-position` updates loan status and removes user exposure.

---

## ⚙️ **Core Parameters**

| Variable                   | Description                                       | Default |
| -------------------------- | ------------------------------------------------- | ------- |
| `minimum-collateral-ratio` | Minimum collateral required for loan issuance     | `150%`  |
| `liquidation-threshold`    | Collateral ratio below which liquidation triggers | `120%`  |
| `platform-fee-rate`        | Base fee rate for protocol services               | `1%`    |
| `interest-rate`            | Fixed interest rate per loan (configurable)       | `5%`    |

---

## 🛡️ **Security & Trust Model**

* **Clarity Smart Contracts:** Deterministic, non-Turing-complete logic ensures full verifiability of contract outcomes.
* **No Custodial Risk:** All collateral remains governed by on-chain logic; no off-chain trust dependencies.
* **Bitcoin Finality:** Transactions leverage Stacks' settlement layer, anchored to Bitcoin blocks.
* **Admin Gating:** Only `CONTRACT-OWNER` can modify critical parameters or price feeds.

---

## 🧮 **Data Structures**

### **Loan Object**

```clarity
{
  borrower: principal,
  collateral-amount: uint,
  loan-amount: uint,
  interest-rate: uint,
  start-height: uint,
  last-interest-calc: uint,
  status: (string-ascii 20)
}
```

### **User Loans Index**

```clarity
{
  user: principal,
  active-loans: (list 10 uint)
}
```

### **Collateral Price Feed**

```clarity
{
  asset: (string-ascii 3),
  price: uint
}
```

---

## 🚀 **Deployment Checklist**

| Step | Action                                              | Function                                                  |
| ---- | --------------------------------------------------- | --------------------------------------------------------- |
| 1    | Deploy contract to Stacks mainnet/testnet           | `bitmint.clar`                                            |
| 2    | Initialize platform                                 | `initialize-platform`                                     |
| 3    | Set BTC and STX prices via oracle                   | `update-price-feed`                                       |
| 4    | Configure collateral ratio & liquidation thresholds | `update-collateral-ratio`, `update-liquidation-threshold` |
| 5    | Accept collateral deposits and enable loans         | `deposit-collateral`, `request-loan`                      |

---

## 🧠 **Future Enhancements**

* Dynamic interest rate models based on protocol utilization
* Multi-asset collateral baskets
* Integration with cross-chain BTC wrapping (sBTC / XBTC)
* Governance-driven parameter tuning
* Layered liquidation auction system

---

## 🪙 **Summary**

**BitMint** introduces a Bitcoin-native liquidity layer within the Stacks ecosystem — merging **BTC-backed collateralization**, **synthetic asset issuance**, and **DeFi-grade transparency** under one secure and composable protocol.

> *Hold your Bitcoin. Unlock its value. Stay on-chain.*
