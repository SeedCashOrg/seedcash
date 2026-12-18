README SeedCash Plus dev
 · MD
# SeedCash Plus: A Specialized Device for Managing Bitcoin Cash
 
## General Description
SeedCash is a specialized device for ultimate security and control over your Bitcoin Cash (BCH). It empowers users to **be their own bank**, offering complete control over private keys and funds while remaining isolated from potential threats. SeedCash focuses exclusively on **BCH security**, providing a reliable, auditable, and user-friendly solution.
 
**SeedCash Plus** is the full edition: every BIP-39 length, SLIP-39 (Shamir) backups and SeedQR, plus watch-only export, BCH addresses and transaction signing. This branch, `SeedCash-Plus-dev`, is where SeedCash Plus is developed. Status: **beta**.
 
---
 
## Security Measures
SeedCash implements multiple layers of security:  
 
- **Air-gapped operation**: The device works offline, reducing exposure to online attack vectors. Data only enters through the camera and only leaves through the screen, as QR codes.
- **Amnesia / No memory**: The device does **not store any private keys or any data** after use. The seed and keys live in RAM only while a wallet is loaded; **Expel Wallet** wipes them and powering off erases them.
- **Review before signing**: Amounts, fee, every recipient and every CashToken movement are shown on the device's own screen before you approve.
- **Restricted signing**: Schnorr signatures, and only the Bitcoin Cash hash types `SIGHASH_ALL | FORKID` (`0x41`) and `SIGHASH_ALL | FORKID | UTXOS` (`0x61`).
- **Source Available code**: Publicly auditable to ensure trust and transparency.
- **GPG-signed images**: Each SeedCash .img file includes a digital signature for authenticity verification.
  
---
 
## Features
- **Generate Seed**: Securely create private keys.   
  - **BIP-39**: 12 words  
  - **BIP-39**: 15 words  
  - **BIP-39**: 18 words  
  - **BIP-39**: 21 words  
  - **BIP-39**: 24 words
  - **SLIP-39**: 20 words  
  - **SLIP-39**: 33 words
  - **Random seed**: entropy from the camera. Live frames and a final photo are hashed with SHA-256; flat or repeated frames are rejected.
  - **Calculate last word** (BIP-39): choose every word except the last, flip a coin for the remaining bits, and SeedCash computes the checksum word.
  - **Custom entropy** (SLIP-39): enter the 128 or 256 bits yourself.
  - **SLIP-39 schemes**: single-level (M-of-N shares) or two-level (groups of shares, each with its own threshold), with optional SLIP-39 passphrase.
  - **Backup check** (BIP-39): after writing the words down, confirm each one by picking it out of four.
 
- **Load Seed**: Securely introduce private keys.   
  - **BIP-39**: 12 words  
  - **BIP-39**: 15 words  
  - **BIP-39**: 18 words  
  - **BIP-39**: 21 words  
  - **BIP-39**: 24 words
  - **SLIP-39**: 20 words  
  - **SLIP-39**: 33 words
  - SLIP-39 shares are entered one by one until the scheme's threshold is reached.
  - **SeedQR**: scan a 12-word CompactSeedQR with the camera.
  - **SeedCash Card**: coming soon.
  - Optional **passphrase**. The wallet fingerprint is shown before you confirm.
 
- **View Seed**: Show the words again, after a warning. 12-word seeds can also be shown as a SeedQR to transcribe.
 
- **Generate XPUB**: Export the extended public key of the account `m/44'/145'/0'`, as QR or text, for watch-only wallets.  
 
- **Generate BCH Addresses**: CashAddr receive addresses `m/44'/145'/0'/0/<index>`, standard (`bitcoincash:q…`) or token-aware (`bitcoincash:z…`, for CashTokens), as QR or text.  
 
- **Sign Transactions**: Scan the PSBT from your wallet as an animated `ur:crypto-psbt` QR, review it on screen, sign it and show the signed PSBT as an animated QR for your wallet to broadcast.
  - Review shows total in/out, fee, each recipient, `OP_RETURN` data and **CashTokens** (fungible amounts, NFTs and commitments), with warnings for new token categories (genesis), minting NFTs, modified NFT commitments, unknown token IDs and very large raw amounts.
  - Signs P2PKH inputs and standard multisig inputs (P2SH and P2SH32).
 
- **Expel Wallet**: Wipe the seed and keys from memory and return to the main menu.
 
- **Store Seed**: coming soon.
 
- **Settings**: Language, Derivation Path, Test Buttons, Test Camera, Camera Rotation, QR Brightness and QR Density. A screensaver starts after three minutes without input.
 
