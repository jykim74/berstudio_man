---
title: "BERStudio Hash - SHA-256, SHA-3, SHAKE, SM3 Digest Calculator"
description: "Calculate a SHA-1, SHA-2, SHA-3, SHAKE, or SM3 hash of text or a file with the BERStudio Hash dialog."
---

# Hash

The **Hash** dialog calculates a digest of text or a file. Open it from **Cryptography > Hash**.

![BERStudio Hash dialog with input data, algorithm selection, and digest value](../images/gen_hash_dlg.png)

*Figure 1. Hash dialog.*

## What It Does

A **hash** turns data of any size into a short fixed-size value (the **digest**). The same data always gives the same digest, and a small change gives a completely different digest. Hashes are used to check file integrity and inside digital signatures.

Common algorithms: SHA-256 (32 bytes), SHA-384, SHA-512, SHA3-256, and SM3. SHAKE128 and SHAKE256 can give any output length.

## Controls

| Control | Description |
| --- | --- |
| Input Data / Input File | Hash text or a file. |
| Input Type | Input format: Hex, String, or Base64. |
| Find | Selects a file (Input File tab). |
| Init / Update / Final / Reset | Hash data in several steps. |
| Algorithm | Hash algorithm. |
| Request length | Output length for SHAKE128/SHAKE256. |
| Digest | Calculates the digest. |
| Digest Value | Result in Hex and its length. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Hash

1. Enter data, or select **Input File** and **Find**.
2. Select the **Algorithm**.
3. Select **Digest**.

For data in several parts, select **Init**, then **Update** for each part, then **Final**.

## Example

**Hash the text "abc" with SHA-256**

1. Select **Cryptography > Hash**.
2. Select **String** as **Input Type** and enter `abc`.
3. Select **SHA256** in **Algorithm**.
4. Select **Digest**. The result is `BA7816BF8F01CFEA414140DE5DAE2223B00361A396177A9CB410FF61F20015AD`.

**Check a downloaded file**

1. Open the **Input File** tab and select **Find**.
2. Choose the file and the algorithm given by the download site.
3. Select **Digest** and compare the result with the value on the site.

## Tips and Troubleshooting

- The input type matters: the String `abc` and the Hex `abc` are different data.
- For large files, select **RunThread** so the window stays responsive.
- SHA-1 and MD5 are not secure for new signatures. Use SHA-256 or stronger.

## Related Guides

- [Message Authentication Code](GEN_MAC_DLG_EN.md)
- [Sign/Verify](SIGN_VERIFY_DLG_EN.md)
- [Settings](SETTINGS_DLG_EN.md)
