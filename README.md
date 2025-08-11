
# Permissionless DEX Smart Contract
This repository contains the smart contract for a permissionless decentralized exchange (DEX) built using Rust and deployed on Arbitrum Nitro with Stylus.

### Features:
- **Token swaps** between ERC-20 tokens.
- **Liquidity provision** for token pairs.
- **Fee collection** for liquidity providers.

## 🛠 Tools & Technologies
- **Arbitrum Nitro**: Layer 2 solution for Ethereum scalability.
- **Stylus**: WebAssembly-based framework for smart contracts.
- **Rust**: Programming language for the smart contract.
- **Bun**: Integrated test runner.



## Quick Start 
### Setup(if not done already)
nstall [Rust](https://www.rust-lang.org/tools/install), and then install the Stylus CLI tool with Cargo

```bash
cargo install --force cargo-stylus cargo-stylus-check
```

Add the `wasm32-unknown-unknown` build target to your Rust compiler:

```
rustup target add wasm32-unknown-unknown
```

You should now have it available as a Cargo subcommand:

```bash
cargo stylus --help
```

### Testing
1. Install Bun
```
curl -fsSL https://bun.sh/install | bash
```

2. Run tests using Bun:
```
bun test
```

## Deploying
1. Run Nitro Dev Node:
In a new terminal window, run the Nitro dev node:
```
./run-dev-node.sh
```
Leave this terminal running.

2. Deploy Smart Contract:
From the root of your Stylus project, run:
```bash
cargo stylus check
```

If successful, you'll see:
```bash
Finished release [optimized] target(s) in 1.88s
```

3. Estimate Gas for Deployment:
Estimate the gas cost for deployment:
```bash
cargo stylus deploy \
  --private-key-path=<PRIVKEY_FILE_PATH> \
  --estimate-gas
```

4. Deploy:
To deploy code, run:
```bash
cargo stylus deploy --no-verify --private-key-path=<PRIVKEY_FILE_PATH>
```

