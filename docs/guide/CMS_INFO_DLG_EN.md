---
title: "BERStudio CMS Information - PKCS#7/CMS Message Viewer"
description: "View CMS (PKCS#7) data, certificates, CRLs, signer info, recipient info, and time-stamp tokens in BERStudio."
---

# CMS Information

The **CMS** dialog shows the content of a CMS (PKCS#7) message. Open it from **File > Open CMS** or from **V** buttons in other dialogs.

![BERStudio CMS information dialog with version, CMS type, and data tabs](../images/cms_info_dlg.png)

*Figure 1. CMS information dialog.*

## What It Does

A CMS message can contain data, certificates, CRLs, signer information, and recipient information. This dialog shows each part on its own tab, so you can see who signed the message, with which certificate, and for whom it was encrypted.

## Controls

| Control | Description |
| --- | --- |
| Version / CMS Type | CMS version and content type (Data, SignedData, EnvelopedData, ...). |
| Data tab | Content data. **D** decodes it. |
| Certificate tab | Certificates in the message. |
| CRL tab | CRLs in the message. |
| Signer Info tab | Signer information. |
| Recip Info tab | Recipient information (EnvelopedData). |
| View TSP / View TST | Shows the time-stamp token and its info. |
| Export | Saves the message. |
| Close | Closes the dialog. |

## Example

**See who signed a message**

1. Select **File > Open CMS** and choose a `.p7s`, `.p7b`, or `.p7m` file.
2. Check **CMS Type** (for example SignedData).
3. Open **Signer Info** to see the signer, the hash, and the signing time.
4. Open **Certificate** to see the signer's certificate.

## Tips and Troubleshooting

- If the message has a timestamp, select **View TST** to see the time.
- A `.p7b` file with only certificates shows them on the Certificate tab.

## Related Guides

- [PKCS7](PKCS7_DLG_EN.md)
- [Document Signer](DOC_SIGNER_DLG_EN.md)
- [TSP Client](TSP_CLIENT_DLG_EN.md)
