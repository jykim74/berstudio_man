---
title: "BERStudio Export Dialog - Save Keys, Certificates, CSR, CRL as PEM/DER"
description: "Use the BERStudio Export dialog to save keys, certificates, CSRs, CRLs, PKCS7, and PKCS12 data in PEM, DER, and other formats."
---

# Export

The **Export** dialog saves an object to a file in the format you choose. It opens from the **Export** button in many dialogs, such as Certificate Information, CSR Information, and KeyPair Manage.

![BERStudio Export dialog for a CSR with Name, Filename, and Export Format set to PEM CSR](../images/export_dlg.png)

*Figure 1. Exporting a CSR in PEM format.*

## What It Does

Keys, certificates, and other PKI objects can be saved in different file formats. **PEM** is Base64 text with `-----BEGIN ...-----` lines and is easy to copy and paste. **DER** is the raw binary form. Some formats also protect the private key with a password (PKCS#8 Encrypt, PKCS#12).

The Export dialog shows only the formats that fit the object you are exporting.

## Controls

| Control | Description |
| --- | --- |
| Title | Type of object being exported, such as **CSR Export**. |
| Name | Object name and its algorithm or type (for example, RSA). |
| Filename | Output file path. Select **Find** to choose a location. |
| Export Format | Output format. The list depends on the object type. |
| Format description | Short description of the selected format. |
| View | Opens the data in a viewer before you save it. |
| OK | Saves the file. |
| Close | Closes the dialog. |

## Export Formats

| Object | Formats |
| --- | --- |
| Private key | PEM/DER PKCS8 Encrypt, PEM/DER private, PEM/DER public, PEM/DER PKCS8 Info |
| Public key | PEM public, DER public |
| Certificate | PEM certificate (*.crt), DER certificate (*.cer), PEM/DER public |
| CRL | PEM CRL, DER CRL |
| CSR | PEM CSR, DER CSR, PEM/DER public |
| DH parameter | PEM/DER DH Parameter |
| PKCS7 | PEM PKCS7 (*.p7b), DER PKCS7 |
| Certificate and private key | PKCS12 (*.pfx), plus certificate and key formats |
| Other data | JSON, XML, Binary |

## How to Export

1. Check the **Name**.
2. Select an **Export Format**.
3. Enter the **Filename** or select **Find**.
4. Select **OK**.

Encrypted formats (PKCS8 Encrypt, PKCS12) ask for a password.

## Example

**Save a private key as an encrypted PKCS#8 file**

1. Open the Export dialog from KeyPair Manage (**Export**) or from another dialog.
2. In **Export Format**, select **PEM PKCS8 Encrypt (\*.key)**.
3. Select **Find** and choose a file name, for example `mykey.key`.
4. Select **OK**.
5. Enter and confirm a new password. The encrypted key is saved.

## Tips and Troubleshooting

- Use PEM if you want to open the file in a text editor or paste it into a web form.
- Use DER if the other program needs binary data.
- Use PKCS12 (`.pfx`) to save a certificate and its private key together, for example to import into a browser.
- Select **View** to check the data before you save it.
- Never share an unencrypted private key file.

## Related Guides

- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
- [Certificate Information](CERT_INFO_DLG_EN.md)
