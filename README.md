# Talky Wallet Assets

Public static assets used by Talky English Course Google Wallet passes.

## Logo asset

- File: `assets/Talky_Wallet_Wide_Logo.png`
- Format: PNG with transparency (RGBA)
- Dimensions: 1280 × 640 px
- Intended use: Talky English Course Generic Pass branding, subject to final Google Wallet rendering validation.

## Hosting requirement

This repository must be **Public** so Google Wallet can fetch image assets without authentication.

After pushing to the `main` branch, the direct image URL will be:

```text
https://raw.githubusercontent.com/<GITHUB_USERNAME>/talky-wallet-assets/main/assets/Talky_Wallet_Wide_Logo.png
```

Replace `<GITHUB_USERNAME>` with the GitHub account or organization that owns the repository.

## Safety

Do not store service-account JSON files, private keys, OAuth tokens, signed Wallet save links, QR tokens, member records, payment information, or other secrets in this repository.

## Notes

The provided Talky wordmark has a 2:1 artwork ratio. Google Wallet's recommended wide-logo canvas is 1280 × 400 px (16:5). Do not stretch the wordmark to force that ratio. Validate the current logo in a TEST pass first; if needed, create a separate padded/cropped wallet-specific variant while preserving the original asset.
