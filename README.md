# Vise Releases

Official release and update repository for Vise software, maintained by **Lord Pig (@lord.pig)** and the Vise community.

This repository contains published releases, product metadata, checksums, HAVOC catalog files, and licensing documentation.

## Available Products

| Product | Current Version | Status |
| --- | --- | --- |
| Vise Macro | 6.5.2 | Published |
| Vise Clash Macro | 2.0.0 | Published |
| Vise Optimizer | 1.1.0 | Published |
| Vise Hub | 2.0.3 | Published |

For the current machine-readable versions and release metadata, see [products.json](products.json).

## Downloads & Updates

- [Official GitHub releases](https://github.com/SLUHSLUH/Vise-Releases/releases)
- [Vise Hub](https://github.com/SLUHSLUH/Vise-Releases/releases/tag/hub-v2.0.3)

Vise Hub provides a central place to manage Vise products and their updates. Use official release sources and do not substitute modified executables or third-party downloads.

## HAVOC Release Integrity

Vise uses HAVOC to protect the integrity of its release catalog and update process.

- [Live HAVOC catalog](havoc/v1/catalog.json)
- [Catalog signature](havoc/v1/catalog.json.sig)
- [Published SHA-256 checksums](SHA256SUMS.txt)

The signed catalog and product metadata list release versions, asset names, file sizes, and SHA-256 hashes. If verification fails, do not proceed with the affected update; report the issue to the Vise team.

A matching checksum confirms that a file matches the recorded bytes. It is not, by itself, proof that software is free of vulnerabilities or other risks.

## Troubleshooting

### Missing `VCRUNTIME140.dll`

If Windows reports that the Microsoft Visual C++ runtime is missing, install or repair the official [Microsoft Visual C++ Redistributable (x64)](https://aka.ms/vc14/vc_redist.x64.exe), then reopen Vise Hub.

Do not download individual replacement DLLs from unofficial websites.

## Community & Support

[Join the official Vise Discord server](https://discord.gg/dUscMDA4bz) for community discussion, announcements, and support.

## Security & Transparency

- Users are encouraged to independently inspect and review Vise software.
- Security concerns and suspected vulnerabilities can be reported privately to the Vise team.
- Download only from official distribution sources and verify your files when possible.
- Never share private signing keys, vault credentials, or personal access tokens when reporting an issue.

## Licensing

Please review the [Vise License Agreement](LICENSE.txt) before using or distributing Vise software.

Third-party components remain subject to their respective licenses. See [third-party licenses](third-party-licenses.zip) for included notices.

## Disclaimer

Vise software is provided as is, without warranty. Users are responsible for complying with applicable laws and third-party terms of service.

---

**Developed by Lord Pig (@lord.pig) and the Vise community.**
