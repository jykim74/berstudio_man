---
title: "BERStudio CRL Information - Certificate Revocation List Viewer"
description: "View CRL fields and revoked certificates, verify the CRL signature, and save or export a CRL in BERStudio."
---

# CRL Information

The **CRL information** dialog shows a Certificate Revocation List (CRL). Open it from **File > Open CRL** or from **V** buttons in other dialogs.

![BERStudio CRL information dialog with CRL fields and the revoked certificate list](../images/crl_info_dlg.png)

*Figure 1. CRL information dialog.*

## What It Does

A **CRL** (Certificate Revocation List) is a list signed by a CA. It contains the serial numbers of certificates that are no longer valid, with the date and reason. CRLs have **thisUpdate** and **nextUpdate** dates. After nextUpdate, you should download a new CRL.

## Controls

| Control | Description |
| --- | --- |
| CRL tab | CRL fields and extensions with their values. |
| Revoke tab | Revoked serial numbers, revocation dates, and reasons. |
| Verify CRL | Verifies the CRL signature with the issuer certificate. |
| Decode CRL | Opens the CRL in the main window. |
| Save to CertMan | Saves the CRL to Certificate Manage. |
| Export | Saves the CRL. See [Export](EXPORT_DLG_EN.md). |
| Close | Closes the dialog. |

## Example

**Check if a serial number is revoked**

1. Select **File > Open CRL** and choose the file.
2. On the **CRL** tab, check the issuer and the update dates.
3. Open the **Revoke** tab and look for the serial number.
4. Select **Verify CRL** and choose the issuer CA certificate.

## Tips and Troubleshooting

- An empty Revoke list means no certificates are revoked.
- Select **Save to CertMan** to use the CRL in path validation.

## Related Guides

- [Certificate Path Validation](CERT_PVD_DLG_EN.md)
- [Get BER from URI](GET_URI_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
