# 📚 Sui Dev Docs & Resources

Links and references I come back to while building. Updated as I go.

[[Home]] | [[Project Ideas & Build Notes]] | [[Community & Growth Notes]] | [[Grants & Funding]]

---

## 🔧 Toolchain & Setup

| Tool | Link | Notes |
|------|------|-------|
| **suiup** | https://github.com/MystenLabs/suiup | Official Sui installer, handles versions |
| **Sui CLI Docs** | https://docs.sui.io/references/cli | All CLI commands |
| **First app guide** | https://docs.sui.io/guides/developer/first-app | Where I started |
| **Move VS Code ext** | https://marketplace.visualstudio.com/items?itemName=mysten.move | Syntax + LSP |

### Install via suiup
```bash
curl -fsSL https://raw.githubusercontent.com/MystenLabs/suiup/main/install.sh | sh
suiup install
sui --version

# Local network with faucet
SUI_LOG_FORMAT=json sui start --with-faucet --force-regenesis
```

---

## 📖 Core Docs

### Official
- https://docs.sui.io
- https://docs.sui.io/concepts
- https://docs.sui.io/concepts/object-model
- https://docs.sui.io/concepts/tokenomics

### Move Language
- **Move Book** → https://move-language.github.io/move/
- **Move by Example** → https://examples.sui.io
- **Framework Reference** → https://docs.sui.io/references/framework
- **Move Prover** → https://docs.sui.io/guides/developer/advanced/move-prover

### Dev Guides
- https://docs.sui.io/guides/developer/first-app
- https://sdk.mystenlabs.com/dapp-kit/create-dapp
- https://docs.sui.io/guides/developer/sui-101/building-ptb
- https://docs.sui.io/guides/developer/sui-101/using-events
- https://docs.sui.io/guides/developer/advanced/package-upgrades

---

## 🧩 SDKs

### TypeScript (main one I'm using)
```bash
npm install @mysten/sui
npm create @mysten/dapp  # scaffold a React dApp
```
- Docs → https://sdk.mystenlabs.com/typescript
- dApp Kit → https://sdk.mystenlabs.com/dapp-kit
- GitHub → https://github.com/MystenLabs/sui/tree/main/sdk/typescript

### Rust SDK
- https://docs.rs/sui-sdk

### Python (community)
- pysui → https://github.com/FrankC01/pysui

---

## 🌐 Networks & RPC

| Network | RPC |
|---------|-----|
| Mainnet | `https://fullnode.mainnet.sui.io:443` |
| Testnet | `https://fullnode.testnet.sui.io:443` |
| Devnet | `https://fullnode.devnet.sui.io:443` |
| Local | `http://127.0.0.1:9000` |

### GraphQL
- Mainnet → https://sui-mainnet.mystenlabs.com/graphql
- Testnet → https://sui-testnet.mystenlabs.com/graphql
- Migration guide → https://docs.sui.io/references/sui-api/graphql-migration

---

## 🔍 Explorers & Tools

| Tool | Link |
|------|------|
| SuiScan | https://suiscan.xyz |
| Sui Vision | https://suivision.xyz |
| Faucet (testnet) | https://faucet.sui.io |
| DeepBook | https://deepbook.tech |

---

## 💻 Move Quick Reference

```move
// Object with key + store
public struct MyObject has key, store {
    id: UID,
    value: u64,
}

// Create and share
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

| Ability | Meaning |
|---------|--------|
| `key` | Top-level object (needs UID) |
| `store` | Can live inside other objects |
| `copy` | Can be copied |
| `drop` | Can be discarded |

---

## 🧪 Testing

```bash
sui move test
sui move test --filter test_my_function
sui move test --coverage
```

```move
#[test_only]
module my_package::tests {
    use sui::test_scenario;

    #[test]
    fun test_create() {
        let mut scenario = test_scenario::begin(@0xA);
        {
            // test logic here
        };
        test_scenario::end(scenario);
    }
}
```

---

## 🚀 Testnet deploy

```bash
sui client switch --env testnet
sui client faucet
sui client publish --gas-budget 100000000
sui client balance
```

---

## 🌐 Ecosystem to study

| Project | Repo / Site |
|---------|-------------|
| Cetus (DEX) | https://github.com/CetusProtocol |
| Suilend (lending) | https://github.com/solendprotocol/suilend |
| Bluefin (perps) | https://bluefin.io |
| Sui Name Service | https://suins.io |

---

## 📹 Learning

- Sui YouTube → https://www.youtube.com/@SuiNetwork
- Sui Dev Forum → https://forums.sui.io
- Sui Blog → https://blog.sui.io
- Encode Sui Bootcamp → https://www.encode.club/sui-educate

---

*← [[Home]] | [[Project Ideas & Build Notes]] →*