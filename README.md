# BlockPulse 💚

**AI-Powered Wellness Platform on Solana**

BlockPulse is an innovative wellness platform that rewards users for building healthy habits through AI-driven tracking and Solana blockchain incentives. Turn your wellness journey into a transparent, tokenized experience you truly own.

## 🌟 Features

- **Daily Check-ins**: Complete wellness goals and earn $PULSE tokens
- **AI Wellness Coach**: Get personalized guidance and motivation
- **NFT Milestone Badges**: Mint unique NFTs for streak achievements
- **Leaderboards**: Compete with other wellness warriors
- **Solana Integration**: Secure, transparent, and decentralized

## 🪙 $PULSE Token

- **Name**: Pulse Token
- **Symbol**: $PULSE
- **Total Supply**: 10,000,000
- **Decimals**: 9
- **Distribution**:
  - 20% (2M) - Rewards Pool
  - 60% (6M) - Public Circulation
  - 10% (1M) - Team
  - 10% (1M) - Partners

## 🎯 How It Works

1. **Connect Wallet**: Use Phantom or compatible Solana wallet
2. **Daily Check-in**: Complete your wellness goals
3. **Earn Rewards**: Get 10 $PULSE tokens per check-in
4. **Build Streaks**: Maintain consistency for bonus rewards
5. **Mint NFTs**: Unlock milestone badges (7, 30, 100+ day streaks)
6. **AI Coaching**: Chat with AI for personalized wellness tips

## 🚀 Quick Start

### Prerequisites

- Node.js 18+
- Rust and Cargo
- Solana CLI
- Anchor Framework

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd blockpulse

# Install dependencies
npm install

# Build the smart contract
anchor build

# Deploy to Solana Devnet
anchor deploy --provider.cluster devnet

# Run the frontend
npm run dev
```

### Environment Setup

1. Configure Solana CLI for devnet:
```bash
solana config set --url devnet
```

2. Create a new keypair (if needed):
```bash
solana-keygen new
```

3. Airdrop SOL for testing:
```bash
solana airdrop 2
```

## 📱 Frontend Features

### Dashboard
- Current streak counter
- Daily check-in button
- Token balance display
- Milestone progress bars
- Achievement overview

### AI Coach
- Interactive chat interface
- Personalized wellness tips
- Mood tracking and suggestions
- Quick action buttons
- Daily motivation messages

### Profile
- Wallet information
- Token transaction history
- NFT badge collection
- Wellness goal progress
- Achievement statistics

### Leaderboard
- Global streak rankings
- Token earnings comparison
- NFT badge counts
- Weekly challenges
- Community engagement

## 🔧 Smart Contract Functions

### Core Functions

- `initialize()` - Set up the platform
- `create_user_profile()` - Create user account
- `daily_checkin()` - Complete daily wellness check-in
- `mint_milestone_nft()` - Mint achievement badges

### Milestone NFTs

- **7-Day Streak**: First consistency milestone
- **30-Day Streak**: Monthly achievement
- **100-Day Streak**: Elite wellness warrior status

## 🛠️ Technology Stack

- **Blockchain**: Solana
- **Smart Contracts**: Anchor Framework (Rust)
- **Frontend**: Next.js 14, React 18, TypeScript
- **Styling**: Tailwind CSS
- **Wallet Integration**: Solana Wallet Adapter
- **Token Standard**: SPL Token
- **NFT Standard**: Metaplex

## 🔐 Security Features

- **Privacy First**: Sensitive data stored locally/encrypted
- **Wallet Security**: Non-custodial wallet integration
- **Smart Contract Auditing**: Built with Anchor security patterns
- **Rate Limiting**: One check-in per 24-hour period
- **Timestamp Verification**: Blockchain-based time validation

## 🌐 Deployment

The platform is deployed on Solana Devnet for testing and demonstration:

- **Network**: Solana Devnet
- **Program ID**: `BPuLsE1111111111111111111111111111111111111`
- **Frontend**: Deployed via Vercel/Netlify
- **Smart Contracts**: Deployed via Anchor

## 🎨 Design Philosophy

- **Wellness Colors**: Soft green (#4ade80) and blue (#60a5fa)
- **Minimal Interface**: Clean, distraction-free design
- **Accessibility**: WCAG compliant components
- **Mobile First**: Responsive design for all devices
- **Gamification**: Progress bars, streaks, and achievements

## 🤝 Contributing

We welcome contributions! Please see our contributing guidelines for more information.

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🔗 Links

- **Demo**: [Live Demo URL]
- **Documentation**: [Docs URL]
- **Discord**: [Community Discord]
- **Twitter**: [@BlockPulse]

## 🏆 Achievements

Built for hackathons and wellness enthusiasts who believe in the power of blockchain technology to incentivize healthy habits and create transparent, community-driven wellness ecosystems.

---

**Start your wellness journey today with BlockPulse! 💚**# blockpulse
