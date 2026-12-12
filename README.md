# Vise Releases setup

Local staging package; no releases have been published.

- Upload `products.json` and `LICENSE.txt` to the repository root.
- Confirm the PC Optimizer release version before assigning its tag.
- Upload each EXE under its corresponding release tag, with applicable license notices. The provided third-party notices are preserved; verify that each product's dependency notices are complete before distribution.
- Set status to published only after verifying the uploaded asset and its SHA-256.
- The original Vise Macro source archive remains separate and should be distributed with the applicable notices.
- Hashes verify integrity against a trusted manifest; the manifest is not digitally signed yet. No launcher is included.
