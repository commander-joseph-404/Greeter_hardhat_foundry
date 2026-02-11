# Greeter Contract - Deployment Addresses

## Deployed Contracts

### Celo Sepolia (Chain ID: 11142220)
- **Foundry:** [`0x1Ba81C98e980Bcd0C400Fe4521aD0ED2A522fE62`](https://celo-sepolia.blockscout.com/address/0x1Ba81C98e980Bcd0C400Fe4521aD0ED2A522fE62)
- **Hardhat:** [`0x902fF99BF9d5C094658d2de9B92EBBEdB16B694a`](https://celo-sepolia.blockscout.com/address/0x902fF99BF9d5C094658d2de9B92EBBEdB16B694a)



## Quick Deploy

**Foundry:**
```bash
# Celo Sepolia
forge script script/Greeter.s.sol --rpc-url $CELO_SEPOLIA_RPC_URL --private-key $PRIVATE_KEY --broadcast 
**Hardhat:**
```bash
# Celo Sepolia
npx hardhat ignition deploy ./ignition/modules/Greeter.ts --network celoSepolia 

```