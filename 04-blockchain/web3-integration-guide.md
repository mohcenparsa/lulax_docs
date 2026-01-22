# LulaX Web3 Integration Guide

## Overview

This guide covers Web3 integration for LulaX, including account abstraction setup, wallet integration, gasless transactions, IPFS integration, and on-chain indexing.

---

## Account Abstraction Setup

### ERC-4337 Account Abstraction

LulaX uses ERC-4337 (Account Abstraction) to provide a gasless, Web2-like user experience.

### Implementation

#### 1. Smart Account Creation

```typescript
import { createSmartAccountClient } from "@account-abstraction/sdk";

const smartAccount = await createSmartAccountClient({
  chain: polygon,
  transport: http(),
  account: {
    address: userAddress,
    // Account abstraction setup
  },
});
```

#### 2. User Registration Flow

```typescript
// Backend: Create smart wallet for user
async function createUserWallet(userId: string) {
  // Generate wallet address
  const walletAddress = await generateWalletAddress();
  
  // Store in database
  await db.users.update({
    where: { id: userId },
    data: { wallet_address: walletAddress },
  });
  
  return walletAddress;
}
```

### Benefits
- **Gasless UX**: Users don't pay gas fees
- **Social Login**: Email/phone login, wallet created automatically
- **Recovery**: Account recovery mechanisms
- **Batch Transactions**: Batch multiple operations

---

## Wallet Integration

### Frontend Wallet Setup

#### 1. Install Dependencies

```bash
npm install viem wagmi @tanstack/react-query
```

#### 2. Configure Wagmi

```typescript
import { createConfig, http } from 'wagmi'
import { polygon } from 'wagmi/chains'

export const config = createConfig({
  chains: [polygon],
  transports: {
    [polygon.id]: http(),
  },
})
```

#### 3. Wallet Connection

```typescript
import { useAccount, useConnect } from 'wagmi'

function ConnectWallet() {
  const { address, isConnected } = useAccount()
  const { connect, connectors } = useConnect()

  if (isConnected) {
    return <div>Connected: {address}</div>
  }

  return (
    <button onClick={() => connect({ connector: connectors[0] })}>
      Connect Wallet
    </button>
  )
}
```

### Backend Wallet Management

#### 1. Wallet Creation

```typescript
import { ethers } from 'ethers'

async function createWallet() {
  const wallet = ethers.Wallet.createRandom()
  return {
    address: wallet.address,
    privateKey: wallet.privateKey, // Encrypt before storing
  }
}
```

#### 2. Wallet Storage

```typescript
// Encrypt private key before storing
import { encrypt } from 'crypto'

async function storeWallet(userId: string, privateKey: string) {
  const encryptedKey = encrypt(privateKey, process.env.ENCRYPTION_KEY)
  
  await db.wallets.create({
    data: {
      user_id: userId,
      address: walletAddress,
      encrypted_private_key: encryptedKey,
    },
  })
}
```

---

## Gasless Transaction Flow

### Paymaster Integration

#### 1. Paymaster Contract

```solidity
contract LulaXPaymaster is IPaymaster {
    function validatePaymasterUserOp(
        UserOperation calldata userOp,
        bytes32 userOpHash,
        uint256 maxCost
    ) external returns (bytes memory, uint256) {
        // Sponsor gas for whitelisted contracts
        return ("", 0);
    }
}
```

#### 2. Backend Gas Sponsorship

```typescript
import { ethers } from 'ethers'

async function sponsorGas(userOperation: UserOperation) {
  const paymaster = new ethers.Contract(
    PAYMASTER_ADDRESS,
    paymasterABI,
    signer
  )
  
  // Validate and sponsor
  await paymaster.validatePaymasterUserOp(userOperation)
}
```

#### 3. Frontend Transaction

```typescript
import { useSendTransaction } from 'wagmi'

function MintSBT() {
  const { sendTransaction } = useSendTransaction({
    to: SBT_CONTRACT_ADDRESS,
    data: mintData,
    // Gas sponsored by paymaster
  })

  return (
    <button onClick={() => sendTransaction()}>
      Mint SBT (Gasless)
    </button>
  )
}
```

---

## IPFS Integration

### IPFS Setup

#### 1. IPFS Client

```typescript
import { create } from 'ipfs-http-client'

const ipfs = create({
  host: 'ipfs.infura.io',
  port: 5001,
  protocol: 'https',
  headers: {
    authorization: `Basic ${Buffer.from(
      `${INFURA_PROJECT_ID}:${INFURA_PROJECT_SECRET}`
    ).toString('base64')}`,
  },
})
```

#### 2. Upload to IPFS

```typescript
async function uploadToIPFS(data: any): Promise<string> {
  // Convert to JSON
  const json = JSON.stringify(data)
  
  // Upload to IPFS
  const result = await ipfs.add(json)
  
  // Return CID
  return result.cid.toString()
}
```

#### 3. Pin to IPFS

```typescript
import { pinata } from '@pinata/sdk'

async function pinToIPFS(cid: string) {
  await pinata.pinByHash(cid)
}
```

