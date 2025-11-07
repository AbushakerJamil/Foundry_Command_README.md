# Foundry Complete Command Guide

## 📚 Table of Contents
- [Installation](#installation)
- [Create New Project](#create-new-project)
- [Building Project](#building-project)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contract Interaction](#contract-interaction)
- [Gas Optimization](#gas-optimization)
- [Other Important Commands](#other-important-commands)

---

## Installation

### Install Foundry
```bash
curl -L https://foundry.paradigm.xyz | bash
foundryup
```

### Check versions
```bash
forge --version
cast --version
anvil --version
```

---

## Create New Project

### Create a new project
```bash
forge init my-project
cd my-project
```

### Initialize project in current directory
```bash
forge init --force
```

### Create project with template
```bash
forge init --template https://github.com/foundry-rs/forge-template my-project
```

---

## Building Project

### Compile contracts
```bash
forge build
```

### Compile specific file
```bash
forge build --contracts src/MyContract.sol
```

### Clean build (delete old files and rebuild)
```bash
forge clean
forge build
```

---

## Testing

### Run all tests
```bash
forge test
```

### Test in verbose mode (detailed output)
```bash
forge test -vv
# More detailed: -vvv, -vvvv, -vvvvv
```

### Run specific test
```bash
forge test --match-test testFunctionName
```

### Run tests for specific contract
```bash
forge test --match-contract MyContractTest
```

### View gas report
```bash
forge test --gas-report
```

### Check coverage
```bash
forge coverage
```

### Test in fork mode (with mainnet data)
```bash
forge test --fork-url https://eth-mainnet.alchemyapi.io/v2/YOUR_API_KEY
```

---

## Deployment

### Start local network (Anvil)
```bash
anvil
```

### Deploy with script
```bash
forge script script/Deploy.s.sol --rpc-url http://localhost:8545 --broadcast
```

### Deploy to testnet (e.g., Sepolia)
```bash
forge script script/Deploy.s.sol \
  --rpc-url https://sepolia.infura.io/v3/YOUR_API_KEY \
  --private-key YOUR_PRIVATE_KEY \
  --broadcast \
  --verify
```

### Deploy to mainnet
```bash
forge script script/Deploy.s.sol \
  --rpc-url https://mainnet.infura.io/v3/YOUR_API_KEY \
  --private-key YOUR_PRIVATE_KEY \
  --broadcast \
  --verify \
  --etherscan-api-key YOUR_ETHERSCAN_KEY
```

### Verify contract (after deployment)
```bash
forge verify-contract CONTRACT_ADDRESS \
  src/MyContract.sol:MyContract \
  --etherscan-api-key YOUR_ETHERSCAN_KEY \
  --chain-id 1
```

---

## Contract Interaction

### Call function (Read)
```bash
cast call CONTRACT_ADDRESS "balanceOf(address)(uint256)" YOUR_ADDRESS --rpc-url RPC_URL
```

### Send transaction (Write)
```bash
cast send CONTRACT_ADDRESS \
  "transfer(address,uint256)" \
  RECIPIENT_ADDRESS \
  1000000000000000000 \
  --rpc-url RPC_URL \
  --private-key YOUR_PRIVATE_KEY
```

### Check ETH balance
```bash
cast balance ADDRESS --rpc-url RPC_URL
```

### View contract code
```bash
cast code CONTRACT_ADDRESS --rpc-url RPC_URL
```

### View transaction details
```bash
cast tx TX_HASH --rpc-url RPC_URL
```

### View block information
```bash
cast block latest --rpc-url RPC_URL
```

---

## Gas Optimization

### Create gas snapshot
```bash
forge snapshot
```

### Compare gas changes
```bash
forge snapshot --diff
```

### View gas report
```bash
forge test --gas-report
```

---

## Other Important Commands

### Install dependencies
```bash
forge install openzeppelin/openzeppelin-contracts
forge install openzeppelin/openzeppelin-contracts@v4.9.0  # specific version
```

### Update dependencies
```bash
forge update
```

### Remove dependencies
```bash
forge remove openzeppelin/openzeppelin-contracts
```

### Check contract size
```bash
forge build --sizes
```

### Generate ABI
```bash
forge inspect MyContract abi
```

### View storage layout
```bash
forge inspect MyContract storage
```

### Flatten contract (all code in one file)
```bash
forge flatten src/MyContract.sol
```

### Format code
```bash
forge fmt
```

### View configuration
```bash
forge config
```

---

## 💡 Important Tips

1. **Use `.env` file**: Store private keys and API keys in `.env` file and load with `source .env`

2. **Setup remappings**: In `foundry.toml`:
   ```toml
   remappings = [
       "@openzeppelin/=lib/openzeppelin-contracts/"
   ]
   ```

3. **Local testing with Anvil**: Launch local blockchain for fast testing

4. **Gas optimization**: Track gas regularly with `forge snapshot`

5. **Version control**: Add `cache/`, `out/`, `.env` to `.gitignore`

---

## 📖 Resources

- [Foundry Book](https://book.getfoundry.sh/)
- [Foundry GitHub](https://github.com/foundry-rs/foundry)
- [Forge Std Library](https://github.com/foundry-rs/forge-std)

---

**Remember**: Always test thoroughly on testnet and get audited before deploying to production.