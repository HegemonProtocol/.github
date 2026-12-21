# Hegemon Wallet privacy policy

Effective December 21, 2026

Hegemon Protocol publishes Hegemon Wallet for Chrome. This policy covers the extension, the default Hegemon Mainnet and Testnet nodes it uses, and the optional Testnet faucet.

## Information on your device

The extension works without a Hegemon account. It uses your wallet passphrase and private keys on your device to unlock the wallet, decrypt notes, and authorize payments. Your passphrase, private spending and decryption keys, decrypted notes, and calculated balance stay on your device.

The browser profile stores your encrypted wallet, balance scan cache, and pending payment records. The extension also stores wallet labels, network and node settings, and any names and addresses you save in Contacts. Wallet labels and contacts are stored locally without encryption. If you export an encrypted backup, the file is saved where you choose.

## Information sent to nodes and the blockchain

To scan your balance, the extension asks your selected Hegemon node for public blockchain data. The node receives your IP address, request timing, and requested block ranges. The extension downloads encrypted notes and public spend records and matches them to your wallet locally. Our default nodes use IP addresses and request counts for short-lived rate limits and use connection information to operate and diagnose the service.

When you approve a payment, the extension generates a proof on your device and submits a shielded transaction to your selected node. The submission contains the proof, encrypted outputs, and public fields such as the network fee. Nodes relay transactions to the Hegemon network. When a payment is included in a block, its on-chain fields become part of the public ledger and network participants can retain copies.

The default nodes and Testnet faucet run on Hetzner-hosted infrastructure. If you choose a custom node, its operator receives the wallet’s requests and any transactions you submit through it. That operator handles the data under its own practices.

## Optional Testnet faucet

When you request test funds on the faucet website, it receives the Testnet receiving address you enter and your IP address. It uses the address to send the requested test payment and keyed hashes of the address and IP information to enforce rate limits. The queue drops the entered address when it starts preparing the payment. Completed requests are removed from the queue after the 24-hour rate-limit window during routine cleanup. The faucet wallet keeps payment records to reconcile payments. [Testnet faucet](https://testnet.hegemonprotocol.com/faucet)

## Your choices

You can edit or delete saved contacts in the extension and change the RPC node it connects to. Removing the extension clears its local browser data. Save an encrypted backup first if you want to restore your wallet. Downloaded backups remain where you saved them. Blockchain records remain on the network independently of this browser profile.

## Chrome Web Store Limited Use

We use service data to provide, operate, and secure the wallet and faucet. Hegemon Wallet’s use and transfer of information obtained through the extension adheres to the Chrome Web Store User Data Policy, including its Limited Use requirements. [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use)

## Contact and updates

For privacy questions or requests about your data, contact the maintainers through the Hegemon Protocol issue tracker. Issues are public. Ask for a private way to follow up if needed, and keep passphrases, keys, and backups out of your message. [Hegemon Protocol issues](https://github.com/HegemonProtocol/.github/issues)

GitHub hosts this page and the issue tracker under its own privacy statement. We post updates to this wallet policy at this URL and revise the effective date when our practices change. [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement)
