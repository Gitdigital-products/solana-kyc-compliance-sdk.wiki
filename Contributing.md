#🤝 Contributing
## We welcome contributions to the solana-kyc-compliance-sdk from the community! Your efforts help ensure compliance integration remains robust, flexible, and up-to-date with Solana standards.
Please read this guide to understand how you can contribute, from reporting bugs to submitting code.
1. 🐛 Reporting Bugs & Filing Issues
Before submitting a new bug report, please search existing issues to see if your problem has already been addressed.
If you are filing a new bug:
 * Title: Start the title with [BUG] and include a brief, descriptive summary (e.g., [BUG] getComplianceStatus fails with 403 when API key is missing).
 * Description:
   * Steps to Reproduce: Provide clear, numbered steps.
   * Expected Behavior: What did you expect the SDK to do?
   * Actual Behavior: What did the SDK actually do (include error messages and stack traces)?
   * Environment: Node version, Solana CLI version, and operating system.
2. ✨ Feature Requests
If you have an idea for a new feature, a supported provider, or a change to the existing compliance flow:
 * Title: Start the title with [FEATURE] (e.g., [FEATURE] Add support for new 'Solid' KYC provider).
 * Context: Explain the problem this feature solves.
 * Proposed Solution: Describe how the feature should work, including any necessary changes to the KYCProviderConfig or ComplianceStatus types.
3. 🖥️ Code Contributions
We follow a standard Git workflow.
3.1. Development Setup
 * Fork the repository on GitHub.
 * Clone your forked repository:
   git clone [your-fork-url]
cd solana-kyc-compliance-sdk

 * Install dependencies:
   yarn install # or npm install

 * Create a new branch for your work:
   git checkout -b feature/my-new-provider

3.2. Style and Quality
 * TypeScript: All new code must be written in TypeScript and fully typed.
 * Testing: New features and bug fixes must include corresponding unit tests in the /tests directory.
 * Formatting: We use Prettier for code formatting. Your code must pass all linting and formatting checks.
   yarn run format # fixes formatting issues
yarn run lint   # checks for quality issues

 * Commit Messages: Please use Conventional Commits (e.g., feat: add new provider X or fix: correct status mapping for AML).
3.3. Submitting a Pull Request (PR)
 * Push your changes to your feature branch.
 * Open a Pull Request against the main branch of the main repository.
 * Ensure all CI checks pass (Linting, Tests, Build).
 * Reference any related issues (e.g., Closes #123).
 * A maintainer will review your PR and may request changes before merging.
## 4. 🔑 Security Vulnerabilities
If you discover a security vulnerability, do not open a public GitHub issue.
Please report it immediately and responsibly to security@Solana-kyc-compliance-sdk.com. We will acknowledge receipt of your report within 48 hours and provide a timeline for addressing the issue.

