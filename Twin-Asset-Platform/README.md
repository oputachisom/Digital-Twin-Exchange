# Digital Twin Marketplace Smart Contract

## Overview

The Digital Twin Marketplace is a comprehensive blockchain-based platform built on the Stacks blockchain for creating, trading, and managing digital twin representations of physical assets. This smart contract provides advanced access controls, automated royalty distribution, and comprehensive interaction tracking capabilities.

## Features

### Core Functionality
- **Digital Asset Creation**: Create digital twin representations with comprehensive metadata
- **Marketplace Trading**: List, buy, and sell digital assets with automated fee distribution
- **Access Control**: Granular permission system for asset interactions
- **Royalty System**: Automatic royalty payments to original creators
- **Interaction Logging**: Track all asset interactions with detailed audit trails
- **User Management**: User profiles with reputation and activity tracking

### Asset Management
- Asset ownership transfer with validation
- Transfer locking mechanism for maintenance or disputes
- Metadata updates by asset owners
- Category-based asset classification
- Asset interaction counting and reputation scoring

### Marketplace Features
- Timed listings with automatic expiration
- Platform fee collection with configurable rates
- Purchase cost breakdown calculations
- Trading volume tracking
- Seller protection mechanisms

## Contract Architecture

### Data Structures

#### Digital Twin Registry
Stores core asset information including:
- Owner and creator addresses
- Asset metadata (title, summary, URI)
- Category classification
- Creation and update timestamps
- Lock status and permissions
- Royalty configuration

#### Marketplace Listings
Manages asset sales including:
- Seller information
- Pricing and duration
- Active status tracking
- Payment token configuration

#### Access Control Registry
Handles permission management:
- User-specific access levels
- Permission expiration
- Granting authority tracking

#### User Account Registry
Maintains user profiles:
- Username and verification status
- Asset creation and ownership counts
- Trading volume and reputation

### Constants and Limits

```clarity
max-royalty-basis-points: 1000 (10%)
max-platform-fee-basis-points: 1000 (10%)
max-asset-price-in-ustx: 1,000,000,000,000 STX
max-listing-duration-blocks: 525,600 blocks (~1 year)
```

## Public Functions

### Asset Creation and Management

#### `create-digital-twin-asset`
Creates a new digital twin asset with metadata.

**Parameters:**
- `asset-title` (string-ascii 64): Asset display name
- `asset-summary` (string-ascii 256): Detailed description
- `metadata-uri` (string-ascii 256): URI to additional metadata
- `category-identifier` (string-ascii 32): Asset category
- `permission-level` (uint): Access control level (0-2)
- `royalty-percentage` (uint): Creator royalty in basis points

**Returns:** Asset ID of created asset

#### `update-asset-metadata`
Updates metadata for existing assets (owner only).

#### `transfer-asset-to-new-owner`
Transfers asset ownership to another user.

#### `enable-transfer-lock` / `disable-transfer-lock`
Controls asset transfer restrictions.

### Marketplace Operations

#### `list-asset-for-sale`
Creates a marketplace listing for an asset.

**Parameters:**
- `asset-identifier` (uint): Asset to list
- `sale-price` (uint): Price in microSTX
- `listing-duration` (uint): Duration in blocks

#### `purchase-listed-asset`
Purchases an asset from the marketplace with automatic fee distribution.

#### `remove-marketplace-listing`
Removes an active listing (seller only).

### Access Control

#### `grant-asset-access-permission`
Grants interaction permissions to users for restricted assets.

#### `revoke-asset-access-permission`
Revokes previously granted permissions.

### Interaction Tracking

#### `log-asset-interaction`
Records user interactions with assets for audit trails.

### User Management

#### `create-user-account`
Registers a new user account with username.

#### `update-account-username`
Updates user display name.

### Administrative Functions

#### `set-platform-fee-percentage`
Adjusts platform fee rates (admin only).

#### `toggle-marketplace-status`
Controls marketplace operational status (admin only).

#### `verify-user-account-status`
Verifies user accounts (admin only).

#### `define-asset-category`
Creates new asset categories (admin only).

## Read-Only Functions

### Data Retrieval

- `get-asset-details`: Retrieve complete asset information
- `get-listing-details`: Get marketplace listing data
- `get-user-profile`: Fetch user account information
- `get-access-permission`: Check user permissions for assets
- `get-interaction-record`: Retrieve interaction log entries
- `get-category-info`: Get category definitions and statistics

