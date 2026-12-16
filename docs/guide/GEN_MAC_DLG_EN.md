---
title: "BERStudio MAC - HMAC, CMAC, GMAC Generator and Verifier"
description: "Generate or verify HMAC, CMAC, and GMAC values for text or files with the BERStudio Message Authentication Code dialog."
---

# Message Authentication Code

The **Message Authentication Code** dialog generates or verifies a MAC. Open it from **Cryptography > Message Authentication Code**.

![BERStudio Message Authentication Code dialog with input data, key value, method, and MAC value](../images/gen_mac_dlg.png)

*Figure 1. Message Authentication Code dialog.*

## What It Does

A **MAC** (Message Authentication Code) is like a hash with a secret key. Only someone with the key can make the correct MAC, so the receiver knows the data was not changed and came from someone with the key.

- **HMAC** uses a hash (for example HMAC-SHA256).
- **CMAC** uses a block cipher (for example AES).
- **GMAC** uses AES-GCM and needs an IV.

## Controls

| Control | Description |
| --- | --- |
| Input Data / Input File | MAC over text or a file. |
| Init / Update / Final / Reset | Process data in several steps. |
| Key value | MAC key. Leave empty to select a key from **Key List**. |
| IV value | IV for GMAC only. |
| Generate / Verify | Operation mode. |
| Method / Algorithm | **HMAC** (hash), **CMAC** or **GMAC** (cipher). |
| MAC | Runs the operation. |
| MAC Value | The result, or the expected MAC for Verify. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Generate a MAC

1. Enter the data or select a file.
2. Enter the **Key value** (and **IV value** for GMAC).
3. Select the **Method** and algorithm.
4. Select **Generate** and **MAC**.

To verify, select **Verify**, enter the expected **MAC Value**, and select **MAC**.

## Example

**Make an HMAC-SHA256**

1. Select **Cryptography > Message Authentication Code**.
2. Enter the message, for example String `hello`.
3. Enter the key in **Key value**, for example String `secret`.
4. Select **HMAC** and **SHA256**.
5. Select **Generate** and **MAC**. The MAC appears in **MAC Value**.

**Verify a MAC**

1. Enter the same message and key.
2. Select **Verify** and paste the MAC you received in **MAC Value**.
3. Select **MAC**. A message shows if it matches.

## Tips and Troubleshooting

- The sender and receiver must use the same key, method, algorithm, and (for GMAC) IV.
- For CMAC with AES, the key must be 16, 24, or 32 bytes.
- Leave the key empty to pick a saved key from the Key List.

## Related Guides

- [Hash](GEN_HASH_DLG_EN.md)
- [Key List](KEY_LIST_DLG_EN.md)
- [Encrypt/Decrypt](ENC_DEC_DLG_EN.md)
