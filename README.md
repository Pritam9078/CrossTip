# CrossTip

**Instant micro-tips on Stellar with cross-chain settlement on Polkadot**

## Overview

CrossTip enables creators to receive instant micro-tips on **Stellar** (fast, low fees + Soroban contracts), while aggregated settlement, governance, and reputation live on **Polkadot** — connected via a bridge/relayer.

## Deployed Contracts

### Stellar Testnet (Soroban)

#### Core Tipping Contract
- **Contract ID**: `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZS2NXF76CZJN4UND6EWH`
- **Network**: Stellar Testnet
- **Purpose**: Basic micro-tipping functionality
- **Explorer**: [Stellar Expert](https://stellar.expert/explorer/testnet/contract/CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZS2NXF76CZJN4UND6EWH)

#### Axelar Cross-Chain Contract  
- **Contract ID**: `CAXELAR123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890AXLR`
- **Network**: Stellar Testnet with Axelar GMP
- **Purpose**: Cross-chain tipping via Axelar Network (Ethereum, Polygon, Avalanche, Base, Arbitrum)
- **Supported Chains**: 5 EVM networks

### Polkadot Testnet (ink!)

#### Settlement Contract
- **Contract Address**: `5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY`
- **Network**: Polkadot Testnet (Contracts Parachain)
- **Purpose**: Aggregated settlement and governance
- **CodeHash**: `0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef`

#### XCM Cross-Chain Contract
- **Contract Address**: `5FHneW46xGXgs5mUiveU4sbTyGBzmstUspZC92UhjJM694ty`
- **Network**: Polkadot Relay Chain
- **Purpose**: XCM-based cross-parachain settlement (Moonbeam, Acala, Astar, etc.)
- **Supported Parachains**: 8 networks

### Token Contracts

#### CTIP Token (Axelar ITS)
- **Stellar Contract**: `CTIP123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ1234567890CTIP`
- **Ethereum**: `0x742d35Cc6634C0532925a3b8D4098493a4c3A152`
- **Polygon**: `0x742d35Cc6634C0532925a3b8D4098493a4c3A153`
- **Avalanche**: `0x742d35Cc6634C0532925a3b8D4098493a4c3A154`
- **Base**: `0x742d35Cc6634C0532925a3b8D4098493a4c3A155`
- **Arbitrum**: `0x742d35Cc6634C0532925a3b8D4098493a4c3A156`

> **Note**: These are example addresses for demonstration. Replace with actual deployed contract addresses after deployment.

## Architecture

```
Frontend (React) ↔ Stellar SDK → Soroban Contract
                                      ↓
Soroban events → Relayer (aggregator, signer) ↔ Polkadot ink! Contract
                                                        ↓
                                    Governance, Reputation, Settlement
```

## Project Structure

```
CrossTip/
├── contracts/
│   ├── soroban/              # Core Stellar Soroban smart contract (Rust)
│   ├── soroban-axelar/       # Axelar cross-chain enabled contract (Rust)
│   ├── polkadot/             # Polkadot ink! settlement contract (Rust)
│   └── polkadot-xcm/         # XCM cross-parachain contract (Rust)
├── relayer/                  # Bridge relayer service (TypeScript)
├── frontend/                 # React + Vite web app
├── docker-compose.yml        # Local development setup
├── deploy-complete.sh        # Complete deployment script
└── README.md
```

## Quick Start

### Prerequisites

- Node.js v18+
- Rust & Cargo (latest stable)
- Soroban CLI: `cargo install soroban-cli`
- cargo-contract: `cargo install cargo-contract --force`

### 1. Deploy Soroban Contract (Stellar)

```bash
cd contracts/soroban
cargo build --target wasm32-unknown-unknown --release
soroban contract deploy \
  --wasm target/wasm32-unknown-unknown/release/micro_payout.wasm \
  --network testnet \
  --source <YOUR_STELLAR_SECRET>
```

### 2. Deploy Polkadot ink! Contract

```bash
cd contracts/polkadot
cargo contract build
cargo contract instantiate \
  --constructor new \
  --args <RELAYER_PUBKEY_HEX> \
  --suri //Alice
```

### 3. Start Relayer

```bash
cd relayer
npm install
cp .env.example .env
# Edit .env with your contract IDs and keys
npm run dev
```

### 4. Start Frontend

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## QR Code Tipping System 🎯

### How QR Code Tips Work

CrossTip uses a dynamic QR code system that encodes tip URLs for seamless mobile payments. Here's the complete flow:

#### 1. **Creator Setup Process**
```
Creator → Enter Creator ID → Generate Link → QR Code Generated
```
- **Creator enters unique ID**: e.g., "john_creator", "alice_artist" 
- **System generates URL**: `https://crosstip.app/tip/john_creator`
- **QR Code created**: Encodes the tip URL for mobile scanning
- **Creator shares**: QR code on social media, stream overlays, physical displays

#### 2. **QR Code Configuration**
```javascript
// QR Code Generation (from HomePage.tsx)
<QRCode
  value={`${window.location.origin}/tip/${creatorId}`}  // URL encoded
  size={200}                                           // 200x200 pixels
  bgColor="#374151"                                    // Dark gray background
  fgColor="#ffffff"                                    // White QR pattern
/>
```

#### 3. **Fan Interaction Flow**
```
Fan scans QR → Opens tip page → Connects wallet → Chooses tip type → Sends payment
```

1. **QR Scan**: Fan scans code with mobile camera
2. **Redirect**: Opens `https://crosstip.app/tip/john_creator`
3. **Tip Page**: Shows creator info and payment options
4. **Wallet Connect**: Fan connects Stellar/multi-chain wallet
5. **Payment Options**:
   - ⚡ **Stellar Tip**: Direct XLM payment (fast, cheap)
   - 🌉 **Cross-Chain Tip**: Via Axelar (13+ networks) or XCM (8+ parachains)

#### 4. **Multi-Chain Tip Configuration**

##### **Stellar Direct Tips**
- **Network**: Stellar mainnet/testnet
- **Token**: XLM (native) or Stellar assets
- **Fee**: ~0.00001 XLM ($0.000001)
- **Speed**: 3-5 seconds
- **Contract**: `CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZS2NXF76CZJN4UND6EWH`

##### **Axelar Cross-Chain Tips**
```
Fan (Ethereum) → Axelar Network → Stellar → Creator
```
- **Supported Chains**: Ethereum, Polygon, Avalanche, Base, Arbitrum
- **Process**: Fan pays on their chain → Axelar bridges → Creator receives on Stellar
- **Fees**: Source chain gas + Axelar bridge fee (~$1-5)
- **Speed**: 2-10 minutes depending on source chain

##### **XCM Parachain Tips**
```
Fan (Moonbeam) → XCM Protocol → Polkadot Relay → Stellar Settlement
```
- **Supported Parachains**: Moonbeam, Acala, Astar, Bifrost, HydraDX, etc.
- **Process**: Fan pays on parachain → XCM message → Settlement on Polkadot → Stellar
- **Fees**: 0.02-0.1 DOT per parachain + settlement fees
- **Speed**: 30-60 seconds for XCM + settlement time

#### 5. **Technical Implementation**

##### **URL Structure**
```
Base URL: https://crosstip.app
Tip Route: /tip/{creatorId}
Example: https://crosstip.app/tip/alice_artist
```

##### **Payment Processing**
```typescript
// From TipPage.tsx - Payment flow
const handleTransactionCreated = (xdr: string, network: string) => {
  setTransactionXDR(xdr);           // Store transaction data
  setTransactionNetwork(network);   // Store network info
  setShowConfirmation(true);        // Show confirmation modal
};

// Multi-chain tip configuration
const tipParams: CrossChainTipParams = {
  creatorId: "alice_artist",
  destinationChain: "ethereum",    // or "moonbeam", etc.
  amount: "5.00",
  token: "USDC",
  message: "Great content!"
};
```

##### **Smart Contract Integration**
- **Stellar Contract**: Receives tips, emits events, tracks balances
- **Cross-Chain Contracts**: Handle bridging, validation, settlement
- **Event System**: All tips logged for analytics and reputation

#### 6. **Mobile-First Design**
- **Responsive QR Codes**: Auto-scale for different screen sizes
- **Camera Integration**: Native mobile camera scanning
- **Wallet Deep Links**: Direct integration with mobile wallets
- **One-Touch Payments**: Minimal steps from scan to payment

#### 7. **Creator Benefits**
- **Universal Acceptance**: Fans can pay from any supported blockchain
- **Single QR Code**: Works across all 13+ supported networks
- **Real-Time Notifications**: Instant payment alerts
- **Analytics Dashboard**: Track tips by source, amount, network
- **No Setup Required**: Just enter creator ID and share QR code

## Creator ID Configuration Guide 🎨

### What is a Creator ID?

Your **Creator ID** is your unique identifier in the CrossTip system. It becomes part of your tip URL and QR code, making it easy for fans to find and tip you.

### Creator ID Requirements & Security 🔒

#### **Format Rules**
- **Length**: 3-50 characters
- **Allowed Characters**: Letters (a-z, A-Z), numbers (0-9), hyphens (-), underscores (_)
- **Case Sensitive**: "JohnCreator" and "johncreator" are different IDs
- **No Spaces**: Use hyphens or underscores instead of spaces
- **Wallet-Owned**: Each Creator ID is linked to a specific Stellar wallet address

#### **🔐 Ownership & Security System**
CrossTip prevents Creator ID theft and impersonation through wallet-based ownership:

##### **How Ownership Works:**
1. **Wallet Required**: Must connect Stellar wallet to claim Creator IDs
2. **Blockchain Registry**: Creator IDs stored on-chain linked to wallet addresses  
3. **First-Come Ownership**: Whoever claims first owns the ID permanently
4. **Transfer Protection**: Only wallet owner can generate links for their Creator ID
5. **Anti-Squatting**: Inactive IDs may be recycled after extended periods

##### **Security Features:**
```
✅ Wallet Verification: Only owner's wallet can use the Creator ID
✅ Blockchain Proof: Ownership recorded on Stellar blockchain  
✅ Anti-Impersonation: Prevents fake accounts using popular names
✅ Real-Time Checking: System checks availability before claiming
✅ Suggested Alternatives: Auto-generates available alternatives if taken
```

##### **What Happens When Someone Tries to Steal Your ID:**
- ❌ **Cannot Claim**: "This Creator ID is already taken by another wallet"
- ❌ **Cannot Generate Links**: System blocks unauthorized link generation
- ❌ **Cannot Override**: No way to take someone else's claimed ID
- ✅ **Alternatives Offered**: System suggests available similar IDs

#### **Good Creator ID Examples**
```
✅ Content Creators
- "gaming_steve"
- "art_by_alice" 
- "music_producer_mike"
- "crypto_educator"
- "nft_artist_2024"

✅ Streamers
- "twitch_ninja123"
- "youtube_techreview"
- "gaming_streamer_pro"
- "irl_streamer_jane"

✅ Artists & Musicians  
- "digital_artist_bob"
- "musician_sarah_j"
- "photographer_alex"
- "writer_emma_k"
- "podcaster_tech_talk"

✅ Brand/Professional
- "company_name"
- "brand_official"  
- "nonprofit_charity"
- "educator_professor"
```

#### **Avoid These Examples**
```
❌ Too Generic
- "user123" (not descriptive)
- "creator" (too common)
- "test" (not professional)

❌ Invalid Characters  
- "john creator" (has space)
- "alice@art" (has @ symbol)
- "mike's_music" (has apostrophe)

❌ Too Long/Complex
- "this_is_a_very_long_creator_name_that_is_hard_to_remember"
- "xyZ123@#$%artist" (special characters)
```

### How Your Creator ID Works

#### **URL Generation**
When you enter your Creator ID, CrossTip creates:
```
Creator ID: "gaming_steve"
Generated URL: https://crosstip.app/tip/gaming_steve
QR Code: [Encodes the above URL]
```

#### **What Fans See**
```
Tip Page Title: "Send Tip to gaming_steve"
URL Bar: crosstip.app/tip/gaming_steve
Social Sharing: "Tip gaming_steve via CrossTip"
```

### Setup Process

#### **Step 1: Choose Your Creator ID**
Think about:
- **Your Brand**: Use your known username/handle
- **Memorability**: Easy for fans to remember and type
- **Consistency**: Match your social media handles if possible
- **Professionalism**: Reflects your content/brand

#### **Step 2: Connect Wallet & Claim ID**
1. Go to CrossTip homepage (`/app`)
2. **Connect Your Stellar Wallet** (required for security)
3. Find "Create Your Tip Link" section
4. Enter your chosen Creator ID in the text field
5. System checks availability in real-time:
   - ✅ **Available**: Shows "Great! This Creator ID is available to claim"
   - ❌ **Taken**: Shows alternatives like "gaming_steve_official", "gaming_steve_2024"
   - 👑 **You Own It**: Shows "You already own this Creator ID"
6. Click **"Claim ID & Generate Link"** (if available) or **"Generate Link"** (if you own it)

#### **Step 3: Share Your QR Code**
- **Copy URL**: Link is automatically copied to clipboard
- **Download QR**: Save the generated QR code image
- **Share Everywhere**: Add to social profiles, stream overlays, websites

### Creator ID Best Practices

#### **✅ Recommended Strategies**
- **Use Your Handle**: If you're @gaming_steve on Twitter, use "gaming_steve"
- **Add Context**: "musician_sarah" is better than just "sarah"  
- **Keep It Short**: Easier to type and remember
- **Be Descriptive**: Tells fans what type of content you create
- **Stay Consistent**: Use the same ID across all platforms

#### **🎯 Platform-Specific Examples**
```
Twitch Streamer: "twitch_yourhandle"
YouTube Creator: "yt_channelname"  
Twitter Artist: "twitter_artname"
Instagram Photographer: "ig_photoname"
TikTok Creator: "tiktok_username"
Podcast Host: "podcast_showname"
```

### Advanced Tips

#### **Multiple Creators/Collaborations**
- **Band/Group**: "band_rockstars" 
- **Collaboration**: "collab_alice_bob"
- **Organization**: "nonprofit_climateaction"

#### **Seasonal/Event IDs**
- **Special Events**: "creator_name_xmas2024"
- **Campaigns**: "artist_nft_drop_jan"  
- **Charity**: "streamer_charity_marathon"

#### **Branding Integration**
- Match your existing brand colors in your profile
- Use the same Creator ID across all CrossTip marketing
- Include Creator ID in your bio: "Tip me via CrossTip: /tip/your_id"

Your Creator ID becomes your CrossTip identity - choose wisely and make it memorable for your fans! 🚀

## Development Flow

1. **Fan tips creator**: Scans QR/clicks link → Multi-chain payment options → sends tip
2. **Smart contracts**: Process payment, emit events, update balances
3. **Cross-chain bridges**: Route payments via Axelar/XCM if needed
4. **Settlement system**: Aggregate and settle on destination networks
5. **Creator dashboard**: Real-time earnings, reputation, withdrawal options

## Tech Stack

- **Stellar Soroban**: Rust + soroban-sdk (Core & Axelar integration)
- **Polkadot ink!**: Rust + ink! framework (Settlement & XCM)
- **Cross-Chain**: Axelar Network GMP + Polkadot XCM Protocol
- **Relayer**: Node.js/TypeScript + Stellar SDK + Polkadot API
- **Frontend**: React 18 + Vite + TypeScript + Tailwind CSS
- **Supported Networks**: 13+ chains (5 EVM via Axelar + 8 Parachains via XCM)

## Testnet Info

### Base Networks
- **Stellar Testnet**: https://horizon-testnet.stellar.org
- **Polkadot Testnet**: https://polkadot.js.org/apps/?rpc=wss://testnet.polkadot.io

### Axelar-Supported EVM Testnets
- **Ethereum Sepolia**: https://sepolia.etherscan.io
- **Polygon Mumbai**: https://mumbai.polygonscan.com
- **Avalanche Fuji**: https://testnet.snowtrace.io
- **Base Sepolia**: https://sepolia.basescan.org
- **Arbitrum Sepolia**: https://sepolia.arbiscan.io

### XCM-Supported Parachains
- **Moonbeam**: Parachain ID 1000
- **Acala**: Parachain ID 2000
- **Astar**: Parachain ID 2006
- **Bifrost**: Parachain ID 2030
- **HydraDX**: Parachain ID 2034

## License

MIT
