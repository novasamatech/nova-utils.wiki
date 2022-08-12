## Contents
* [Error! “Bad input data. Input generated within unknown network”](#error-bad-input-data-input-generated-within-unknown-network)
* [Error! “All parsing attempts failed with following errors...Network spec version decoded from extensions (version) differs from the version in metadata (version)”](#error-all-parsing-attempts-failed-with-following-errorsnetwork-spec-version-decoded-from-extensions-version-differs-from-the-version-in-metadata-version)
* [Error! "bd error - invalid checksum" during the scanning in Parity Signer](#error-bd-error---invalid-checksum-during-the-scanning-in-parity-signer)
* [Error! “Failed to decode extensions...Network spec version decoded from extensions (version) differs from the version in metadata (version)”](#error-failed-to-decode-extensionsnetwork-spec-version-decoded-from-extensions-version-differs-from-the-version-in-metadata-version)
* [Still have any issues?](#still-have-any-issues)
* [Metadata portal links](#metadata-portal-links)
* [General tips on how to use Parity Signer](#general-tips-on-how-to-use-parity-signer)

## Error: “Bad input data. Input generated within unknown network”  

<p align="center">
<img width="300" alt="missing network error" src="https://user-images.githubusercontent.com/16337578/183390942-95a273ca-6ac0-432d-8610-1ed73923bb01.jpg">
</p>

You are trying to sign transaction in the network which has not yet been added to your Parity Signer. Steps to solve this:
1. Find network that you are trying to sing operation in on [Nova Wallet metadata portal](https://nova-wallet.github.io/metadata-portal/)
2. Select “Chains Specs” tab on top, scan QR code with Parity Signer to add the missing network
3. Select “Metadata” tab on top, scan QR code with Parity Signer and wait until the update is finished
4. Done! You have successfully added new network to Parity Signer with it’s up-to-date metadata. If you experiencing any issues please [report to us](#still-have-any-issues)

## Error: “All parsing attempts failed with following errors...Network spec version decoded from extensions (version) differs from the version in metadata (version)”

<p align="center">
<img width="300" alt="Update metadata error on iOS" src="https://user-images.githubusercontent.com/16337578/183389342-c3c8ba36-d9ae-4119-834c-4f8d0585cfa5.jpg">
</p>

Your Parity Signer has outdated information about the network you are signing a transaction in. Steps to solve this:
1. Find the network that you are trying to sign operation in on:
* [Parity metadata portal](https://metadata.parity.io/) for Polkadot, Kusama, and Westend
* [Nova Wallet metadata portal](https://nova-wallet.github.io/metadata-portal/) for parachains and solochains
2. Select “Metadata” tab on top, scan the QR code with Parity Signer, and wait until the update is finished
3. Done! You have successfully updated network information in the Parity Signer. If you experiencing any issues please [report to us](#still-have-any-issues)

## Error: "bd error - invalid checksum" during the scanning in Parity Signer

1. Relaunch Parity Signer and try scanning the QR code again
2. Done! Scanning works again. If you experiencing any issues please [report to us](#still-have-any-issues)

## Error: “Failed to decode extensions...Network spec version decoded from extensions (version) differs from the version in metadata (version)”

<p align="center">
<img width="300" alt="Update metadata error on Android" src="https://user-images.githubusercontent.com/16337578/183908721-3e24d9d2-77cb-4837-9834-71c71e9efe6a.jpg">
</p>

Your Parity Signer has outdated information about the network you are signing a transaction in. Steps to solve this:
1. Find the network that you are trying to sign operation in on:
* [Parity metadata portal](https://metadata.parity.io/) for Polkadot, Kusama, and Westend
* [Nova Wallet metadata portal](https://nova-wallet.github.io/metadata-portal/) for parachains and solochains
2. Select “Metadata” tab on top, scan the QR code with Parity Signer, and wait until the update is finished
3. Done! You have successfully updated network information in the Parity Signer. If you experiencing any issues please [report to us](#still-have-any-issues)

## Still have any issues?

Please let us know by contacting us via email: support@novawallet.io and sending the following information:
1. Issue description — what happened?
2. Parity Signer information: device platform (iOS/Android), app version and the issue on Parity Signer device (if any)
3. Nova Wallet information: device platform (iOS/Android), app version and the issue on Nova Wallet device (if any)

_NOTE: Never share your mnemonic passphrase (12 words) and/or other representation of your private keys! Admins/team members will never request it from you. Store your mnemonic passphrase/keys and any backups securely and privately._

## Metadata portal links

* [Parity metadata portal](https://metadata.parity.io/) for Polkadot, Kusama, and Westend   
* [Nova Wallet metadata portal](https://nova-wallet.github.io/metadata-portal/) for parachains and solochains

## General tips on how to use Parity Signer
1. You need to add any new networks that you would like to sing operations in into the Parity Signer. For that, please use [Metadata portal links](#metadata-portal-links), scan "Chain spec" QR and then "Metadata" QR for adding new network to Parity Signer
2. You need to maintain updates for networks' metadata on the Parity Signer. Usually, every network does the runtime upgrade every 2-4 weeks, therefore before signing any new operation check that you have the latest version of metadata on your Parity Signer
3. Cross-chain transfers — you need to have metadata for both networks (e.g. you would like to transfer DOT from Polkadot to Acala, in this case you need to have both Polkadot and Acala networks in Parity Signer with up-to-date metadata)
