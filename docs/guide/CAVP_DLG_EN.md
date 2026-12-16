---
title: "BERStudio CAVP - Cryptographic Algorithm Validation Test Vectors"
description: "Run CAVP/KCMVP test vectors (REQ/RSP files) for block ciphers, hash, HMAC, ECDSA, RSA, DRBG, PBKDF, and Monte Carlo tests with BERStudio."
---

# CAVP

The **CAVP** (Cryptographic Algorithm Validation Program) dialog processes test request files and writes response files. Open it from **Service > CAVP**.

![BERStudio CAVP dialog on the Symmetric Hash tab](../images/cavp_dlg.png)

*Figure 1. CAVP dialog.*

## What It Does

Crypto products must prove that their algorithms are correct. Test labs (NIST CAVP, KCMVP) give **request files** (`.req`) with test inputs. The product must calculate the answers and return **response files** (`.rsp`). This dialog reads request files, runs the tests with BERStudio's crypto library, and writes the response files. **Monte Carlo Tests (MCT)** run an algorithm thousands of times in a chain.

## Tabs

| Tab | Tests |
| --- | --- |
| Symmetric Hash | Symmetric cipher, AE (authenticated encryption), Hash, HMAC. |
| Asymmetric DRBG PBKDF | ECC (ECDSA, ECDH), RSA (RSAES, RSA PSS), DRBG, PBKDF. |
| Monte Carlo Test | Symmetric MCT and Hash MCT with step-by-step values. |
| DRBG | DRBG test with entropy, nonce, personalization string, and additional input. |

## Common Controls

| Control | Description |
| --- | --- |
| Rsp Path / Find | Folder for response (RSP) files. |
| Req File / Find | Test request (REQ) file. |
| Type / Mode / Hash / Algorithm | Test settings. |
| Run | Runs the test and writes the result. |
| Close | Closes the dialog. |

## How to Run a Test

1. Set the **Rsp Path**.
2. Select a tab and the test group.
3. Select the **Req File** and the settings.
4. Select **Run**. Results are saved in the RSP folder.

## Example

**Run a hash test**

1. Select **Service > CAVP**.
2. Set **Rsp Path** to the output folder.
3. On **Symmetric Hash**, find the **Hash** group.
4. Select the **Req File** (for example `SHA256ShortMsg.req`) and the hash.
5. Select **Run**. The `.rsp` file is written to the Rsp Path.

## Tips and Troubleshooting

- The request file must match the selected algorithm and mode.
- Use the **Monte Carlo Test** tab to check a single MCT step by step.

## Related Guides

- [Hash](GEN_HASH_DLG_EN.md)
- [Encrypt/Decrypt](ENC_DEC_DLG_EN.md)
