---
title: "BERStudio BER Check - Validate Certificate, CRL, CSR, Key, CMS Format"
description: "Detect and validate the ASN.1 format of certificates, CRLs, CSRs, keys, CMS, PKCS7, OCSP, and CMP messages with BERStudio."
---

# BER Check

The **BER format check** dialog finds the PKI format of BER data and checks if it is valid. Open it from **Tool > Check BER**.

![BERStudio BER format check dialog with the list of supported formats and source input](../images/ber_check_dlg.png)

*Figure 1. BER format check dialog.*

## What It Does

You may get a file and not know what it is: a certificate, a CSR, or a private key? Or you may need to know if a file is really valid. **BER Check** detects the PKI type of the data and checks if it follows that format.

## Supported Formats

Certificate, CRL, CSR, PublicKey, PrivateKey, PrivateKeyInfo, EncPrivateKey, CMS, PKCS7, OCSP response, and CMP message.

## Controls

| Control | Description |
| --- | --- |
| BER file / Find | Uses a file as the source. |
| Source | Source format (**Hex** or **Base64**) and data, when no file is used. |
| BER Type Check | Detects the format of the source. |
| Format | The format to check. |
| Format Check | Checks the source against the selected format. |
| V | Opens the detail viewer for the format. Encrypted keys need a password. |
| D | Decodes the source in the main window. |
| Clear / Close | Clears the input or closes the dialog. |

## How to Check

1. Select a file with **Find**, or enter Hex or Base64 data.
2. Select **BER Type Check** to detect the format, or select a format yourself.
3. Select **Format Check**.
4. Select **V** to see details or **D** to decode.

## Example

**Find out what a file is**

1. Select **Tool > Check BER**.
2. Select **BER file** and **Find**, then choose the file.
3. Select **BER Type Check**. The detected type (for example **Certificate**) is selected in the list.
4. Select **V** to open the matching detail view.

**Check that a file is a valid CRL**

1. Load the file.
2. Select **CRL** in the format list.
3. Select **Format Check**. A message shows success or the error.

## Tips and Troubleshooting

- If BER Type Check cannot detect the type, the data may be damaged or in an unsupported format.
- For an encrypted private key, **V** asks for the password.
- Select **D** to see the raw structure in the main window.

## Related Guides

- [Decode BER](DECODE_DATA_DLG_EN.md)
- [Certificate Information](CERT_INFO_DLG_EN.md)
- [CRL Information](CRL_INFO_DLG_EN.md)
