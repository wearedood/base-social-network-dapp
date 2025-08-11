# Base Social Network DApp

## Overview

A decentralized social network built on Base blockchain with content monetization, creator rewards, NFT profile systems, and community governance features.

## Features

- **Decentralized Content**: All posts and content stored on IPFS
- **Creator Monetization**: Direct payments and tips using Base tokens
- **NFT Profiles**: Unique profile NFTs with customizable traits
- **Community Governance**: DAO-based platform governance
- **Content Rewards**: Algorithmic reward distribution for quality content
- **Cross-chain Integration**: Support for multiple blockchain networks

## Technology Stack

- **Frontend**: React.js, Next.js, Web3.js
- **Smart Contracts**: Solidity, Hardhat
- **Blockchain**: Base (Ethereum L2)
- **Storage**: IPFS, Arweave
- **Backend**: Node.js, Express
- **Database**: MongoDB, The Graph

## Getting Started

### Prerequisites

- Node.js v16+
- MetaMask or compatible Web3 wallet
- Base testnet ETH

### Installation

```bash
git clone https://github.com/wearedood/base-social-network-dapp.git
cd base-social-network-dapp
npm install
```

### Configuration

1. Copy `.env.example` to `.env`
2. Add your private keys and API endpoints
3. Configure Base network settings

### Running the Application

```bash
npm run dev
```

## Smart Contract Architecture

### Core Contracts

- `SocialNetwork.sol`: Main platform contract
- `ProfileNFT.sol`: User profile NFT management
- `ContentRewards.sol`: Reward distribution system
- `Governance.sol`: DAO governance implementation

## Contributing

We welcome contributions! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Roadmap

- [ ] Phase 1: Core social features
- [ ] Phase 2: NFT marketplace integration
- [ ] Phase 3: Advanced governance features
- [ ] Phase 4: Cross-chain expansion

## Support

For support, join our [Discord](https://discord.gg/basesocial) or create an issue.
