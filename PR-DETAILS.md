## Overview

This PR introduces the savings-router smart contract, enabling privacy-focused savings accounts with verifiable transactions and automated interest distribution.

## Changes

### Smart Contract Implementation

**savings-router.clar** (313 lines)
- Complete savings account management system
- Deposit and withdrawal functionality
- Interest calculation and distribution
- Goal-based savings support
- Time-locked accounts

### Key Features

1. **Account Management**
   - Create savings accounts with optional goals
   - Support for multiple accounts per user (up to 50)
   - Account status tracking (active, locked, completed)
   - Metadata support for account customization

2. **Deposits & Withdrawals**
   - Minimum deposit enforcement
   - Withdrawal lock periods for enhanced security
   - Transaction history tracking
   - Balance verification

3. **Interest System**
   - Automated interest calculation
   - Configurable interest rates (default 5% annual)
   - Period-based interest payments
   - Interest earnings tracking

4. **Goal-Based Savings**
   - Optional savings goals
   - Goal completion verification
   - Account status changes on goal achievement

5. **Transaction Tracking**
   - Complete transaction history
   - Timestamped records
   - Balance after each transaction
   - Transaction type identification

### Contract Functions

**Public Functions:**
- `create-account` - Create new savings account
- `deposit` - Deposit funds into account
- `withdraw` - Withdraw funds from account
- `claim-interest` - Claim accrued interest
- `lock-account` - Set withdrawal lock period
- `complete-goal` - Mark savings goal as achieved
- `set-interest-rate` - Admin: configure interest rate
- `set-min-deposit` - Admin: set minimum deposit
- `transfer-admin` - Admin: transfer ownership

**Read-Only Functions:**
- `get-account` - Retrieve account details
- `get-user-accounts` - List user's accounts
- `get-transaction` - Get specific transaction
- `get-account-balance` - Get account balance
- `get-interest-payment` - Get interest payment details
- `get-total-deposited` - Platform-wide deposits
- `get-total-withdrawn` - Platform-wide withdrawals
- `get-account-count` - Total accounts created
- `get-admin` - Current admin principal
- `get-interest-rate` - Current interest rate
- `get-min-deposit` - Minimum deposit requirement

## Technical Details

- **Language:** Clarity
- **Contract Size:** 313 lines
- **Error Codes:** 9 distinct error types
- **Status Types:** 3 account status states
- **Data Maps:** 5 core data structures
- **Interest Rate:** 5% annual (configurable up to 20%)
- **Min Deposit:** 1 STX (configurable)

## Security

- Non-custodial design - users maintain full control
- Time-lock support for withdrawal restrictions
- Admin-only configuration changes
- Balance checks prevent overdrawing
- Transaction immutability

## Testing

Contract passes `clarinet check` with standard warnings for production readiness.

## Configuration

Updated `Clarinet.toml` with savings-router contract configuration.