### Proof Bundle Storage

```typescript
interface ProofBundle {
  workout_id: string
  verification_score: number
  heart_rate_data: HeartRateData[]
  motion_data: MotionData[]
  gym_check_in: GymCheckIn
  timestamp: Date
}

async function storeProofBundle(proof: ProofBundle): Promise<string> {
  // Encrypt proof bundle
  const encrypted = encrypt(JSON.stringify(proof))
  
  // Upload to IPFS
  const cid = await uploadToIPFS(encrypted)
  
  // Pin to IPFS
  await pinToIPFS(cid)
  
  return cid
}
```

---

## On-Chain Indexing

### The Graph Integration

#### 1. Subgraph Schema

```graphql
type Attestation @entity {
  id: ID!
  issuer: Bytes!
  recipient: Bytes!
  badgeId: String!
  timestamp: BigInt!
  cid: String!
  score: BigInt!
  revoked: Boolean!
}

type SBT @entity {
  id: ID!
  tokenId: BigInt!
  owner: Bytes!
  attestationId: BigInt!
  mintedAt: BigInt!
}
```

#### 2. Subgraph Mapping

```typescript
import { AttestationCreated, AttestationRevoked } from '../types/AttestationRegistry'

export function handleAttestationCreated(event: AttestationCreated): void {
  let attestation = new Attestation(event.params.attestationId.toString())
  attestation.issuer = event.params.issuer
  attestation.recipient = event.params.recipient
  attestation.badgeId = event.params.badgeId
  attestation.timestamp = event.block.timestamp
  attestation.cid = event.params.cid
  attestation.score = event.params.score
  attestation.revoked = false
  attestation.save()
}
```

#### 3. Query from Frontend

```typescript
import { useQuery } from '@apollo/client'
import { gql } from '@apollo/client'

const GET_USER_ATTESTATIONS = gql`
  query GetUserAttestations($recipient: Bytes!) {
    attestations(where: { recipient: $recipient }) {
      id
      badgeId
      timestamp
      score
      cid
    }
  }
`

function UserAttestations({ address }: { address: string }) {
  const { data } = useQuery(GET_USER_ATTESTATIONS, {
    variables: { recipient: address },
  })
  
  return <div>{/* Render attestations */}</div>
}
```

---

## Event Listening

### Backend Event Listener

```typescript
import { ethers } from 'ethers'

const provider = new ethers.providers.JsonRpcProvider(POLYGON_RPC)
const contract = new ethers.Contract(
  ATTESTATION_REGISTRY_ADDRESS,
  abi,
  provider
)

// Listen for AttestationCreated events
contract.on('AttestationCreated', async (attestationId, issuer, recipient, event) => {
  // Update database
  await db.attestations.create({
    data: {
      on_chain_id: attestationId.toString(),
      issuer_address: issuer,
      recipient_address: recipient,
      tx_hash: event.transactionHash,
    },
  })
})
```

### Frontend Event Listening

```typescript
import { useContractEvent } from 'wagmi'

function SBTMintedListener() {
  useContractEvent({
    address: SBT_CONTRACT_ADDRESS,
    abi: sbtABI,
    eventName: 'SBTMinted',
    listener(tokenId, to, attestationId) {
      // Update UI
      console.log(`SBT ${tokenId} minted to ${to}`)
    },
  })
}
```

---

## Error Handling

### Transaction Errors

```typescript
try {
  const tx = await contract.mintSBT(recipient, tokenURI)
  await tx.wait()
} catch (error) {
  if (error.code === 'USER_REJECTED') {
    // User rejected transaction
    console.error('User rejected transaction')
  } else if (error.code === 'INSUFFICIENT_FUNDS') {
    // Insufficient funds (shouldn't happen with paymaster)
    console.error('Insufficient funds')
  } else {
    // Other errors
    console.error('Transaction failed:', error)
  }
}
```

### IPFS Errors

```typescript
try {
  const cid = await uploadToIPFS(data)
} catch (error) {
  // Fallback to S3
  const s3Url = await uploadToS3(data)
  return s3Url
}
```

### Network Errors

```typescript
import { useNetwork } from 'wagmi'

function NetworkStatus() {
  const { chain } = useNetwork()
  
  if (chain?.id !== POLYGON_CHAIN_ID) {
    return <div>Please switch to Polygon network</div>
  }
  
  return <div>Connected to Polygon</div>
}
```

---

## Best Practices

### Security
- **Private Key Management**: Never store unencrypted private keys
- **Access Control**: Use role-based access control
- **Input Validation**: Validate all inputs
- **Rate Limiting**: Prevent abuse

### Performance
- **Caching**: Cache on-chain data
- **Batch Operations**: Batch multiple operations
- **Indexing**: Use The Graph for fast queries
- **CDN**: Use CDN for IPFS content

### User Experience
- **Gasless UX**: Always use paymaster for user transactions
- **Loading States**: Show loading states during transactions
- **Error Messages**: Clear, user-friendly error messages
- **Confirmation**: Confirm before critical operations

---

*This Web3 integration guide will be updated as the platform evolves.*

