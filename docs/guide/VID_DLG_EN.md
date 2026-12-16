---
title: "BERStudio VID - Create and Verify a Virtual ID"
description: "Create and verify a VID (Virtual ID) from an identity number, a random value, and a hash algorithm in BERStudio."
---

# VID

The **VID** dialog creates and verifies a Virtual ID (VID) used in Korean NPKI certificates. Open it from **Cryptography > VID**.

![BERStudio VID dialog with SSN, random value, hash, VID, and hash content](../images/vid_dlg.png)

*Figure 1. VID dialog.*

## What It Does

In Korean accredited certificates, the owner's identity number is not stored directly. Instead, the certificate holds a **VID** (Virtual ID): a hash made from the identity number and a random value (R). The random value is stored inside the private key file. To prove identity, you recalculate the VID with the identity number and R, and check that it matches the certificate.

## Controls

| Control | Description |
| --- | --- |
| SSN | Identity number. |
| Random | Random value. |
| Hash | Hash algorithm. |
| Make VID | Creates the VID. |
| Verify VID | Checks the VID. |
| VID | VID value in Hex. **D** decodes it. |
| Hash Content | Hash input data in Hex. **D** decodes it. |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Use

1. Enter the **SSN** and **Random** value.
2. Select the **Hash**.
3. Select **Make VID**, or enter a **VID** and select **Verify VID**.

## Example

**Verify a VID**

1. Select **Cryptography > VID**.
2. Enter the identity number in **SSN**.
3. Enter the random value (R) from the private key.
4. Enter the **VID** from the certificate and select the **Hash**.
5. Select **Verify VID**.

## Tips and Troubleshooting

- The random value format (Hex, String, Base64) must be correct.
- The identity number is personal data. Clear the dialog when you finish.

## Related Guides

- [Certificate Information](CERT_INFO_DLG_EN.md)
- [Hash](GEN_HASH_DLG_EN.md)
