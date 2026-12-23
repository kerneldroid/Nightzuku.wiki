# Verification and reporting

Download releases from the [official repository](https://github.com/kerneldroid/Nightzuku/releases).

If your release includes a provenance bundle, use a current GitHub CLI to verify the exact APK you downloaded. Replace the example filename with the actual filename.

```sh
gh attestation verify ./nightzuku-vX.Y.Z-release.apk \
  --repo kerneldroid/Nightzuku \
  --signer-workflow kerneldroid/Nightzuku/.github/workflows/release.yml
```

To verify with a saved release bundle, add `--bundle ./nightzuku-provenance.sigstore.json`. See the [release workflow guide](https://github.com/kerneldroid/Nightzuku/blob/main/docs/releases.md) for details.

Use [GitHub Issues](https://github.com/kerneldroid/Nightzuku/issues) for ordinary bugs and feature requests. For vulnerabilities, use GitHub Private Vulnerability Reporting as documented in the [security policy](https://github.com/kerneldroid/Nightzuku/blob/main/SECURITY.md).