### Utility Functions

- `get-platform-statistics`: Comprehensive platform metrics
- `check-interaction-permission`: Verify user interaction rights
- `calculate-purchase-breakdown`: Detailed cost analysis for purchases

## Fee Structure

### Platform Fees
- Default platform fee: 2.5% (250 basis points)
- Configurable by contract administrator
- Collected on each marketplace transaction

### Royalty Payments
- Configurable per asset (0-10%)
- Paid to original creator on secondary sales
- Automatic distribution during purchases

### Fee Distribution Flow
1. Buyer pays total price
2. Platform fee deducted and sent to contract owner
3. Creator royalty deducted and sent to original creator
4. Remaining amount sent to seller

## Asset Categories

The contract includes predefined categories:

- **iot-devices**: Internet of Things devices and sensors
- **smart-buildings**: Buildings and infrastructure
- **transportation**: Vehicles and logistics systems
- **manufacturing**: Industrial equipment and processes
- **energy-systems**: Power generation and distribution
- **healthcare**: Medical devices and facilities

## Error Codes

```clarity
ERR-UNAUTHORIZED-ACCESS: u100
ERR-ASSET-NOT-FOUND: u101
ERR-ASSET-ALREADY-EXISTS: u102
ERR-INVALID-PRICE-VALUE: u103
ERR-INSUFFICIENT-BALANCE: u104
ERR-ASSET-NOT-FOR-SALE: u105
ERR-CANNOT-PURCHASE-OWN-ASSET: u106
ERR-INVALID-ROYALTY-PERCENTAGE: u107
ERR-MARKETPLACE-LISTING-EXPIRED: u108
ERR-INVALID-ACCESS-PERMISSION-LEVEL: u109
ERR-ACCESS-PERMISSION-DENIED: u110
ERR-INVALID-METADATA-FORMAT: u111
ERR-ASSET-CURRENTLY-LOCKED: u112
ERR-INVALID-FEE-PERCENTAGE: u113
ERR-INVALID-FIELD-IDENTIFIER: u114
ERR-INVALID-ASSET-IDENTIFIER: u115
ERR-INVALID-TIME-DURATION: u116
ERR-INVALID-PRINCIPAL-ADDRESS: u117
ERR-INVALID-INTERACTION-TYPE: u118
ERR-INVALID-DATA-HASH-FORMAT: u119
```

## Usage Examples

### Creating a Digital Twin Asset

```clarity
(contract-call? .digital-twin-marketplace create-digital-twin-asset
  "Smart Sensor Array"
  "Industrial temperature and humidity monitoring system"
  "https://metadata.example.com/sensor-001"
  "iot-devices"
  u0  ;; Public access
  u500) ;; 5% royalty
```

### Listing an Asset for Sale

```clarity
(contract-call? .digital-twin-marketplace list-asset-for-sale
  u1           ;; Asset ID
  u1000000000  ;; 1000 STX price
  u144000)     ;; ~100 day listing
```

### Purchasing an Asset

```clarity
(contract-call? .digital-twin-marketplace purchase-listed-asset u1)
```

## Security Considerations

### Access Control
- Owner-only functions protected by tx-sender validation
- Administrator functions restricted to contract deployer
- Asset transfer locks prevent unauthorized movements

### Input Validation
- All string inputs validated for length limits
- Numeric inputs checked against reasonable bounds
- Principal addresses validated for proper format

### Economic Security
- Maximum price limits prevent overflow attacks
- Fee calculations use basis points for precision
- Automatic fee distribution prevents manual errors

## Development and Testing

### Prerequisites
- Clarinet CLI for local development
- Stacks blockchain testnet access
- STX tokens for transaction fees

### Local Testing
```bash
clarinet check
clarinet test
clarinet console
```

### Deployment
```bash
clarinet deploy --network testnet
```

## Integration Guide

### Frontend Integration
The contract provides comprehensive read-only functions for building user interfaces:

1. Use `get-platform-statistics` for dashboard metrics
2. Query `get-asset-details` for asset display pages
3. Call `calculate-purchase-breakdown` before transactions
4. Monitor `get-user-profile` for account management

### Event Monitoring
Monitor blockchain events for:
- New asset creation
- Marketplace transactions
- Ownership transfers
- Permission changes