---
title: "BERStudio Shamir Secret Sharing - Split and Join a Secret"
description: "Split a secret into shares and rebuild it from a threshold of shares with Shamir Secret Sharing over GF(256) in BERStudio."
---

# Shamir Secret Sharing

The **Shamir Secret Sharing** dialog splits a secret into shares and rebuilds it from enough shares. Open it from **Cryptography > Shamir Secret Sharing**.

![BERStudio Shamir Secret Sharing dialog with shares, threshold, prime, source, and the shared value list](../images/sss_dlg.png)

*Figure 1. Shamir Secret Sharing dialog.*

## What It Does

**Shamir Secret Sharing** splits a secret (for example a master key) into several **shares**. You need at least **Threshold** shares to rebuild the secret. Fewer shares reveal nothing. For example, with 5 shares and a threshold of 3, any 3 people can rebuild the key, but 2 cannot.

## Controls

| Control | Description |
| --- | --- |
| Shares | Number of shares to create (default 5). |
| Threshold | Shares needed to rebuild the secret (default 3). |
| Prime / Bytes | Prime in Hex. **Make Prime** creates one; **IsPrime** checks it. |
| Source | The secret. **Split** creates the shares. |
| Shared / Add | Adds a share to the list. |
| Shared list | The shares. Right-click to copy or delete. |
| Join | Rebuilds the secret. |
| Joined | The rebuilt secret. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## Split a Secret

1. Set **Shares** and **Threshold**.
2. Enter a **Prime** or select **Make Prime**. The prime must be larger than the secret.
3. Enter the **Source** and select **Split**.

## Join Shares

1. Enter the same **Prime** and **Threshold**.
2. Add at least **Threshold** shares with **Add**.
3. Select **Join**.

## Example

**Split a key into 5 shares (threshold 3) and rebuild it**

1. Select **Cryptography > Shamir Secret Sharing**.
2. Set **Shares** to `5` and **Threshold** to `3`.
3. Select **Make Prime** to create a prime.
4. Enter the secret in **Source** (Hex, for example `00112233445566778899AABBCCDDEEFF`) and select **Split**. Five shares appear in the list.
5. Select **Clear** to empty the list.
6. Paste any three shares into **Shared** and select **Add** after each one.
7. Select **Join**. **Joined** shows the original secret.

## Tips and Troubleshooting

- Keep the prime and threshold. You need them to rebuild the secret.
- Give each share to a different person or store it in a different place.
- Duplicate shares are not added.

## Related Guides

- [Key Manage](KEY_MAN_DLG_EN.md)
- [BN Calculator](BN_CALC_DLG_EN.md)
