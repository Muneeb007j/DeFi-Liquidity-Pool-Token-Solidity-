# DeFi Liquidity Pool Token (Solidity)

A decentralized finance (DeFi) liquidity pool protocol built on Ethereum that allows users to provide liquidity, receive LP tokens, and remove liquidity trustlessly. The protocol is implemented using Solidity smart contracts and follows core Automated Market Maker (AMM) principles.

---

## 🚀 Features

- Add liquidity to a decentralized liquidity pool
- Remove liquidity at any time
- Mint LP (Liquidity Provider) tokens representing pool share
- Burn LP tokens upon liquidity withdrawal
- Trustless and fully on-chain liquidity management
- Deterministic token pricing based on pool reserves

---

## 🛠 Tech Stack

- **Blockchain:** Ethereum  
- **Smart Contracts:** Solidity  
- **Development Framework:** Hardhat  
- **Testing:** Hardhat + Chai  
- **Token Standard:** ERC20 (LP Token)

---

## 📂 Project Structure

```

defi-liquidity-pool-token/
│
├── contracts/          # Liquidity pool & LP token smart contracts
├── ignition/           # Hardhat Ignition deployment modules
├── scripts/            # Deployment scripts
├── test/               # Smart contract tests
├── hardhat.config.js   # Hardhat configuration
└── README.md


### 2️⃣ Install dependencies

```bash
npm install
```

### 3️⃣ Compile smart contracts

```bash
npx hardhat compile
```

### 4️⃣ Run tests

```bash
npx hardhat test
```

---

## 🧪 Local Development

Start a local Hardhat node:

```bash
npx hardhat node
```

Deploy contracts locally using Ignition:

```bash
npx hardhat ignition deploy ./ignition/modules/Lock.js --network localhost
```

---

## 🔐 Smart Contract Highlights

* ERC20-compliant LP token implementation
* Liquidity pool maintains token reserve ratios
* LP token supply dynamically adjusts based on liquidity
* All state changes handled fully on-chain

---

## 📌 Future Improvements

* Swap functionality (AMM trading)
* Fee distribution to liquidity providers
* Frontend integration (React / Web3)
* Oracle price feeds integration

---

## 👨‍💻 Author

Developed during a **Blockchain Internship**, focusing on decentralized finance (DeFi) protocols and smart contract architecture using Solidity.