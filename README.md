# Rosetta SC — Multi-chain smart contract toolchain

One interface to **compile, deploy and run the same smart contract scenarios on Solana, Ethereum (EVM), Tezos and Cardano**, and compare what they cost.

Built during a research internship at the **University of Cagliari** (2025). It is the project behind my BSc thesis on smart contracts and decentralized applications.

![Component diagram](Solana_module/images/component_diagram.png)

---

## What it does

- **One trace, four blockchains.** Execution scenarios are written once in a unified JSON trace format ([`traces_guide/`](traces_guide/README.md)). The toolchain replays them on every enabled chain.
- **Cost and size comparison.** For every transaction it records fees and size in bytes. The scripts in [`cartella_grafici/`](cartella_grafici/) turn the results into the comparison charts used in the thesis.
- **Full contract lifecycle per chain.** Upload, compile, deploy, call functions interactively, run automated traces.
- **Web UI.** Streamlit front end (`Rosetta_SC.py`, `pages/`) on top of a Flask backend (`flask_backend.py`) that drives the chain modules.

| Chain | Contracts | Tooling |
|---|---|---|
| **Solana** | Rust programs with Anchor | Anchor CLI, `anchorpy` client generation, `solders`, `solana-py` |
| **Ethereum / EVM** | Solidity (HTLC, auction, bet, vesting, …) | Hardhat, `py-solc-x`, `web3.py`, meta-transactions |
| **Tezos** | SmartPy (19 contracts: escrow, vesting, HTLC, upgradable proxy, …) | SmartPy CLI, `pytezos`, Ghostnet |
| **Cardano** | Plutus | Plutus scripts, Cardano Python utilities |

## Architecture

```
Streamlit UI (Rosetta_SC.py, pages/*.py)
        │  HTTP
        ▼
Flask backend (flask_backend.py)
        │
        ├── Solana_module    → Anchor build / deploy / client-gen / trace replay
        ├── Ethereum_module  → solc compile / web3 deploy / interaction / meta-tx
        ├── Tezos_module     → SmartPy compile / origination / entrypoint calls
        └── Cardano_module   → Plutus scripts / transactions
```

## Quick start

Tested on **Windows + WSL (Ubuntu 22.04)** with Python 3.12; it works the same on Linux and macOS.

```bash
python -m venv venv && source venv/bin/activate
pip install streamlit flask python-dotenv          # core
pip install -r Solana_module/solana_module/requirements.txt
pip install web3 py-solc-x eth-account pytezos     # EVM + Tezos

python flask_backend.py          # terminal 1
streamlit run Rosetta_SC.py      # terminal 2
```

Per-chain requirements (Rust, Solana and Anchor CLI, SmartPy CLI, a local Hardhat or Ganache node) are described in each module's README.

### Wallets

**No wallets or keys are included in this repository.** Put your own **test** wallets in:

| Chain | Folder |
|---|---|
| Solana | `Solana_module/solana_module/solana_wallets/*.json` |
| Ethereum | `Ethereum_module/ethereum_wallets/*.json` |
| Tezos | `Tezos_module/tezos_module/tezos_wallets/wallet.json` |
| Cardano | `Cardano_module/cardano_module/wallets/` |

These folders are ignored by git. Use devnet/testnet funds only.

## Team

Team project for a University of Cagliari internship:

- **Lorenzo Palumbo** — Solana and Tezos modules, Flask backend, integration into the unified UI
- **Mauro Piras** ([@armadillo20](https://github.com/armadillo20)) — Ethereum/EVM module, Solana module

Commit history is preserved from the original team repository.
