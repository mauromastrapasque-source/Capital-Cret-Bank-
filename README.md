# Capital Crest Bank

**⚠️ DISCLAIMER: This is a fictional demonstration application for educational, portfolio, and demonstration purposes only. Capital Crest Bank is not a real financial institution and does not connect to any real banking systems, payment processors, or financial institutions.**

## Overview

Capital Crest Bank is a modern, premium-quality fictional online banking web application built with React, TypeScript, and Tailwind CSS. It showcases a complete banking platform user experience with authentication, accounts, transfers, transactions, loans, investments, and an admin dashboard.

## Features

### Public Website
- Home page with hero banner and CTAs
- About Us, Personal Banking, Business Banking
- Product pages (Savings, Checking, Credit Cards, Loans, Mortgages, Investments)
- Security Center and Financial Education
- Contact, FAQ, Careers, Privacy Policy, Terms of Service

### Authentication
- Customer registration and login
- Forgot password and reset password
- Email verification (simulated)
- Login success animations
- Logout confirmation

### Customer Dashboard
- Welcome message and profile overview
- Multiple account types (Checking, Savings, Investment, Fixed Deposit, Joint)
- Quick action buttons
- Spending overview with charts
- Recent transactions
- Notifications panel

### Transfers (Simulation Only)
- Between own accounts
- Domestic and international transfers
- Beneficiary management
- **Demo OTP Verification**: 6-digit OTP generation and validation
- Transfer review, confirmation, and receipts
- Scheduled and recurring transfers

### Transaction History
- Search and advanced filters
- Date range filtering
- Category-based sorting
- Export to PDF
- Print statements

### Cards
- Virtual card display with realistic details
- Card management (freeze, unfreeze, replace)
- Limits and PIN management (simulated)

### Additional Features
- Bill payments (utility demo pages)
- Loan calculator and management
- Investment portfolio tracking
- Notifications center
- Settings with theme switcher (light/dark mode)
- Customer support interface
- Admin dashboard with demo data management

## Technology Stack

- **Frontend Framework**: React 18
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **Charting**: Chart.js and react-chartjs-2
- **Routing**: React Router v6
- **Build Tool**: Vite
- **Icons**: Lucide React

## Project Structure

```
src/
├── components/
│   ├── public/
│   │   ├── Navbar.tsx
│   │   ├── Footer.tsx
│   │   ├── HomePage.tsx
│   │   ├── AboutUs.tsx
│   │   └── ...
│   ├── auth/
│   │   ├── Login.tsx
│   │   ├── Register.tsx
│   │   ├── ForgotPassword.tsx
│   │   └── ...
│   ├── dashboard/
│   │   ├── Dashboard.tsx
│   │   ├── AccountOverview.tsx
│   │   ├── Transactions.tsx
│   │   └── ...
│   ├── transfers/
│   │   ├── Transfers.tsx
│   │   ├── OTPVerification.tsx
│   │   └── ...
│   ├── admin/
│   │   ├── AdminDashboard.tsx
│   │   ├── CustomerManagement.tsx
│   │   └── ...
│   └── common/
│       ├── Button.tsx
│       ├── Card.tsx
│       └── ...
├── data/
│   ├── mockData.ts
│   ├── sampleCustomers.ts
│   └── sampleTransactions.ts
├── types/
│   └── index.ts
├── hooks/
│   ├── useAuth.ts
│   ├── useLocalStorage.ts
│   └── ...
├── utils/
│   ├── formatters.ts
│   ├── validators.ts
│   └── constants.ts
├── App.tsx
├── index.css
└── main.tsx
```

## Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/mauromastrapasque-source/Capital-Cret-Bank-.git
   cd Capital-Cret-Bank-
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run development server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

4. **Build for production**
   ```bash
   npm run build
   ```

5. **Preview production build**
   ```bash
   npm run preview
   ```

## Data Storage

All data is stored locally using browser's localStorage. No data is sent to any server. The application is completely self-contained and works offline.

## Demo Accounts

Sample customer accounts are pre-populated with fictional data:
- **Email**: demo@capitalcrest.com
- **Password**: Demo@12345

Admin account:
- **Email**: admin@capitalcrest.com
- **Password**: Admin@12345

## OTP Verification (Demo)

The transfer process includes a simulated OTP verification:
1. A random 6-digit OTP is generated
2. The OTP is displayed on screen (for demonstration)
3. User enters the OTP to complete the transfer
4. A countdown timer and resend option are provided

**This is purely for demonstration purposes and does not send real SMS/Email.**

## Design Features

- **Color Palette**: Professional blue, white, and silver
- **Effects**: Glassmorphism, subtle gradients, smooth animations
- **Responsive Design**: Fully responsive on desktop, tablet, and mobile
- **Modern Components**: Rounded cards, clean layouts, intuitive navigation
- **Accessibility**: Semantic HTML, keyboard navigation, ARIA labels

## Deployment

This application can be deployed to:
- **GitHub Pages**: `npm run build` and push the `dist/` folder
- **Netlify**: Connect the GitHub repository and set build command to `npm run build`
- **Vercel**: Connect the GitHub repository

## Important Notes

⚠️ **This is a fictional demonstration application:**
- No real banking transactions occur
- No connection to real financial institutions
- All data is simulated and stored locally
- For portfolio and educational purposes only
- The footer displays the required disclaimer

## License

MIT License - See LICENSE file for details

## Author

Created as a portfolio project to demonstrate modern web development practices, React proficiency, and UI/UX design implementation.
