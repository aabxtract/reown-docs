Reown Documentation

This repository contains the official documentation for Reown, built using the Mintlify
 documentation framework.

We welcome contributions from the community — whether it's fixing typos, improving clarity, or adding new guides.

🚀 Contributing

You can contribute to Reown’s documentation by submitting a Pull Request. Follow the steps below:

1. Fork & Branch
git checkout -b feature/your-feature-name

2. Make Your Changes

Edit or add documentation files as needed.

3. Commit Your Updates
git add .
git commit -m "Describe your changes"

4. Push to Your Fork
git push origin feature/your-feature-name

5. Open a Pull Request

Create a PR from your branch to the main repository and fill out the PR template.
A team member will review and provide feedback.

🖥️ Running the Documentation Locally

You’ll need Node.js installed. You can run the docs locally using either pnpm or the Mintlify CLI.

Option A — Using pnpm

Install dependencies:

pnpm install


Start the development server:

pnpm run dev

Option B — Using Mintlify CLI

Install Mintlify globally:

npm install -g mintlify


Clone the repository:

git clone https://github.com/your-username/reown-docs.git
cd reown-docs


Start the server:

mintlify dev


Open the docs in your browser:
http://localhost:3000

The server reloads automatically as you update files.

📂 Documentation Structure
/api         → API references
/advanced    → Advanced guides and deep dives
/appkit      → AppKit usage and setup
/cloud       → Reown Cloud documentation
/components  → UI components and examples
/snippets    → Code samples and reusable snippets
/web3modal   → Web3Modal documentation
/walletkit   → WalletKit documentation


All documentation is written in MDX.

✍️ Writing Guidelines

When adding or editing content:

Use simple and clear language

Follow the existing style and tone

Place images inside the /images folder

Include code samples where helpful

Ensure all code examples work correctly

Avoid overly long explanations — concise is better

🤖 Using Reown With AI IDEs (Cursor)

If you're using Cursor IDE or any AI-powered editor with Reown AppKit, this repo includes a .mdc rules file to improve code understanding and autocomplete.

To enable it:

Copy the reown-appkit.mdc file to your project

Create a .cursor/rules folder in your project root

Place the .mdc file inside .cursor/rules

Learn more in Cursor’s docs: https://docs.cursor.com/context/rules#project-rules

💬 Need Help?

Before opening an issue:

Check existing docs

Join our community on Discord:
https://discord.gg/reown

Thanks for helping improve Reown’s documentation! 🙌
