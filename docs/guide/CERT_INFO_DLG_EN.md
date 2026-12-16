---
title: "BERStudio Certificate Information - X.509 Certificate Viewer"
description: "View X.509 certificate fields and extensions, verify signatures, check revocation with CRL or OCSP, and build the certificate path in BERStudio."
---

# Certificate Information

The **Certificate information** dialog shows the fields of an X.509 certificate. Open it from **File > Open Certificate** or from **V** buttons in other dialogs.

![BERStudio Certificate information dialog with the field list and detail value](../images/cert_info_dlg.png)

*Figure 1. Certificate information dialog.*

## What It Does

An X.509 **certificate** links a public key to an identity (a person, a server, or a CA). It has a subject, an issuer, a validity period, a public key, extensions (for example Key Usage and Subject Alternative Name), and the CA's signature. This dialog shows each field in plain text and lets you check the certificate's chain and revocation status.

## Information Tab

| Control | Description |
| --- | --- |
| Field List | Certificate fields and extensions. |
| Detail Value | Value of the selected field. |
| KID | Key identifier. |

## Path Validation Tab

| Button | Description |
| --- | --- |
| Make Tree | Builds the certificate path tree. |
| GetURL CA / Get CA | Gets the issuer CA certificate from AIA. |
| GetURL CRL / Get CRL | Gets the CRL from the CRL distribution point. |
| CRL Check | Checks if the certificate is revoked in the CRL. |
| OCSP Check / OCSP Client | Checks the status with an OCSP server. |
| Verify Cert | Verifies the certificate signature. |
| Cert PVD | Opens [Certificate Path Validation](CERT_PVD_DLG_EN.md). |
| Save to CA / Save To RCA / Save to Man | Saves to Certificate Manage (CA, trusted root, or other). |

## Other Buttons

| Button | Description |
| --- | --- |
| View PubKey | Shows the public key. |
| Decode Cert | Opens the certificate in the main window. |
| Export | Saves the certificate. See [Export](EXPORT_DLG_EN.md). |
| Close | Closes the dialog. |

## Example

**Check a certificate completely**

1. Select **File > Open Certificate** and choose the file.
2. On **Information**, check **Subject**, **Issuer**, and the validity dates.
3. Open **Path Validation** and select **Get CA** to download the issuer.
4. Select **Make Tree** to build the chain.
5. Select **Verify Cert** to check the signature.
6. Select **OCSP Check** or **CRL Check** to check revocation.

## Tips and Troubleshooting

- **Get CA**, **Get CRL**, and **OCSP Check** use the URLs in the certificate and need internet access.
- Select **Save To RCA** only for root CAs you really trust.

## Related Guides

- [Certificate Path Validation](CERT_PVD_DLG_EN.md)
- [OCSP Client](OCSP_CLIENT_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
- [Export](EXPORT_DLG_EN.md)
