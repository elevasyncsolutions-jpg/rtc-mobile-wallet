# RTC Mobile Wallet — Design Document

## Overview
A cross-platform mobile wallet for RustChain (RTC) tokens built with React Native.

## Screens

### 1. Home Screen
- Balance display (RTC + USD equivalent)
- Recent transactions list
- Quick actions: Send, Receive, Scan

### 2. Send Screen
- Address input (with QR scanner)
- Amount input
- Gas fee selector (Slow/Average/Fast)
- Confirmation screen

### 3. Receive Screen
- QR code for address
- Copy address button
- Share address option

### 4. Settings Screen
- Network selector (Mainnet/Testnet)
- Security (PIN, biometrics)
- Export private key (encrypted)
- About

### 5. Transaction History
- List of all transactions
- Filter by type (sent/received)
- Tap for details (block, fee, timestamp)

## Tech Stack
- **React Native** with Expo
- **TypeScript** for type safety
- **react-native-camera** for QR scanning
- **react-native-biometrics** for secure auth
- **RustChain RPC** for on-chain data

## Architecture
```
Mobile App (React Native)
    |
RustChain RPC Client
    |
RustChain Node (via JSON-RPC)
```

## Security
- Private key stored in device secure enclave
- PIN/biometric authentication required for transactions
- No plaintext key exposure in logs
- HTTPS for all RPC communication

## Repository
Source: `elevasyncsolutions-jpg/rtc-mobile-wallet`
License: MIT

Wallet: RTCfb884c0b05d258020dcd2331e2fc9b78b0030e69
