# LulaX Smart Contract Specification

## Contract Architecture Overview

LulaX uses a modular smart contract architecture on Polygon:

1. **AttestationRegistry**: Core registry for verification attestations
2. **SBT Contract**: Soulbound Token contract for credentials
3. **Paymaster Contract**: Gas sponsorship for gasless UX
4. **Access Control**: Role-based access control

---

## AttestationRegistry Contract

### Purpose
Store verification attestations on-chain, linking to SBTs and proof bundles.

### Contract Interface

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/access/AccessControl.sol";
import "@openzeppelin/contracts/utils/ReentrancyGuard.sol";

contract AttestationRegistry is AccessControl, ReentrancyGuard {
    bytes32 public constant ISSUER_ROLE = keccak256("ISSUER_ROLE");
    
    struct Attestation {
        address issuer;
        address recipient;
        string badgeId;
        uint256 timestamp;
        string cid; // IPFS CID
        uint256 score; // Verification score (0-10000, representing 0.0000-1.0000)
        bool revoked;
    }
    
    mapping(uint256 => Attestation) public attestations;
    mapping(address => uint256[]) public recipientAttestations;
    mapping(address => uint256[]) public issuerAttestations;
    
    uint256 public attestationCount;
    
    event AttestationCreated(
        uint256 indexed attestationId,
        address indexed issuer,
        address indexed recipient,
        string badgeId,
        string cid
    );
    
    event AttestationRevoked(uint256 indexed attestationId);
    
    function createAttestation(
        address recipient,
        string memory badgeId,
        string memory cid,
        uint256 score
    ) external onlyRole(ISSUER_ROLE) returns (uint256) {
        uint256 attestationId = attestationCount++;
        
        attestations[attestationId] = Attestation({
            issuer: msg.sender,
            recipient: recipient,
            badgeId: badgeId,
            timestamp: block.timestamp,
            cid: cid,
            score: score,
            revoked: false
        });
        
        recipientAttestations[recipient].push(attestationId);
        issuerAttestations[msg.sender].push(attestationId);
        
        emit AttestationCreated(
            attestationId,
            msg.sender,
            recipient,
            badgeId,
            cid
        );
        
        return attestationId;
    }
    
    function revokeAttestation(uint256 attestationId) 
        external 
        onlyRole(ISSUER_ROLE) 
    {
        require(
            attestations[attestationId].issuer == msg.sender,
            "Not the issuer"
        );
        require(!attestations[attestationId].revoked, "Already revoked");
        
        attestations[attestationId].revoked = true;
        
        emit AttestationRevoked(attestationId);
    }
    
    function getAttestation(uint256 attestationId) 
        external 
        view 
        returns (Attestation memory) 
    {
        return attestations[attestationId];
    }
    
    function getRecipientAttestations(address recipient) 
        external 
        view 
        returns (uint256[] memory) 
    {
        return recipientAttestations[recipient];
    }
}
```

### Key Features
- **Role-Based Access**: Only issuers can create attestations
- **Immutable Records**: Attestations cannot be modified (only revoked)
- **IPFS Integration**: CID stored for proof bundle
- **Verification Score**: On-chain score (0-10000 = 0.0000-1.0000)

---

## SBT Contract Specification

### Purpose
Non-transferable Soulbound Token representing fitness credentials.

### Contract Interface

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/AccessControl.sol";

contract LulaXSBT is ERC721, AccessControl {
    bytes32 public constant MINTER_ROLE = keccak256("MINTER_ROLE");
    
    mapping(uint256 => string) private _tokenURIs;
    mapping(uint256 => uint256) private _attestationIds;
    
    uint256 private _tokenIdCounter;
    
    event SBTMinted(
        uint256 indexed tokenId,
        address indexed to,
        uint256 indexed attestationId
    );
    
    constructor() ERC721("LulaX SBT", "AXSBT") {
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
    }
    
    function mint(
        address to,
        string memory tokenURI,
        uint256 attestationId
    ) external onlyRole(MINTER_ROLE) returns (uint256) {
        uint256 tokenId = _tokenIdCounter++;
        
        _safeMint(to, tokenId);
        _setTokenURI(tokenId, tokenURI);
        _attestationIds[tokenId] = attestationId;
        
        emit SBTMinted(tokenId, to, attestationId);
        
        return tokenId;
    }
    
    // Override transfer functions to make non-transferable
    function _beforeTokenTransfer(
        address from,
        address to,
        uint256 tokenId,
        uint256 batchSize
    ) internal override {
        require(
            from == address(0) || to == address(0),
            "SBT: token is non-transferable"
        );
        super._beforeTokenTransfer(from, to, tokenId, batchSize);
    }
    
    function tokenURI(uint256 tokenId) 
        public 
        view 
        override 
        returns (string memory) 
    {
        return _tokenURIs[tokenId];
    }
    
    function getAttestationId(uint256 tokenId) 
        external 
        view 
        returns (uint256) 
    {
        return _attestationIds[tokenId];
    }
    
    function supportsInterface(bytes4 interfaceId)
        public
        view
        override(ERC721, AccessControl)
        returns (bool)
    {
        return super.supportsInterface(interfaceId);
    }
}
```

### Key Features
- **Non-Transferable**: Override transfer functions
- **Metadata**: IPFS URI for SBT metadata
- **Attestation Link**: Links to AttestationRegistry
- **ERC-721 Compatible**: Standard NFT interface