- XPRIV export and Legacy addresses (from v1.x) are no longer offered.
 
- **Educational Articles Collection**: Step-by-step guidance and resources for safe BCH management:
 
### Theoretical and Practical Fundamentals
1. Everything you need to know to use Bitcoin Cash with SeedCash
2. Step-by-step practical guide to using SeedCash
3. Storage and backup of a mnemonic phrase in Bitcoin Cash
 
### Bitcoin Cash Technical Functioning
4. Public and private keys. A system based on elliptic curve asymmetric cryptography for Bitcoin Cash
5. Technical understanding of BIP-39
6. Technical understanding of SLIP-39
7. Technical understanding of BIP-32 and BIP-44
 
---
 
## Software
### SeedCash versions
 
| Version of SeedCash | Find File |
|----------------------|------|
| PLUS | --- |
 
### Image Verification for SeedCash
SeedCash provides GPG-signed images to ensure the authenticity and security of each .img file. 
You can download the latest image [here](https://seedcash.cash/resources). The following commands guide you through verifying the downloaded image on Mac/Linux and Windows.
 
 
#### MAC / LINUX
 
- Open a terminal in the directory containing the downloaded folder.
 
- Import SeedCash public key
```bash
gpg --fetch-keys https://keybase.io/seedcash/pgp_keys.asc 
```
<img width="1291" height="210" alt="1" src="https://github.com/user-attachments/assets/102c0641-134b-4b7a-83b7-47b849bea63d" />
 
- Verify SeedCash public key fingerprint 
```bash
gpg --fingerprint
```
<img width="561" height="108" alt="2" src="https://github.com/user-attachments/assets/b24d84a6-6e71-4df0-8dfb-9229068d78f9" />
 
To verify that the public key you imported is correct, you should compare the public key fingerprint  you see locally with the public key fingerprint you find [here](https://keybase.io/seedcash) (keybase.io/seedcash).
If they match exactly, then you have the correct key from the official source. If there’s any difference — even one character — you should consider it unsafe and re‑import/verify from the official source.
 
<img width="846" height="549" alt="6" src="https://github.com/user-attachments/assets/95b890c7-16fb-4f49-87a0-aee645e2108b" />
<img width="993" height="608" alt="7" src="https://github.com/user-attachments/assets/d2372004-068d-4549-b3b7-b359385bb374" />
 
 
- Verify compatibility between the downloaded image and its signature
```bash
gpg --verify seedcash_v.1.1.0.img.sig seedcash_v.1.1.0.img
```
<img width="1282" height="209" alt="3" src="https://github.com/user-attachments/assets/f06e6050-1982-4531-b225-4214e30d8f62" />
 
 
#### WINDOWS
 
- Open a terminal in the directory containing the downloaded folder.
 
- Import SeedCash public key
```bash
gpg --fetch-keys https://keybase.io/seedcash/pgp_keys.asc
```
<img width="909" height="98" alt="4" src="https://github.com/user-attachments/assets/75e583f4-f2d2-4357-bced-9c4a7cc3a1ea" />
 
- Verify SeedCash public key fingerprint
```bash
gpg --fingerprint
```
<img width="615" height="136" alt="5" src="https://github.com/user-attachments/assets/6cc46e3e-c1b8-408e-a112-13394dff9547" />
 
To verify that the public key you imported is correct, you should compare the public key fingerprint  you see locally with the public key fingerprint you find [here](https://keybase.io/seedcash) (keybase.io/seedcash).
If they match exactly, then you have the correct key from the official source. If there’s any difference — even one character — you should consider it unsafe and re‑import/verify from the official source.
 
<img width="846" height="549" alt="6" src="https://github.com/user-attachments/assets/95b890c7-16fb-4f49-87a0-aee645e2108b" />
<img width="993" height="608" alt="7" src="https://github.com/user-attachments/assets/d2372004-068d-4549-b3b7-b359385bb374" />
 
- Verify compatibility between the downloaded image and its signature
```bash
gpg --verify seedcash_v.1.1.0.img.sig seedcash_v.1.1.0.img
```
<img width="956" height="100" alt="8" src="https://github.com/user-attachments/assets/0879d52b-b37f-4bb2-999f-0a96f70e6413" />
 
 
---
 
## Contact & Community
- **Telegram**: [SeedCash Telegram](https://t.me/+tdY1ioshyPZkOGFk)  
- **Twitter**: [@seedcash_](https://twitter.com/seedcash_)  
- **Website**: [seedcash.cash](https://seedcash.cash)
 
---
 
© 2025 SeedCash. All rights reserved.  
*"In code we trust"*
