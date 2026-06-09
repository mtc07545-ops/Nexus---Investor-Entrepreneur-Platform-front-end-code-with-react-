# Nexus Platform - Phase 2

Nexus is an advanced collaboration platform connecting investors and entrepreneurs.

## 🚀 Features

### Week 1 - Scheduling & Setup
- ✅ Meeting Scheduling Calendar (FullCalendar integration)
- ✅ Add/modify availability slots
- ✅ Send/accept/decline meeting requests
- ✅ Display confirmed meetings on dashboard
- ✅ Consistent UI theme setup

### Week 2 - Video Calling & Document Chamber
- ✅ Video Calling UI with WebRTC
- ✅ Start/End call functionality
- ✅ Video + audio toggle controls
- ✅ Screen share capability (optional)
- ✅ Document Processing Chamber
- ✅ Upload & preview PDFs/documents
- ✅ E-signature integration
- ✅ Document status tracking (Draft/In Review/Signed)

### Week 3 - Payments, Security & Final Polish
- ✅ Mock Payment System (Stripe/PayPal style)
- ✅ Deposit/Withdraw/Transfer simulation
- ✅ Transaction history
- ✅ Wallet balance display
- ✅ Funding deal flow (Investor → Entrepreneur)
- ✅ Password strength meter
- ✅ Multi-step login with 2FA mockup
- ✅ Role-based UI (Investor vs Entrepreneur)
- ✅ Guided walkthrough (React Joyride)
- ✅ Responsive design

## 📦 Installation

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 🌐 Deployment

### Vercel Deployment
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

## 🏗️ Project Structure

```
nexus-platform/
├── src/
│   ├── components/       # Reusable components
│   ├── pages/           # Page components
│   ├── context/         # React Context providers
│   ├── utils/           # Utility functions
│   ├── styles/          # Global styles
│   ├── App.jsx          # Main App component
│   └── main.jsx         # Entry point
├── assets/              # Static assets
└── public/              # Public files
```

## 🎨 Tech Stack

- **Framework:** React 18
- **Build Tool:** Vite
- **Routing:** React Router v6
- **Calendar:** FullCalendar
- **Video:** WebRTC (Simple Peer)
- **UI Icons:** Lucide React
- **Signature:** React Signature Canvas
- **Tour:** React Joyride

## 📅 Project Timeline

- **Week 1:** Setup, Calendar, Meeting Scheduling
- **Week 2:** Video Calling, Document Chamber
- **Week 3:** Payments, Security, Polish & Demo

## 🎯 Deliverables

- GitHub Repository (this repo)
- Vercel Deployment Link
- Demo Presentation/Video

## 📝 License

Private - Internal Project
