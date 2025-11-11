
# 🔗 Integration Guides
## 1. Integrating with SPL Token-2022 ### Transfer Hooks
This guide explains how to use the ComplianceSDK within your client application to mint and manage tokens that automatically enforce KYC/AML status during every transfer, leveraging the SPL Token-2022 Transfer Hook Extension.
1.1. The Compliance Flow
The process involves two main components working together:
 * Client/Issuer (using the SDK): A trusted entity (usually the token issuer) uses the ComplianceSDK to check a user's off-chain KYC status and writes a cryptographically signed proof (attestation) onto the Solana ledger.
 * On-Chain Program (The Hook): Your custom Solana program (the "Hook") is designated by the Token Mint. Before any token transfer, the Hook program runs and checks for the required on-chain attestation. If the proof is missing or expired, the transfer fails.
1.2. Prerequisite: On-Chain Program (The Hook)
You must have a Solana program deployed that implements the Transfer Hook logic. This program must be configured to check the state written by the Issuer in Step 2.
 * Key Data: Your hook program will verify a Compliance State Account (PDA) derived from the recipient's public key.
 * Logic: The Hook program must deserialize the state account and ensure the kyc_status field matches the required level for the token (e.g., KYC_LEVEL::Accredited).
1.3. Step-by-Step Client Integration
This procedure is executed by the Issuer Wallet or a dedicated service that manages compliance attestations.
Step A: Check Off-Chain Status
Use the SDK to confirm the user has passed KYC via your external provider.
import { ComplianceSDK, ComplianceStatus } from '@your-org/solana-kyc-compliance-sdk';
import { Connection, PublicKey } from '@solana/web3.js';
// Assume sdk is already initialized (as per API Reference)

const recipientWallet = new PublicKey('...');
const status: ComplianceStatus = await sdk.getComplianceStatus(recipientWallet);

if (!status.isKYCVerified || status.isSanctioned) {
    throw new Error('User is non-compliant or sanctioned. Cannot proceed.');
}

console.log(`User is verified as: ${status.kycTier}`);

Step B: Generate and Send the Attestation Transaction
The SDK generates the instruction that writes the compliance proof to the PDA that your Transfer Hook will check.
// The trusted keypair that signs and validates the compliance record.
// This Keypair must be known to your on-chain Transfer Hook program.
const complianceIssuerKeypair = loadKeypair('./issuer-wallet.json'); 

const attestationInstruction = await sdk.createAttestationInstruction({
    userKey: recipientWallet,
    kycLevel: status.kycTier, 
    jurisdiction: status.jurisdiction,
    issuerSigner: complianceIssuerKeypair 
});

// Build and send the transaction
const transaction = new Transaction().add(attestationInstruction);
transaction.feePayer = complianceIssuerKeypair.publicKey;
transaction.recentBlockhash = (await connection.getLatestBlockhash()).blockhash;

const signature = await sendAndConfirmTransaction(connection, transaction, [complianceIssuerKeypair]);

console.log(`Compliance Attestation updated on-chain. Signature: ${signature}`);

Step C: Token Transfer
Once the compliance state is updated (Step B), the user can transfer the KYC-enabled token. The Transfer Hook will execute, verify the updated state account, and allow the transfer.