---

## Paymaster Contract (ERC-4337)

### Purpose
Sponsor gas fees for users, enabling gasless UX.

### Contract Interface

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@account-abstraction/contracts/interfaces/IPaymaster.sol";
import "@account-abstraction/contracts/interfaces/IEntryPoint.sol";

contract LulaXPaymaster is IPaymaster {
    IEntryPoint public immutable entryPoint;
    address public owner;
    mapping(address => bool) public whitelistedContracts;
    
    event GasSponsored(address indexed user, uint256 amount);
    
    constructor(IEntryPoint _entryPoint) {
        entryPoint = _entryPoint;
        owner = msg.sender;
    }
    
    function validatePaymasterUserOp(
        UserOperation calldata userOp,
        bytes32 userOpHash,
        uint256 maxCost
    ) external override returns (bytes memory context, uint256 validationData) {
        require(
            whitelistedContracts[userOp.to],
            "Contract not whitelisted"
        );
        
        // Sponsor gas for whitelisted contracts
        return ("", 0);
    }
    
    function postOp(
        PostOpMode mode,
        bytes calldata context,
        uint256 actualGasCost
    ) external override {
        // Handle post-operation logic if needed
    }
    
    function addWhitelistedContract(address contractAddress) external {
        require(msg.sender == owner, "Not owner");
        whitelistedContracts[contractAddress] = true;
    }
    
    function deposit() external payable {
        entryPoint.depositTo{value: msg.value}(address(this));
    }
}
```

### Key Features
- **Gas Sponsorship**: Pay for user transactions
- **Whitelist**: Only whitelisted contracts
- **EntryPoint Integration**: ERC-4337 compatible

---

## Access Control Design

### Roles

1. **DEFAULT_ADMIN_ROLE**: Full control, contract upgrades
2. **ISSUER_ROLE**: Can create attestations (LulaX, gyms)
3. **MINTER_ROLE**: Can mint SBTs (AttestationRegistry contract)

### Role Assignment

```solidity
// Grant issuer role to gym
attestationRegistry.grantRole(ISSUER_ROLE, gymAddress);

// Grant minter role to AttestationRegistry
sbtContract.grantRole(MINTER_ROLE, attestationRegistryAddress);
```

---

## Upgradeability Pattern (UUPS)

### Implementation

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts-upgradeable/proxy/utils/UUPSUpgradeable.sol";
import "@openzeppelin/contracts-upgradeable/access/AccessControlUpgradeable.sol";

contract AttestationRegistryUpgradeable is 
    UUPSUpgradeable, 
    AccessControlUpgradeable 
{
    bytes32 public constant UPGRADER_ROLE = keccak256("UPGRADER_ROLE");
    
    function initialize() public initializer {
        __AccessControl_init();
        __UUPSUpgradeable_init();
        _grantRole(DEFAULT_ADMIN_ROLE, msg.sender);
    }
    
    function _authorizeUpgrade(address newImplementation) 
        internal 
        override 
        onlyRole(UPGRADER_ROLE) 
    {}
}
```

### Upgrade Process
1. Deploy new implementation
2. Call `upgradeTo(newImplementation)` with UPGRADER_ROLE
3. Verify upgrade success

---

## Gas Optimization Strategies

### Optimizations

1. **Packed Structs**: Pack structs to reduce storage slots
2. **Events Instead of Storage**: Use events for historical data
3. **Batch Operations**: Batch multiple operations
4. **Storage Caching**: Cache storage reads
5. **Minimal On-Chain Data**: Store only essential data, use IPFS for details

### Estimated Gas Costs

- **Create Attestation**: ~50,000 gas
- **Mint SBT**: ~80,000 gas
- **Revoke Attestation**: ~30,000 gas
- **Query Attestation**: ~0 gas (view function)

---

## Security Considerations

### Best Practices

1. **Access Control**: Role-based access control
2. **Reentrancy Guards**: Protect against reentrancy attacks
3. **Input Validation**: Validate all inputs
4. **Upgrade Safety**: Timelock for upgrades
5. **Audits**: Multiple security audits

### Known Risks

- **Centralization**: Admin roles have significant power
- **Upgrade Risk**: Upgrade bugs could affect all users
- **IPFS Dependency**: IPFS availability affects metadata

### Mitigation

- **Multi-Sig**: Multi-signature for admin actions
- **Timelock**: 48-hour timelock for upgrades
- **IPFS Pinning**: Multiple IPFS pinning services

---

## Contract Interaction Flows

### SBT Minting Flow

```mermaid
sequenceDiagram
    participant User
    participant Backend
    participant AttestationRegistry
    participant SBTContract
    participant Paymaster
    participant Polygon

    User->>Backend: Workout verified
    Backend->>AttestationRegistry: createAttestation()
    AttestationRegistry->>Polygon: Transaction (gasless via Paymaster)
    Polygon->>AttestationRegistry: Attestation created
    Backend->>SBTContract: mint()
    SBTContract->>Paymaster: Request gas sponsorship
    Paymaster->>Polygon: Submit transaction
    Polygon->>SBTContract: SBT minted
    SBTContract->>User: SBT issued
```

---

*This smart contract specification will be updated as contracts are developed and audited.*

