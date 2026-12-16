---
title: "BERStudio CSR Information - PKCS#10 Certificate Signing Request Viewer"
description: "View PKCS#10 CSR fields, verify the CSR signature, view the public key, and export the CSR in BERStudio."
---

# CSR Information

The **CSR Information** dialog shows a PKCS#10 Certificate Signing Request. Open it from **File > Open CSR** or from **V** buttons in other dialogs.

![BERStudio CSR Information dialog with the field list and detail value](../images/csr_info_dlg.png)

*Figure 1. CSR Information dialog.*

## What It Does

A **CSR** (Certificate Signing Request, PKCS#10) is what you send to a CA to get a certificate. It contains your subject name, your public key, and optional attributes such as extension requests. It is signed with your private key to prove that you own the key.

## Controls

| Control | Description |
| --- | --- |
| Field List | Subject, public key, attributes, and extensions. |
| Detail Value | Value of the selected field. |
| KID | Key identifier. |
| Verify CSR | Verifies the CSR signature. |
| View PubKey | Shows the public key. |
| Decode CSR | Opens the CSR in the main window. |
| Export | Saves the CSR. See [Export](EXPORT_DLG_EN.md). |
| Close | Closes the dialog. |

## Example

**Check a CSR before sending it to a CA**

1. Select **File > Open CSR** and choose the file.
2. Check the **Subject** fields (CN, O, C).
3. Check the extensions (for example Subject Alternative Name).
4. Select **Verify CSR** to check the signature.

## Tips and Troubleshooting

- Make CSRs in [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md).
- If verification fails, the CSR was changed or is damaged.

## Related Guides

- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
- [Export](EXPORT_DLG_EN.md)
