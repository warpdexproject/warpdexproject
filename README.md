<div align="center">
  <img src="https://avatars.githubusercontent.com/u/363115046?v=4" alt="WarpDEX Logo" width="104" height="104" />

  <h1>WarpDEX — Robinhood Chain (<code>#4663</code>) DEX Aggregator</h1>

  <p><strong>Non-Custodial Multi-DEX Execution, Verified On-Chain Settlement &amp; Real-Time Market Intelligence</strong></p>

  <p>
    <a href="https://warpdex.site"><img src="https://img.shields.io/badge/App-warpdex.site-0ea5e9?style=flat-square" alt="Website" /></a>
    <a href="https://warpdex.site/mcp/health"><img src="https://img.shields.io/badge/Remote%20MCP-warpdex.site%2Fmcp-10b981?style=flat-square" alt="Remote MCP" /></a>
    <a href="https://x.com/warpdexproject"><img src="https://img.shields.io/badge/X-%40warpdexproject-111827?style=flat-square" alt="X" /></a>
    <a href="https://github.com/warpdexproject/warpdex-agent-kit/actions/workflows/ci.yml"><img src="https://github.com/warpdexproject/warpdex-agent-kit/actions/workflows/ci.yml/badge.svg" alt="WarpDEX SDK CI" /></a>
    <a href="https://github.com/warpdexproject/warpdex-contracts/actions/workflows/ci.yml"><img src="https://github.com/warpdexproject/warpdex-contracts/actions/workflows/ci.yml/badge.svg" alt="Contracts CI" /></a>
    <a href="https://github.com/warpdexproject/warpdex-mcp/actions/workflows/ci.yml"><img src="https://github.com/warpdexproject/warpdex-mcp/actions/workflows/ci.yml/badge.svg" alt="MCP &amp; CLI CI" /></a>
  </p>
</div>

---

### Ecosystem Repositories

| Repository | Purpose | Stack | Status |
| :--- | :--- | :--- | :--- |
| [**warpdex-agent-kit**](https://github.com/warpdexproject/warpdex-agent-kit) | Non-custodial execution SDK, RAM-only local wallet vault, Simple Autopilot presets, Pons Dev & Copy-Trader analyzers & 5-wallet fleet | ESM JavaScript · TypeScript · `viem` | [![WarpDEX SDK CI](https://github.com/warpdexproject/warpdex-agent-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/warpdexproject/warpdex-agent-kit/actions/workflows/ci.yml) |
| [**warpdex-contracts**](https://github.com/warpdexproject/warpdex-contracts) | Verified Solidity smart contracts, Hardhat suite, deployment manifest & security invariants for `#4663` | Solidity `0.8.24` · Hardhat · Chai | [![Contracts CI](https://github.com/warpdexproject/warpdex-contracts/actions/workflows/ci.yml/badge.svg)](https://github.com/warpdexproject/warpdex-contracts/actions/workflows/ci.yml) |
| [**warpdex-mcp**](https://github.com/warpdexproject/warpdex-mcp) | CLI & MCP server for quotes, token intel, smart-wallet analysis & `#4663` calldata · Hosted Remote MCP: `https://warpdex.site/mcp` | Node.js · MCP JSON-RPC · `viem` | [![WarpDEX MCP & CLI CI](https://github.com/warpdexproject/warpdex-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/warpdexproject/warpdex-mcp/actions/workflows/ci.yml) |

---

### Architecture Overview

![WarpDEX Architecture Blueprint](https://raw.githubusercontent.com/warpdexproject/warpdex-agent-kit/main/assets/warpdex-architecture-blueprint.svg)

---

### Verified On-Chain Contracts (`Robinhood Mainnet #4663`)

| Contract | Address | Verification |
| :--- | :--- | :--- |
| **`WarpdexAggregator`** | `0xfD17b82C7896329De26617eC1593c05721d14513` | [Sourcify Exact Match (`60471590`)](https://repo.sourcify.dev/contracts/full_match/4663/0xfD17b82C7896329De26617eC1593c05721d14513/) · [Etherscan](https://robin.etherscan.io/address/0xfD17b82C7896329De26617eC1593c05721d14513#code) · [Blockscout](https://robinhoodchain.blockscout.com/address/0xfD17b82C7896329De26617eC1593c05721d14513?tab=contract) |

---

### Security & Non-Custodial Guarantees

- **Zero Key Persistence**: Private keys in `@warpdex/agent-vault-engine` remain strictly in volatile client RAM and are never stored on servers or transmitted to APIs.
- **Deterministic Aggregator Fee**: Protocol fee is configured at `20 bps` (`0.20%`) and immutably capped at `MAX_FEE_BPS = 100` (`1.00%`) inside `WarpdexAggregator.sol`.
- **Execution Guards**: Reentrancy protection (`nonReentrant`), strict `deadline` checks, slippage bounds, and post-swap ERC20 router allowance reset back to `0`.
- **Non-Custodial Risk & Token Status**: Automated execution tools are rule-based software utilities only with no guaranteed financial return ([Terms](https://warpdex.site/terms) · [Privacy](https://warpdex.site/privacy)). Any future WARPDEX token contract is **pre-launch** (`CA · PENDING`) and will be announced exclusively on `warpdex.site`, `@warpdexproject`, and GitHub.
- **Transparent Source Code**: Both the smart contracts and execution SDK are open-source under the MIT license with automated GitHub Actions CI.
