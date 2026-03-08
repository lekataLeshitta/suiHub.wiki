# 📚 Sui Dev Docs & Resources

> Your complete reference library for building on Sui. Bookmark this page.

[[Home]] | [[Project Ideas & Builder Prompts]] | [[Community & Monetization Strategy]] | [[Grants & Funding]]

---

## 🔧 Toolchain & Setup

| Tool | Link | Purpose |
|------|------|---------|
| **suiup** (official installer) | https://github.com/MystenLabs/suiup | Install & manage Sui CLI versions |
| **Sui CLI Docs** | https://docs.sui.io/references/cli | CLI commands reference |
| **Move Compiler** | https://docs.sui.io/guides/developer/first-app | Compile & publish Move packages |
| **Sui VS Code Extension** | https://marketplace.visualstudio.com/items?itemName=mysten.move | Move syntax highlighting & LSP |

### Install Sui (via suiup)
```bash
# Install suiup
curl -fsSL https://raw.githubusercontent.com/MystenLabs/suiup/main/install.sh | sh

# Install latest Sui
suiup install

# Verify
sui --version

# Set up local network (optional)
SUI_LOG_FORMAT=json sui start --with-faucet --force-regenesis
```

---

## 📖 Core Documentation

### Official Docs
- **Sui Docs (main)** → https://docs.sui.io
- **Sui Concepts** → https://docs.sui.io/concepts
- **Object Model** → https://docs.sui.io/concepts/object-model
- **Sui Tokenomics** → https://docs.sui.io/concepts/tokenomics
- **Cryptography** → https://docs.sui.io/concepts/cryptography

### Move Language
- **Move Book (official)** → https://move-language.github.io/move/
- **Sui Move by Example** → https://examples.sui.io
- **Move Reference (Mysten)** → https://docs.sui.io/references/framework
- **Move Prover** → https://docs.sui.io/guides/developer/advanced/move-prover

### Guides
- **Your First Sui dApp** → https://docs.sui.io/guides/developer/first-app
- **Build a Counter dApp** → https://sdk.mystenlabs.com/dapp-kit/create-dapp
- **Working with Objects** → https://docs.sui.io/guides/developer/sui-101/working-with-ptbs
- **Programmable Transaction Blocks** → https://docs.sui.io/guides/developer/sui-101/building-ptb
- **Events** → https://docs.sui.io/guides/developer/sui-101/using-events
- **Upgrading Packages** → https://docs.sui.io/guides/developer/advanced/package-upgrades

---

## 🧩 SDKs & Libraries

### TypeScript SDK (most popular)
```bash
npm install @mysten/sui
```
- **Docs** → https://sdk.mystenlabs.com/typescript
- **dApp Kit (React)** → https://sdk.mystenlabs.com/dapp-kit
- **GitHub** → https://github.com/MystenLabs/sui/tree/main/sdk/typescript

### dApp Kit Quickstart
```bash
# Create a new Sui dApp with React template
npm create @mysten/dapp
```

### Rust SDK
- **Docs** → https://docs.rs/sui-sdk
- **GitHub** → https://github.com/MystenLabs/sui/tree/main/crates/sui-sdk

### Python SDK (community)
- **pysui** → https://github.com/FrankC01/pysui

---

## 🌐 RPC & Network Info

| Network | RPC Endpoint |
|---------|--------------|
| **Mainnet** | `https://fullnode.mainnet.sui.io:443` |
| **Testnet** | `https://fullnode.testnet.sui.io:443` |
| **Devnet** | `https://fullnode.devnet.sui.io:443` |
| **Localnet** | `http://127.0.0.1:9000` |

### GraphQL (new)
- **Mainnet GraphQL** → https://sui-mainnet.mystenlabs.com/graphql
- **Testnet GraphQL** → https://sui-testnet.mystenlabs.com/graphql
- **GraphQL Docs** → https://docs.sui.io/references/sui-api/graphql-migration

---

## 🔍 Explorers & Tools

| Tool | Link | Use |
|------|------|-----|
| **SuiScan** | https://suiscan.xyz | Main explorer |
| **Sui Vision** | https://suivision.xyz | Alt explorer |
| **Polymedia** | https://explorer.polymedia.app | Object explorer |
| **Faucet (Testnet)** | https://faucet.sui.io | Get test SUI |
| **Sui Wallet** | https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil | Official wallet |
| **DeepBook** | https://deepbook.tech | On-chain CLOB orderbook |

---

## 💻 Key Move Patterns (Cheatsheet)

```move
// Define an object
public struct MyObject has key, store {
    id: UID,
    value: u64,
}

// Create and share an object
public fun create(ctx: &mut TxContext) {
    let obj = MyObject {
        id: object::new(ctx),
        value: 42,
    };
    transfer::share_object(obj);
}

// Emit an event
public struct ValueChanged has copy, drop {
    old: u64,
    new: u64,
}

public fun update(obj: &mut MyObject, new_val: u64) {
    let old = obj.value;
    obj.value = new_val;
    event::emit(ValueChanged { old, new: new_val });
}
```

### Object Abilities
| Ability | Meaning |
|---------|--------|
| `key` | Can be stored as a top-level object (has UID) |
| `store` | Can be stored inside other objects |
| `copy` | Can be copied |
| `drop` | Can be discarded without explicit destruction |

---

## 🧪 Testing

```bash
# Run all tests in a package
sui move test

# Run specific test
sui move test --filter test_my_function

# Test with coverage
sui move test --coverage
```

```move
#[test_only]
module my_package::my_module_tests {
    use sui::test_scenario;

    #[test]
    fun test_create_object() {
        let mut scenario = test_scenario::begin(@0xA);
        {
            // your test logic
        };
        test_scenario::end(scenario);
    }
}
```

---

## 🚀 Deploy to Testnet

```bash
# Switch to testnet
sui client switch --env testnet

# Get testnet SUI from faucet
sui client faucet

# Publish a package
sui client publish --gas-budget 100000000

# Check balance
sui client balance
```

---

## 🌐 Ecosystem Projects to Study

| Project | What it does | Learn from |
|---------|-------------|------------|
| **Cetus** | DEX / AMM | https://github.com/CetusProtocol |
| **Suilend** | Lending protocol | https://github.com/solendprotocol/suilend |
| **Navi Protocol** | DeFi hub | https://naviprotocol.io |
| **Bluefin** | Perps DEX | https://bluefin.io |
| **Turbos Finance** | Concentrated liquidity | https://turbos.finance |
| **Sui Name Service** | DNS for wallets | https://suins.io |

---

## 📹 Learning Resources

- **Sui YouTube Channel** → https://www.youtube.com/@SuiNetwork
- **Move Lang Discord** → https://discord.gg/cPUmhe24Mz
- **Sui Dev Forum** → https://forums.sui.io
- **Sui Blog (technical)** → https://blog.sui.io
- **Encode x Sui Bootcamp** → https://www.encode.club/sui-educate
- **Build with Sui YouTube tutorial** → https://www.youtube.com/watch?v=2XbHtHzl2ds

---

*← [[Home]] | Next: [[Project Ideas & Builder Prompts]] →*